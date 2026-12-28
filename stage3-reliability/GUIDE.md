# Stage 3: Health checks, limits, rollouts and HTTPS

**Goal:** make Odoo tell Kubernetes how it's doing, survive a bad release, and open at a proper HTTPS address.

Run everything from the `odoo-k8s-lab` folder. Check first: `kubectl get nodes` should show three nodes as `Ready`, and `kubectl get pods` should show Odoo and `postgres-0` running. If it doesn't, make `odoo` your default namespace: `kubectl config set-context --current --namespace=odoo`.

This stage has four parts. Each one works on its own, so you can stop after any of them.

## The idea

So far Kubernetes has only known whether a program is *running*. That isn't the same as *working*.

| Word | Meaning |
|---|---|
| Startup probe | "Have you finished starting?" The other checks wait for it |
| Readiness probe | "Can you serve a page?" If not, the pod gets no traffic, but is left running |
| Liveness probe | "Are you responding at all?" If not, the pod is restarted |
| Request | What the scheduler sets aside for a pod |
| Limit | The most a pod can use |
| Rollout | Replacing old pods with new ones after a change |
| Gateway | The front door: an open port and its certificate |
| HTTPRoute | The signpost: which address leads to which Service |

## 0. Put the images on both workers

The only new image is Traefik, about 60 MB. If it's already there, the command returns straight away.

```bash
for n in odoo-lab-worker odoo-lab-worker2; do docker exec $n crictl pull docker.io/library/traefik:v3.8.3; done
```

---

# Part A: Health checks

## 1. Add the checks

Read `02-odoo.yaml` first and find the three probes. Which one asks about the database?

```bash
kubectl apply -f stage3-reliability/01-postgres.yaml -f stage3-reliability/02-odoo.yaml
```

```bash
kubectl rollout status deployment/odoo
```

Both pods are replaced, and your data stays on its disks.

```bash
kubectl describe service odoo | grep Endpoints
```

**Look at:** one address. That's the list of pods that get traffic.

## 2. Take the database away

**Predict first:** will Odoo's pod restart, stay as it is, or something else?

```bash
kubectl scale statefulset/postgres --replicas=0
```

Wait about 15 seconds, then:

```bash
kubectl get pods
```

```bash
kubectl describe service odoo | grep Endpoints
```

**Look at:** the `READY` and `RESTARTS` columns for Odoo, and the list of addresses. Now bring the database back:

```bash
kubectl scale statefulset/postgres --replicas=1
```

```bash
kubectl get pods -w
```

Press Ctrl+C when Odoo is `1/1`. You didn't touch Odoo at any point.

---

# Part B: Resource limits

## 3. Go over the limits

`03-limits-demo.yaml` has two greedy pods. One takes more and more memory, the other takes as much CPU as it can.

**Predict first:** what happens to each one?

```bash
kubectl apply -f stage3-reliability/03-limits-demo.yaml
```

Wait about 20 seconds, then:

```bash
kubectl get pods -l demo=limits
```

```bash
kubectl describe pod memory-hog | grep -A4 "Last State"
```

**Look at:** the reason and the exit code. 137 means the program was killed from outside.

Now the other one. Run this twice, a few seconds apart:

```bash
kubectl exec cpu-hog -- grep throttled /sys/fs/cgroup/cpu.stat
```

**Look at:** `nr_throttled`, which counts how often it was made to wait. It's still `Running`.

CPU can be shared out more slowly. Memory can't be, so the only option is to stop the program.

```bash
kubectl delete -f stage3-reliability/03-limits-demo.yaml
```

---

# Part C: Rollouts and rollbacks

## 4. Ship a broken version

`web` is a small app with three copies that says which version it is.

```bash
kubectl apply -f stage3-reliability/04-web-v1.yaml
```

```bash
kubectl rollout status deployment/web
```

In a **second terminal**, send it steady traffic and leave it running:

```bash
kubectl run probe --image=curlimages/curl:8.16.0 --rm -it --restart=Never --command -- sh -c 'sleep 2; while true; do curl -s -m 2 http://web/ | grep Name || echo FAILED; sleep 1; done'
```

Version 2 has a bug: it starts, but listens on the wrong port. **Predict first:** what will the second terminal show?

```bash
kubectl apply -f stage3-reliability/05-web-v2-broken.yaml
```

```bash
kubectl rollout status deployment/web
```

This one fails after about 30 seconds. That's the point.

```bash
kubectl get pods -l app=web
```

**Look at:** how many old pods are left, and what `READY` says for the new one. Without a readiness check, Kubernetes would have replaced all three.

## 5. Undo it

```bash
kubectl rollout undo deployment/web
```

```bash
kubectl rollout status deployment/web
```

The warning is worth reading. An undo changes the cluster, not your files, so anyone who applies the broken file again brings the bug back. In real work, fix the file as well.

