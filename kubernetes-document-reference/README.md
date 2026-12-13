# Kubernetes Document Reference

Plain-language reference notes for **Kubernetes**: what it is, how it works inside, how you deploy an application
with it, and then, on a real **Amazon EKS** cluster, how you expose and secure it, run its stateful parts, and scale
it.

> **Who this is for:** anyone who knows basic Docker (images, containers, ports, environment variables) and has
> **never used Kubernetes before**. Every term is explained the first time it appears, and every command comes with
> what it does and what you should see.

> **Note:** This folder is **reference material**, and it is self-contained: every link here leads to another page
> inside this folder (plus official kubernetes.io references). The hands-on projects never require you to read these
> pages first. Read these pages to build a mental model before a
> session, or come back to them when a term confuses you.

---

## 🧭 Start Here

The material is split into **five learning modules**. Modules 1–2 run on a laptop (Kind); Modules 3–5 run on one
small **EKS** cluster you create on the [☁️ EKS Lab Setup](EKS-LAB-SETUP.md) page. Read them in order the first time.

```mermaid
flowchart LR
    S["👋 You know<br/>basic Docker"]:::external

    subgraph M1["Module 1 · Kubernetes: The Control Room for Containers"]
        direction TB
        A["01 · Fundamentals<br/>why Kubernetes exists"]:::control
        B["02 · Architecture<br/>who does what inside"]:::control
        C["03 · Images & Runtime<br/>how containers actually start"]:::pod
        D["04 · API Resources<br/>the shape of every object"]:::config
        HA["05 · HA Control Plane<br/>multi-master · leaders · etcd quorum"]:::storage
        NET["06 · Networking & IPs<br/>node · Pod · Service addresses"]:::network
        A --> B --> C --> D --> HA --> NET
    end

    subgraph M2["Module 2 · Deploy Apps the Kubernetes Way"]
        direction TB
        E["01 · Namespaces"]:::network
        F["02 · Pods"]:::pod
        G["03 · Deployments"]:::workload
        H["04 · ConfigMaps"]:::config
        I["05 · Secrets"]:::config
        J["06 · StatefulSets"]:::storage
        E --> F --> G --> H --> I --> J
    end

    EKS["☁️ EKS Lab Setup<br/>one cluster for Modules 3–5"]:::external

    subgraph M3["Module 3 · Secure and Expose Apps"]
        direction TB
        K1["01 · Services"]:::network
        K2["02 · Ingress & ALB"]:::network
        K3["03 · RBAC & EKS Access"]:::config
        K4["04 · EKS Pod Identity"]:::config
        K5["05 · Network Policies"]:::network
        K6["06 · Pod Security"]:::control
        K1 --> K2 --> K3 --> K4 --> K5 --> K6
    end

    subgraph M4["Module 4 · Run Stateful Apps"]
        direction TB
        L1["01 · Volumes"]:::storage
        L2["02 · PV, PVC & StorageClasses"]:::storage
        L3["03 · StatefulSets on EKS"]:::workload
        L4["04 · Shared Storage (EFS)"]:::storage
        L5["05 · Volume Snapshots"]:::storage
        L6["06 · Operating Stateful Apps"]:::workload
        L1 --> L2 --> L3 --> L4 --> L5 --> L6
    end

    subgraph M5["Module 5 · Scale Workloads Smartly"]
        direction TB
        Q1["01 · Requests, Limits & QoS"]:::pod
        Q2["02 · HPA"]:::workload
        Q3["03 · VPA"]:::workload
        Q4["04 · KEDA"]:::workload
        Q5["05 · Node Autoscaling"]:::control
        Q6["06 · Scale Safely"]:::config
        Q1 --> Q2 --> Q3 --> Q4 --> Q5 --> Q6
    end

    P["📖 Glossary<br/>revise every term"]:::external

    S --> A
    NET --> E
    J --> EKS --> K1
    K6 --> L1
    L6 --> Q1
    Q6 --> P

    classDef external fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0c4a6e
    classDef network  fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef workload fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12
    classDef pod      fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    classDef config   fill:#fce7f3,stroke:#db2777,stroke-width:2px,color:#831843
    classDef storage  fill:#e0e7ff,stroke:#4f46e5,stroke-width:2px,color:#312e81
    classDef control  fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a
```

---

## 📘 Module 1 — Kubernetes: The Control Room for Containers

**The big idea:** you stop *running containers yourself* and start *describing what you want*. Kubernetes is the
control room: it watches every machine and every container, and keeps fixing things until reality matches your
description.

