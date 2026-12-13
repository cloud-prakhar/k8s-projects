# 06 · Operating Stateful Apps

[⬅ Module 4](README.md) · Page 6 of 6 · [🏠 Reference home](../README.md)

[01 Volumes](01-volumes-and-ephemeral-storage.md) › [02 PV, PVC & StorageClasses](02-persistent-volumes-and-storageclasses.md) › [03 StatefulSets on EKS](03-statefulsets-on-eks.md) › [04 Shared Storage (EFS)](04-shared-storage-with-efs.md) › [05 Volume Snapshots](05-volume-snapshots.md) › **06 Operating Stateful Apps**

---

## The problem: "day 2" is where stateful apps get hard

Getting PostgreSQL running was day 1. Keeping it healthy is every day after:

| Day-2 event | What happens if you haven't planned for it |
|---|---|
| The disk is 90% full | At 100% PostgreSQL stops accepting writes. The Bookstore stops taking orders. |
| Someone runs `kubectl delete pvc data-postgres-0` (or deletes the namespace) | With `reclaimPolicy: Delete`, the EBS volume is **gone** within seconds |
| A node is drained for an upgrade | PostgreSQL is killed; if it doesn't get time to shut down cleanly, start-up needs crash recovery |
| The only replica's node is drained | The database is **down** until the Pod restarts somewhere (in the same zone) |
| The database needs Multi-AZ failover, point-in-time recovery, patching | You are now running a database service, not just an app |

This page covers the four habits that make stateful apps boring (in a good way): **resize**, **retain**, **shut down
cleanly**, and **choose where data lives**.

---

## The idea in one picture

```mermaid
flowchart TB
    subgraph OPS["Day-2 controls for StatefulSet/postgres"]
        direction LR
        R["📈 Resize<br/>edit PVC 5Gi → 10Gi<br/>EBS grows online"]:::storage
        RT["🛡️ Retain<br/>PV reclaimPolicy: Retain<br/>deleting the PVC keeps the disk"]:::storage
        SD["🛑 Clean shutdown<br/>SIGINT → fast shutdown<br/>terminationGracePeriodSeconds: 60"]:::pod
        PDB["🚧 PodDisruptionBudget<br/>a drain waits for a human"]:::workload
    end
    Q{"Should this data<br/>live in the cluster?"}:::problem
    IN["In-cluster StatefulSet<br/>+ operator · you run it"]:::workload
    RDS["☁️ Amazon RDS / Aurora<br/>AWS runs Multi-AZ, backups, patching"]:::external

    OPS --> Q
    Q -->|"cache, queue, dev/test,<br/>team has DB expertise"| IN
    Q -->|"business-critical<br/>relational data"| RDS

    classDef external fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0c4a6e
    classDef workload fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12
    classDef pod      fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    classDef storage  fill:#e0e7ff,stroke:#4f46e5,stroke-width:2px,color:#312e81
    classDef problem  fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
```

---

## How it works

### 1 · Resizing a volume

If the StorageClass has `allowVolumeExpansion: true` (our `gp3` does), you grow a volume by **editing the PVC**:

1. You raise `spec.resources.requests.storage` on the PVC.
2. The EBS CSI controller calls `ec2:ModifyVolume`: the EBS volume grows **while attached**.
3. The EBS CSI node agent grows the **filesystem** (`resize2fs`/`xfs_growfs`) on the running node.
4. The PVC's `status.capacity` shows the new size. No restart needed.

| Rule | Why |
|---|---|
| You can **only grow**, never shrink | Neither EBS nor the filesystem can shrink safely |
| One modification per EBS volume every **6 hours** | An AWS EBS limit; plan increments generously |
| Edit the **PVC**, not the StatefulSet's `volumeClaimTemplates` | Templates are immutable after creation; they only affect *new* PVCs |

### 2 · Retaining a volume

The **reclaim policy** lives on the **PV**, copied from the StorageClass when the PV was created. You can change it
on an existing PV at any time:

| PV policy | `kubectl delete pvc …` → | To get the data back |
|---|---|---|
| `Delete` | PV and EBS volume deleted | Restore from a snapshot (page 05), if you have one |
| `Retain` | PV goes `Released`; EBS volume **kept** | Clear the PV's old `claimRef`, then create a PVC with `volumeName:` pointing at it |

