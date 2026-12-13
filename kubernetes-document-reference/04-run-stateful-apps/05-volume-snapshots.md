# 05 · Volume Snapshots

[⬅ Module 4](README.md) · Page 5 of 6 · [🏠 Reference home](../README.md)

[01 Volumes](01-volumes-and-ephemeral-storage.md) › [02 PV, PVC & StorageClasses](02-persistent-volumes-and-storageclasses.md) › [03 StatefulSets on EKS](03-statefulsets-on-eks.md) › [04 Shared Storage (EFS)](04-shared-storage-with-efs.md) › **05 Volume Snapshots** › [06 Operating Stateful Apps](06-operating-stateful-apps.md)

---

## The problem: a durable disk faithfully keeps your mistakes

Everything so far protects data from **infrastructure** failures: crashes, Pod deletion, node loss. None of it
protects data from **people and bugs**:

| Event | What the disk does |
|---|---|
| A migration drops the wrong column | Stores the result, durably |
| `DELETE FROM orders;` without a `WHERE` | Stores the empty table, durably |
| Ransomware encrypts the files | Stores the encrypted files, durably |
| Someone deletes the PVC (`reclaimPolicy: Delete`) | Deletes the EBS volume. There's nothing left to restore. |

We need a **point-in-time copy** that lives **outside** the volume, and a way to turn that copy back into a working
PVC. In Kubernetes that's a **VolumeSnapshot**; on EKS it becomes an **EBS snapshot**.

---

## The idea in one picture

```mermaid
flowchart LR
    PVC[("PVC/data-postgres-0<br/>EBS vol-0aaa · us-east-1b")]:::storage
    VS["VolumeSnapshot/<br/>orders-before-migration<br/>readyToUse: true"]:::config
    VSC["VolumeSnapshotContent<br/>(cluster-wide, like a PV)"]:::config
    SNAP[("☁️ EBS snapshot snap-0bbb<br/>stored regionally by AWS<br/>incremental")]:::storage
    NEW[("PVC/data-postgres-0 (restored)<br/>dataSource: the snapshot<br/>new EBS vol-0ccc · any zone")]:::storage

    PVC -->|"1 · take snapshot"| VS
    VS --> VSC -->|"2 · ec2:CreateSnapshot"| SNAP
    SNAP -->|"3 · restore = new PVC<br/>from the snapshot"| NEW

    classDef config   fill:#fce7f3,stroke:#db2777,stroke-width:2px,color:#831843
    classDef storage  fill:#e0e7ff,stroke:#4f46e5,stroke-width:2px,color:#312e81
```

---

## How it works

### Three objects (they mirror PVC / PV / StorageClass)

| Snapshot object | Scope | Like… | Job |
|---|---|---|---|
| **VolumeSnapshot** | Namespace | PVC | "Snapshot *this* PVC" |
| **VolumeSnapshotContent** | Cluster | PV | Points at the real EBS snapshot (`snap-…`) |
| **VolumeSnapshotClass** | Cluster | StorageClass | Which CSI driver makes snapshots, and what happens when you delete one |

**Restore** is just a **new PVC** whose `dataSource` is the VolumeSnapshot. The CSI driver creates a fresh volume
pre-filled from the snapshot.

### Who does the work

| Component | Installed by | Job |
|---|---|---|
| Snapshot **CRDs** + **snapshot-controller** | The `snapshot-controller` EKS add-on (step 1) | Adds the three object types and binds VolumeSnapshots to contents |
| `csi-snapshotter` sidecar in the **EBS CSI controller** | Already there | Calls `ec2:CreateSnapshot` / `DeleteSnapshot` |

### EBS snapshot facts that matter

