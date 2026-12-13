# 01 · Requests, Limits & QoS

[⬅ Module 5](README.md) · Page 1 of 6 · [🏠 Reference home](../README.md)

**01 Requests & Limits** › [02 HPA](02-horizontal-pod-autoscaler.md) › [03 VPA](03-vertical-pod-autoscaler.md) › [04 KEDA](04-event-driven-scaling-with-keda.md) › [05 Node Autoscaling](05-node-autoscaling.md) › [06 Scale Safely](06-scale-safely.md)

---

## The problem: Kubernetes doesn't know how big your Pods are

Until now our Pods never said how much CPU or memory they need. That causes trouble everywhere:

| Without sizes… | What goes wrong |
|---|---|
| The scheduler places Pods by count, not by size | 15 busy Pods land on one node while another idles; the busy node slows to a crawl |
| A memory leak has no ceiling | One Pod eats the node's RAM; the kernel or kubelet starts killing **other** Pods |
| An autoscaler wants "CPU at 50%" | 50% **of what**? Without a request there's no denominator: the HPA shows `<unknown>` |
| A node autoscaler wants to know "does this Pod fit?" | It can't decide whether to add a node |

Everything in this module starts with telling Kubernetes how big each container is: **requests** and **limits**.

---

## The idea in one picture

```mermaid
flowchart LR
    subgraph NODE["EC2 t3.medium · allocatable ≈ 1930m CPU · ≈ 3.3 GiB RAM"]
        direction TB
        P1["Pod storefront<br/>request 50m / 32Mi<br/>limit 200m / 64Mi"]:::pod
        P2["Pod postgres<br/>request 100m / 256Mi<br/>limit — / 512Mi"]:::pod
        FREE["Unrequested capacity<br/>(the scheduler can still place Pods here)"]:::network
    end
    SCHED["Scheduler<br/>uses REQUESTS:<br/>does it fit?"]:::control
    KUBELET["kubelet + Linux cgroups<br/>enforce LIMITS:<br/>CPU → throttle · memory → OOMKill"]:::control
    BIG["Pod asking 3 CPU<br/>❌ Pending: Insufficient cpu"]:::problem

    SCHED -->|"sum of requests ≤ allocatable"| NODE
    SCHED -.-> BIG
    KUBELET -.-> P1 & P2

    classDef network  fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef pod      fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    classDef control  fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a
    classDef problem  fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
```

**Requests** are a **reservation** used for **placement**. **Limits** are a **ceiling** enforced **at runtime**.

---

## How it works

### Units

| Resource | Unit | Examples |
|---|---|---|
| CPU | cores, or **millicores** (`m`) | `1` = one vCPU · `500m` = half · `50m` = 5% of one vCPU |
| Memory | bytes with binary suffixes | `64Mi` = 64 × 1024² bytes · `1Gi`. ⚠️ `64M` is decimal and `64m` would mean 0.064 bytes. |

### Request vs limit

| | **Request** | **Limit** |
|---|---|---|
| Used by | **Scheduler** (placement), HPA (utilization %), node autoscalers | **kubelet / Linux cgroups** at runtime |
| Meaning | "Reserve at least this much for me" | "Never let me use more than this" |
| CPU over the value | Fine: Pods may use spare CPU above their request | **Throttled**: the process is slowed down, never killed |
| Memory over the value | Fine, while the node has spare memory (but first in line for eviction) | **OOMKilled**: the kernel kills the process (exit code 137) |
| If you set only a limit | Request is set **equal** to the limit | |

> 💡 **Mental model:** a request is a **restaurant reservation**: your table is guaranteed, and the restaurant can't
> overbook it. A limit is the **fire-code capacity**: CPU over capacity means waiting at the door (throttling); memory
> over capacity means being thrown out (OOMKill).

### Quality of Service (QoS) classes

Kubernetes labels every Pod with a QoS class, computed from its requests and limits. When a node runs out of memory,
the kubelet **evicts** Pods in this order:

| QoS class | Rule | Evicted |
|---|---|---|
| **BestEffort** | No requests or limits on any container | **First** |
| **Burstable** | At least one request or limit, but not Guaranteed | Next: those using most above their request first |
| **Guaranteed** | Every container has CPU **and** memory requests **equal** to limits | **Last** |

### What a t3.medium really offers

A node's **capacity** minus what's reserved for the OS, kubelet and container runtime is its **allocatable**. That's
the number the scheduler uses. On EKS also remember the **Pod count limit**: with the VPC CNI, a `t3.medium` can run
at most **17 Pods** (based on its network interfaces and IPs), however small they are.

```bash
kubectl describe node <node-name> | grep -A6 -E "^Allocatable|^Allocated resources"
```

### Recommended starting point

