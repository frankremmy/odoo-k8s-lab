# Stage 2: Odoo and its database

**Goal:** run a real application with real data, then delete its pods and prove nothing is lost.

Run everything from the `odoo-k8s-lab` folder. Check the cluster first: `kubectl get nodes` should show three nodes as `Ready`.

## The idea

In stage 1 any `hello` pod could replace any other, because none of them stored anything. A database is different. A replacement with an empty disk would start perfectly and have none of your data. So the data has to live **outside** the pod.

| Word | Meaning |
|---|---|
| Namespace | A separate area of the cluster, here called `odoo` |
| Secret | Passwords, kept apart from your files. Encoded, **not encrypted**: anyone allowed to read it can decode it |
| ConfigMap | Settings that aren't secret, such as `odoo.conf` |
| PersistentVolumeClaim (PVC) | A request for a disk: "I need 2 GB that outlives my pod" |
| PersistentVolume (PV) | The actual disk the cluster provides for that request |
| StatefulSet | Like a Deployment, but each pod keeps the same name and the same disk |
| Job | Runs once, then stops |

```
 browser -> port-forward -> Service "odoo" -> Odoo pod ------> Service "db" -> postgres-0
                                                |                                 |
                                       disk "odoo-filestore"             disk "data-postgres-0"
                                       uploaded files, images            customers, orders, users
```

## 0. Put the images on both workers

They're large: Odoo is about 700 MB, and each worker needs its own copy. On a slow connection this can take half an hour or more, so do it first. If an image is already there, the command returns straight away.

```bash
for n in odoo-lab-worker odoo-lab-worker2; do docker exec $n crictl pull docker.io/library/odoo:19.0-20261215; docker exec $n crictl pull docker.io/library/postgres:17.12; done
```

## 1. Make a space and a password

```bash
kubectl apply -f stage2-odoo/00-namespace.yaml
```

Make `odoo` your default namespace, so you don't have to type it every time:

```bash
kubectl config set-context --current --namespace=odoo
```

Create a random database password. It goes straight into the cluster, never into a file or Git:

```bash
kubectl create secret generic odoo-db --from-literal=password="$(openssl rand -hex 16)"
```

```bash
kubectl describe secret odoo-db
```

**Look at:** it shows the size of the password, not the password.

## 2. Start the database

Read `01-postgres.yaml` first, then:

```bash
kubectl apply -f stage2-odoo/01-postgres.yaml
```

```bash
kubectl get pods
```

```bash
kubectl get pvc
```

**Look at:** the pod is called `postgres-0`, with no random ending. The PVC says `Bound`, which means it has its disk.

## 3. Prepare Odoo

```bash
kubectl apply -f stage2-odoo/02-odoo-config.yaml
```

```bash
kubectl get pvc
```

**Look at:** `odoo-filestore` is `Pending`. That's normal here: this cluster waits until a pod needs the disk before creating it. `kubectl describe pvc odoo-filestore` says so.

Now the one-time setup, which creates Odoo's tables:

```bash
kubectl apply -f stage2-odoo/03-odoo-init.yaml
```

```bash
kubectl logs -f job/odoo-init
```

If it says the container is still being created, wait a few seconds and try again. The setup itself takes about half a minute. When the log stops:

```bash
kubectl get jobs
```

You want `Complete` and `1/1`.

## 4. Start Odoo

```bash
kubectl apply -f stage2-odoo/04-odoo.yaml
```

```bash
kubectl rollout status deployment/odoo
```

In a second terminal, leave this running:

```bash
kubectl port-forward service/odoo 8069:8069
```

Open <http://localhost:8069>. If it doesn't load, give Odoo a few seconds and refresh. Log in with `admin` and `admin`, then change that password from your profile menu.

Type both by hand, in lower case: a browser may fill in a saved password from another project. Don't use the sign-up link. It creates a customer ("portal") account, which only shows "You are logged in" and can't open any apps.

Now make some data you'd be sorry to lose. In **Contacts**, create a new contact, **give it a photo**, and save it. The name goes into PostgreSQL and the photo goes onto the filestore disk, so this tests both.

## 5. Prove the data survives

**Predict first:** what happens to your contact, and to its photo, when both pods are deleted?

```bash
kubectl delete pod postgres-0
```

```bash
kubectl delete pod -l app=odoo
```

```bash
kubectl get pods
```

**Look at:** which pod came back with the same name, and which one didn't?

The port-forward was attached to the old pod, so it no longer works. If it's still running, press Ctrl+C. Start it again, then refresh the page:

```bash
kubectl port-forward service/odoo 8069:8069
```

## 6. Find where the data really is

```bash
kubectl get pvc,pv
```

**Look at:** `RECLAIM POLICY` says `Delete`. The disk survives losing its pod, but **not** losing its PVC. Deleting the namespace deletes the PVCs too, and your data with them. That's why stage 5 covers backups.

## Challenge

A small stock database should start, and keep its data when its pod is deleted. It does neither.

```bash
kubectl apply -f stage2-odoo/challenge/broken.yaml
```

There are three faults. Two stop it from starting. The third is silent, and only this test finds it:

```bash
kubectl exec deploy/stock -- psql -U postgres -c "create table items(name text)" -c "insert into items values ('laptop stand')"
```

```bash
kubectl delete pod -l app=stock
```

```bash
kubectl exec deploy/stock -- psql -U postgres -c "select * from items"
```

It's fixed when that last command still shows `laptop stand`. If it says the container isn't found or the server isn't ready, wait a few seconds and repeat it.

Useful commands:

- `kubectl get pods,pvc`
- `kubectl describe pod POD-NAME` and `kubectl describe pvc stock-data`
- `kubectl get storageclass`
- `kubectl describe secret odoo-db`

A PVC's storage class can't be edited once it exists. To change it, delete the challenge with `kubectl delete -f stage2-odoo/challenge/broken.yaml` and apply it again.

Write down what you saw, what you first thought it was, and what it really was. Compare with `challenge/fixed.yaml` only when you're done.

## Clean up

Remove the challenge and **keep Odoo**, which stage 3 builds on:

```bash
kubectl delete -f stage2-odoo/challenge/broken.yaml
```
