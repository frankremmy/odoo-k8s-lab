# Odoo on Kubernetes lab

Learning Kubernetes by moving a real application onto it: Odoo 19 and its PostgreSQL database, from my [Odoo support lab](https://github.com/frankremmy/odoo-support-lab). Each stage has its files, the real output, and an honest account of what broke and how it was fixed.

**What this is not.** It's a learning lab on one laptop, not a production cluster, and it carries no real data.

## Why Odoo

A demo web page skips the hard parts. Odoo has a database, uploaded files stored outside that database, passwords and a config file, so it raises the question that matters most: if pods are disposable, where does the data live?

## Stages

| # | Stage | What it covers | Status |
|---|---|---|---|
| 1 | [First cluster](stage1-first-cluster/) | Pods, Deployments, Services, self-healing, scaling, diagnosing an app that won't answer | Done |
| 2 | [Odoo and its database](stage2-odoo/) | ConfigMaps, Secrets, volumes, StatefulSets, Jobs, proving that data survives | Done |
| 3 | [Reliability](stage3-reliability/) | Health checks, resource limits, rollouts and rollbacks, HTTPS with Gateway API | Done |
| 4 | [Security](stage4-security/) | Network policies, RBAC, non-root containers, Pod Security | Done |
| 5 | Operations | Helm, Argo CD, Prometheus and Grafana, backup and restore | Next |
| 6 | Cloud | k3s on Oracle Cloud, deployed with Terraform | Planned |

## Run it

Needs Docker, [kind](https://kind.sigs.k8s.io/) and `kubectl`. All commands run from this folder.

```bash
kind create cluster --config kind-cluster.yaml
kubectl get nodes
```

[`kind-cluster.yaml`](kind-cluster.yaml) creates one control plane and two workers, each running as a Docker container. To remove everything:

```bash
kind delete cluster --name odoo-lab
```

Built with kind 0.33.0 and Kubernetes 1.37.0 on an Apple Silicon Mac.