| # | Page | You will be able to answer… | Time |
|---|---|---|---|
| 01 | [Kubernetes Fundamentals](01-control-room-for-containers/01-kubernetes-fundamentals.md) | Why isn't Docker alone enough? What does "desired state" mean? | 25 min |
| 02 | [Kubernetes Architecture](01-control-room-for-containers/02-kubernetes-architecture.md) | What happens, step by step, after I type `kubectl apply`? | 35 min |
| 03 | [Images & Container Runtime](01-control-room-for-containers/03-images-and-container-runtime.md) | Who actually pulls my image and starts my container? | 25 min |
| 04 | [API Resources & Object Definitions](01-control-room-for-containers/04-api-resources-and-object-definitions.md) | What are `apiVersion`, `kind`, `metadata`, `spec`, `status`? | 30 min |
| 05 | [High-Availability (Multi-Master) Control Plane](01-control-room-for-containers/05-high-availability-control-plane.md) | How do 3 control-plane nodes pick leaders, and how is etcd kept consistent? | 40 min |
| 06 | [Cluster Networking & IP Allocation](01-control-room-for-containers/06-cluster-networking-and-ip-allocation.md) | Where do node, Pod, CoreDNS and Service IPs come from on Kind, kubeadm and EKS? | 35 min |

Module overview: [01-control-room-for-containers/README.md](01-control-room-for-containers/README.md)

## 📗 Module 2 — Deploy Apps the Kubernetes Way

**The big idea:** take one small web application and run it the way Kubernetes expects. Give it its own space, wrap
it in a Pod, keep it alive with a Deployment, feed it settings with a ConfigMap and a Secret, and finally run a
database with a StatefulSet.

| # | Page | You will be able to answer… | Time |
|---|---|---|---|
| 01 | [Namespaces](02-deploy-apps-the-kubernetes-way/01-namespaces.md) | How do I keep my app's objects separate from everyone else's? | 15 min |
| 02 | [Pods](02-deploy-apps-the-kubernetes-way/02-pods.md) | What is the smallest thing Kubernetes runs, and why isn't it a container? | 30 min |
| 03 | [Deployments](02-deploy-apps-the-kubernetes-way/03-deployments.md) | How do I get self-healing, scaling, rolling updates and rollback? | 35 min |
| 04 | [ConfigMaps](02-deploy-apps-the-kubernetes-way/04-configmaps.md) | How do I change settings without rebuilding the image? | 25 min |
| 05 | [Secrets](02-deploy-apps-the-kubernetes-way/05-secrets.md) | Where do passwords go, and why is base64 *not* encryption? | 25 min |
| 06 | [StatefulSets](02-deploy-apps-the-kubernetes-way/06-statefulsets.md) | Why does a database need something different from a Deployment? | 30 min |

Module overview: [02-deploy-apps-the-kubernetes-way/README.md](02-deploy-apps-the-kubernetes-way/README.md)

## ☁️ Before Modules 3–5 — EKS Lab Setup

One page, about 30 minutes (most of it waiting): tools, an `eksctl` cluster file, the AWS Load Balancer Controller,
what it costs, and how to clean up. → [EKS Lab Setup](EKS-LAB-SETUP.md)

## 📙 Module 3 — Secure and Expose Apps on Kubernetes

**The big idea:** let the right traffic in, and keep everything else out. Services and an ALB expose the Bookstore;
RBAC, EKS access entries, Pod Identity, NetworkPolicies and Pod Security decide who may do what, talk to whom, and run
how.

| # | Page | You will be able to answer… | Time |
|---|---|---|---|
| 01 | [Services](03-secure-and-expose-apps/01-services.md) | How do Pods find each other, and how does `type: LoadBalancer` become an NLB? | 35 min |
| 02 | [Ingress & the AWS Load Balancer Controller](03-secure-and-expose-apps/02-ingress-and-alb.md) | How does one ALB route paths and hosts, with HTTPS? | 35 min |
| 03 | [ServiceAccounts, RBAC & EKS Access](03-secure-and-expose-apps/03-serviceaccounts-rbac-and-eks-access.md) | How do IAM users and Pods get exactly the Kubernetes rights they need? | 40 min |
| 04 | [EKS Pod Identity](03-secure-and-expose-apps/04-eks-pod-identity.md) | How does one Pod read S3 without access keys? | 35 min |
| 05 | [Network Policies](03-secure-and-expose-apps/05-network-policies.md) | How do I firewall Pods from each other on EKS? | 35 min |
| 06 | [Pod Security](03-secure-and-expose-apps/06-pod-security.md) | How do I stop root containers, and enforce it per namespace? | 30 min |

Module overview: [03-secure-and-expose-apps/README.md](03-secure-and-expose-apps/README.md)

## 📕 Module 4 — Run Stateful Apps on Kubernetes

**The big idea:** data must outlive containers, Pods, nodes and mistakes. EBS for one writer, EFS for many, a
StatefulSet that respects availability zones, snapshots for backups, and the day-2 habits that keep it all safe.

| # | Page | You will be able to answer… | Time |
|---|---|---|---|
| 01 | [Volumes & Ephemeral Storage](04-run-stateful-apps/01-volumes-and-ephemeral-storage.md) | Why do files vanish on restart, and how long does each volume type live? | 25 min |
| 02 | [PersistentVolumes, Claims & StorageClasses](04-run-stateful-apps/02-persistent-volumes-and-storageclasses.md) | How does a PVC become an EBS volume, and why does the zone matter? | 40 min |
| 03 | [StatefulSets on EKS](04-run-stateful-apps/03-statefulsets-on-eks.md) | How do I run PostgreSQL with its own disk, across zones? | 40 min |
| 04 | [Shared Storage with EFS](04-run-stateful-apps/04-shared-storage-with-efs.md) | How do Pods on many nodes share one folder? | 35 min |
| 05 | [Volume Snapshots](04-run-stateful-apps/05-volume-snapshots.md) | How do I back up and restore a volume? | 30 min |
| 06 | [Operating Stateful Apps](04-run-stateful-apps/06-operating-stateful-apps.md) | Resize, retain, shut down cleanly, and when to use RDS? | 35 min |

