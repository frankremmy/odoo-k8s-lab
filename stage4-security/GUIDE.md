# Stage 4: Network policies, access rules and non-root containers

**Goal:** assume something in the cluster gets broken into, and limit what the attacker can do next.

Run everything from the `odoo-k8s-lab` folder. Check first: `kubectl get pods` should show Odoo and `postgres-0` as `1/1`, and <https://odoo.localhost> should open. If the page doesn't load, try `docker start odoo-lab-door`.

This stage has three parts and needs no downloads. Do them in order, because the challenge uses all three.

## The idea

Your database has a password, and Odoo has a login. That's one lock on each door. If a password leaks or a program has a bug, nothing else stands in the way. This stage adds more locks, each of a different kind.

| Word | Meaning |
|---|---|
| NetworkPolicy | Which pods may connect to which |
| ServiceAccount | An identity for a program, or here, for a helper |
| Role | A list of things someone may do in one namespace |
| RoleBinding | Gives a Role to an identity |
| RBAC | The whole system of Roles and bindings: "role-based access control" |
| Security context | Which user a container runs as, and what it's allowed to do |
| Pod Security | A rule on a namespace that refuses unsafe pods |

---

# Part A: Network policies

## 1. Play the intruder

This starts a pod in a **different namespace**, with no connection to Odoo, and tries your database.

**Predict first:** will it get an answer?

```bash
kubectl run intruder -n default --image=postgres:17.12 --rm -it --restart=Never --command -- sh -c "sleep 3; pg_isready -h db.odoo -t 5"
```

**Look at:** the line starting with `db.odoo:5432`. It would still need the password, but it can try as many as it likes.

## 2. Close everything, then open what's needed

Read `01-network-policies.yaml` first. Who may connect to the database? What may Odoo call?

```bash
kubectl apply -f stage4-security/01-network-policies.yaml
```

```bash
kubectl get networkpolicy
```

Run the intruder again:

```bash
kubectl run intruder -n default --image=postgres:17.12 --rm -it --restart=Never --command -- sh -c "sleep 3; pg_isready -h db.odoo -t 5"
```

You want `no response`. It ends with `Error`, which is only `pg_isready` reporting that it failed.

Now check that Odoo still works. Open <https://odoo.localhost> and look at a contact, or run:

```bash
curl --cacert secrets/lab.crt -o /dev/null -sw '%{http_code}\n' https://odoo.localhost/web/login
```

Two limits to know about:

- The rule trusts a **label**. Anyone who can create a pod here and label it `app: odoo` gets in. That's why Part B matters.
- A new pod isn't covered until the rules reach it. In this cluster that took a few seconds.

---

# Part B: Access rules (RBAC)

## 3. Create a read-only helper

Imagine a colleague in support who needs to see what's running, but shouldn't change anything or see passwords. Read `02-support-role.yaml`, then:

```bash
kubectl apply -f stage4-security/02-support-role.yaml
```

You are an administrator, so you may act as someone else. This makes a shortcut for the current terminal:

```bash
alias ks='kubectl --as=system:serviceaccount:odoo:support'
```

**Predict first:** which of these will work?

```bash
ks get pods
```

```bash
ks logs deployment/odoo --tail=3
```

```bash
ks get secret odoo-db
```

```bash
ks delete pod postgres-0
```

```bash
ks exec deployment/odoo -- env
```

```bash
ks get pods -n kube-system
```

**Look at:** how each refusal names who asked, what they tried and where. You'll need to read one of these in the challenge.

The `exec` one matters more than it looks. Odoo gets the database password as an environment variable, so anyone who can run a command inside its pod can read it, even without access to Secrets.

You can also ask without trying:

```bash
ks auth can-i --list
```

---

# Part C: Non-root containers

## 4. Who is running as root?

```bash
kubectl exec deployment/odoo -- id
```

```bash
kubectl exec postgres-0 -- id
```

```bash
kubectl exec -n gateway deployment/traefik -- id
```

`uid=0` is root. One of these is the only program that faces the outside. Which one, and what does it run as?

Now look at something Odoo carries but never uses:

```bash
kubectl exec deployment/odoo -- ls /var/run/secrets/kubernetes.io/serviceaccount
```

That `token` is a login for the Kubernetes API. Every pod gets one unless you say no.

## 5. Lock them down

Compare the new file with the old one. Find the lines that remove root, the token and write access:

```bash
diff stage3-reliability/02-odoo.yaml stage4-security/04-odoo.yaml
```

```bash
kubectl apply -f stage4-security/03-postgres.yaml -f stage4-security/04-odoo.yaml -f stage4-security/05-traefik.yaml
```

```bash
kubectl rollout status deployment/odoo
```

```bash
kubectl rollout status -n gateway deployment/traefik
```

Run the three `id` commands from step 4 again, then try to change a program file inside Odoo:

```bash
kubectl exec deployment/odoo -- touch /usr/bin/new-file
```

You want `Read-only file system`. Then check that your contact and its photo are still there at <https://odoo.localhost>.

## 6. Make it a rule

So far you've fixed these pods. Nothing stops the next one from being unsafe. First ask what would break, without changing anything:

```bash
kubectl label namespace odoo pod-security.kubernetes.io/enforce=restricted --dry-run=server
```

It should name one pod: `odoo-init`, the setup Job from stage 2. It finished long ago, so remove it. Your data isn't part of it:

```bash
kubectl delete job odoo-init
```

Turn the rule on:

```bash
kubectl apply -f stage4-security/06-namespace.yaml
```

**Predict first:** what happens if the intruder tries to start inside this namespace?

```bash
kubectl run intruder --image=postgres:17.12 --command -- sleep 60
```

---

## Challenge

A status board should list the pods in this namespace and check that Odoo answers, every 10 seconds. It does neither.

```bash
kubectl apply -f stage4-security/challenge/broken.yaml
```

There are three faults, one from each part of this stage. It writes its results to its log:

```bash
kubectl logs deployment/status-board --tail=6
```

It's fixed when the log shows this:

```
--- pods, from the Kubernetes API
      3         "phase": "Running",
--- Odoo
answered 200
```

Useful commands:

- `kubectl get replicaset,pods -l app=status-board`
- `kubectl describe replicaset -l app=status-board --show-events=true`
- `kubectl describe networkpolicy status-board`
- `kubectl get pods --show-labels`
- `kubectl auth can-i list pods --as=system:serviceaccount:odoo:status-board`

A new pod waits 10 seconds before its first check, and a failed check takes about 8 seconds more, so give it half a minute after each fix. If something can't be reached, ask whether it's really broken, or whether something is stopping you from reaching it.

After each edit, save the file, check it with `grep`, apply it again and look for `configured`. Write down what you saw, what you first thought it was, and what it really was. Compare with `challenge/fixed.yaml` only when you're done.

## Clean up

Remove the challenge and **keep the rest**, which stage 5 builds on:

```bash
kubectl delete -f stage4-security/challenge/broken.yaml
```
