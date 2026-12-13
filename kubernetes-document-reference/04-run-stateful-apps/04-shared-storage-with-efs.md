# 04 · Shared Storage with EFS

[⬅ Module 4](README.md) · Page 4 of 6 · [🏠 Reference home](../README.md)

[01 Volumes](01-volumes-and-ephemeral-storage.md) › [02 PV, PVC & StorageClasses](02-persistent-volumes-and-storageclasses.md) › [03 StatefulSets on EKS](03-statefulsets-on-eks.md) › **04 Shared Storage (EFS)** › [05 Volume Snapshots](05-volume-snapshots.md) › [06 Operating Stateful Apps](06-operating-stateful-apps.md)

---

## The problem: many Pods, one folder

Bookstore staff upload cover images through the `web` tier. `web` runs **3 replicas on 3 nodes in 3 zones**, and an
image uploaded through one replica must be visible to the other two. What happens if they all use one EBS-backed PVC?

| Attempt | Result |
|---|---|
| 3 replicas, one `gp3` PVC (`ReadWriteOnce`) | The first Pod mounts it. The others are stuck: `Pending` with `volume node affinity conflict` (other zone), or `ContainerCreating` with `Multi-Attach error` (other node, same zone) |
| Ask for `ReadWriteMany` on `gp3` | EBS can't do it: a block device attaches to **one** instance |
| One PVC per replica | Each replica has its *own* folder: an upload through replica 1 is invisible to replicas 2 and 3 |
| Store files in the container | Gone on restart (page 01) |

We need a **network file system**: many readers and writers, on many nodes, in every zone, at the same time. On AWS
that's **Amazon EFS** (Elastic File System).

---

## The idea in one picture

```mermaid
flowchart TB
    subgraph K8S["EKS · namespace bookstore"]
        PVC[("PVC/uploads<br/>ReadWriteMany · class efs")]:::storage
        subgraph AZA["us-east-1a"]
            WA["Pod uploader-…-a"]:::pod
        end
        subgraph AZB["us-east-1b"]
            WB["Pod uploader-…-b"]:::pod
        end
        subgraph AZC["us-east-1c"]
            WC["Pod uploader-…-c"]:::pod
        end
    end
    subgraph AWS["☁️ AWS"]
        MTA["Mount target 1a<br/>NFS :2049"]:::network
        MTB["Mount target 1b"]:::network
        MTC["Mount target 1c"]:::network
        EFS[("EFS file system fs-0abc…<br/>regional · grows automatically<br/>access point per PVC")]:::storage
    end

    WA & WB & WC -.-> PVC
    WA -->|"NFS"| MTA
    WB -->|"NFS"| MTB
    WC -->|"NFS"| MTC
    MTA & MTB & MTC --> EFS

    classDef network  fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef pod      fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    classDef storage  fill:#e0e7ff,stroke:#4f46e5,stroke-width:2px,color:#312e81
```

EFS is **one file system for the whole region**. In each zone it exposes a **mount target** (an NFS endpoint with an
IP in your subnet). Pods in any zone mount the same files through their local mount target.

---

## How it works

### EBS vs EFS

| | EBS (`gp3`) | EFS |
|---|---|---|
| Kind of storage | **Block** device (a virtual disk) | **File** system over NFS |
| Access modes | `ReadWriteOnce` / `ReadWriteOncePod` | `ReadWriteMany`, `ReadOnlyMany`, `ReadWriteOnce` |
| Zones | **One** zone | **All** zones of the region |
| Size | Fixed; you choose and pay for it (expandable) | Elastic: grows and shrinks, pay for what's stored. The PVC size is ignored. |
| Latency | Lowest (sub-millisecond) | Higher (network file system, a few ms) |
| Best for | Databases, anything with lots of small random writes | Shared uploads, content, home directories, ML datasets |

> **Mental model:** EBS is a **USB drive**: fast, but plugged into one computer. EFS is a **shared network drive**:
> everybody in the office sees the same folder.

### What has to exist

| Piece | Who creates it | Why |
|---|---|---|
| EFS **CSI driver** (`aws-efs-csi-driver` add-on) + IAM role | You, once per cluster | Creates **access points** for new PVCs, and mounts EFS into Pods |
| An EFS **file system** | You, in AWS | The storage itself |
| A **mount target** in each zone's node subnet | You, in AWS | Nodes reach EFS through it |
| A **security group** allowing **NFS (TCP 2049)** from the nodes | You, in AWS | Without it, mounts hang until they time out |
| A **StorageClass** `efs` with `provisioningMode: efs-ap` | You, once | Each PVC becomes an **access point**: its own directory and user ID inside the file system |