> 🏭 **Production:** use a separate StorageClass (e.g. `gp3-retain` with `reclaimPolicy: Retain`) for databases,
> *and* StatefulSet `persistentVolumeClaimRetentionPolicy: Retain`, *and* snapshots. Three independent safety nets.

### 3 · Shutting down cleanly

When a Pod is deleted (or its node drained), the kubelet:

1. Removes it from Service endpoints (no new connections).
2. Sends the container's **stop signal**. The official `postgres` image sets `STOPSIGNAL SIGINT`, which PostgreSQL
   treats as **fast shutdown**: abort open transactions, write a final checkpoint, exit.
3. Waits up to **`terminationGracePeriodSeconds`** (default 30).
4. Sends **SIGKILL** if the process is still running. For a database that means crash recovery on next start.

| Setting | Recommendation for databases |
|---|---|
| `terminationGracePeriodSeconds` | Comfortably longer than a shutdown checkpoint takes: `60`–`120` |
| `readinessProbe` (`pg_isready`) | Keeps the Pod out of the Service until it really accepts queries |
| `startupProbe` | Give crash recovery time before a `livenessProbe` starts killing the Pod |
| `livenessProbe` | Be careful: a liveness probe that fails during a long query **kills the database**. Many teams use none, or a very generous one. |

### 4 · PodDisruptionBudget: stop routine operations from taking the database down

A **PodDisruptionBudget (PDB)** limits how many Pods of a group may be **voluntarily** evicted at once (by `kubectl
drain`, node upgrades, node autoscalers). With **one** replica, `maxUnavailable: 0` means: *no drain may evict
it*. The drain waits, and a human decides when the database goes down. *(PDBs are covered in depth in Module 5,
page 06.)*

### 5 · In the cluster, or Amazon RDS?

| Question | StatefulSet in EKS | Amazon RDS / Aurora |
|---|---|---|
| Who handles failover across zones? | You (an operator like CloudNativePG, and testing) | AWS: **Multi-AZ** standby with automatic failover |
| Backups and point-in-time recovery | You (snapshots, WAL archiving, tooling) | Built in: automated backups, PITR to any second in the retention window |
| Minor-version patching | You | AWS, in a maintenance window |
| Cost | Only nodes + EBS | Higher per GB / per vCPU |
| Portability, local dev parity, full control | ✅ | Tied to AWS |
| Best for | Caches, queues, search, dev/test, teams with deep DB skills | **Business-critical relational data** |

From Kubernetes, an RDS database looks like any external hostname. A neat pattern is an `ExternalName` Service, so
apps keep using a cluster name:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: orders-db
  namespace: bookstore
spec:
  type: ExternalName
  externalName: bookstore.abcdefgh1234.us-east-1.rds.amazonaws.com   # your RDS endpoint
```

Apps connect to `orders-db:5432`; moving between in-cluster and RDS changes one object, not every app. Credentials
come from a Secret (Module 2), or IAM database authentication with Pod Identity (Module 3, page 04).

---

## Try it

> 🧪 **Try it:** You need `StatefulSet/postgres` with the `orders` table from [page 03](03-statefulsets-on-eks.md#try-it)
> (steps 1–2).

**1. Grow the database disk online:**

```bash
kubectl exec -n bookstore postgres-0 -- df -h /var/lib/postgresql/data
kubectl patch pvc data-postgres-0 -n bookstore -p '{"spec":{"resources":{"requests":{"storage":"10Gi"}}}}'
kubectl get pvc data-postgres-0 -n bookstore -w
```

Expected: about a minute later `CAPACITY` changes from `5Gi` to `10Gi` (press `Ctrl+C`). Then:

```bash
kubectl describe pvc data-postgres-0 -n bookstore | grep -iE "resiz|Normal" | tail -4
kubectl exec -n bookstore postgres-0 -- df -h /var/lib/postgresql/data
kubectl get pod postgres-0 -n bookstore        # RESTARTS still 0
```

Expected: events like `External resizer is resizing volume` and `FileSystemResizeSuccessful`, `df` shows ≈ `9.7G`,
and the Pod never restarted.

**2. Try to shrink it:**

```bash
kubectl patch pvc data-postgres-0 -n bookstore -p '{"spec":{"resources":{"requests":{"storage":"5Gi"}}}}'
```

Expected: `Forbidden: field can not be less than status.capacity`. Volumes only grow.

**3. Watch a clean shutdown.** In a second terminal: `kubectl logs -f postgres-0 -n bookstore --tail=0`. Then:

```bash
kubectl delete pod postgres-0 -n bookstore
```

Expected in the log terminal:

```
LOG:  received fast shutdown request
LOG:  aborting any active transactions
LOG:  shutting down
LOG:  checkpoint starting: shutdown immediate
LOG:  checkpoint complete: wrote 47 buffers (0.3%); …
LOG:  database system is shut down
```

That's SIGINT → fast shutdown, finished well inside the 60-second grace period. No crash recovery on the next start.

**4. Protect the disk: switch the PV to `Retain`, then "accidentally" delete the claim.**

```bash
kubectl wait --for=condition=Ready pod/postgres-0 -n bookstore --timeout=180s
PV=$(kubectl get pvc data-postgres-0 -n bookstore -o jsonpath='{.spec.volumeName}')
kubectl patch pv $PV -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
kubectl get pv $PV

