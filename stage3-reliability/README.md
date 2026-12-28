# Stage 3: Health checks, limits, rollouts and HTTPS

**Goal:** let Kubernetes see how Odoo is really doing, survive a bad release, and open Odoo at a proper HTTPS address.

**Runs on:** the cluster and the Odoo from [stage 2](../stage2-odoo/), with Traefik 3.8.3 and Gateway API 1.7.0

To follow it step by step, use [`GUIDE.md`](GUIDE.md). This page is what happened when I ran it.

## How it fits together

```
 browser -> odoo-lab-door -> port 30443 on a node -> Traefik -> Service "odoo" -> Odoo pod
            (on my Mac)                              HTTPS ends here
```

| File | What it does |
|---|---|
| [`01-postgres.yaml`](01-postgres.yaml) | The stage 2 database, plus a readiness check and limits |
| [`02-odoo.yaml`](02-odoo.yaml) | The stage 2 Odoo, plus three health checks and limits |
| [`03-limits-demo.yaml`](03-limits-demo.yaml) | One pod that eats memory and one that eats CPU |
| [`04-web-v1.yaml`](04-web-v1.yaml), [`05-web-v2-broken.yaml`](05-web-v2-broken.yaml) | A small app, and a second version with a bug |
| [`06-gateway-controller.yaml`](06-gateway-controller.yaml) | Traefik, which receives the web traffic |
| [`07-gateway.yaml`](07-gateway.yaml) | The HTTPS front door, and the route to Odoo |
| [`08-odoo-config.yaml`](08-odoo-config.yaml) | Odoo's settings, plus `proxy_mode` |

## Results

### Health checks: I took the database away

| | Odoo `READY` | `RESTARTS` | Gets traffic |
|---|---|---|---|
| Database up | 1/1 | 0 | Yes |
| Database gone | 0/1 | 0 | No |
| Database back | 1/1 | 0 | Yes |

It was the same Odoo pod throughout. Kubernetes stopped sending it traffic, left it running, and started again when the database returned.

### Limits: two greedy pods

| | Limit | What happened |
|---|---|---|
| Memory | 64Mi | Killed: `OOMKilled`, exit code 137, 3 restarts in 49 seconds |
| CPU | A fifth of a core | Slowed down: still `Running`, 0 restarts, about 57 seconds spent waiting |

CPU can be shared out more slowly. Memory can't, so the program is stopped.

### Rollouts: the same mistake, two outcomes

I released a broken version of a small app with three copies while sending it steady traffic. The new pod started but never became ready, so it got no visitors and the old pods stayed:

```
NAME                   READY   STATUS    RESTARTS   AGE
web-564f8896b4-kvtph   0/1     Running   0          81s
web-584c4c49cd-2jwng   1/1     Running   0          4m22s
web-584c4c49cd-8sb79   1/1     Running   0          4m22s
web-584c4c49cd-pw7jn   1/1     Running   0          4m22s
```

All 164 requests, up to the moment I deleted the app, were answered by version 1.

Then I gave Odoo an image that doesn't exist. This time there was an outage:

```
NAME                  READY   STATUS         RESTARTS   AGE
odoo-68f76c77-gbmzh   0/1     ErrImagePull   0          13s
```

| | Small app | Odoo |
|---|---|---|
| Strategy | `RollingUpdate`: start the new pod, then remove an old one | `Recreate`: remove the old pod, then start the new one |
| Result | No outage | Offline until I ran `kubectl rollout undo` |

### HTTPS

`https://odoo.localhost` returns `200`. A client that hasn't been told about the certificate refuses it, as it should:

```
curl: (60) SSL certificate problem: self signed certificate
```

Odoo's own idea of its address changed from `http://odoo.localhost` to `https://odoo.localhost` once `proxy_mode` was on. Without that, links in its emails would start with `http`.

## Design choices

