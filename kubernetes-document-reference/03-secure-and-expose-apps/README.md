# Module 3 — Secure and Expose Apps on Kubernetes

[🏠 Reference home](../README.md) · Module 3 of 5 · ☁️ Runs on the [EKS lab cluster](../EKS-LAB-SETUP.md)

[Module 1 — Control Room](../01-control-room-for-containers/README.md) › [Module 2 — Deploy Apps](../02-deploy-apps-the-kubernetes-way/README.md) › **Module 3 — Secure & Expose** › [Module 4 — Stateful Apps](../04-run-stateful-apps/README.md) › [Module 5 — Scale Smartly](../05-scale-workloads-smartly/README.md)

---

## The story of this module

In Module 2 the Bookstore ran, but nobody could **reach** it, and nothing stopped anyone (or anything) from doing
whatever they liked inside the cluster. This module moves the Bookstore to **Amazon EKS** and fixes both halves:

| Page | We add… | Because without it… |
|---|---|---|
| 01 | **Service** (ClusterIP, then LoadBalancer → AWS NLB) | Pod IPs change on every restart; nobody outside the cluster can connect |
| 02 | **Ingress** → AWS **ALB** | One load balancer per Service is expensive and can't route `/` and `/api` separately |
| 03 | **ServiceAccounts, RBAC** and **EKS access entries** | Every person and every Pod has the same (too much) power |
| 04 | **EKS Pod Identity** | A Pod that needs S3 either gets hard-coded keys or borrows the *node's* AWS power |
| 05 | **NetworkPolicy** | Any Pod can open a connection to any other Pod, including the database |
| 06 | **Security contexts** + **Pod Security Admission** | Containers run as root with a writable filesystem and every Linux capability |

**Expose** (pages 01–02) → **who may do what** (03–04) → **who may talk to whom** (05) → **what a container may do**
(06).

## What we build, piece by piece

```mermaid
flowchart TB
    USER["🌍 Internet user"]:::external
    DEV["👩‍💻 Developer<br/>IAM role"]:::external

    subgraph AWS["☁️ AWS"]
        ALB["Application Load Balancer<br/>(page 02)"]:::network
        S3[("S3 bucket<br/>book covers (page 04)")]:::storage
        IAMR["IAM role<br/>covers-reader (page 04)"]:::config
        AE["EKS access entry<br/>IAM role → group (page 03)"]:::control
    end

    subgraph NS["📦 Namespace: bookstore · Pod Security: restricted (page 06)"]
        direction TB
        ING["Ingress/bookstore<br/>/ and /api (page 02)"]:::network
        SW["Service/web (page 01)"]:::network
        SA["Service/api (page 01)"]:::network
        W["Deployment/web<br/>non-root, read-only FS (page 06)"]:::workload
        A["Deployment/api<br/>ServiceAccount/covers-reader (page 04)"]:::workload
        NP["NetworkPolicy<br/>default deny + allow rules (page 05)"]:::problem
        RB["Role + RoleBinding<br/>bookstore-devs (page 03)"]:::config
    end

    USER --> ALB --> ING
    ING --> SW --> W
    ING --> SA --> A
    A -.->|"temporary AWS credentials"| IAMR -.-> S3
    DEV --> AE --> RB
    NP -.-> W & A

    classDef external fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0c4a6e
    classDef network  fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef workload fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12
    classDef config   fill:#fce7f3,stroke:#db2777,stroke-width:2px,color:#831843
    classDef storage  fill:#e0e7ff,stroke:#4f46e5,stroke-width:2px,color:#312e81
    classDef control  fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a
    classDef problem  fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
```

## Pages in this module

