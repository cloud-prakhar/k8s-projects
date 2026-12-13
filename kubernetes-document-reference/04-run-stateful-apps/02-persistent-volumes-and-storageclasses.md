# 02 · PersistentVolumes, Claims & StorageClasses

[⬅ Module 4](README.md) · Page 2 of 6 · [🏠 Reference home](../README.md)

[01 Volumes](01-volumes-and-ephemeral-storage.md) › **02 PV, PVC & StorageClasses** › [03 StatefulSets on EKS](03-statefulsets-on-eks.md) › [04 Shared Storage (EFS)](04-shared-storage-with-efs.md) › [05 Volume Snapshots](05-volume-snapshots.md) › [06 Operating Stateful Apps](06-operating-stateful-apps.md)

---

## The problem: the data must outlive the Pod

Page 01 ended with an `emptyDir` deleted along with its Pod. A database needs a disk that:

| Requirement | Why |
|---|---|
| Exists **independently** of any Pod | Deleting or upgrading the Pod must not delete orders |
| Is **created on demand** | Nobody wants to click "Create volume" in the AWS console for every database |
| **Follows** the Pod when it's replaced | The new `postgres` Pod must get the *same* disk back |
| Hides AWS details from the app team | A developer should ask for "10 GiB, fast", not learn EBS APIs |

Kubernetes splits this into three objects: the **claim** (what the app wants), the **class** (how to make it) and the
**volume** (the real disk).

---

## The idea in one picture

```mermaid
flowchart LR
    DEV["👩‍💻 App team writes<br/>PVC/orders-data<br/>10Gi · ReadWriteOnce<br/>storageClassName: gp3"]:::external
    SC["StorageClass/gp3<br/>provisioner: ebs.csi.aws.com<br/>type gp3 · encrypted<br/>WaitForFirstConsumer"]:::storage
    POD["Pod/orders-writer<br/>scheduled to a node in us-east-1b"]:::pod
    CSI["EBS CSI controller<br/>(kube-system, own IAM role)"]:::control
    EBS[("☁️ EBS volume vol-0abc…<br/>gp3 · 10 GiB · us-east-1b")]:::storage
    PV[("PV/pvc-1234…<br/>nodeAffinity: zone = us-east-1b")]:::storage
    KL["kubelet + EBS CSI node agent<br/>attach → format → mount"]:::control

    DEV --> SC
    POD -->|"1 · Pod uses the claim<br/>and lands in a zone"| SC
    SC -->|"2 · provision in THAT zone"| CSI
    CSI -->|"3 · ec2:CreateVolume"| EBS
    CSI -->|"4 · create + bind"| PV
    PV -->|"5 · attach to the node"| KL
    KL -->|"6 · mounted at /data"| POD

    classDef external fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0c4a6e
    classDef pod      fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    classDef storage  fill:#e0e7ff,stroke:#4f46e5,stroke-width:2px,color:#312e81
    classDef control  fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a
```

---

## How it works

### Three objects

| Object | Scope | Written by | Analogy |
|---|---|---|---|
| **PersistentVolumeClaim (PVC)** | Namespace | The app team | An **order form**: "10 GiB, single writer, class gp3" |
| **StorageClass** | Cluster | The platform team, once | The **catalogue**: "gp3 means: EBS, type gp3, encrypted" |
| **PersistentVolume (PV)** | Cluster | Usually the **CSI driver**, automatically | The **delivered item**: one specific EBS volume |

A PVC **binds** to exactly one PV, one-to-one. Pods never mention PVs: they mention the PVC.

### Dynamic provisioning with the EBS CSI driver

**CSI** (Container Storage Interface) is the plug-in standard that lets storage vendors add drivers to Kubernetes.
The **Amazon EBS CSI driver** (an EKS add-on in our lab) has two parts:

| Part | Runs as | Does |
|---|---|---|
| `ebs-csi-controller` | Deployment, with its **own IAM role** (Pod Identity) | Calls the EC2 API: create, delete, attach, detach, snapshot volumes |
| `ebs-csi-node` | DaemonSet, one per node | Formats the attached device and mounts it into the Pod |

