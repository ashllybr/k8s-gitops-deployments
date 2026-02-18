# ⎈ K8s GitOps Deployments — Kubernetes Manifests with Kustomize & Multi-Environment Strategy

> Production-grade Kubernetes YAML manifests for a multi-tier web application — structured with GitOps principles, Kustomize environment overlays, Horizontal Pod Autoscaling, and resource governance.
>
> ---
>
> ## 🎯 What This Project Demonstrates
>
> Most Kubernetes tutorials show you how to run a single Pod. Real production workloads are more complex: multiple services, different configs per environment, autoscaling rules, resource limits, and health checks. This repo shows how all of that fits together using the GitOps pattern — where Git is the single source of truth for cluster state.
>
> ---
>
> ## 🏗️ Application Architecture
>
> ```
> Internet
>     ↓
> Ingress (NGINX) → Service (frontend) → Deployment (3 replicas)
>                                               ↓
>                        Service (api) → Deployment (2 replicas)
>                                               ↓
>                        Service (redis) → StatefulSet (1 replica)
> ```
>
> **Stack:**
> - **Frontend**: React app served by NGINX
> - - **API**: Flask REST API
>   - - **Cache**: Redis
>    
>     - ---
>
> ## 📁 Repository Structure
>
> ```
> k8s-gitops-deployments/
> ├── base/                        # Shared manifests — applied to all environments
> │   ├── frontend/
> │   │   ├── deployment.yaml
> │   │   ├── service.yaml
> │   │   └── hpa.yaml
> │   ├── api/
> │   │   ├── deployment.yaml
> │   │   ├── service.yaml
> │   │   └── configmap.yaml
> │   ├── redis/
> │   │   ├── statefulset.yaml
> │   │   └── service.yaml
> │   └── kustomization.yaml
> ├── overlays/
> │   ├── dev/                     # Dev: lower replicas, debug logging, no HPA
> │   │   ├── kustomization.yaml
> │   │   └── patches/
> │   │       └── replicas-patch.yaml
> │   ├── staging/                 # Staging: mirrors prod config, reduced resources
> │   │   ├── kustomization.yaml
> │   │   └── patches/
> │   │       └── resources-patch.yaml
> │   └── prod/                    # Production: HPA enabled, strict resource limits
> │       ├── kustomization.yaml
> │       └── patches/
> │           ├── hpa-patch.yaml
> │           └── resources-patch.yaml
> └── README.md
> ```
>
> ---
>
> ## 🔥 Features
>
> - **Kustomize overlays** — One base, three environments (dev/staging/prod) without duplication
> - - **Horizontal Pod Autoscaler** — Auto-scales API pods 2→10 based on CPU utilization
>   - - **Resource requests & limits** — Every container has defined CPU/memory bounds
>     - - **Liveness & readiness probes** — Kubernetes knows when pods are healthy and ready
>       - - **ConfigMaps & Secrets pattern** — Config separated from images (12-factor app)
>         - - **Rolling update strategy** — Zero-downtime deployments with `maxUnavailable: 0`
>           - - **Namespace isolation** — Dev/staging/prod in separate namespaces
>            
>             - ---
>
> ## 🛠️ Key Manifest Examples
>
> ### Deployment with Health Probes (`base/api/deployment.yaml`)
> ```yaml
> apiVersion: apps/v1
> kind: Deployment
> metadata:
>   name: api
>   labels:
>     app: api
>     tier: backend
> spec:
>   replicas: 2
>   strategy:
>     type: RollingUpdate
>     rollingUpdate:
>       maxUnavailable: 0
>       maxSurge: 1
>   selector:
>     matchLabels:
>       app: api
>   template:
>     spec:
>       containers:
>         - name: api
>           image: ashllybr/flask-api:latest
>           ports:
>             - containerPort: 5000
>           resources:
>             requests:
>               cpu: "100m"
>               memory: "128Mi"
>             limits:
>               cpu: "500m"
>               memory: "256Mi"
>           livenessProbe:
>             httpGet:
>               path: /health
>               port: 5000
>             initialDelaySeconds: 10
>             periodSeconds: 30
>           readinessProbe:
>             httpGet:
>               path: /ready
>               port: 5000
>             initialDelaySeconds: 5
>             periodSeconds: 10
>           envFrom:
>             - configMapRef:
>                 name: api-config
> ```
>
> ### Horizontal Pod Autoscaler (`base/api/hpa.yaml`)
> ```yaml
> apiVersion: autoscaling/v2
> kind: HorizontalPodAutoscaler
> metadata:
>   name: api-hpa
> spec:
>   scaleTargetRef:
>     apiVersion: apps/v1
>     kind: Deployment
>     name: api
>   minReplicas: 2
>   maxReplicas: 10
>   metrics:
>     - type: Resource
>       resource:
>         name: cpu
>         target:
>           type: Utilization
>           averageUtilization: 70
> ```
>
> ### Kustomize Environment Patch (`overlays/prod/patches/resources-patch.yaml`)
> ```yaml
> apiVersion: apps/v1
> kind: Deployment
> metadata:
>   name: api
> spec:
>   template:
>     spec:
>       containers:
>         - name: api
>           resources:
>             requests:
>               cpu: "250m"
>               memory: "256Mi"
>             limits:
>               cpu: "1000m"
>               memory: "512Mi"
> ```
>
> ---
>
> ## 🚀 Deploy to a Cluster
>
> ### Prerequisites
> - `kubectl` configured with cluster access
> - - `kustomize` CLI (or `kubectl` 1.14+ with `-k` flag)
>  
>   - ### Apply to Dev Environment
>   - ```bash
>     kubectl apply -k overlays/dev/
>     ```
>
> ### Apply to Production
> ```bash
> kubectl apply -k overlays/prod/
> ```
>
> ### Verify Deployments
> ```bash
> kubectl get deployments -n prod
> kubectl get hpa -n prod
> kubectl get pods -n prod -w
> ```
>
> ### Rollback
> ```bash
> kubectl rollout undo deployment/api -n prod
> ```
>
> ---
>
> ## 📊 Environment Comparison
>
> | Setting            | Dev        | Staging    | Prod         |
> |--------------------|------------|------------|--------------|
> | API replicas       | 1          | 2          | 2-10 (HPA)   |
> | Frontend replicas  | 1          | 2          | 3            |
> | CPU limit (API)    | 200m       | 500m       | 1000m        |
> | HPA enabled        | No         | No         | Yes          |
> | Log level          | DEBUG      | INFO       | WARNING      |
> | Namespace          | `dev`      | `staging`  | `prod`       |
>
> ---
>
> ## 💡 GitOps Principles Applied
>
> | Principle | How This Repo Implements It |
> |---|---|
> | Git as source of truth | All cluster state is in YAML — no `kubectl edit` in prod |
> | Declarative config | Desired state defined in files, not imperative commands |
> | Environment parity | Same base manifests, diverge only at the overlay level |
> | Auditability | Git history shows every change to cluster config |
> | Rollback by design | `git revert` + `kubectl apply` is the rollback strategy |
>
> ---
>
> ## 🔮 What I'd Add Next
>
> - [ ] **ArgoCD integration** — Auto-sync cluster with this repo on every push
> - [ ] - [ ] **Sealed Secrets** — Encrypt Kubernetes Secrets for safe Git storage
> - [ ] - [ ] **NetworkPolicy** — Restrict pod-to-pod traffic (zero-trust networking)
> - [ ] - [ ] **Pod Disruption Budgets** — Guarantee minimum availability during node drains
> - [ ] - [ ] **OPA/Gatekeeper policies** — Enforce resource limits and image registry rules
> - [ ] - [ ] **GitHub Actions CD** — `kubectl apply -k` on merge to main
>
> - [ ] ---
>
> - [ ] ## 🔑 Skills Demonstrated
>
> - [ ] - Kubernetes resource design (Deployments, Services, ConfigMaps, HPA, StatefulSets)
> - [ ] - GitOps workflow and repository structure
> - [ ] - Kustomize for DRY, environment-specific configuration
> - [ ] - Horizontal autoscaling based on CPU metrics
> - [ ] - Production reliability patterns (probes, rolling updates, resource governance)
> - [ ] - Namespace-based environment isolation
> - [ ] - Zero-downtime deployment strategies
>
> - [ ] ---
>
> - [ ] ## 📜 License
>
> - [ ] MIT — Free to use for learning and portfolio work.
>
> - [ ] ---
>
> - [ ] ## 👤 Author
>
> - [ ] **Alex Brian** — Cloud & DevOps Engineer
>
> - [ ] 📧 ashllybr01@gmail.com | 💻 [GitHub](https://github.com/ashllybr)
>
> - [ ] ---
>
> - [ ] ⭐ *Star this repo if it helped you understand how production Kubernetes is actually structured!*