| # | Page | Key question | Time |
|---|---|---|---|
| 01 | [Services](01-services.md) | How do Pods find each other, and how does the internet reach them on EKS? | 35 min |
| 02 | [Ingress & the AWS Load Balancer Controller](02-ingress-and-alb.md) | How does one ALB route many paths and hosts, with HTTPS? | 35 min |
| 03 | [ServiceAccounts, RBAC & EKS Access](03-serviceaccounts-rbac-and-eks-access.md) | Who may do what inside the cluster, and how do IAM users get in? | 40 min |
| 04 | [EKS Pod Identity](04-eks-pod-identity.md) | How does one Pod get AWS permissions without access keys? | 35 min |
| 05 | [Network Policies](05-network-policies.md) | How do I stop Pods talking to Pods they shouldn't? | 35 min |
| 06 | [Pod Security](06-pod-security.md) | How do I stop containers running as root, and enforce it? | 30 min |

## Before you start

1. You have the cluster from [☁️ EKS Lab Setup](../EKS-LAB-SETUP.md), including the AWS Load Balancer Controller.
   Using a cluster you already have? Follow [Option B](../EKS-LAB-SETUP.md#option-b--use-an-eks-cluster-you-already-have) first. Pages 03 and 04 create IAM
   pieces; [this table](../EKS-LAB-SETUP.md#everything-the-pages-install-and-how-to-remove-it) lists everything the pages install and how to remove it.
2. In every new terminal:

```bash
export CLUSTER=reference-lab REGION=us-east-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
kubectl config use-context reference-lab
```

### 🔁 Catch-up block (starting on page 02 or later)

Each page builds on the previous one. If you start in the middle, or deleted the namespace, run this once to
recreate the state at the **end of page 01** (namespace, two apps, two ClusterIP Services):

```bash
kubectl create namespace bookstore --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -n bookstore -f - <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata: {name: web-page}
data:
  index.html: "<h1>📚 Bookstore</h1><p>served by nginx on EKS</p>\n"
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: web, labels: {app: web}}
spec:
  replicas: 2
  selector: {matchLabels: {app: web}}
  template:
    metadata: {labels: {app: web}}
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports: [{containerPort: 80}]
          volumeMounts: [{name: page, mountPath: /usr/share/nginx/html}]
      volumes: [{name: page, configMap: {name: web-page}}]
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: api, labels: {app: api}}
spec:
  replicas: 2
  selector: {matchLabels: {app: api}}
  template:
    metadata: {labels: {app: api}}
    spec:
      containers:
        - name: echo
          image: hashicorp/http-echo:1.0.0
          args: ["-listen=:5678", "-text={\"books\": 3}"]
          ports: [{containerPort: 5678}]
---
apiVersion: v1
kind: Service
metadata: {name: web}
spec:
  selector: {app: web}
  ports: [{port: 80, targetPort: 80}]
---
apiVersion: v1
kind: Service
metadata: {name: api}
spec:
  selector: {app: api}
  ports: [{port: 80, targetPort: 5678}]
EOF
kubectl rollout status deployment/web deployment/api -n bookstore
```

> **Note:** The catch-up block uses compact "flow" YAML (`{key: value}`) to stay short. The pages themselves use the
> normal, commented block style.

## The secure-and-expose way, in one sentence each

1. **Never connect to Pod IPs**: put a Service in front.
2. **One ALB, many apps**: use Ingress (and `group.name`) instead of one load balancer per Service.
3. **Least privilege for people**: IAM identity → access entry → Kubernetes group → RoleBinding.
4. **Least privilege for Pods**: one ServiceAccount per app, one IAM role per ServiceAccount, no access keys.
5. **Default deny**: block all traffic, then allow only the flows you can name.
6. **Non-root, read-only, no capabilities**: and let the namespace enforce it.

> 🧪 **Try it:** To start this module over, run `kubectl delete namespace bookstore`. It removes every Kubernetes
> object (and the load balancers they created). Pages 03 and 04 also create IAM roles, an access entry and an S3
> bucket: each page ends with its own clean-up commands for those.

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[☁️ EKS Lab Setup](../EKS-LAB-SETUP.md)** | [🏠 Reference home](../README.md) | **[01 Services](01-services.md)** ▶ |