### The zone rule (the most important fact on this page)

> ⚠️ **An EBS volume lives in exactly one availability zone, and can only attach to an EC2 instance in that same
> zone.**

That's why the binding mode matters:

| `volumeBindingMode` | When the disk is created | Result on a 3-zone cluster |
|---|---|---|
| `Immediate` | As soon as the PVC exists, in a **random** zone | The Pod may then be scheduled into a **different** zone → can never attach. Stuck. |
| `WaitForFirstConsumer` | When the first Pod using it is **scheduled** | The scheduler picks a node first, then the disk is created **in that node's zone** ✅ |

After that, the PV carries a **node affinity** (`topology.kubernetes.io/zone = us-east-1b`), so the scheduler will
only ever place Pods using it on nodes in `us-east-1b`. If that zone has no room, the Pod stays `Pending`.

### EKS has no default StorageClass (for new clusters)

New EKS clusters ship a `gp2` StorageClass that is **not** marked default, and uses the older `gp2` volume type. A
PVC without `storageClassName` then waits forever. We create our own `gp3` class and make it the default:

```yaml
# storageclass-gp3.yaml
# WHY: EKS has no default StorageClass. gp3 is cheaper and faster than gp2, and
#      WaitForFirstConsumer creates each disk in the zone where its Pod runs.
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"   # PVCs without a class get this one
provisioner: ebs.csi.aws.com          # the EBS CSI driver
parameters:
  type: gp3                           # 3000 IOPS / 125 MiB/s baseline, any size
  encrypted: "true"                   # encrypt with the account's default EBS KMS key
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true            # PVCs can be grown later (page 06)
reclaimPolicy: Delete                 # delete the EBS volume when the PVC is deleted
```

### The PVC

```yaml
# pvc-orders.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: orders-data
  namespace: bookstore
spec:
  storageClassName: gp3
  accessModes: [ReadWriteOnce]        # one node may mount it read-write
  resources:
    requests:
      storage: 10Gi
```

| Access mode | Meaning | EBS | EFS (page 04) |
|---|---|---|---|
| `ReadWriteOnce` (RWO) | Read-write by **one node** at a time (several Pods on that node may share it) | ✅ | ✅ |
| `ReadWriteOncePod` (RWOP) | Read-write by **one Pod** only | ✅ | — |
| `ReadOnlyMany` (ROX) | Read-only by many nodes | ❌ | ✅ |
| `ReadWriteMany` (RWX) | Read-write by **many nodes** | ❌ | ✅ |

### Reclaim policy: what happens on PVC deletion

| `reclaimPolicy` | When the PVC is deleted |
|---|---|
| `Delete` | PV **and the EBS volume** are deleted. Data gone. |
| `Retain` | PV becomes `Released`; the EBS volume and data stay (and keep billing) until an admin deletes them |

