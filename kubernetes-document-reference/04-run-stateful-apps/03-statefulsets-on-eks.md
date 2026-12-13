# 03 · StatefulSets on EKS

[⬅ Module 4](README.md) · Page 3 of 6 · [🏠 Reference home](../README.md)

[01 Volumes](01-volumes-and-ephemeral-storage.md) › [02 PV, PVC & StorageClasses](02-persistent-volumes-and-storageclasses.md) › **03 StatefulSets on EKS** › [04 Shared Storage (EFS)](04-shared-storage-with-efs.md) › [05 Volume Snapshots](05-volume-snapshots.md) › [06 Operating Stateful Apps](06-operating-stateful-apps.md)

---

## The problem: one PVC is not a database deployment

Page 02 gave one Pod one disk. A real stateful app needs more, and EKS adds a twist:

| Need | With a Deployment + one PVC |
|---|---|
| Each replica has **its own** disk | All replicas share one RWO claim → only Pods on one node can mount it; the rest are stuck |
| A **stable name** per replica (`postgres-0`) so clients and peers can find "the primary" | Random Pod names that change on every restart |
| **Ordered** start-up and shutdown | All at once, in any order |
| Disks that **survive** a bad `kubectl delete` | Delete the claim and, with `reclaimPolicy: Delete`, the data is gone |
| 🆕 **On EKS:** replicas whose disks are in **different zones** | Nothing stops all disks from landing in one zone, so one zone outage takes everything |
| 🆕 **On EKS:** a plan for "the node in my disk's zone is gone" | The Pod just sits `Pending` (page 02, step 7) |

The **StatefulSet** handles the first three; a **headless Service**, **PVC retention**, **topology spread** and
**capacity per zone** handle the rest.

---

## The idea in one picture

```mermaid
flowchart TB
    HS["Service/ledger (headless)<br/>clusterIP: None<br/>ledger-0.ledger · ledger-1.ledger · ledger-2.ledger"]:::network
    STS["StatefulSet/ledger<br/>replicas: 3<br/>topologySpreadConstraints: 1 per zone<br/>volumeClaimTemplates: data (gp3)"]:::workload

    subgraph AZA["us-east-1a"]
        P0["Pod/ledger-0"]:::pod
        V0[("PVC data-ledger-0<br/>EBS in 1a")]:::storage
    end
    subgraph AZB["us-east-1b"]
        P1["Pod/ledger-1"]:::pod
        V1[("PVC data-ledger-1<br/>EBS in 1b")]:::storage
    end
    subgraph AZC["us-east-1c"]
        P2["Pod/ledger-2"]:::pod
        V2[("PVC data-ledger-2<br/>EBS in 1c")]:::storage
    end

    STS --> P0 & P1 & P2
    HS -.-> P0 & P1 & P2
    P0 --> V0
    P1 --> V1
    P2 --> V2

    classDef network  fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef workload fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12
    classDef pod      fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    classDef storage  fill:#e0e7ff,stroke:#4f46e5,stroke-width:2px,color:#312e81
```

Each replica gets a **fixed name**, its **own PVC** (from the template), and, thanks to the spread constraint, its own
**zone**. Because each PV is pinned to its zone, `ledger-1` will always come back in `us-east-1b`.

---

## How it works

### What a StatefulSet guarantees

| Guarantee | Mechanism |
|---|---|
| Stable names `name-0`, `name-1`, … | The controller creates Pods with ordinal suffixes, and a replacement reuses the name |
| One PVC per replica, re-attached on replacement | `volumeClaimTemplates` creates `<template>-<pod>`, e.g. `data-postgres-0`, once; a new `postgres-0` uses it again |
| Stable DNS per replica | `serviceName` + a **headless** Service (`clusterIP: None`) → `postgres-0.postgres.bookstore.svc.cluster.local` |
| Ordered operations | Default `podManagementPolicy: OrderedReady`: create 0 → 1 → 2, each Ready before the next; scale down 2 → 1 → 0 |
| Rolling updates from the highest ordinal down | `updateStrategy: RollingUpdate` replaces `N-1` first, `0` last |

> ⚠️ **Warning:** A StatefulSet does **not** replicate data. Three PostgreSQL replicas = three **independent**
> databases. Replication (primary/standby, failover) is the database's job, usually done by an **operator** such as
> CloudNativePG, or by using a managed service like **Amazon RDS** (page 06).

### EKS-specific settings that matter

