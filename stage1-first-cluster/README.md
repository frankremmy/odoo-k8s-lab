# Stage 1: First cluster

**Goal:** see what Kubernetes does by itself, using a small web app that replies with the name of the pod that answered. Then diagnose an app that doesn't work.

**Runs on:** a three-node kind cluster (one control plane, two workers), Kubernetes 1.37.0, on a Mac

To follow it step by step, use [`GUIDE.md`](GUIDE.md). This page is what happened when I ran it.

## How it fits together

```
 Deployment "hello"            "three copies should exist"
      |
 ReplicaSet hello-85897c8cf9   counts the pods, creates any that are missing
      |
 pod   pod   pod               disposable: a new name and a new IP each time
      ^
 Service "hello"               fixed name and IP, sends traffic to ready pods labelled app=hello
```

Files: [`deployment.yaml`](deployment.yaml), [`service.yaml`](service.yaml)

## Results

| Test | What happened |
|---|---|
| Delete a pod | The ReplicaSet created a replacement, which started about a second later |
| Delete a pod behind the Service | Its IP left the endpoint list and the new pod's IP joined. `http://hello` answered 6 of 6 requests afterwards |
| Scale to 5 by hand, then apply the file again | Back to 3, because the file says 3 |
| Delete the Deployment | Its pods went too, and nothing recreated them |

### A pod is replaced, not restarted

```
42s   Killing            pod/hello-85897c8cf9-q5lm4      Stopping container whoami
42s   SuccessfulCreate   replicaset/hello-85897c8cf9     Created pod: hello-85897c8cf9-bpv8s
42s   Scheduled          pod/hello-85897c8cf9-bpv8s      Successfully assigned default/hello-85897c8cf9-bpv8s to odoo-lab-worker2
41s   Started            pod/hello-85897c8cf9-bpv8s      Container started
```

The first three pods took 12 to 16 seconds, because each worker had to download the image. The replacement was quick because its worker already had it.

### The Service follows the pods

I watched the endpoint list while deleting the pod at `10.244.1.3`:

```
$ kubectl get endpointslices -l kubernetes.io/service-name=hello -w
hello-k58bt   IPv4   80   10.244.2.3,10.244.1.3,10.244.2.2
hello-k58bt   IPv4   80   10.244.2.3,10.244.2.2
hello-k58bt   IPv4   80   10.244.2.3,10.244.2.2,10.244.1.9
```

I had predicted that the list wouldn't change. It still has three entries, but they aren't the same three, and that is why the app stays reachable. (AGE column and one repeated line removed.)

## The challenge: an app that won't answer

[`challenge/broken.yaml`](challenge/broken.yaml) has faults planted in it for practice. The symptom:

```
curl: (7) Failed to connect to shop port 80 after 6 ms: Could not connect to server
```

**First fault: the image doesn't exist.** The pods showed `ErrImagePull`, and the end of the event message gave the reason:

```
Failed to pull image "traefik/whoami:v1.11.00": ... docker.io/traefik/whoami:v1.11.00: not found
```

The registry answered, so it wasn't a network or login problem. Comparing it with the working app showed the typo:

```
$ kubectl get deployments -o wide
NAME    READY   IMAGES                    SELECTOR
hello   3/3     traefik/whoami:v1.11.0    app=hello
shop    0/2     traefik/whoami:v1.11.00   app=shop
```

**Second fault: the Service matched no pods.** Its selector was `app: shopp`, but the pods are labelled `app: shop`. Nothing reports this as an error. The only sign is an empty endpoint list:

```
NAME          ADDRESSTYPE   PORTS     ENDPOINTS
hello-k58bt   IPv4          80        10.244.2.2,10.244.1.9,10.244.1.11
shop-q2fnq    IPv4          <unset>   <unset>
```

**After fixing both** ([`challenge/fixed.yaml`](challenge/fixed.yaml)):

```
shop-q2fnq    IPv4          80        10.244.2.13,10.244.1.13

Hostname: shop-5986f456dc-28k7g
```

## What broke that wasn't planned

### 1. The cluster wouldn't create

`kind create cluster` failed with a long block of JSON. The cause was in the last line:

```
failed to connect to the docker API at unix:///.../docker.sock; check if the path is correct and if the daemon is running
```

Docker Desktop had updated itself earlier that day and later shut down. The log showed a clean shutdown, but not what triggered it.

**Fix:** start Docker, and check `docker info --format '{{.ServerVersion}}'` before creating a cluster.

### 2. Three of six replies were missing

A test pod sent six requests, but only three replies appeared. The app was fine. The pod had started sending before `kubectl` was connected to show its output. Run side by side, the original command showed 3 of 6 replies, and the same command with a two-second pause showed 6 of 6.

**Fix:** start the test command with `sleep 2`.

### 3. Test pods timed out on one worker only

Some test pods never started, and all of them were on the same worker. Each node keeps its own images, and that one didn't have the `curl` image yet. On the other worker, the download had taken 52.6 seconds, close to the one minute that `kubectl run` waits.

`kind load docker-image` should copy an image from the Mac to the nodes, but it failed here with `content digest ... not found`.

**Fix:** download the image on each node with `docker exec odoo-lab-worker crictl pull docker.io/curlimages/curl:8.16.0`.

## Takeaways

- When an app won't answer, check the pods, then their events, then the Service's endpoints.
- Running pods with empty endpoints usually mean the Service's selector doesn't match the pods' labels.
- Never rely on one pod's name or IP. Use a Service.
- Change the file, not the live cluster. The next `kubectl apply` undoes manual changes.
- To remove an app, delete the Deployment. Deleting its pods only makes new ones.
- In a long error, read the last line first.