- **Readiness and liveness ask different questions.** Readiness uses `/web/health?db_server_status=1`, which fails without the database. Liveness uses `/web/health`, which doesn't look at it. Restarting Odoo can't repair a database.
- **The checks wait 5 seconds, not the default 1.** In a test, Odoo's first answer after losing its database took 3 seconds. The default would have counted that as a failure.
- **The login page isn't used as a health check.** With the database down it answers `302`, which Kubernetes counts as healthy.
- **The database has no liveness check.** Restarting a busy database can make things worse.
- **Gateway API, not Ingress.** The widely used ingress-nginx controller was retired in March 2026.
- **The private key stays out of Git.** It's in `secrets/`, which is ignored.
- **A small `socat` container lets traffic in.** The cluster was built without open ports, and adding them would have meant recreating it and losing Odoo's data. It listens on `127.0.0.1`, so only this Mac can reach it.

## The challenge: a portal that won't stay up

[`challenge/broken.yaml`](challenge/broken.yaml) is a customer portal with three faults planted for practice. Each one hid the next.

**First fault: a memory limit of almost nothing.** Both pods stayed at `ContainerCreating`, and the events said there was `no space left on device`. No disk was full. The better clue was printed by `kubectl apply`:

```
Warning: ...limits[memory]: fractional byte value "64m" is invalid, must be an integer
```

In Kubernetes, `m` means one thousandth, so `64m` of memory is 0.064 of a byte. It should have been `64Mi`. The odd message comes from the small in-memory folder that holds the pod's access token: it can't be larger than the memory limit.

**Second fault: a check on the wrong port.** The pods reached `1/1`, then restarted again and again until they were in `CrashLoopBackOff`. The app wasn't crashing. Kubernetes was stopping it:

```
Liveness probe failed: Get "http://10.244.1.59:8080/health": connect: connection refused
Container portal failed liveness probe, will be restarted
```

The app listens on port 80.

**Third fault: a route to a port that doesn't exist.** Both pods were healthy with 0 restarts, and the page still returned `500`. The route explained it:

```
Message:   Cannot load HTTPBackendRef odoo/portal: service port 8080 not found
Reason:    BackendNotFound
```

**After fixing all three** ([`challenge/fixed.yaml`](challenge/fixed.yaml)), `https://portal.localhost` answered `Name: customer-portal`.

## What broke that wasn't planned

### 1. Odoo looked offline, but it wasn't

The browser couldn't load Odoo, twice, while its pod was `1/1`. I had closed the `port-forward`, so nothing connected my Mac to the cluster.

**Fix:** start it again. If the pod is ready and the page won't load, check the path to it before the app. HTTPS through the gateway has since replaced `port-forward`.

### 2. The events were missing

`kubectl describe pod -l app=portal` showed no events, which is where the cause was. It leaves them out when it describes more than one pod.

**Fix:** describe one pod by name, or add `--show-events=true`.

### 3. A fix that wasn't saved

After the first fix, the pods didn't change. `kubectl apply` had said the Deployment was `unchanged`, and `grep` showed the file still had `64m`. The same thing happened in stage 2. This time the check found it straight away.

## Limits

- **The certificate is self-signed.** Browsers warn about it, and it expires after 90 days. A real one comes with the cloud stage.
- **Updating Odoo still means a short outage,** because of `Recreate`.
- **Traffic between Traefik and Odoo is plain HTTP** inside the cluster.
- **Anything in the cluster can reach the database.** Network policies are stage 4.
- **An undo only changes the cluster.** The broken file stays broken until someone fixes it.

## Takeaways

- `Running` means the program started. It takes a readiness check to know it works.
- When a pod keeps restarting, first find out whether the app stopped or Kubernetes stopped it.
- The rollout strategy decides whether a bad release is an outage.
- Work inwards to outwards: did it start, does it stay up, can visitors reach it?
- An error can describe the symptom correctly and still point to the wrong cause.