| Setting | Why on EKS |
|---|---|
| `storageClassName: gp3` (WaitForFirstConsumer) | Each replica's disk is created in the zone its Pod was scheduled to |
| `topologySpreadConstraints` on `topology.kubernetes.io/zone` | Put replicas in **different zones**, so one zone outage takes at most one replica |
| `PGDATA` set to a **sub-folder** of the mount | A fresh ext4 EBS volume contains `lost+found`; `initdb` refuses a non-empty directory |
| `persistentVolumeClaimRetentionPolicy` | Choose whether PVCs survive `kubectl delete statefulset` and scale-down |
| At least **one spare node per zone** (🏭 two or more nodes per zone) | A Pod can only move to a node **in its disk's zone** |

### The PostgreSQL StatefulSet

```yaml
# postgres.yaml
# WHY: the Bookstore's orders need a database with its own disk and a stable name.
#      A Deployment gives neither.
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: bookstore
spec:
  clusterIP: None                     # headless: DNS returns Pod IPs, gives postgres-0.postgres
  selector: {app: postgres}
  ports:
    - name: postgres
      port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: bookstore
spec:
  serviceName: postgres               # must name the headless Service above
  replicas: 1
  selector:
    matchLabels: {app: postgres}
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Retain               # kubectl delete statefulset → PVCs (and data) kept
    whenScaled: Retain                # scale 3 → 1 → PVCs of 1 and 2 kept for a later scale-up
  template:
    metadata:
      labels: {app: postgres}
    spec:
      terminationGracePeriodSeconds: 60   # let PostgreSQL finish a clean shutdown (page 06)
      containers:
        - name: postgres
          image: postgres:16-alpine
          ports:
            - name: postgres
              containerPort: 5432
          envFrom:
            - secretRef:
                name: db-credentials      # POSTGRES_USER / PASSWORD / DB (Module 2)
          env:
            - name: PGDATA                # a SUB-folder: the EBS volume root holds lost+found
              value: /var/lib/postgresql/data/pgdata
          readinessProbe:                 # only Ready (and in DNS/Service) when it accepts queries
            exec:
              command: ["sh", "-c", "pg_isready -U \"$POSTGRES_USER\" -d \"$POSTGRES_DB\""]
            periodSeconds: 5
          resources:
            requests: {cpu: 100m, memory: 256Mi}
            limits: {memory: 512Mi}
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:               # one PVC per replica: data-postgres-0, data-postgres-1…
    - metadata:
        name: data
      spec:
        storageClassName: gp3
        accessModes: [ReadWriteOnce]
        resources:
          requests:
            storage: 5Gi
```

### Spreading replicas across zones

```yaml
spec:
  template:
    spec:
      topologySpreadConstraints:
        - maxSkew: 1                                # zones may differ by at most 1 replica
          topologyKey: topology.kubernetes.io/zone  # the label EKS puts on every node
          whenUnsatisfiable: DoNotSchedule          # rather Pending than all in one zone
          labelSelector:
            matchLabels: {app: ledger}
```

| `whenUnsatisfiable` | Behaviour |
|---|---|
| `DoNotSchedule` | Hard rule: the Pod waits rather than break the spread |
| `ScheduleAnyway` | Soft preference: spread if possible, never block |

---

## Try it