kubectl scale statefulset postgres -n bookstore --replicas=0
kubectl wait --for=delete pod/postgres-0 -n bookstore --timeout=120s
kubectl delete pvc data-postgres-0 -n bookstore          # "oops"
kubectl get pv $PV
```

Expected: `RECLAIM POLICY Retain`, and after the delete the PV is **`Released`**, still pointing at the old claim. The
EBS volume still exists (`aws ec2 describe-volumes --volume-ids $(kubectl get pv $PV -o
jsonpath='{.spec.csi.volumeHandle}') --region $REGION`).

**5. Recover it: free the PV, and claim it again by name.**

```bash
kubectl patch pv $PV --type json -p '[{"op":"remove","path":"/spec/claimRef"}]'
kubectl get pv $PV                                        # STATUS Available
kubectl apply -n bookstore -f - <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-postgres-0
spec:
  storageClassName: gp3
  volumeName: $PV                # bind to THIS existing PV, don't create a new one
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 5Gi               # must be ≤ the PV's size (10Gi after step 1, 5Gi if you skipped it)
EOF
kubectl get pvc data-postgres-0 -n bookstore
kubectl scale statefulset postgres -n bookstore --replicas=1
kubectl wait --for=condition=Ready pod/postgres-0 -n bookstore --timeout=180s
kubectl exec -n bookstore postgres-0 -- psql -U bookstore -d bookstore -tAc "SELECT count(*) FROM orders;"
```

Expected: PV `Available` → PVC `Bound` to the same PV → `2`. Every order survived a deleted claim.

**6. Add a PodDisruptionBudget and try to drain the node:**

```bash
kubectl apply -n bookstore -f - <<'EOF'
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: postgres
spec:
  maxUnavailable: 0              # with 1 replica: no voluntary eviction allowed
  selector:
    matchLabels: {app: postgres}
EOF
NODE=$(kubectl get pod postgres-0 -n bookstore -o jsonpath='{.spec.nodeName}')
kubectl drain $NODE --ignore-daemonsets --delete-emptydir-data --timeout=30s
kubectl uncordon $NODE
```

Expected: the drain evicts other Pods, then repeats `error when evicting pods/"postgres-0" -n "bookstore" (will retry
after 5s): Cannot evict pod as it would violate the pod's disruption budget.` and gives up after 30 s. The database
stayed up. `uncordon` makes the node schedulable again.

> **Note:** With one replica, a PDB of `maxUnavailable: 0` blocks **node upgrades** too. That's intentional: someone
> must schedule the database's downtime (or run a replicated database, where `maxUnavailable: 1` is enough).

**🧹 Module 4 clean-up:**

