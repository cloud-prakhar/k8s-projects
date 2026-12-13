# 01 · Volumes & Ephemeral Storage

[⬅ Module 4](README.md) · Page 1 of 6 · [🏠 Reference home](../README.md)

**01 Volumes** › [02 PV, PVC & StorageClasses](02-persistent-volumes-and-storageclasses.md) › [03 StatefulSets on EKS](03-statefulsets-on-eks.md) › [04 Shared Storage (EFS)](04-shared-storage-with-efs.md) › [05 Volume Snapshots](05-volume-snapshots.md) › [06 Operating Stateful Apps](06-operating-stateful-apps.md)

---

## The problem: a restarted container forgets everything

A container's filesystem is the image's read-only layers plus one thin **writable layer** on top. That writable layer
belongs to **that one container instance**:

| Event | The writable layer… |
|---|---|
| The process crashes and the kubelet restarts the container | is **thrown away**. The new container starts from the clean image. |
| The Pod is deleted or rescheduled to another node | is gone too, obviously |
| Two containers in the same Pod want to share a file | can't: each container has its **own** writable layer |

So a Bookstore container that writes an order to `/orders.txt` loses it on its first crash. Before we even talk about
databases, we need to know **where files can live, and for how long**.

---

## The idea in one picture

```mermaid
flowchart LR
    subgraph NODE["EC2 node"]
        subgraph POD["Pod/notes"]
            subgraph C1["container app (restart #1)"]
                L1["writable layer<br/>/container-layer.txt<br/>❌ lost on restart"]:::problem
            end
            C2["container reader"]:::pod
            ED[("emptyDir 'scratch'<br/>/scratch/boots.txt<br/>✅ survives container restart<br/>❌ deleted with the Pod")]:::storage
        end
        DISK[("node's root EBS volume<br/>(where emptyDir really lives)")]:::control
    end
    PVC[("PersistentVolumeClaim<br/>✅ survives Pod deletion<br/>(page 02)")]:::storage

    C1 --- ED
    C2 -.->|"read-only mount"| ED
    ED -.-> DISK
    POD -.->|"next page"| PVC

    classDef pod      fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    classDef storage  fill:#e0e7ff,stroke:#4f46e5,stroke-width:2px,color:#312e81
    classDef control  fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a
    classDef problem  fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
```

A **volume** is a directory that Kubernetes mounts into one or more containers of a Pod. Its **lifetime** depends on
its **type**, and is never shorter than the Pod's.

---

## How it works

### Two halves of every volume

```yaml
spec:
  volumes:                 # 1 · DECLARE the volume once, at Pod level: name + type
    - name: scratch
      emptyDir: {}
  containers:
    - name: app
      volumeMounts:        # 2 · MOUNT it into each container that needs it
        - name: scratch    #     must match the volume's name
          mountPath: /scratch
```

### Volume types and how long they live

| Type | Data comes from | Lives as long as | Typical use |
|---|---|---|---|
| Container writable layer *(not a volume)* | — | **One container instance** | Nothing you care about |
| `emptyDir` | An empty directory on the node's disk (or RAM) | **The Pod** | Scratch space, caches, sharing files between containers in a Pod |
| `emptyDir: {medium: Memory}` | RAM (tmpfs) | The Pod | Fast scratch; counts against the container's **memory** limit |
| `configMap` / `secret` / `projected` | API objects | The Pod (content follows the object) | Config files, credentials (Module 2) |
| `hostPath` | A path on the **node** | The node | ⚠️ System agents only. Ties the Pod to one node, and a container can read the host. Blocked by Pod Security `baseline`. |
| `persistentVolumeClaim` | A real disk: **EBS**, **EFS**… | **Independent of any Pod** | Databases, uploads, anything that must survive (pages 02–04) |
| Generic ephemeral volume (`ephemeral:`) | A PVC created and deleted **with the Pod** | The Pod | Big scratch space on a real disk, without filling the node |

### Where `emptyDir` really lives on EKS

`emptyDir` is a folder under `/var/lib/kubelet/pods/<pod-uid>/volumes/` on the **node's root EBS volume** (20 GiB in
our lab). Every Pod's `emptyDir`, container writable layers, image cache and container logs **share** that disk.

| Setting | Effect |
|---|---|
| `emptyDir: {sizeLimit: 100Mi}` | If the Pod writes more, the kubelet **evicts** the Pod. `df` inside the container still shows the whole node disk; the limit is enforced by the kubelet, not the filesystem. |
| `resources.requests["ephemeral-storage"]` | The scheduler only places the Pod on a node with that much local disk free |
| `resources.limits["ephemeral-storage"]` | Writable layer + logs + `emptyDir` above this → Pod **evicted** |

