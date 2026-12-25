# Stage 1: first cluster

**Goal:** understand what Kubernetes does for you, using a tiny web app that replies with the name of the pod that answered.

Run everything from the `odoo-k8s-lab` folder, with Docker Desktop running.

## The idea

You don't tell Kubernetes *what to do*. You tell it *what should exist*, and it keeps working to make that true. If something disappears, it notices the difference and repairs it.

| Word | Meaning |
|---|---|
| Cluster | A group of machines that Kubernetes manages as one |
| Node | One of those machines. Here, each is a Docker container on the Mac |
| Pod | The smallest thing Kubernetes runs: one or more containers sharing an address |
| Deployment | "Keep N copies of this pod running" |
| Service | A stable name and address in front of pods that come and go |
| Label | A tag such as `app: hello`. Services and Deployments use it to find their pods |

## 1. Create the cluster

First check that Docker is running. This should print a version number:

```bash
docker info --format '{{.ServerVersion}}'
```

If it says `failed to connect to the docker API`, run `open -a Docker`, wait for it to start, and check again.

```bash
kind create cluster --config kind-cluster.yaml
```

```bash
kubectl get nodes
```

One control plane and two workers. New workers show `NotReady` for a few seconds.

```bash
kubectl get pods -A
```

This lists the pods in every namespace. Kubernetes runs its own parts as pods too: look for `etcd`, `kube-apiserver`, `kube-scheduler` and `coredns`.

## 2. Run an app

Read `deployment.yaml` first, then:

```bash
kubectl apply -f stage1-first-cluster/deployment.yaml
```

```bash
kubectl get pods -o wide
```

**Look at:** the `NODE` column. Who decided where each pod runs?

## 3. Delete a pod

Copy one pod name from the list:

```bash
kubectl delete pod PASTE-A-POD-NAME
```

```bash
kubectl get pods
```

There are three again, and one has a new name and a small `AGE`.

```bash
kubectl get events --sort-by=.lastTimestamp
```

**Explain in your own words:** what noticed the pod was gone, and why is the name different?

## 4. Give it a stable address

```bash
kubectl apply -f stage1-first-cluster/service.yaml
```

```bash
kubectl get endpointslices -l kubernetes.io/service-name=hello
```

The addresses under `ENDPOINTS` are your pods. Compare them with `kubectl get pods -o wide`.

The next command uses a small image containing `curl`. Each node keeps its own images, so download it on both workers first. Otherwise the first run on each node waits for the download and can time out:

```bash
docker exec odoo-lab-worker crictl pull docker.io/curlimages/curl:8.16.0
```

```bash
docker exec odoo-lab-worker2 crictl pull docker.io/curlimages/curl:8.16.0
```

Now call the app by name from inside the cluster. This starts a temporary pod and removes it afterwards:

```bash
kubectl run probe --rm -i --restart=Never --image=curlimages/curl:8.16.0 --command -- sh -c 'sleep 2; for i in 1 2 3 4 5 6; do curl -s http://hello | grep Hostname; done'
```

The `sleep 2` gives `kubectl` time to connect. Without it, the first replies can be missing from your screen.

**Look at:** the hostname changes. The Service spreads requests across the pods, at random rather than in strict turns.

To see it in your browser, run this, open <http://localhost:8080>, and press Ctrl+C when you're done:

```bash
kubectl port-forward service/hello 8080:80
```

The hostname stays the same here, because a port-forward connects to one pod and stays on it. It's a debugging tool, not a way to publish an app.

## 5. Scale, then see which side wins

```bash
kubectl scale deployment hello --replicas=5
```

```bash
kubectl get pods
```

```bash
kubectl apply -f stage1-first-cluster/deployment.yaml
```

```bash
kubectl get deployment hello
```

It's back to three, because the file says three. This is why teams change the file and not the live cluster.

## 6. Explore with k9s

```bash
k9s
```

Arrow keys move, `Enter` opens, `l` shows logs, `d` describes, `Esc` goes back, `:q` quits.

## Challenge

This app should answer at `http://shop`, but it doesn't.

```bash
kubectl apply -f stage1-first-cluster/challenge/broken.yaml
```

Check whether it works:

```bash
kubectl run probe --rm -i --restart=Never --image=curlimages/curl:8.16.0 --command -- sh -c 'sleep 2; curl -sS -m 4 http://shop'
```

Work from the outside in: are the pods running, what do their events say, and does the Service have any endpoints?

- `kubectl get pods`
- `kubectl describe pod POD-NAME` (read `Events` at the bottom)
- `kubectl get endpointslices`

Edit `challenge/broken.yaml`, apply it again, and repeat until it answers. Compare it with `challenge/fixed.yaml` only when you're done. Don't stop at the first fault you fix. Write down what you saw, what you thought, and what it really was.

## Clean up

Remove the apps but keep the cluster for stage 2:

```bash
kubectl delete -f stage1-first-cluster/
```

```bash
kubectl delete -f stage1-first-cluster/challenge/broken.yaml
```

If you ever want a completely fresh start, `kind delete cluster --name odoo-lab` removes the cluster and everything in it.