Stop the traffic with Ctrl+C, then remove the app:

```bash
kubectl delete -f stage3-reliability/04-web-v1.yaml
```

## 6. Now do it to Odoo

This asks for an Odoo version that doesn't exist. **Predict first:** will Odoo stay up, like `web` did?

```bash
kubectl set image deployment/odoo odoo=odoo:19.0-typo
```

```bash
kubectl get pods
```

Look at the `strategy` in `02-odoo.yaml` to see why. Then undo it:

```bash
kubectl rollout undo deployment/odoo
```

```bash
kubectl rollout status deployment/odoo
```

---

# Part D: HTTPS

```
 browser -> odoo-lab-door -> port 30443 on a node -> Traefik -> Service "odoo" -> Odoo pod
            (on your Mac)                            HTTPS ends here
```

## 7. Install the gateway

Kubernetes doesn't know the words `Gateway` and `HTTPRoute` until you add them:

```bash
kubectl apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.0/standard-install.yaml
```

Those are only definitions. Traefik is the program that acts on them:

```bash
kubectl apply -f stage3-reliability/06-gateway-controller.yaml
```

```bash
kubectl -n gateway rollout status deployment/traefik
```

## 8. Make a certificate

The `secrets` folder is ignored by Git, so the private key stays out of the repo.

```bash
mkdir -p secrets
```

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 90 -subj "/CN=odoo-lab" -addext "subjectAltName=DNS:odoo.localhost,DNS:portal.localhost" -keyout secrets/lab.key -out secrets/lab.crt
```

```bash
kubectl create secret tls lab-tls --cert=secrets/lab.crt --key=secrets/lab.key
```

## 9. Open the front door

```bash
kubectl apply -f stage3-reliability/07-gateway.yaml
```

```bash
kubectl get gateway,httproute
```

**Look at:** `PROGRAMMED` should say `True`.

On a cloud server, a load balancer would bring traffic in. On a Mac the cluster sits inside Docker, so a tiny container (about 5 MB) does that job. Only your Mac can reach it:

```bash
docker run -d --name odoo-lab-door --network kind -p 127.0.0.1:443:443 alpine/socat:1.8.1.3 TCP-LISTEN:443,fork,reuseaddr TCP:odoo-lab-worker:30443
```

If Docker restarts, bring it back with `docker start odoo-lab-door`.

Test it, telling `curl` which certificate to trust:

```bash
curl --cacert secrets/lab.crt -o /dev/null -sw '%{http_code}\n' https://odoo.localhost/web/login
```

You want `200`. Now ask again without naming the certificate, and read the error:

```bash
curl https://odoo.localhost/web/login
```

Open <https://odoo.localhost>. The browser warns you, for the same reason `curl` did: you signed this certificate yourself, and nobody it trusts has vouched for it. The connection is still encrypted. Continue past the warning, for this address only. Stage 6 uses a real certificate.

## 10. Tell Odoo it's behind HTTPS

Log in as `admin`, then look at the address Odoo has saved for itself:

```bash
kubectl exec postgres-0 -- psql -U odoo odoo -Atc "select value from ir_config_parameter where key='web.base.url'"
```

**Look at:** `http`, not `https`. Traefik passes plain HTTP to Odoo, so Odoo gets it wrong, and so would the links in its emails. `08-odoo-config.yaml` adds one setting, `proxy_mode`:

```bash
kubectl apply -f stage3-reliability/08-odoo-config.yaml
```

Odoo reads its settings only when it starts, so changing a ConfigMap isn't enough:

```bash
kubectl rollout restart deployment/odoo
```

```bash
kubectl rollout status deployment/odoo
```

Log out, log in as `admin` again, and repeat the `psql` command.

---

## Challenge

A customer portal should answer at `https://portal.localhost` and stay up. It does neither.

```bash
kubectl apply -f stage3-reliability/challenge/broken.yaml
```

There are three faults: one stops it starting, one appears only once it's running, and one remains when the pods look perfect. It's fixed when this prints `Name: customer-portal`, and the pods stay at 0 restarts for a minute:

```bash
curl -s --cacert secrets/lab.crt https://portal.localhost | grep Name
```

Useful commands:

- `kubectl get pods -l app=portal -w`
- `kubectl describe pod POD-NAME` (one pod at a time: it hides the events if you describe several)
- `kubectl describe httproute portal`
- `kubectl get service portal`

An error message can describe the symptom and still point you at the wrong cause. Read everything `kubectl apply` prints, too.

After each edit, save the file, apply it again, and look for `configured`. Write down what you saw, what you first thought it was, and what it really was. Compare with `challenge/fixed.yaml` only when you're done.

## Clean up

Remove the challenge and **keep Odoo and the gateway**, which stage 4 builds on:

```bash
kubectl delete -f stage3-reliability/challenge/broken.yaml
```
