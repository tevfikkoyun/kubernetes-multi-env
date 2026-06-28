# Kubernetes Multi-Environment Deployment

A demonstration of multi-environment Kubernetes deployments using **Kustomize** — the same backend application running in `dev` and `production` namespaces with different configurations, replica counts, resource limits, and autoscaling behavior, all from a single shared base.

![Dev (1 Pod) and Production (3 Pods) running simultaneously](multi-env-pods.png)

## The Problem This Solves

Without a tool like Kustomize, deploying the same application to multiple environments means either:
- **Copy-pasting manifests** — two near-identical YAML files that drift apart over time
- **Templating everything** — complex Helm charts for simple differences

Kustomize solves this with a `base + overlay` pattern: common configuration lives in `base/` once, and only the *differences* per environment are defined in each overlay.

## Structure

```
kubernetes-multi-env/
├── base/                        ← shared manifests (environment-agnostic)
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── configmap.yaml
│   └── kustomization.yaml
└── overlays/
    ├── dev/                     ← dev-specific overrides
    │   ├── namespace.yaml
    │   └── kustomization.yaml
    └── production/              ← production-specific overrides
        ├── namespace.yaml
        ├── hpa.yaml
        └── kustomization.yaml
```

## What changes between environments

| Setting | dev | production |
|---|---|---|
| Namespace | `taskmanager-dev` | `taskmanager-production` |
| Resource prefix | `dev-` | `prod-` |
| Replicas | 1 | 3 |
| Memory limit | 64Mi | 256Mi |
| CPU limit | 100m | 500m |
| `NODE_ENV` | `development` | `production` |
| `LOG_LEVEL` | `debug` | `info` |
| HPA | — | 3–8 replicas, CPU >60% |

Everything else — the Deployment spec, Service definition, probe configuration, image — comes from `base/` unchanged.

## How Kustomize works here

### Base

Contains environment-agnostic manifests with **no namespace set** — Kustomize injects the namespace at overlay time:

```yaml
# base/deployment.yaml (no namespace field)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 1
  ...
```

### Overlay

Each overlay defines:
1. Which namespace to use (`namespace:` field — applied to every resource automatically)
2. A name prefix (`namePrefix:` — avoids name collisions between environments)
3. Patches — only the fields that differ from base

```yaml
# overlays/dev/kustomization.yaml
namespace: taskmanager-dev
namePrefix: dev-

resources:
  - ../../base
  - namespace.yaml

patches:
  - patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: backend
      spec:
        replicas: 1
        template:
          spec:
            containers:
              - name: backend
                resources:
                  limits:
                    memory: "64Mi"
                    cpu: "100m"
```

### Preview before applying

```bash
kubectl kustomize overlays/dev
kubectl kustomize overlays/production
```

`kubectl kustomize` renders the final manifest without applying it — useful for reviewing what will actually be deployed.

## Deploying

```bash
# Deploy dev
kubectl apply -k overlays/dev

# Deploy production
kubectl apply -k overlays/production
```

```bash
# Verify
kubectl get pods -n taskmanager-dev        # → 1 Pod (dev-backend)
kubectl get pods -n taskmanager-production # → 3 Pods (prod-backend x3)

# Confirm config differences
kubectl get configmap -n taskmanager-dev dev-backend-config -o yaml
# → LOG_LEVEL: debug, NODE_ENV: development

kubectl get configmap -n taskmanager-production prod-backend-config -o yaml
# → LOG_LEVEL: info, NODE_ENV: production
```

## Teardown

```bash
kubectl delete -k overlays/dev
kubectl delete -k overlays/production
```

`kubectl delete -k` removes every resource the overlay created — namespace, Deployment, Service, ConfigMap, HPA — in a single command.

## Key concepts applied

| Concept | Where | Lab reference |
|---|---|---|
| Namespaces | `taskmanager-dev` vs `taskmanager-production` | Lab 06 |
| ConfigMap per environment | `LOG_LEVEL`, `NODE_ENV` differ per overlay | Lab 05 |
| Resource limits per environment | dev: 64Mi/100m, prod: 256Mi/500m | Lab 10 |
| HPA only in production | `overlays/production/hpa.yaml` | Lab 12 |
| Kustomize base + overlay | entire project structure | — |

## Design decisions

- **No namespace in base manifests.** The base is environment-agnostic — namespaces are injected by each overlay's `namespace:` field. Mixing namespace definitions between base and overlay causes Kustomize conflicts (learned through debugging during this project).
- **`namePrefix` prevents collisions.** `dev-backend` and `prod-backend` can coexist in the same cluster without conflict. In a real multi-tenant cluster, this matters.
- **Production-only HPA.** Dev doesn't need autoscaling — it's for a single developer, not real traffic. Adding HPA to dev would waste cluster resources and add noise. Production gets HPA with a higher minimum (3 replicas) to ensure availability during rolling updates.
- **Same image tag in both environments here.** In a real pipeline, dev would use `latest` (most recent build) and production would use a pinned version tag (e.g. `v1.2.3`) for stability and reproducibility.

## Related projects

- [kubernetes-task-manager](https://github.com/tevfikkoyun/kubernetes-task-manager) — the full application this backend is part of, deployed as a single environment
- [kubernetes-mastery-labs](https://github.com/tevfikkoyun/kubernetes-mastery-labs) — the 12-lab series covering namespaces (Lab 06), ConfigMaps (Lab 05), resource limits (Lab 10), and HPA (Lab 12)
- [dockerized-fullstack-platform](https://github.com/tevfikkoyun/dockerized-fullstack-platform) — the source of the `tevfikkoyun/fullstack-backend` image used here