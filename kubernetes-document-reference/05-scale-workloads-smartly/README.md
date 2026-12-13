# Module 5 — Scale Kubernetes Workloads Smartly

[🏠 Reference home](../README.md) · Module 5 of 5 · ☁️ Runs on the [EKS lab cluster](../EKS-LAB-SETUP.md)

[Module 1 — Control Room](../01-control-room-for-containers/README.md) › [Module 2 — Deploy Apps](../02-deploy-apps-the-kubernetes-way/README.md) › [Module 3 — Secure & Expose](../03-secure-and-expose-apps/README.md) › [Module 4 — Stateful Apps](../04-run-stateful-apps/README.md) › **Module 5 — Scale Smartly**

---

## The story of this module

It's Black Friday. The Bookstore's `storefront` gets **10× normal traffic** for a few hours, then almost none
overnight. A fixed `replicas: 2` on a fixed 3 nodes is wrong twice a day: too small at noon (slow, failing
checkouts), too big at 3 a.m. (paying for idle machines). This module makes the Bookstore size itself, at every
layer, without dropping requests.

| Page | We add… | Because without it… |
|---|---|---|
| 01 | **Requests, limits** and **QoS** | The scheduler is guessing, a memory leak can take a node down, and autoscalers have nothing to measure against |
| 02 | **HorizontalPodAutoscaler** | Replicas stay fixed while CPU hits 100% |
| 03 | **VerticalPodAutoscaler** | Nobody knows what the right requests are, so they're wrong (usually far too high) |
| 04 | **KEDA** (event-driven scaling, scale to zero) | CPU isn't the right signal for queue workers or scheduled peaks, and the HPA can't go to zero |
| 05 | **Node autoscaling**: Cluster Autoscaler, Karpenter | New Pods sit `Pending` because the 3 nodes are full; idle nodes keep billing |
| 06 | **Scale safely**: probes, PodDisruptionBudgets, zone spread, graceful shutdown | Scaling events drop requests, and scale-down can take an app's last replica away |

**Size each Pod** (01, 03) → **count of Pods** (02, 04) → **count of nodes** (05) → **don't break anything while it
moves** (06).

## What we build, piece by piece

```mermaid
flowchart TB
    LOAD["🛒 Traffic / queue / schedule"]:::external

    subgraph NS["📦 Namespace: shop"]
        direction TB
        HPA["HorizontalPodAutoscaler<br/>target CPU 50% (page 02)"]:::workload
        KEDA["KEDA ScaledObject<br/>cron / queue → 0..N (page 04)"]:::workload
        VPA["VerticalPodAutoscaler<br/>recommends requests (page 03)"]:::workload
        DEP["Deployment/storefront<br/>requests + limits (page 01)<br/>probes + preStop (page 06)"]:::workload
        PDB["PodDisruptionBudget<br/>+ zone spread (page 06)"]:::config
        P["Pods ×N"]:::pod
    end

    subgraph NODES["Worker nodes (page 05)"]
        CA["Cluster Autoscaler or Karpenter<br/>adds nodes for Pending Pods,<br/>removes empty ones"]:::control
        N["EC2 nodes 2..5"]:::control
    end

    MS["Metrics Server<br/>CPU / memory per Pod"]:::network

    LOAD --> P
    MS -.-> HPA & VPA
    HPA --> DEP
    KEDA --> DEP
    VPA -.->|"right-size"| DEP
    DEP --> P
    PDB -.-> P
    P -.->|"Pending = needs room"| CA --> N

    classDef external fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0c4a6e
    classDef network  fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef workload fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12
    classDef pod      fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    classDef config   fill:#fce7f3,stroke:#db2777,stroke-width:2px,color:#831843
    classDef control  fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a
```

## Pages in this module

| # | Page | Key question | Time |
|---|---|---|---|
| 01 | [Requests, Limits & QoS](01-requests-limits-and-qos.md) | How much CPU and memory does a Pod get, and what happens when it wants more? | 35 min |
| 02 | [Horizontal Pod Autoscaler](02-horizontal-pod-autoscaler.md) | How do replicas follow the load automatically? | 35 min |
| 03 | [Vertical Pod Autoscaler](03-vertical-pod-autoscaler.md) | What should my requests actually be? | 30 min |
| 04 | [Event-Driven Scaling with KEDA](04-event-driven-scaling-with-keda.md) | How do I scale on queues and schedules, and down to zero? | 30 min |
| 05 | [Node Autoscaling](05-node-autoscaling.md) | Who adds and removes EC2 nodes, and how? | 40 min |
| 06 | [Scale Safely](06-scale-safely.md) | How do I scale (and drain) without dropping a single request? | 40 min |

## Before you start

1. You have the cluster from [☁️ EKS Lab Setup](../EKS-LAB-SETUP.md). **Metrics Server** is the add-on that matters
   for pages 01–03; the node group's `maxSize: 5` matters for page 05. Using a cluster you already have? Follow
   [Option B](../EKS-LAB-SETUP.md#option-b--use-an-eks-cluster-you-already-have). Pages 03–05 install VPA, KEDA and Cluster Autoscaler with Helm;
   [this table](../EKS-LAB-SETUP.md#everything-the-pages-install-and-how-to-remove-it) lists every install and its remove command.
2. In every new terminal:

```bash
export CLUSTER=reference-lab REGION=us-east-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
kubectl config use-context reference-lab
```

3. Create the namespace and check metrics work:

```bash
kubectl create namespace shop --dry-run=client -o yaml | kubectl apply -f -
kubectl top nodes
```

Expected: CPU and memory for 3 nodes. `Metrics API not available` means Metrics Server isn't ready: check
`kubectl get deployment metrics-server -n kube-system`.

### 🔁 Catch-up block (starting on page 02 or later)

Recreates `Deployment/storefront` with requests and limits (the end of page 01) and its Service:

```bash
kubectl apply -n shop -f - <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata: {name: storefront, labels: {app: storefront}}
spec:
  replicas: 1
  selector: {matchLabels: {app: storefront}}
  template:
    metadata: {labels: {app: storefront}}
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports: [{containerPort: 80}]
          resources:
            requests: {cpu: 50m, memory: 32Mi}
            limits: {cpu: 200m, memory: 64Mi}
---
apiVersion: v1
kind: Service
metadata: {name: storefront}
spec:
  selector: {app: storefront}
  ports: [{port: 80, targetPort: 80}]
EOF
kubectl rollout status deployment/storefront -n shop
```

## The scale-smart way, in one sentence each

1. **Every container gets requests**: no requests, no scheduling guarantees, no autoscaling.
2. **Memory limit = a hard wall; CPU limit = a speed limit.** Know which one you're setting.
3. **Scale out on the signal that matters**: CPU for web, queue length for workers, a schedule for known peaks.
4. **Measure, then size**: let VPA recommend requests before you guess.
5. **Pods scale, nodes follow**: Pending Pods trigger new nodes; empty nodes get removed.
6. **Never drop a request**: readiness, `preStop`, grace periods, PDBs, and spread across zones.

> 🧪 **Try it:** To start this module over, run `kubectl delete namespace shop`. Pages 03–05 install cluster-wide
> components (VPA, KEDA, Cluster Autoscaler) with Helm; each page ends with its own uninstall commands. Page 05 can
> add EC2 nodes: always finish its clean-up so the node group shrinks back.

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[Module 4 · 06 Operating Stateful Apps](../04-run-stateful-apps/06-operating-stateful-apps.md)** | [🏠 Reference home](../README.md) | **[01 Requests & Limits](01-requests-limits-and-qos.md)** ▶ |
