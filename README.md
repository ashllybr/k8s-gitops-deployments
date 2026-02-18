# k8s_gitops_deployments

Kubernetes manifests for a multi-tier web app, structured with GitOps in mind. One base set of manifests, three environment overlays (dev/staging/prod) using Kustomize, with HPA and resource limits that actually reflect what a production workload needs.

---

## What's in here

Frontend (React/NGINX), API (Flask), and Redis, each with their own Deployment, Service, and where relevant a HPA. Everything is split between a base layer that's shared and overlays that adjust replicas, resource limits, and log levels per environment.

---

## App architecture

```
Internet
  |
  v
Ingress (NGINX) --> frontend Service --> frontend Deployment (3 replicas in prod)
                        |
                        v
                  api Service --> api Deployment (2-10 replicas, HPA in prod)
                        |
                        v
                  redis Service --> Redis StatefulSet
```

---

## Repo structure

```
k8s-gitops-deployments/
|- base/
|  |- frontend/
|  |  |- deployment.yaml
|  |  |- service.yaml
|  |  |- hpa.yaml
|  |- api/
|  |  |- deployment.yaml
|  |  |- service.yaml
|  |  |- configmap.yaml
|  |- redis/
|  |  |- statefulset.yaml
|  |  |- service.yaml
|  |- kustomization.yaml
|- overlays/
|  |- dev/        # 1 replica, no HPA, debug logging
|  |- staging/    # mirrors prod config, smaller resource limits
|  |- prod/       # HPA on, strict limits, production log level
|- README.md
```

---

## Features

- Kustomize overlays so you don't duplicate manifests across environments
- HPA on the API in prod (scales 2 to 10 pods based on CPU at 70%)
- Resource requests and limits on every container
- Liveness and readiness probes so Kubernetes knows when pods are actually ready
- Rolling update with maxUnavailable: 0 for zero-downtime deploys
- Separate namespaces for dev, staging, prod

---

## Key manifest examples

Deployment with probes and resource limits:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  template:
    spec:
      containers:
        - name: api
          image: ashllybr/flask-api:latest
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          livenessProbe:
            httpGet:
              path: /health
              port: 5000
            initialDelaySeconds: 10
            periodSeconds: 30
          readinessProbe:
            httpGet:
              path: /ready
              port: 5000
            initialDelaySeconds: 5
            periodSeconds: 10
```

HPA config (prod overlay):

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

---

## Deploying it

```bash
# Dev
kubectl apply -k overlays/dev/

# Prod
kubectl apply -k overlays/prod/

# Check what's running
kubectl get deployments -n prod
kubectl get hpa -n prod

# Roll back
kubectl rollout undo deployment/api -n prod
```

---

## Environment differences

| Setting | dev | staging | prod |
|---|---|---|---|
| API replicas | 1 | 2 | 2-10 (HPA) |
| Frontend replicas | 1 | 2 | 3 |
| CPU limit (API) | 200m | 500m | 1000m |
| HPA | no | no | yes |
| Log level | DEBUG | INFO | WARNING |
| Namespace | dev | staging | prod |

---

## What I'd add next

- [ ] ArgoCD to auto-sync the cluster when this repo changes
- [ ] Sealed Secrets so credentials can live in Git safely
- [ ] NetworkPolicy to restrict pod-to-pod traffic
- [ ] Pod Disruption Budgets for safe node drains
- [ ] GitHub Actions to run kubectl apply on merge to main

---

## Skills this covers

Kubernetes resource design, Kustomize, GitOps structure, HPA, rolling deployments, liveness/readiness probes, namespace isolation

---

## License

MIT

---

## Author

Alex Brian - Cloud and DevOps engineer

ashllybr01@gmail.com | github.com/ashllybr