```bash
kubectl delete namespace bookstore
kubectl get pv                                  # the Retain PV from step 4 is still here, Released
PV_LEFT=$(kubectl get pv -o jsonpath='{range .items[?(@.spec.persistentVolumeReclaimPolicy=="Retain")]}{.metadata.name}{" "}{.spec.csi.volumeHandle}{"\n"}{end}')
echo "$PV_LEFT"
echo "$PV_LEFT" | while read P V; do [ -n "$P" ] && kubectl delete pv $P && aws ec2 delete-volume --volume-id $V --region $REGION; done
aws ec2 describe-volumes --region $REGION --filters Name=tag:kubernetes.io/created-for/pvc/namespace,Values=bookstore \
  --query 'Volumes[].[VolumeId,State]' --output text
```

Expected: the last command prints nothing: no Bookstore EBS volumes left. Optionally delete the `gp3` StorageClass
(`kubectl delete storageclass gp3`); Module 5 doesn't need it.

---

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Resizing a PVC whose class lacks `allowVolumeExpansion` | `only dynamically provisioned pvc can be resized and the storageclass that provisions the pvc must support resize` | Set `allowVolumeExpansion: true` on the class (it applies to existing PVCs too) |
| Resizing again within 6 hours | Events: `VolumeModificationRateExceeded` | Wait; size up in bigger steps |
| Editing `volumeClaimTemplates` to resize | `Forbidden: updates to statefulset spec…` | Patch each PVC |
| `Delete` policy on a production database | One mistaken command = data loss | `Retain` on the PV/class + snapshots |
| Forgetting `Retain` PVs after clean-up | EBS volumes keep billing, invisible to `kubectl get pvc` | `kubectl get pv`; delete PV and EBS volume by hand |
| `terminationGracePeriodSeconds` too short | `database system was not properly shut down; automatic recovery in progress` on every restart | 60–120 s for databases |
| Aggressive liveness probe on a database | Restarts during heavy load, making things worse | Generous probe or none; use a startupProbe |
| Treating "in-cluster" as free | Hidden cost: your team becomes the DBA | For critical relational data, compare with RDS |

---

## Quick recap

- **Resize** by editing the PVC; EBS and the filesystem grow **online**. Only grow, at most once per 6 hours.
- **Retain** keeps the disk when the claim is deleted; recover by clearing `claimRef` and binding with `volumeName`.
- Give databases a **clean shutdown**: the right stop signal and a generous `terminationGracePeriodSeconds`.
- A **PodDisruptionBudget** stops drains and upgrades from evicting a single-replica database unplanned.
- Probes: **readiness** yes, **startup** for recovery, **liveness** with great care.
- For business-critical relational data on AWS, weigh **RDS/Aurora**; an `ExternalName` Service hides the choice.

**🎉 Module 4 complete.** The Bookstore's data now survives container crashes, Pod deletion, node failure, human
mistakes and day-2 operations, on block storage, shared file storage and snapshots.

**Next problem:** Black Friday. Traffic triples for six hours, then drops to almost nothing overnight. A fixed
`replicas: 2` is either too few (slow, failing checkout) or too many (paying for idle Pods and nodes all night). The
Bookstore needs to **grow and shrink by itself**, Pods *and* nodes, without dropping a single request. →
[Module 5 · Scale Workloads Smartly](../05-scale-workloads-smartly/README.md)

---

## 📚 Official documentation

| Reference | What it adds |
|---|---|
| [Persistent Volumes: expanding claims](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#expanding-persistent-volumes-claims) | Online expansion rules |
| [Change the Reclaim Policy of a PersistentVolume](https://kubernetes.io/docs/tasks/administer-cluster/change-pv-reclaim-policy/) | The official `Retain` procedure |
| [Pod Lifecycle: termination of Pods](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination) | Grace periods, signals and the shutdown sequence |
| [Specifying a Disruption Budget for your Application](https://kubernetes.io/docs/tasks/run-application/configure-pdb/) | Writing and testing PDBs |
| [Amazon EBS: modify a volume](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-modify-volume.html) | Online resize and the modification limits |
| [Amazon RDS Multi-AZ deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html) | How RDS handles failover across zones |

*Links verified 2026-12-12.*

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[05 Volume Snapshots](05-volume-snapshots.md)** | [Module 4](README.md) · [🏠 Reference home](../README.md) | **[Module 5 · 01 Requests & Limits](../05-scale-workloads-smartly/01-requests-limits-and-qos.md)** ▶ |