> ⚠️ **Warning:** When the node's disk fills up, the kubelet starts **evicting Pods** (`The node was low on resource:
> ephemeral-storage`), not just the one that filled it. One Pod writing huge logs to its writable layer can take
> others down with it. Set `sizeLimit` and ephemeral-storage limits.

---

## Try it

> 🧪 **Try it:** Watch a file in the writable layer vanish on restart while the same file in an `emptyDir` survives,
> and see a second container read it. Do the [Before you start](README.md#before-you-start) block first.

**1. Create a Pod with two containers sharing an `emptyDir`:**

```bash
kubectl apply -n bookstore -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: notes
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c"]
      args:
        - |
          trap 'exit 1' TERM                                   # exit (= "crash") when told to stop
          echo "boot at $(date +%T)" >> /container-layer.txt   # writable layer
          echo "boot at $(date +%T)" >> /scratch/boots.txt     # emptyDir volume
          while true; do sleep 1; done
      volumeMounts:
        - name: scratch
          mountPath: /scratch
    - name: reader                    # a second container, same Pod
      image: busybox:1.36
      command: ["sh", "-c", "while true; do sleep 3600; done"]
      volumeMounts:
        - name: scratch
          mountPath: /from-app        # same volume, different path
          readOnly: true
  volumes:
    - name: scratch
      emptyDir:
        sizeLimit: 100Mi
EOF
kubectl wait -n bookstore --for=condition=Ready pod/notes --timeout=90s
kubectl exec -n bookstore notes -c app    -- cat /container-layer.txt /scratch/boots.txt
kubectl exec -n bookstore notes -c reader -- cat /from-app/boots.txt
```

Expected: `boot at 06:54:55` three times: once from the writable layer, once from the `emptyDir`, and once from the
**other container**, which sees the same file at a different path.

**2. "Crash" the app container:**

```bash
kubectl exec -n bookstore notes -c app -- kill 1
sleep 6
kubectl get pod notes -n bookstore
kubectl exec -n bookstore notes -c app -- cat /container-layer.txt
echo ---
kubectl exec -n bookstore notes -c app -- cat /scratch/boots.txt
```

Expected:

```
NAME    READY   STATUS    RESTARTS     AGE
notes   2/2     Running   1 (6s ago)   8s
boot at 06:54:57
---
boot at 06:54:55
boot at 06:54:57
```

The writable layer has only the **new** boot: the first one is gone. The `emptyDir` has **both**: it belongs to the
Pod, not the container.

**3. See where the volume lives and how big it "looks":**

```bash
kubectl exec -n bookstore notes -c app -- df -h /scratch
kubectl get pod notes -n bookstore -o jsonpath='{.spec.nodeName}{"\n"}'
```

Expected: the filesystem is the **node's** disk (≈20 GiB on our lab nodes), not 100 MiB. The `sizeLimit` is watched by
the kubelet, which evicts the Pod if it's exceeded.

**4. Now delete the Pod and recreate it:**

```bash
kubectl delete pod notes -n bookstore
# re-run the apply from step 1, then:
kubectl exec -n bookstore notes -c app -- cat /scratch/boots.txt
```

Expected: **one** boot line. The `emptyDir` was deleted with the old Pod. Nothing survives Pod deletion yet.

**5. Clean up:**

```bash
kubectl delete pod notes -n bookstore
```

---

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Writing important files outside any volume | Data gone after a crash (`RESTARTS` > 0) | Mount a volume at that path |
| Using `emptyDir` for a database | Data gone when the Pod is deleted or rescheduled | Use a PersistentVolumeClaim (page 02) |
| `volumeMounts.name` doesn't match any `volumes.name` | Pod rejected: `volumeMounts[0].name: Not found` | Names must match exactly |
| `hostPath` "to make data survive" | Data stuck on one node; Pod on another node sees nothing; security risk | Never for apps. Use a PVC. |
| No `sizeLimit` / ephemeral-storage limit | Node disk fills, kubelet evicts many Pods | Set both on anything that writes a lot |
| `emptyDir: {medium: Memory}` for big files | Container `OOMKilled` | tmpfs counts as memory: size the limit, or use disk |

---

## Quick recap

- A container's **writable layer** dies with the **container**: a restart wipes it.
- A **volume** is declared once at Pod level and **mounted** into containers.
- `emptyDir` lives as long as the **Pod**: survives container restarts, shareable between containers, deleted with
  the Pod.
- On EKS, `emptyDir` sits on the **node's root EBS volume**, shared with logs and images. Limit it.
- `hostPath` is for system agents, not apps.
- To survive **Pod deletion**, data needs a **PersistentVolumeClaim**.

**Next problem:** PostgreSQL can't use `emptyDir`: deleting or rescheduling its Pod would delete every order. We need
a disk whose life is **independent of any Pod**, created on demand in AWS, that follows the Pod when it's replaced.
→ [02 · PersistentVolumes, Claims & StorageClasses](02-persistent-volumes-and-storageclasses.md)

---

## 📚 Official documentation

| Reference | What it adds |
|---|---|
| [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/) | Every volume type and its options |
| [Ephemeral Volumes](https://kubernetes.io/docs/concepts/storage/ephemeral-volumes/) | `emptyDir`, generic ephemeral volumes and CSI ephemeral volumes |
| [Resource Management for Pods and Containers: local ephemeral storage](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/#local-ephemeral-storage) | Ephemeral-storage requests, limits and eviction |
| [Configure a Pod to Use a Volume for Storage](https://kubernetes.io/docs/tasks/configure-pod-container/configure-volume-storage/) | The official `emptyDir` walkthrough |

*Links verified 2026-12-12.*

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[Module 3 · 06 Pod Security](../03-secure-and-expose-apps/06-pod-security.md)** | [Module 4](README.md) · [🏠 Reference home](../README.md) | **[02 PV, PVC & StorageClasses](02-persistent-volumes-and-storageclasses.md)** ▶ |