> **Note:** With `efs-ap`, every PVC is an EFS **access point**: a separate directory (`/dynamic_provisioning/pvc-…`)
> plus a fixed POSIX user and group. Every process that writes through it appears as that user, so containers with
> different UIDs can share files without permission problems.

---

## Try it

> 🧪 **Try it:** Do the [Before you start](README.md#before-you-start) and
> [catch-up](README.md#-catch-up-block-starting-on-page-03-or-later) blocks first.

**1. The problem, live: three replicas, one EBS claim.**

```bash
kubectl apply -n bookstore -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: uploads-ebs}
spec:
  storageClassName: gp3
  accessModes: [ReadWriteOnce]
  resources: {requests: {storage: 1Gi}}
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: uploader-ebs}
spec:
  replicas: 3
  selector: {matchLabels: {app: uploader-ebs}}
  template:
    metadata: {labels: {app: uploader-ebs}}
    spec:
      topologySpreadConstraints:
        - {maxSkew: 1, topologyKey: topology.kubernetes.io/zone, whenUnsatisfiable: DoNotSchedule,
           labelSelector: {matchLabels: {app: uploader-ebs}}}     # replicas MUST spread across zones
      containers:
        - {name: app, image: busybox:1.36, command: ["sleep", "3600"],
           volumeMounts: [{name: uploads, mountPath: /uploads}]}
      volumes:
        - {name: uploads, persistentVolumeClaim: {claimName: uploads-ebs}}
EOF
sleep 60; kubectl get pods -n bookstore -l app=uploader-ebs -o wide
```

Expected: **one** Pod `Running`, the others `Pending`. `kubectl describe pod <a Pending one> -n bookstore` shows
(tested 2026-12-12, 2 zones):

```
0/2 nodes are available: 1 node(s) didn't match PersistentVolume's node affinity,
1 node(s) didn't match pod topology spread constraints.
```

The disk lives in one zone, and the spread rule forbids stacking every replica there. If a Pod lands on a
**different node** in the **same** zone, it gets stuck in `ContainerCreating` with `Multi-Attach error for volume …
Volume is already used by pod(s)` instead.

> ⚠️ **Warning:** `ReadWriteOnce` means **one node**, not one Pod. With `whenUnsatisfiable: ScheduleAnyway`, the
> scheduler happily puts all three replicas on the **one node** that has the disk attached, and all three show
> `Running`. It *looks* fine, but it's a single-node app: losing that node takes all three. If you need one Pod per
> disk, use `ReadWriteOncePod`. If you need many nodes, you need RWX storage (EFS).

Remove it:

```bash
kubectl delete deployment uploader-ebs -n bookstore; kubectl delete pvc uploads-ebs -n bookstore
```

**2. Install the EFS CSI driver** (an IAM role for its controller, then the add-on):

```bash
eksctl create podidentityassociation --cluster $CLUSTER --region $REGION \
  --namespace kube-system --service-account-name efs-csi-controller-sa \
  --role-name ${CLUSTER}-efs-csi-driver \
  --permission-policy-arns arn:aws:iam::aws:policy/service-role/AmazonEFSCSIDriverPolicy
eksctl create addon --cluster $CLUSTER --region $REGION --name aws-efs-csi-driver
aws eks wait addon-active --cluster-name $CLUSTER --addon-name aws-efs-csi-driver --region $REGION
kubectl rollout status deployment/efs-csi-controller -n kube-system --timeout=300s
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-efs-csi-driver
```

**What it does:** the association gives the ServiceAccount `efs-csi-controller-sa` (created by the add-on) an IAM role
with the AWS-managed EFS policy. **Expected:** `efs-csi-controller-…` (2 Pods) and one `efs-csi-node-…` per node,
all `Running`.

> **Note:** `eksctl create addon` can return while the add-on is still `CREATING`. Without the `wait addon-active`
> line, the next command fails with `deployments.apps "efs-csi-controller" not found`. Wait, then re-run it.

**3. Create the file system, a security group and one mount target per zone:**

```bash
VPC_ID=$(aws eks describe-cluster --name $CLUSTER --region $REGION --query cluster.resourcesVpcConfig.vpcId --output text)
VPC_CIDR=$(aws ec2 describe-vpcs --vpc-ids $VPC_ID --region $REGION --query 'Vpcs[0].CidrBlock' --output text)

# Security group: allow NFS (TCP 2049) from inside the VPC
EFS_SG=$(aws ec2 create-security-group --region $REGION --vpc-id $VPC_ID \
  --group-name ${CLUSTER}-efs --description "NFS from ${CLUSTER} nodes" --query GroupId --output text)
aws ec2 authorize-security-group-ingress --region $REGION --group-id $EFS_SG \
  --protocol tcp --port 2049 --cidr $VPC_CIDR >/dev/null

# The file system: encrypted, elastic throughput
EFS_ID=$(aws efs create-file-system --region $REGION --encrypted \
  --performance-mode generalPurpose --throughput-mode elastic \
  --tags Key=Name,Value=${CLUSTER}-uploads --query FileSystemId --output text)
echo "EFS=$EFS_ID  SG=$EFS_SG"
until [ "$(aws efs describe-file-systems --file-system-id $EFS_ID --region $REGION \
  --query 'FileSystems[0].LifeCycleState' --output text)" = available ]; do sleep 5; done

# One mount target in each subnet the worker nodes use (one per zone)
NG=$(aws eks list-nodegroups --cluster-name $CLUSTER --region $REGION --query 'nodegroups[0]' --output text)
for SUBNET in $(aws eks describe-nodegroup --cluster-name $CLUSTER --nodegroup-name $NG --region $REGION \
                 --query 'nodegroup.subnets' --output text); do
  aws efs create-mount-target --region $REGION --file-system-id $EFS_ID \
    --subnet-id $SUBNET --security-groups $EFS_SG --query MountTargetId --output text
done
sleep 90
aws efs describe-mount-targets --file-system-id $EFS_ID --region $REGION \
  --query 'MountTargets[].[AvailabilityZoneName,IpAddress,LifeCycleState]' --output table
```

Expected: one mount target **per zone** your nodes use (three on the lab cluster, two if your node group spans two
zones), each with an IP from your VPC and state `available`. If some still say `creating`, re-run the last command.

> **Tip:** Write down `EFS_ID` and `EFS_SG`: the clean-up step needs them. A new terminal loses them.

**4. Create the `efs` StorageClass and a shared claim:**

```bash
kubectl apply -f - <<EOF
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: efs
provisioner: efs.csi.aws.com
parameters:
  provisioningMode: efs-ap        # one access point per PVC
  fileSystemId: ${EFS_ID}
  directoryPerms: "700"           # permissions of each PVC's directory
  basePath: /dynamic_provisioning # where PVC directories are created
reclaimPolicy: Delete             # deleting the PVC deletes its access point AND its files
volumeBindingMode: Immediate      # fine here: EFS is reachable from every zone
EOF
kubectl apply -n bookstore -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: uploads
spec:
  storageClassName: efs
  accessModes: [ReadWriteMany]    # ← many nodes, read-write
  resources:
    requests:
      storage: 5Gi                # required by Kubernetes, ignored by EFS
EOF
sleep 15; kubectl get pvc uploads -n bookstore
aws efs describe-access-points --file-system-id $EFS_ID --region $REGION \
  --query 'AccessPoints[].[AccessPointId,RootDirectory.Path,PosixUser.Uid]' --output table
```

Expected: `uploads Bound … 5Gi RWX efs`, and one access point with path `/dynamic_provisioning/pvc-…`.

**5. Three replicas in three zones, writing to the same folder:**

```bash
kubectl apply -n bookstore -f - <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: uploader
spec:
  replicas: 3
  selector:
    matchLabels: {app: uploader}
  template:
    metadata:
      labels: {app: uploader}
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels: {app: uploader}
      containers:
        - name: app
          image: busybox:1.36
          env:
            - name: NODE                         # Downward API: which node am I on?
              valueFrom: {fieldRef: {fieldPath: spec.nodeName}}
          command: ["sh", "-c"]
          args:
            - |
              while true; do
                echo "$(date +%T) cover uploaded by $(hostname) on $NODE" >> /uploads/covers.log
                sleep 10
              done
          volumeMounts:
            - name: uploads
              mountPath: /uploads
      volumes:
        - name: uploads
          persistentVolumeClaim:
            claimName: uploads
EOF
kubectl rollout status deployment/uploader -n bookstore --timeout=300s
kubectl get pods -n bookstore -l app=uploader -o wide
sleep 25
kubectl exec -n bookstore deploy/uploader -- tail -6 /uploads/covers.log
```

Expected: three `Running` Pods spread over your zones (on a 2-zone cluster, two of them share a node). Read the log
from any one Pod and it contains lines from **all three**:

```
07:21:10 cover uploaded by uploader-6f9c7d-2xk4p on ip-192-168-12-34.ec2.internal
07:21:11 cover uploaded by uploader-6f9c7d-9qwz8 on ip-192-168-45-67.ec2.internal
07:21:13 cover uploaded by uploader-6f9c7d-tt7nm on ip-192-168-78-90.ec2.internal
…
```

**6. Data outlives every Pod:**

```bash
kubectl delete pod -n bookstore -l app=uploader
kubectl rollout status deployment/uploader -n bookstore
kubectl exec -n bookstore deploy/uploader -- wc -l /uploads/covers.log
kubectl exec -n bookstore deploy/uploader -- mount | grep /uploads
```

Expected: the line count kept growing (nothing lost), and the mount is of type `nfs4` from `127.0.0.1` (the EFS
driver tunnels NFS through a local TLS helper, because the volume is encrypted in transit).

**7. Clean up** (EFS bills per GB stored):

```bash
kubectl delete deployment uploader -n bookstore
kubectl delete pvc uploads -n bookstore              # deletes the access point and its files
kubectl delete storageclass efs
for MT in $(aws efs describe-mount-targets --file-system-id $EFS_ID --region $REGION \
             --query 'MountTargets[].MountTargetId' --output text); do
  aws efs delete-mount-target --mount-target-id $MT --region $REGION
done
sleep 60
aws efs delete-file-system --file-system-id $EFS_ID --region $REGION
aws ec2 delete-security-group --group-id $EFS_SG --region $REGION
```

If `delete-file-system` says mount targets still exist, wait another minute and retry. If `delete-security-group`
says it's in use, the mount targets' network interfaces are still going away: retry shortly. You can leave the EFS
driver add-on installed.

---

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Security group doesn't allow TCP 2049 | Pods stuck `ContainerCreating`; events: `mount.nfs4: Connection timed out` | Allow NFS from the node subnets / VPC CIDR |
| No mount target in a zone | Pods in that zone can't mount | One mount target per zone where nodes run |
| EFS driver installed without its IAM role | PVC `Pending`: `failed to provision volume … AccessDenied` | Pod Identity association for `efs-csi-controller-sa` |
| Putting a database on EFS | Slow queries; some databases warn about NFS locking | Databases on EBS (page 03); EFS for shared files |
| Expecting the PVC size to limit usage | Usage grows past "5Gi" | EFS ignores it. Watch the file system's size in CloudWatch. |
| Deleting the cluster before the file system | EFS keeps billing; its SG blocks VPC deletion | Run the clean-up, in order |

---

## Quick recap

- EBS is **block** storage: one node, one zone, `ReadWriteOnce`.
- EFS is a **regional network file system**: many nodes, every zone, `ReadWriteMany`, elastic size.
- EKS needs: the **EFS CSI driver** (with an IAM role), a **file system**, **mount targets** per zone, and **NFS
  (2049)** allowed in a security group.
- `provisioningMode: efs-ap` turns each PVC into an **access point**: its own directory and POSIX user.
- Use EFS for **shared files** (uploads, content), EBS for **databases**.

**Next problem:** the data now survives crashes, Pod deletion and node failures. It does **not** survive **us**: a
migration that drops the wrong column, or a `DELETE FROM orders` without a `WHERE`, is written faithfully to the
disk. A durable disk is not a **backup**. →
[05 · Volume Snapshots](05-volume-snapshots.md)

---

## 📚 Official documentation

| Reference | What it adds |
|---|---|
| [Use elastic file system storage with Amazon EFS (EKS)](https://docs.aws.amazon.com/eks/latest/userguide/efs-csi.html) | Installing the EFS CSI driver and its IAM permissions |
| [Amazon EFS: how it works](https://docs.aws.amazon.com/efs/latest/ug/how-it-works.html) | File systems, mount targets and availability |
| [Amazon EFS access points](https://docs.aws.amazon.com/efs/latest/ug/efs-access-points.html) | What an access point enforces |
| [Persistent Volumes: access modes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes) | RWO, ROX, RWX and RWOP explained |

*Links verified 2026-12-12.*

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[03 StatefulSets on EKS](03-statefulsets-on-eks.md)** | [Module 4](README.md) · [🏠 Reference home](../README.md) | **[05 Volume Snapshots](05-volume-snapshots.md)** ▶ |