| Resource | Request | Limit |
|---|---|---|
| CPU | What the app uses under **normal** load (page 03 measures it) | Often **none**, so the app may burst into idle CPU. Set one if noisy neighbours are a concern. |
| Memory | What the app uses under normal load | **Always**, usually = request or a bit above. Memory can't be throttled, only killed. |

### LimitRange: defaults for a namespace

A **LimitRange** fills in requests/limits for containers that don't set them, so nobody lands in BestEffort by accident:

```yaml
# limitrange.yaml
# WHY: give every container in "shop" sensible defaults, so the scheduler and the
#      HPA always have numbers to work with.
apiVersion: v1
kind: LimitRange
metadata:
  name: defaults
  namespace: shop
spec:
  limits:
    - type: Container
      defaultRequest: {cpu: 50m, memory: 64Mi}   # used when a container sets no request
      default:        {memory: 128Mi}            # used when a container sets no limit
      max:            {cpu: "1", memory: 1Gi}    # anything bigger is rejected
```

---

## Try it

> 🧪 **Try it:** Do the [Before you start](README.md#before-you-start) block first.

**1. Look at node capacity and what's already reserved:**

```bash
kubectl top nodes
NODE=$(kubectl get nodes -o jsonpath='{.items[0].metadata.name}')
kubectl describe node $NODE | grep -A6 -E "^Allocatable|^Allocated resources"
```

Expected: `cpu: 1930m` and `pods: 17` under Allocatable, and `Allocated resources` showing the requests of system
Pods already there (CoreDNS, aws-node, kube-proxy…).

**2. A Pod that's too big to fit anywhere:**

```bash
kubectl apply -n shop -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata: {name: too-big}
spec:
  containers:
    - name: big
      image: busybox:1.36
      command: ["sleep", "3600"]
      resources:
        requests: {cpu: "3"}          # more than any t3.medium (2 vCPU) can offer
EOF
sleep 5; kubectl get pod too-big -n shop
kubectl describe pod too-big -n shop | grep -A1 FailedScheduling
```

Expected: `Pending` and `0/3 nodes are available: 3 Insufficient cpu. preemption: …`. The scheduler did the maths.
On a busy node you may also see `1 Too many pods`: a t3.medium allows only **17 Pods** (the `pods:` line from step 1),
because the VPC CNI gives every Pod a real VPC IP and the instance has a limited number of them. Add-ons count too.
(Page 05's node autoscaler can't help either: no instance in the node group is big enough.)

**3. A memory leak meets a memory limit:**

```bash
kubectl apply -n shop -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata: {name: memory-hog}
spec:
  restartPolicy: Never
  containers:
    - name: hog
      image: busybox:1.36
      command: ["sh", "-c", "echo eating memory; tail /dev/zero"]   # tail buffers forever: memory keeps growing
      resources:
        requests: {cpu: 50m, memory: 32Mi}
        limits: {memory: 64Mi}
EOF
sleep 20; kubectl get pod memory-hog -n shop
kubectl get pod memory-hog -n shop \
  -o jsonpath='{.status.containerStatuses[0].state.terminated.reason} exit={.status.containerStatuses[0].state.terminated.exitCode}{"\n"}'
```

Expected: `STATUS OOMKilled` and `OOMKilled exit=137` (128 + signal 9). Only this Pod died; its neighbours never
noticed.

**4. A CPU hog meets a CPU limit:**

```bash
kubectl apply -n shop -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata: {name: cpu-burner}
spec:
  containers:
    - name: burn
      image: busybox:1.36
      command: ["sh", "-c", "while true; do :; done"]               # an endless busy loop
      resources:
        requests: {cpu: 100m, memory: 16Mi}
        limits:   {cpu: 200m, memory: 32Mi}
EOF
sleep 60; kubectl top pod cpu-burner -n shop
```

Expected: `CPU(cores) 200m`. The loop wants a whole core; the limit **throttles** it to 0.2 cores. It's slow, not
dead: `RESTARTS 0`.

**5. See the QoS classes:**

```bash
kubectl apply -n shop -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata: {name: guaranteed}
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sleep", "3600"]
      resources:
        requests: {cpu: 50m, memory: 32Mi}
        limits:   {cpu: 50m, memory: 32Mi}    # equal to requests → Guaranteed
---
apiVersion: v1
kind: Pod
metadata: {name: besteffort}
spec:
  containers:
    - {name: app, image: busybox:1.36, command: ["sleep", "3600"]}   # nothing set → BestEffort
EOF
for p in guaranteed cpu-burner besteffort; do
  echo "$p → $(kubectl get pod $p -n shop -o jsonpath='{.status.qosClass}')"
done
```

Expected: `guaranteed → Guaranteed`, `cpu-burner → Burstable`, `besteffort → BestEffort`. Under memory pressure the
kubelet would evict them in the reverse order.

**6. Add namespace defaults, then the real app:**

```bash
kubectl delete pod too-big memory-hog cpu-burner guaranteed besteffort -n shop
kubectl apply -n shop -f - <<'EOF'
apiVersion: v1
kind: LimitRange
metadata: {name: defaults}
spec:
  limits:
    - type: Container
      defaultRequest: {cpu: 50m, memory: 64Mi}
      default: {memory: 128Mi}
      max: {cpu: "1", memory: 1Gi}
EOF
kubectl run defaulted -n shop --image=busybox:1.36 --restart=Never -- sleep 3600
kubectl get pod defaulted -n shop -o jsonpath='{.spec.containers[0].resources}{"\n"}'
kubectl delete pod defaulted -n shop
```

Expected: `{"limits":{"cpu":"1","memory":"128Mi"},"requests":{"cpu":"50m","memory":"64Mi"}}`, all filled in by the
LimitRange.

> **Note:** We never wrote a default **CPU limit**, yet the Pod got `cpu: "1"`. When a LimitRange has a `max` and no
> `default` for a resource, Kubernetes uses the **`max` as the default limit** (tested 2026-12-12). To leave CPU
> unlimited by default, drop `cpu` from `max`.

**7. Deploy `storefront`, the app the rest of the module scales:**

```bash
kubectl apply -n shop -f - <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: storefront
  labels: {app: storefront}
spec:
  replicas: 1
  selector:
    matchLabels: {app: storefront}
  template:
    metadata:
      labels: {app: storefront}
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
          resources:
            requests: {cpu: 50m, memory: 32Mi}   # small on purpose: easy to push past 50%
            limits:   {cpu: 200m, memory: 64Mi}
---
apiVersion: v1
kind: Service
metadata:
  name: storefront
spec:
  selector: {app: storefront}
  ports:
    - port: 80
      targetPort: 80
EOF
kubectl rollout status deployment/storefront -n shop
kubectl top pod -n shop
```

Expected: `storefront-…` running and, while idle, using about `0m`–`1m` CPU and a few Mi of memory (3Mi when
tested). If `kubectl top` says `metrics not available yet`, wait 30 seconds: Metrics Server scrapes every 15–60 s.

---

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| No requests at all | BestEffort Pods, uneven nodes, HPA `<unknown>` | Always set requests (or a LimitRange default) |
| Requests far above real use | Nodes "full" on paper but idle in `kubectl top`; extra nodes billed | Measure (page 03) and lower them |
| Memory limit below real peak | `OOMKilled`, exit 137, `CrashLoopBackOff` | Raise the limit; find the leak |
| Tight CPU limits on latency-sensitive apps | Slow responses under load though the node has idle CPU | Raise or remove CPU limits; rely on requests |
| `memory: 64m` (lowercase m) | Rejected or absurdly small | Memory uses `Mi` / `Gi` |
| Forgetting the 17-Pods-per-t3.medium limit | `Pending`: `Too many pods` with CPU to spare | Bigger instances, or VPC CNI prefix delegation |

---

## Quick recap

- **Requests** = reservation for **scheduling**; **limits** = ceiling **enforced** at runtime.
- Over the CPU limit → **throttled**. Over the memory limit → **OOMKilled** (exit 137).
- **QoS**: Guaranteed (requests = limits) > Burstable > BestEffort (nothing set); evicted in reverse order.
- The scheduler compares the **sum of requests** with each node's **allocatable**; on EKS also the **max Pods** per
  instance type.
- A **LimitRange** gives a namespace defaults and maximums.
- Autoscalers (HPA, VPA, node autoscalers) all **depend on requests**.

**Next problem:** `storefront` now has a size. At noon on Black Friday its single Pod is pinned at its 200m CPU limit
and requests queue up. We could `kubectl scale` by hand, all day, every day, or let Kubernetes watch the CPU and add
replicas for us. → [02 · Horizontal Pod Autoscaler](02-horizontal-pod-autoscaler.md)

---

## 📚 Official documentation

| Reference | What it adds |
|---|---|
| [Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) | Units, requests, limits and how they're enforced |
| [Pod Quality of Service Classes](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/) | The exact QoS rules |
| [Node-pressure Eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/) | When and in which order the kubelet evicts Pods |
| [Limit Ranges](https://kubernetes.io/docs/concepts/policy/limit-range/) | Namespace defaults, minimums and maximums |
| [Amazon EKS best practices: cost optimization (right-sizing)](https://docs.aws.amazon.com/eks/latest/best-practices/cost-opt.html) | Why accurate requests save money on EKS |

*Links verified 2026-12-12.*

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[Module 4 · 06 Operating Stateful Apps](../04-run-stateful-apps/06-operating-stateful-apps.md)** | [Module 5](README.md) · [🏠 Reference home](../README.md) | **[02 HPA](02-horizontal-pod-autoscaler.md)** ▶ |