| Fact | Consequence |
|---|---|
| Stored **regionally** by AWS (not in the volume's zone) | Survives a zone outage. A restore can create the new volume **in any zone**: the one way to move EBS data across zones. |
| **Incremental**: only changed blocks after the first | Frequent snapshots are cheap |
| **Crash-consistent**: like pulling the power cord at that instant | Databases recover like after a crash. For a clean copy, flush first (PostgreSQL: `CHECKPOINT`), or stop writes. |
| Independent of the volume | Deleting the PVC/volume does **not** delete the snapshot (with `deletionPolicy: Retain`, not even deleting the VolumeSnapshot does) |

> 🏭 **Production:** a snapshot you took by hand is a start, not a backup strategy. Production needs **scheduled**
> snapshots with **retention** (for example AWS Backup or Velero), copies to **another region or account**, and a
> **tested restore**. A backup you've never restored is a hope, not a backup.

---

## Try it

> 🧪 **Try it:** You need `StatefulSet/postgres` with the `orders` table from [page 03](03-statefulsets-on-eks.md#try-it)
> (steps 1–2).

**1. Install the snapshot controller add-on:**

```bash
eksctl create addon --cluster $CLUSTER --region $REGION --name snapshot-controller
aws eks wait addon-active --cluster-name $CLUSTER --addon-name snapshot-controller --region $REGION
kubectl get crd | grep snapshot.storage.k8s.io
kubectl get pods -n kube-system | grep snapshot-controller
```

Expected: the three CRDs we use (`volumesnapshotclasses`, `volumesnapshotcontents`, `volumesnapshots`) and two
`snapshot-controller-…` Pods `Running`. Newer add-on versions (v8.7, tested 2026-12-12) also install three
`volumegroupsnapshot…` CRDs, which snapshot several volumes at once. The grep matches them too, and we don't use them.

**2. Create a VolumeSnapshotClass for EBS:**

```bash
kubectl apply -f - <<'EOF'
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshotClass
metadata:
  name: ebs-snapshots
driver: ebs.csi.aws.com        # the CSI driver that takes the snapshot
deletionPolicy: Delete         # deleting the VolumeSnapshot deletes the EBS snapshot (🏭 Retain)
EOF
```

**3. Check the data, flush it, and snapshot:**

```bash
kubectl exec -n bookstore postgres-0 -- psql -U bookstore -d bookstore -tAc "SELECT count(*) FROM orders;"
kubectl exec -n bookstore postgres-0 -- psql -U bookstore -d bookstore -c "CHECKPOINT;"
kubectl apply -n bookstore -f - <<'EOF'
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: orders-before-migration
spec:
  volumeSnapshotClassName: ebs-snapshots
  source:
    persistentVolumeClaimName: data-postgres-0   # the PVC to copy
EOF
kubectl get volumesnapshot -n bookstore -w
```

Expected: `2` orders, `CHECKPOINT`, then the snapshot goes from `READYTOUSE false` to **`true`** (from a few seconds to
a few minutes). Press `Ctrl+C`.

```bash
SNAPID=$(kubectl get volumesnapshotcontent \
  $(kubectl get volumesnapshot orders-before-migration -n bookstore -o jsonpath='{.status.boundVolumeSnapshotContentName}') \
  -o jsonpath='{.status.snapshotHandle}')
aws ec2 describe-snapshots --snapshot-ids $SNAPID --region $REGION \
  --query 'Snapshots[0].[SnapshotId,VolumeSize,State,Progress]' --output text
```

Expected: `snap-0…  5  completed  100%`: a real EBS snapshot.

**4. The disaster:**

```bash
kubectl exec -n bookstore postgres-0 -- psql -U bookstore -d bookstore -c "DELETE FROM orders;"
kubectl exec -n bookstore postgres-0 -- psql -U bookstore -d bookstore -tAc "SELECT count(*) FROM orders;"
```

Expected: `DELETE 2`, then `0`. Every order gone, and the EBS volume durably remembers it.

**5. Restore: replace the claim with one made from the snapshot.** The StatefulSet looks for a PVC called
`data-postgres-0`, so we stop the database, swap the claim, and start it again:

```bash
kubectl scale statefulset postgres -n bookstore --replicas=0
kubectl wait --for=delete pod/postgres-0 -n bookstore --timeout=120s
kubectl delete pvc data-postgres-0 -n bookstore           # the damaged copy (safe: we have the snapshot)
kubectl apply -n bookstore -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-postgres-0                   # exactly the name the StatefulSet expects
spec:
  storageClassName: gp3
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 5Gi                        # at least the snapshot's size
  dataSource:                             # ← "fill me from this snapshot"
    apiGroup: snapshot.storage.k8s.io
    kind: VolumeSnapshot
    name: orders-before-migration
EOF
kubectl scale statefulset postgres -n bookstore --replicas=1
kubectl wait --for=condition=Ready pod/postgres-0 -n bookstore --timeout=300s
kubectl exec -n bookstore postgres-0 -- psql -U bookstore -d bookstore -c "SELECT * FROM orders;"
```

Expected: both orders are back (`1001 | Kubernetes for Beginners`, `1002 | EKS in Action`). The PostgreSQL log
(`kubectl logs postgres-0 -n bookstore`) may show `database system was not properly shut down; automatic recovery in
progress`: that's crash consistency, handled by PostgreSQL itself.

> **Note:** The restored PVC gets a **brand-new** EBS volume, created (thanks to `WaitForFirstConsumer`) in whichever
> zone `postgres-0` was scheduled to this time. It may differ from the original zone.

**6. Clean up the snapshot** (it costs a little per GB-month):

```bash
kubectl delete volumesnapshot orders-before-migration -n bookstore
sleep 20; aws ec2 describe-snapshots --snapshot-ids $SNAPID --region $REGION 2>&1 | grep -o InvalidSnapshot.NotFound
```

Expected: `InvalidSnapshot.NotFound`: `deletionPolicy: Delete` removed it in AWS. Keep `postgres` for page 06.

---

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| No snapshot controller / CRDs | `no matches for kind "VolumeSnapshot"` | Install the `snapshot-controller` add-on |
| Snapshotting a volume from the old in-tree `gp2` (`kubernetes.io/aws-ebs`) class | Snapshot never becomes ready | Snapshots need volumes created by `ebs.csi.aws.com` |
| Restoring while the old Pod still uses the claim | Can't delete the PVC (it waits, `Terminating`) | Scale the StatefulSet to 0 first |
| Restore PVC smaller than the snapshot | Provisioning fails | `storage` ≥ the snapshot's size |
| `deletionPolicy: Delete` on production snapshots | Deleting the namespace deletes the backups too | `Retain` for real backups, plus copies outside the cluster |
| Never testing a restore | The backup turns out to be unusable on the day you need it | Restore regularly into a scratch namespace |

---

## Quick recap

- Durable storage protects against **infrastructure** failure, not **mistakes**. Snapshots protect against both.
- **VolumeSnapshot / VolumeSnapshotContent / VolumeSnapshotClass** mirror **PVC / PV / StorageClass**.
- On EKS: the **snapshot-controller** add-on + the **EBS CSI driver** create real **EBS snapshots**.
- **Restore = a new PVC with `dataSource`** pointing at the snapshot. For a StatefulSet, reuse the exact PVC name.
- EBS snapshots are **regional**, **incremental** and **crash-consistent**; flush the database first.
- Production: **scheduled**, **retained**, **copied off-cluster**, **tested**.

**Next problem:** the database is safe from mistakes. Now come the day-2 questions: the disk is **90% full**; someone
is about to delete the PVC by accident; a node drain kills PostgreSQL **mid-write**; and should this database even be
**in the cluster**? → [06 · Operating Stateful Apps](06-operating-stateful-apps.md)

---

## 📚 Official documentation

| Reference | What it adds |
|---|---|
| [Volume Snapshots](https://kubernetes.io/docs/concepts/storage/volume-snapshots/) | The snapshot API, binding, deletion policies |
| [Volume Snapshot Classes](https://kubernetes.io/docs/concepts/storage/volume-snapshot-classes/) | Drivers, parameters and deletion policy |
| [Persistent Volumes: restore a volume from a snapshot](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#volume-snapshot-and-restore-volume-from-snapshot-support) | Creating a PVC with a `dataSource` |
| [Enable snapshot functionality for CSI volumes (EKS)](https://docs.aws.amazon.com/eks/latest/userguide/csi-snapshot-controller.html) | Installing the snapshot controller add-on |
| [Amazon EBS snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html) | How EBS snapshots are stored, priced and copied |

*Links verified 2026-12-12.*

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[04 Shared Storage (EFS)](04-shared-storage-with-efs.md)** | [Module 4](README.md) · [🏠 Reference home](../README.md) | **[06 Operating Stateful Apps](06-operating-stateful-apps.md)** ▶ |