> 🧪 **Demo vs 🏭 production:** `Delete` keeps the lab tidy. 🏭 For production databases use a `Retain` class (or
> change the PV's policy, page 06), plus snapshots (page 05): a mistyped `kubectl delete pvc` should not be a
> data-loss event.

---

## Try it

> 🧪 **Try it:** Do the [Before you start](README.md#before-you-start) block first.

**1. Look at what EKS gives you:**

```bash
kubectl get storageclass
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-ebs-csi-driver
```

Expected: one `gp2` class with provisioner `kubernetes.io/aws-ebs`, **not** `(default)`; and `ebs-csi-controller-…`
(2 Pods) and `ebs-csi-node-…` (one per node) `Running`.

**2. The problem: a claim with no class.**

```bash
kubectl apply -n bookstore -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: orders-data
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 10Gi
EOF
sleep 5; kubectl get pvc orders-data -n bookstore
kubectl describe pvc orders-data -n bookstore | tail -3
```

Expected: `STATUS Pending`, `STORAGECLASS` empty, and the event `no persistent volumes available for this claim and
no storage class is set`. Nobody knows how to make this disk.

**3. Create the `gp3` default StorageClass, and watch the waiting claim pick it up:**

```bash
kubectl apply -f - <<'EOF'
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  encrypted: "true"
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
reclaimPolicy: Delete
EOF
sleep 10
kubectl get storageclass
kubectl get pvc orders-data -n bookstore
kubectl describe pvc orders-data -n bookstore | tail -2
```

Expected: `gp3 (default)`. The PVC now shows `STORAGECLASS gp3` (Kubernetes assigns the new default to claims that
had none) but is **still `Pending`** with `waiting for first consumer to be created before binding`. That's
`WaitForFirstConsumer` doing its job: no Pod, no disk.

**4. Start a Pod that uses the claim:**

```bash
kubectl apply -n bookstore -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: orders-writer
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "echo \"order #1001 at $(date +%T)\" >> /data/orders.txt; sleep 3600"]
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: orders-data          # the Pod names the CLAIM, never the PV
EOF
kubectl wait -n bookstore --for=condition=Ready pod/orders-writer --timeout=180s
kubectl get pvc orders-data -n bookstore
kubectl get pv
kubectl exec -n bookstore orders-writer -- cat /data/orders.txt
```

Expected: PVC `Bound` to a PV named `pvc-<uid>`, `10Gi`, `RWO`, `gp3`; and `order #1001 at …`.

**5. Find the real disk in AWS and its zone:**

```bash
PV=$(kubectl get pvc orders-data -n bookstore -o jsonpath='{.spec.volumeName}')
VOL=$(kubectl get pv $PV -o jsonpath='{.spec.csi.volumeHandle}')
NODE=$(kubectl get pod orders-writer -n bookstore -o jsonpath='{.spec.nodeName}')
echo "PV=$PV  EBS=$VOL  node=$NODE"
kubectl get node $NODE -L topology.kubernetes.io/zone
kubectl get pv $PV -o jsonpath='{.spec.nodeAffinity.required.nodeSelectorTerms[0].matchExpressions[0]}{"\n"}'
aws ec2 describe-volumes --volume-ids $VOL --region $REGION \
  --query 'Volumes[0].[AvailabilityZone,VolumeType,Size,Encrypted,State]' --output text
```

Expected: the node's zone, the PV's node affinity and the EBS volume's `AvailabilityZone` are **the same zone**, e.g.
`us-east-1b  gp3  10  True  in-use`.

**6. Prove the data outlives the Pod:**

```bash
kubectl delete pod orders-writer -n bookstore
kubectl get pvc orders-data -n bookstore          # still Bound
# re-run the apply from step 4, then:
kubectl wait -n bookstore --for=condition=Ready pod/orders-writer --timeout=180s
kubectl exec -n bookstore orders-writer -- cat /data/orders.txt
```

Expected: **two** order lines. The disk was detached, kept, and re-attached to the new Pod.

**7. Break it on purpose: force the Pod into the wrong zone.**

```bash
ZONE=$(aws ec2 describe-volumes --volume-ids $VOL --region $REGION --query 'Volumes[0].AvailabilityZone' --output text)
OTHER=$(kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.labels.topology\.kubernetes\.io/zone}{"\n"}{end}' | grep -v "$ZONE" | head -1)
echo "disk is in $ZONE, forcing the Pod into $OTHER"
kubectl delete pod orders-writer -n bookstore
kubectl apply -n bookstore -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: orders-writer
spec:
  nodeSelector:
    topology.kubernetes.io/zone: $OTHER
  containers:
    - {name: app, image: busybox:1.36, command: ["sleep", "3600"], volumeMounts: [{name: data, mountPath: /data}]}
  volumes:
    - {name: data, persistentVolumeClaim: {claimName: orders-data}}
EOF
sleep 10; kubectl get pod orders-writer -n bookstore
kubectl describe pod orders-writer -n bookstore | grep -A2 FailedScheduling
```

Expected: `Pending`, with a `FailedScheduling` message like this one (EKS 1.37, 2 nodes, tested 2026-12-12):

```
0/2 nodes are available: 1 node(s) didn't match PersistentVolume's node affinity,
1 node(s) didn't match Pod's node affinity/selector.
```

With 3 nodes the numbers read `0/3 … 2 node(s) didn't match Pod's node affinity/selector`. Older Kubernetes versions
say `had volume node affinity conflict` instead. Either way, the key words are **node affinity** next to
**PersistentVolume**. This is exactly what happens in real life when **every node in the disk's zone
is gone or full**: the Pod can't follow its data to another zone. Page 03 shows how to plan for it.

**8. Clean up, and watch the EBS volume disappear:**

```bash
kubectl delete pod orders-writer -n bookstore
kubectl delete pvc orders-data -n bookstore
sleep 20; kubectl get pv
aws ec2 describe-volumes --volume-ids $VOL --region $REGION 2>&1 | grep -o "InvalidVolume.NotFound" || echo "still deleting…"
```

Expected: no PV left, and `InvalidVolume.NotFound`: `reclaimPolicy: Delete` removed the disk in AWS. **Keep the
`gp3` StorageClass**: the rest of the module uses it.

---

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| No default StorageClass on EKS | PVC `Pending`: `no storage class is set` | Create a default `gp3` class (step 3) |
| EBS CSI driver not installed / no IAM role | PVC `Pending`; events show `failed to provision volume` / `UnauthorizedOperation` | Install the `aws-ebs-csi-driver` add-on with its Pod Identity role |
| `volumeBindingMode: Immediate` on a multi-zone cluster | Pod `Pending`: `volume node affinity conflict` | Use `WaitForFirstConsumer` |
| Expecting the Pod to move to another zone | Pod `Pending` after a zone's nodes are lost | Keep capacity in every zone, or replicate at the app level (page 03) |
| `ReadWriteMany` on EBS | PVC `Pending`: access mode not supported | EBS is RWO; use EFS for shared access (page 04) |
| Deleting a PVC with `reclaimPolicy: Delete` | Data **permanently** gone | Use `Retain` for important data, and snapshots |
| Deleting the cluster while PVCs exist | Orphaned EBS volumes keep billing | Delete PVCs first; check `aws ec2 describe-volumes` |

---

## Quick recap

- **PVC** = what the app asks for; **StorageClass** = how to make it; **PV** = the real disk. Pods name the PVC.
- On EKS the **EBS CSI driver** creates EBS volumes on demand, using its own IAM role.
- **An EBS volume lives in one zone** and only attaches to nodes in that zone.
- **`WaitForFirstConsumer`** creates the disk where the Pod is scheduled; the PV's **node affinity** then pins Pods
  to that zone.
- New EKS clusters have **no default StorageClass**: create a `gp3` one.
- EBS is **ReadWriteOnce**; **reclaimPolicy** decides whether deleting a PVC deletes the data.

**Next problem:** one Pod and one PVC work. But a real database runs as a **StatefulSet** whose replicas each need
**their own** disk, a **stable name**, and a plan for the zone rule: if all three replicas' disks end up in
`us-east-1a`, losing that zone loses the database. →
[03 · StatefulSets on EKS](03-statefulsets-on-eks.md)

---

## 📚 Official documentation

| Reference | What it adds |
|---|---|
| [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) | Binding, access modes, reclaim policies, expansion |
| [Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/) | Provisioners, parameters, binding modes, default class |
| [Dynamic Volume Provisioning](https://kubernetes.io/docs/concepts/storage/dynamic-provisioning/) | How claims trigger provisioning |
| [Use Kubernetes volume storage with Amazon EBS](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html) | Installing and permissioning the EBS CSI driver |
| [Amazon EBS volume types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html) | gp3 vs gp2 vs io2 performance and pricing model |

*Links verified 2026-12-12.*

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[01 Volumes](01-volumes-and-ephemeral-storage.md)** | [Module 4](README.md) · [🏠 Reference home](../README.md) | **[03 StatefulSets on EKS](03-statefulsets-on-eks.md)** ▶ |
