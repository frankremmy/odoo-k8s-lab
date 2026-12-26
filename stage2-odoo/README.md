# Stage 2: Odoo and its database

**Goal:** run a real application with real data on Kubernetes, then delete its pods and prove that nothing is lost.

**Runs on:** the three-node kind cluster from [stage 1](../stage1-first-cluster/), with Odoo 19 and PostgreSQL 17.12

To follow it step by step, use [`GUIDE.md`](GUIDE.md). This page is what happened when I ran it.

## How it fits together

```
 browser -> port-forward -> Service "odoo" -> Odoo pod ------> Service "db" -> postgres-0
                                                |                                 |
                                       disk "odoo-filestore"             disk "data-postgres-0"
                                       uploaded files, images            customers, orders, users
```

| File | What it creates |
|---|---|
| [`00-namespace.yaml`](00-namespace.yaml) | A separate area of the cluster for the app |
| [`01-postgres.yaml`](01-postgres.yaml) | The database: a StatefulSet with its own disk, and a Service named `db` |
| [`02-odoo-config.yaml`](02-odoo-config.yaml) | `odoo.conf` as a ConfigMap, and the disk for uploaded files |
| [`03-odoo-init.yaml`](03-odoo-init.yaml) | A Job that creates Odoo's tables once, then stops |
| [`04-odoo.yaml`](04-odoo.yaml) | Odoo itself: a Deployment and a Service |

## Results

I created a contact with a photo in Odoo, then deleted the database pod and the Odoo pod. I predicted that both would survive, and they did:

| | Where it's stored | Saved | New pod started |
|---|---|---|---|
| Contact | PostgreSQL | 00:03 | 00:09 |
| Photo | A file on Odoo's own disk | 23:59 | 00:09 |

Odoo names each stored file after its SHA-1 checksum. The photo's checksum still matched its name afterwards, so the file was intact.

```
$ kubectl get pods
NAME                   READY   STATUS      RESTARTS   AGE
odoo-575644566-9vfx9   1/1     Running     0          15s
odoo-init-zs7n5        0/1     Completed   0          36m
postgres-0             1/1     Running     0          23s
```

The database pod came back with the **same name**, and Odoo's pod got a new one. A StatefulSet pod keeps its name so that it always gets its own disk back. Any Odoo pod will do, because the Deployment always points to the same disk.

## Design choices

- **The database password is never in a file.** It's random, created straight into a Secret. A Secret is only encoded, not encrypted, so access to it still has to be restricted.
- **There are two disks to protect, not one.** Uploaded files are stored outside the database, so a database backup alone would lose them.
- **`list_db = False`** turns off the web page that can create, copy and delete whole databases.
- **Setup is a Job**, separate from the running app, so a restart never repeats it. Mine took 21 seconds.
- **Odoo uses the `Recreate` strategy**, which stops the old pod before starting the new one, so two never share the files.

## The challenge: a database that forgets

[`challenge/broken.yaml`](challenge/broken.yaml) is a small stock database with three faults planted for practice.

**First fault: no disk.** The pod stayed `Pending`, and `kubectl exec` said it `does not have a host assigned`. The reason was in the claim's events, not the pod's:

```
ProvisioningFailed   storageclass.storage.k8s.io "standrad" not found
```

The class is called `standard`. With no disk, the pod was never given a node.

`Pending` isn't always a fault. Odoo's own claim was `Pending` earlier with the reason `WaitForFirstConsumer`, which only means that no pod had needed the disk yet.

**Second fault: the wrong key in the Secret.** The pod got a node, then stopped with `CreateContainerConfigError`:

```
Error: couldn't find key pasword in Secret odoo/odoo-db
```

**Third fault: the disk was attached to the wrong folder.** The pod was `Running` and the disk was `Bound`, but a row I had saved was gone after deleting the pod:

```
ERROR:  relation "items" does not exist
```

Counting the files in both folders showed why:

```
on the disk: 0
where PostgreSQL writes: 24
```

The disk was attached at `/var/lib/postgres/data`, but PostgreSQL writes to `/var/lib/postgresql/data`. The data was in the pod's temporary space.

**After fixing all three** ([`challenge/fixed.yaml`](challenge/fixed.yaml)), the row was still there after the pod was deleted:

```
     name
--------------
 laptop stand
(1 row)
```

## What broke that wasn't planned

### 1. I could log in, but there were no apps

Odoo only showed "You are logged in". Its log had the answer: five failed logins as `admin`, then a new account created through the sign-up link. Signing up creates a customer ("portal") account, which can't open any apps.

**Fix:** log in as `admin`. The default password had been right all along, so something else had been entered.

It also showed that anyone who can reach this Odoo can create an account. That's harmless while only my Mac can reach it, but it has to be closed before the cloud stage.

### 2. A fix that never reached the cluster

I applied the third fix, the rollout succeeded, and the data still disappeared. The clue was one word:

```
deployment.apps/stock unchanged
```

The file still had the old path, so there was nothing to roll out.

**Fix:** correct the file, check it with `grep`, and look for `configured` in the output.

### 3. An image couldn't be copied between nodes

Odoo's image is about 700 MB, so the plan was to download it on one worker and copy it to the other. The export failed with `content digest ... not found`. kind's nodes are configured to throw away the compressed layers once an image is unpacked (`discard_unpacked_layers = true`), so there was nothing complete to copy.

**Fix:** download it on each worker. Until the second one was ready, `kubectl cordon` kept new pods off it.

## Limits

- **No backups yet.** The disks survive losing a pod, but not losing the claim: the reclaim policy is `Delete`, so deleting the namespace deletes the data. Backup and restore come in stage 5.
- **One copy of the database.** While its pod restarts, Odoo is down.
- **No health checks or resource limits.** Those are stage 3.
- **The disks are folders on one node.** If that node is lost, so is the data.

## Takeaways

- A `Bound` disk proves the disk exists, not that the app uses it. Delete the pod and check the data.
- If a pod is `Pending`, look at the events of its disk claims as well as its own.
- `kubectl apply` says `configured` when something changed and `unchanged` when nothing did. Read it every time.
- Find out everywhere an app stores data before calling it safe. Odoo uses two places.
