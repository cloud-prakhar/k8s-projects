# Module 4 — Run Stateful Apps on Kubernetes

[🏠 Reference home](../README.md) · Module 4 of 5 · ☁️ Runs on the [EKS lab cluster](../EKS-LAB-SETUP.md)

[Module 1 — Control Room](../01-control-room-for-containers/README.md) › [Module 2 — Deploy Apps](../02-deploy-apps-the-kubernetes-way/README.md) › [Module 3 — Secure & Expose](../03-secure-and-expose-apps/README.md) › **Module 4 — Stateful Apps** › [Module 5 — Scale Smartly](../05-scale-workloads-smartly/README.md)

---

## The story of this module

Everything in Module 3 was **stateless**: delete any Pod and nothing is lost. The Bookstore also has **state**:
orders in a PostgreSQL database and book-cover images uploaded by staff. This module keeps that data alive through
container crashes, Pod deletion, node failure and even a bad deploy.

| Page | We add… | Because without it… |
|---|---|---|
| 01 | **Volumes** (`emptyDir`) | A container restart wipes every file it wrote |
| 02 | **PersistentVolumeClaim** + an EBS **gp3 StorageClass** | Deleting the Pod still deletes the data; EKS has no default StorageClass |
| 03 | **StatefulSet** for PostgreSQL, spread across zones | Each replica needs its *own* disk, a stable name, and EBS disks can't leave their zone |
| 04 | **EFS** shared storage (`ReadWriteMany`) | An EBS disk attaches to **one** node: three `web` Pods can't share the uploads folder |
| 05 | **VolumeSnapshots** (backup & restore) | A bad migration or `DROP TABLE` destroys data, and the disk faithfully keeps the damage |
| 06 | **Operating it**: resize, retain, safe shutdown, and when to use RDS | Disks fill up, deletes are permanent, and some data shouldn't live in the cluster at all |

## What we build, piece by piece

```mermaid
flowchart TB
    subgraph NS["📦 Namespace: bookstore"]
        direction TB
        subgraph WEB["Web tier (page 04)"]
            W["Deployment/web · 3 replicas<br/>all mount /uploads"]:::workload
        end
        subgraph DB["Database tier (pages 02–03)"]
            STS["StatefulSet/postgres · 1 replica<br/>headless Service/postgres"]:::workload
            P0["Pod/postgres-0"]:::pod
        end
        SC1["StorageClass/gp3<br/>ebs.csi.aws.com · WaitForFirstConsumer"]:::storage
        SC2["StorageClass/efs<br/>efs.csi.aws.com"]:::storage
        PVC0[("PVC/data-postgres-0 · RWO")]:::storage
        PVCU[("PVC/uploads · RWX")]:::storage
        SNAP["VolumeSnapshot/orders-before-migration<br/>(page 05)"]:::config
    end

    subgraph AWS["☁️ AWS"]
        EBS[("EBS gp3 volume<br/>in ONE availability zone")]:::storage
        EFS[("EFS file system<br/>all zones")]:::storage
        S3SNAP[("EBS snapshot<br/>stored by AWS")]:::storage
    end

    STS --> P0 --> PVC0 --> EBS
    SC1 -.-> PVC0
    W --> PVCU --> EFS
    SC2 -.-> PVCU
    PVC0 -.-> SNAP -.-> S3SNAP

    classDef workload fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12
    classDef pod      fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    classDef config   fill:#fce7f3,stroke:#db2777,stroke-width:2px,color:#831843
    classDef storage  fill:#e0e7ff,stroke:#4f46e5,stroke-width:2px,color:#312e81
```

## Pages in this module

| # | Page | Key question | Time |
|---|---|---|---|
| 01 | [Volumes & Ephemeral Storage](01-volumes-and-ephemeral-storage.md) | Why do files disappear, and which volumes live how long? | 25 min |
| 02 | [PersistentVolumes, Claims & StorageClasses](02-persistent-volumes-and-storageclasses.md) | How does a PVC turn into a real EBS disk, and why does the zone matter? | 40 min |
| 03 | [StatefulSets on EKS](03-statefulsets-on-eks.md) | How do I run PostgreSQL with its own disk per replica, across zones? | 40 min |
| 04 | [Shared Storage with EFS](04-shared-storage-with-efs.md) | How do many Pods on many nodes share the same files? | 35 min |
| 05 | [Volume Snapshots](05-volume-snapshots.md) | How do I back up a volume and restore it to a new one? | 30 min |
| 06 | [Operating Stateful Apps](06-operating-stateful-apps.md) | Resize, retain, shut down safely, and when should data live in RDS? | 35 min |

## Before you start

1. You have the cluster from [☁️ EKS Lab Setup](../EKS-LAB-SETUP.md) (the **EBS CSI driver** add-on is what matters
   here). Using a cluster you already have? Follow [Option B](../EKS-LAB-SETUP.md#option-b--use-an-eks-cluster-you-already-have) first. Pages 04 and 05 install extra
   add-ons (EFS CSI driver, snapshot controller); [this table](../EKS-LAB-SETUP.md#everything-the-pages-install-and-how-to-remove-it) lists them with their remove
   commands.
2. In every new terminal:

```bash
export CLUSTER=reference-lab REGION=us-east-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
kubectl config use-context reference-lab
```

3. Create the namespace and the database password (Module 2's Secret, recreated on EKS):

```bash
kubectl create namespace bookstore --dry-run=client -o yaml | kubectl apply -f -
kubectl create secret generic db-credentials -n bookstore \
  --from-literal=POSTGRES_USER=bookstore \
  --from-literal=POSTGRES_PASSWORD='change-me-lab-only' \
  --from-literal=POSTGRES_DB=bookstore \
  --dry-run=client -o yaml | kubectl apply -f -
```

> **Note:** If you finished Module 3, its clean-up deleted `bookstore`; this block recreates it. Nothing in Module 4
> depends on Module 3's objects.

### 🔁 Catch-up block (starting on page 03 or later)

Pages 03–06 need the `gp3` StorageClass from page 02:

```bash
kubectl apply -f - <<'EOF'
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
  annotations: {storageclass.kubernetes.io/is-default-class: "true"}
provisioner: ebs.csi.aws.com
parameters: {type: gp3, encrypted: "true"}
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
reclaimPolicy: Delete
EOF
```

Pages 05–06 also need the PostgreSQL StatefulSet: run steps 1–3 of [page 03's Try it](03-statefulsets-on-eks.md#try-it).

## The stateful way, in one sentence each

1. **Container filesystems are disposable**: anything worth keeping goes on a volume.
2. **Claim storage, don't build it**: a PVC asks, a StorageClass provisions.
3. **Bind late**: `WaitForFirstConsumer`, so the disk is created in the zone where the Pod lands.
4. **One disk per replica**: StatefulSet `volumeClaimTemplates`.
5. **Block storage for one writer, file storage for many**: EBS `ReadWriteOnce`, EFS `ReadWriteMany`.
6. **A disk is not a backup**: snapshot before every risky change, and test the restore.
7. **Deleting is forever**: know your reclaim policy before you delete a PVC.

> 🧪 **Try it:** To start this module over: `kubectl delete namespace bookstore`, then check `kubectl get pv`. PVs
> with `RECLAIM POLICY Retain` survive the namespace on purpose and must be deleted by hand, along with their EBS
> volumes. Page 04 also creates an EFS file system: its clean-up step deletes it.

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[Module 3 · 06 Pod Security](../03-secure-and-expose-apps/06-pod-security.md)** | [🏠 Reference home](../README.md) | **[01 Volumes](01-volumes-and-ephemeral-storage.md)** ▶ |