> 🧪 **Try it:** Do the [Before you start](README.md#before-you-start) block and the
> [catch-up block](README.md#-catch-up-block-starting-on-page-03-or-later) (the `gp3` class) first.

**1. Deploy PostgreSQL:** save the YAML above as `postgres.yaml` (both documents), then:

```bash
kubectl apply -f postgres.yaml
kubectl rollout status statefulset/postgres -n bookstore --timeout=300s
kubectl get pods,pvc -n bookstore -l app=postgres
kubectl get pvc -n bookstore
```

Expected: `postgres-0 1/1 Running` and `data-postgres-0 Bound … 5Gi RWO gp3`.

**2. Write some orders:**

```bash
kubectl exec -n bookstore postgres-0 -- psql -U bookstore -d bookstore \
  -c "CREATE TABLE orders (id int PRIMARY KEY, title text);" \
  -c "INSERT INTO orders VALUES (1001,'Kubernetes for Beginners'),(1002,'EKS in Action');" \
  -c "SELECT * FROM orders;"
```

Expected:

```
CREATE TABLE
INSERT 0 2
  id  |          title
------+--------------------------
 1001 | Kubernetes for Beginners
 1002 | EKS in Action
(2 rows)
```

**3. Delete the Pod: same name, same disk, same data. Then connect by its stable DNS name:**

```bash
kubectl delete pod postgres-0 -n bookstore
kubectl wait --for=condition=Ready pod/postgres-0 -n bookstore --timeout=180s
kubectl exec -n bookstore postgres-0 -- psql -U bookstore -d bookstore -tAc "SELECT count(*) FROM orders;"
kubectl run pg-client -n bookstore --rm -i --restart=Never --image=postgres:16-alpine \
  --env PGPASSWORD=change-me-lab-only -- \
  psql -h postgres-0.postgres -U bookstore -d bookstore -tAc "SELECT title FROM orders ORDER BY id"
```

Expected: `2`, then the two titles. The new `postgres-0` was re-attached to `data-postgres-0`.

**4. A node failure in the disk's zone.** Our lab has **one node per zone**. Make that node unavailable:

```bash
NODE=$(kubectl get pod postgres-0 -n bookstore -o jsonpath='{.spec.nodeName}')
kubectl get node $NODE -L topology.kubernetes.io/zone
kubectl cordon $NODE                                  # "no new Pods here"
kubectl delete pod postgres-0 -n bookstore
sleep 15; kubectl get pod postgres-0 -n bookstore
kubectl describe pod postgres-0 -n bookstore | grep -A2 FailedScheduling
```

Expected: `Pending`, with a `FailedScheduling` event like this one (seen on a 2-node, 2-zone cluster, 2026-12-12):

```
0/2 nodes are available: 1 node(s) didn't match PersistentVolume's node affinity,
1 node(s) were unschedulable. preemption: 0/2 nodes are available: 2 Preemption is not helpful for scheduling.
```

On the 3-node lab it reads `0/3 nodes … 2 node(s) didn't match PersistentVolume's node affinity`. There are healthy
nodes, and the database **can't** use any of them, because they're in other zones.

> **Note:** The exact wording changes between Kubernetes versions (older ones say `had volume node affinity
> conflict`). Look for the phrase **"node affinity"** next to **PersistentVolume** or **volume**.

```bash
kubectl uncordon $NODE
kubectl wait --for=condition=Ready pod/postgres-0 -n bookstore --timeout=180s
```

Expected: `postgres-0` back in the same zone, data intact.

> 🏭 **Production:** run **at least two nodes per zone** (and let Module 5's node autoscaler add more), so a single
> node failure doesn't strand a disk. Surviving a **zone** failure needs **data replication** (a database operator,
> or RDS Multi-AZ), because a disk never leaves its zone.

**5. Three replicas, three zones: the `ledger` StatefulSet.**

```bash
kubectl apply -n bookstore -f - <<'EOF'
apiVersion: v1
kind: Service
metadata: {name: ledger}
spec:
  clusterIP: None
  selector: {app: ledger}
  ports: [{port: 80}]
---
apiVersion: apps/v1
kind: StatefulSet
metadata: {name: ledger}
spec:
  serviceName: ledger
  replicas: 3
  selector: {matchLabels: {app: ledger}}
  persistentVolumeClaimRetentionPolicy: {whenDeleted: Delete, whenScaled: Retain}
  template:
    metadata: {labels: {app: ledger}}
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector: {matchLabels: {app: ledger}}
      containers:
        - name: app
          image: busybox:1.36
          command: ["sh", "-c", "echo \"I am $(hostname)\" >> /data/who.txt; sleep 3600"]
          volumeMounts: [{name: data, mountPath: /data}]
  volumeClaimTemplates:
    - metadata: {name: data}
      spec:
        storageClassName: gp3
        accessModes: [ReadWriteOnce]
        resources: {requests: {storage: 1Gi}}
EOF
kubectl rollout status statefulset/ledger -n bookstore --timeout=300s
for i in 0 1 2; do
  N=$(kubectl get pod ledger-$i -n bookstore -o jsonpath='{.spec.nodeName}')
  echo "ledger-$i → $(kubectl get node $N -o jsonpath='{.metadata.labels.topology\.kubernetes\.io/zone}')"
done
```

Expected: Pods created **in order** (watch with `kubectl get pods -n bookstore -w` in another terminal), and three
**different** zones:

```
ledger-0 → us-east-1a
ledger-1 → us-east-1c
ledger-2 → us-east-1b
```

> **Note:** If your node group only spans **two** zones, you'll see something like `1c, 1a, 1c`. That is correct:
> `maxSkew: 1` allows a 2-and-1 split, so no Pod stays `Pending`. Run `kubectl get nodes -L
> topology.kubernetes.io/zone` to count your zones. Three replicas only get three zones if the node group has
> subnets in three zones.

**6. Scale down, then up: the retention policy at work.**

```bash
kubectl scale statefulset ledger -n bookstore --replicas=1
sleep 20; kubectl get pods,pvc -n bookstore -l app=ledger
kubectl get pvc -n bookstore | grep ledger
kubectl scale statefulset ledger -n bookstore --replicas=3
kubectl rollout status statefulset/ledger -n bookstore
kubectl exec -n bookstore ledger-2 -- cat /data/who.txt
```

Expected: `ledger-2` is removed first, then `ledger-1`; all **three** PVCs stay (`whenScaled: Retain`). After scaling
up, `ledger-2` prints `I am ledger-2` **twice**: it got its own old disk back.

**7. Delete the ledger; its PVCs go with it (`whenDeleted: Delete`):**

```bash
kubectl delete statefulset ledger -n bookstore
kubectl delete service ledger -n bookstore
sleep 20; kubectl get pvc -n bookstore
```

Expected: only `data-postgres-0` left. Keep `postgres`: pages 05 and 06 use it.

---

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| `PGDATA` at the volume root | `initdb: error: directory "/var/lib/postgresql/data" exists but is not empty` (it contains `lost+found`) | Set `PGDATA` to a sub-folder |
| No headless Service, or `serviceName` mismatch | `postgres-0.postgres` doesn't resolve | Create `clusterIP: None` Service, name it in `serviceName` |
| Hard zone spread with fewer zones than replicas | Extra replicas `Pending` (spread can't be satisfied) | `maxSkew` is per zone: 3 zones fit 3, 6, 9… evenly; or use `ScheduleAnyway` |
| One node per zone in production | A single node failure strands that zone's disk | ≥ 2 nodes per zone, plus node autoscaling |
| Thinking replicas = replication | Data only on `postgres-0`; reads from `-1` are empty | Use the database's replication (operator) or RDS |
| Editing `volumeClaimTemplates` to resize | `Forbidden: updates to statefulset spec for fields other than …` | Resize each PVC instead (page 06) |
| `whenDeleted: Delete` on the production database | `kubectl delete sts` removes all data | Use `Retain` for anything precious |

---

## Quick recap

- A **StatefulSet** gives replicas **stable names**, **one PVC each** (`volumeClaimTemplates`) and **ordered**
  operations; a **headless Service** gives each a DNS name.
- On EKS each replica's **EBS disk is pinned to one zone**; its Pod can only ever run there.
- **Topology spread** on `topology.kubernetes.io/zone` puts replicas in different zones.
- A node loss in a zone with **no spare node** leaves the Pod `Pending`: plan **capacity per zone**.
- **`persistentVolumeClaimRetentionPolicy`** decides whether PVCs survive scale-down and deletion.
- Set **`PGDATA` to a sub-folder** on EBS. A StatefulSet **doesn't replicate** data.

**Next problem:** the database has its disk. Now the `web` tier, three replicas on three nodes in three zones, needs
to store **uploaded cover images in one shared folder**. EBS is `ReadWriteOnce` and zonal: it attaches to **one node**.
We need storage that **many Pods on many nodes in all zones** can write at once. →
[04 · Shared Storage with EFS](04-shared-storage-with-efs.md)

---

## 📚 Official documentation

| Reference | What it adds |
|---|---|
| [StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) | Guarantees, PVC retention policy, update strategies, partitions |
| [Pod Topology Spread Constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/) | `maxSkew`, `whenUnsatisfiable` and how spread is calculated |
| [Run a Replicated Stateful Application](https://kubernetes.io/docs/tasks/run-application/run-replicated-stateful-application/) | An official example of a replicated database on a StatefulSet |
| [Amazon EKS best practices: reliability (data plane)](https://docs.aws.amazon.com/eks/latest/best-practices/data-plane.html) | Spreading nodes and workloads across availability zones |

*Links verified 2026-12-12.*

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[02 PV, PVC & StorageClasses](02-persistent-volumes-and-storageclasses.md)** | [Module 4](README.md) · [🏠 Reference home](../README.md) | **[04 Shared Storage (EFS)](04-shared-storage-with-efs.md)** ▶ |
