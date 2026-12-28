# Stage 4: Network policies, access rules and non-root containers

**Goal:** assume something in the cluster gets broken into, and limit what the attacker can do next.

**Runs on:** the cluster, Odoo and HTTPS gateway from [stage 3](../stage3-reliability/). Nothing new to download except a small `curl` image for the challenge.

To follow it step by step, use [`GUIDE.md`](GUIDE.md). This page is what happened when I ran it.

## How it fits together

```
 browser -> Traefik -> Odoo -> PostgreSQL
            (no root)  (no root)  (no root)

 any other pod ----X--> Odoo, PostgreSQL        network policies
 support helper --look only--> pods and logs    RBAC
 unsafe new pod ---X--> namespace "odoo"        Pod Security
```

| File | What it does |
|---|---|
| [`01-network-policies.yaml`](01-network-policies.yaml) | Blocks all traffic in the namespace, then opens only what Odoo and its database need |
| [`02-support-role.yaml`](02-support-role.yaml) | A read-only identity for a support colleague |
| [`03-postgres.yaml`](03-postgres.yaml), [`04-odoo.yaml`](04-odoo.yaml) | The stage 3 database and Odoo, locked down |
| [`05-traefik.yaml`](05-traefik.yaml) | The stage 3 gateway, no longer root |
| [`06-namespace.yaml`](06-namespace.yaml) | Makes Kubernetes refuse unsafe pods |

## Results

### Network policies: the intruder is shut out

I started a pod in a different namespace and pointed it at the database:

```
db.odoo:5432 - no response
```

It couldn't even try a password. Odoo still answered `200` over HTTPS, so the rules blocked the intruder without blocking the app.

I didn't keep the output from before the rules. In separate tests without them, a pod in any namespace could connect.

### Access rules: look, but don't touch

I acted as the support helper with `kubectl --as=system:serviceaccount:odoo:support`:

| The helper tried to | Result |
|---|---|
| List pods | Allowed |
| Read Odoo's log | Allowed |
| Read the database password's Secret | Forbidden |
| Delete the database pod | Forbidden |
| Run a command inside Odoo | Forbidden |
| List pods in `kube-system` | Forbidden |

Each refusal says who asked, what they tried, and where:

```
pods "postgres-0" is forbidden: User "system:serviceaccount:odoo:support"
cannot delete resource "pods" in API group "" in the namespace "odoo"
```

### Non-root containers

I predicted that Traefik was the one running as root. It was, but it wasn't the only one:

| | `id` before | `id` after |
|---|---|---|
| Traefik | uid 0 (root) | uid 65532 |
| PostgreSQL | uid 0 (root) | uid 999 |
| Odoo | uid 100 | uid 100 |

Traefik mattered most, because it's the only one that faces outside. PostgreSQL's image starts as root and then switches user for the database itself, so the root part was the container and any command run in it.

Odoo wasn't root, but it carried a Kubernetes login token it never used. That's gone, and it can no longer change its own program files. After the change, the site loaded and my contact and its photo were still there.

### Making it a rule

Fixing these pods doesn't stop the next one from being unsafe, so I turned on the `restricted` level for the namespace. I predicted that the intruder would never be created there, and it wasn't:

```
pods "intruder" is forbidden: violates PodSecurity "restricted:latest":
allowPrivilegeEscalation != false, unrestricted capabilities,
runAsNonRoot != true, seccompProfile
```

(Shortened.) I was the administrator and was still refused. RBAC looks at who is asking; Pod Security looks at what they're asking for.

## Design choices

- **Block first, then open.** Forgetting a rule breaks something visibly. The other way round, forgetting a rule leaves a hole that nobody notices.
- **Odoo is allowed to use DNS.** Without it, Odoo can't turn the name `db` into an address.
- **The helper can't run commands in pods.** Odoo gets the database password as an environment variable, so `exec` would reveal it without any access to Secrets.
- **Traefik keeps its token.** It has to read routes from Kubernetes. Odoo and PostgreSQL don't, so theirs are gone.
- **Small writable folders where they're needed.** With a read-only file system, Odoo still needs `/tmp`, and PostgreSQL needs `/tmp` and a place for its socket.
- **The finished setup Job was deleted.** `odoo-init` from stage 2 was the one pod that broke the new rule. The data isn't part of it.

## The challenge: a status board that shows nothing

[`challenge/broken.yaml`](challenge/broken.yaml) should list the pods in the namespace and check that Odoo answers. It has three faults planted for practice, one from each part of this stage.

**First fault: a pod that was never created.** `kubectl apply` said the Deployment was `created`, but the ReplicaSet wanted one pod and had none:

```
NAME                                      DESIRED   CURRENT   READY   AGE
replicaset.apps/status-board-5d87586874   1         0         0       107s
```

Its events gave the reason, `FailedCreate`, and the exact setting: `allowPrivilegeEscalation` was `true`. `kubectl` had only warned me, because a Deployment is allowed. It was the ReplicaSet that got refused.

**Second fault: a network policy aimed at nothing.** The pod ran, but nothing answered:

```
curl: (28) Resolving timed out after 4001 milliseconds
```

`Resolving` means it was stuck at the DNS lookup. The policy meant to let it out was for `app=statusboard`, and the pod is labelled `app=status-board`. One missing hyphen, and no warning: a policy that matches no pods is still valid.

**Third fault: the wrong permission.** Odoo now answered `200`, but the list of pods didn't come:

```
pods is forbidden: User "system:serviceaccount:odoo:status-board" cannot list resource "pods"
```

The Role allowed `get`, which reads one pod by name. The board needs `list`. I replaced `get` with `list` rather than allowing both, and the board works without `get`.

**After fixing all three** ([`challenge/fixed.yaml`](challenge/fixed.yaml)):

```
--- pods, from the Kubernetes API
      3         "phase": "Running",
--- Odoo
answered 200
```

## What broke that wasn't planned

### 1. An error I didn't see

With the third fault still there, I thought the log was clean. The earlier errors had started with `curl:`. This time `curl` had worked, and the refusal was inside the answer it got back.

**Fix:** check for the result I want, not only for the absence of an error. The list of pods was missing.

### 2. The right refusal for the wrong reason

To prove that Odoo's file system was read-only, I ran `touch /usr/bin/test` and got `Permission denied` instead of `Read-only file system`. The lock was on. But `/usr/bin/test` is a real program that belongs to root, so I was refused for that first.

**Fix:** use a name that doesn't exist. `touch /usr/bin/new-file` gave `Read-only file system`. The first error is about which user you are; the second applies to everyone, root included.

## Limits

- **Network policies trust labels.** In a test, a pod in the same namespace labelled `app: odoo` got through to the database. Who may create pods matters just as much.
- **A new pod is uncovered for a moment.** In a test on this cluster, one could reach the network for a few seconds before the rules caught up.
- **Odoo can't reach the internet.** That's deliberate, but sending email or installing apps from Odoo's store would need a new rule.
- **The `restricted` level doesn't check everything.** It doesn't ask for a read-only file system or for the token to be removed.
- **Only the `odoo` namespace has these rules.** The gateway's namespace has no network policies and no Pod Security level.
- **The database password is still an environment variable** inside Odoo's pod.

## Takeaways

- No answer points to the network rules. An answer that says `forbidden` points to permissions. No pod at all points to the ReplicaSet's events.
- `created` means Kubernetes saved the request, not that anything is running.
- A password is one lock. These rules still help if it leaks.
- Read a refusal to the end. It usually names the exact fix.