Module overview: [04-run-stateful-apps/README.md](04-run-stateful-apps/README.md)

## 📒 Module 5 — Scale Kubernetes Workloads Smartly

**The big idea:** capacity follows load at every layer (Pod size, Pod count, node count) without dropping a request.

| # | Page | You will be able to answer… | Time |
|---|---|---|---|
| 01 | [Requests, Limits & QoS](05-scale-workloads-smartly/01-requests-limits-and-qos.md) | What do requests and limits really do, and who gets evicted first? | 35 min |
| 02 | [Horizontal Pod Autoscaler](05-scale-workloads-smartly/02-horizontal-pod-autoscaler.md) | How do replicas follow CPU load? | 35 min |
| 03 | [Vertical Pod Autoscaler](05-scale-workloads-smartly/03-vertical-pod-autoscaler.md) | What should my requests be? | 30 min |
| 04 | [Event-Driven Scaling with KEDA](05-scale-workloads-smartly/04-event-driven-scaling-with-keda.md) | How do I scale on an SQS queue or a schedule, down to zero? | 30 min |
| 05 | [Node Autoscaling](05-scale-workloads-smartly/05-node-autoscaling.md) | Who adds and removes EC2 nodes: Cluster Autoscaler, Karpenter, Auto Mode? | 40 min |
| 06 | [Scale Safely](05-scale-workloads-smartly/06-scale-safely.md) | How do I scale, roll out and drain without a single failed request? | 40 min |

Module overview: [05-scale-workloads-smartly/README.md](05-scale-workloads-smartly/README.md)

📖 Stuck on a word? → [Glossary](GLOSSARY.md)

---

## How Each Page Is Written

Every topic page follows the same shape, so you always know where to look:

| Section | What it gives you |
|---|---|
| **The problem** | A real situation where life is painful *without* this concept |
| **The idea in one picture** | A colored diagram you can redraw on a whiteboard |
| **How it works** | The mechanism: what Kubernetes actually does behind the scenes |
| **Try it** | Copy-paste commands with the output you should expect |
| **Common mistakes** | What goes wrong for beginners, and how to spot it |
| **Quick recap** | Five-to-eight bullet summary for revision |
| **📚 Official documentation** | Verified links to kubernetes.io for going deeper |

### Colors mean the same thing on every page

| Color | Layer | Examples |
|---|---|---|
| 🔵 Light blue | External / user | You, your laptop, the internet, a container registry |
| 🟢 Green | Networking / grouping | Namespaces, DNS names |
| 🟡 Yellow | Workload controllers | Deployment, ReplicaSet, StatefulSet |
| 🟠 Orange | Pods and containers | Pod, container, container runtime |
| 🩷 Pink | Configuration | ConfigMap, Secret, environment variables |
| 🟣 Indigo | Storage | Volumes, PersistentVolumeClaims |
| ⚪ Slate grey | Control plane | API server, scheduler, controller manager, etcd, kubelet |
| 🔴 Red | Failure / problem | Something broke, or something to avoid |

---

## What You Need To Follow Along

| Tool | Check it works | Why |
|---|---|---|
| Docker | `docker version` | Builds and runs container images; Kind runs on top of it |
| kubectl | `kubectl version --client` | The command-line tool you use to talk to Kubernetes |
| Kind | `kind version` | Creates a small Kubernetes cluster inside Docker on your laptop (Modules 1–2) |
| AWS CLI, eksctl, Helm | `aws --version` · `eksctl version` · `helm version` | Create and use the EKS cluster for Modules 3–5 ([EKS Lab Setup](EKS-LAB-SETUP.md)) |

Create a practice cluster (one command, no config file needed):

```bash
kind create cluster --name kubernetes-lab
kubectl get nodes
```

Expected output, which means you are ready:

```
NAME                           STATUS   ROLES           AGE   VERSION
kubernetes-lab-control-plane   Ready    control-plane   40s   v1.xx.x
```

> 🧪 **Try it:** Every `Try it` block in Modules 1–2 works on this one cluster. When you are finished for the day,
> run `kind delete cluster --name kubernetes-lab` to remove everything.

---

## What Is Deliberately *Not* Here (Yet)

These pages cover the core path. The following topics are taught later, inside the projects, when a real problem
needs them:

| Topic | Where it is taught |
|---|---|
| Observability: Prometheus, logs, tracing, alerts | Later projects |
| GitOps, Helm charts of your own, CI/CD pipelines | Later projects |
| Service meshes, multi-cluster, cost reporting | Later projects |

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ *(start)* | [📖 Glossary](GLOSSARY.md) | **[Module 1 · 01 Fundamentals](01-control-room-for-containers/01-kubernetes-fundamentals.md)** ▶ |
