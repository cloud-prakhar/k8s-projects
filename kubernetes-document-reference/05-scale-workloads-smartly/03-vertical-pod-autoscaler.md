# 03 · Vertical Pod Autoscaler

[⬅ Module 5](README.md) · Page 3 of 6 · [🏠 Reference home](../README.md)

[01 Requests & Limits](01-requests-limits-and-qos.md) › [02 HPA](02-horizontal-pod-autoscaler.md) › **03 VPA** › [04 KEDA](04-event-driven-scaling-with-keda.md) › [05 Node Autoscaling](05-node-autoscaling.md) › [06 Scale Safely](06-scale-safely.md)

---

## The problem: everybody guesses requests, and guesses high

The Bookstore's `catalog` service was written by a team that, to be safe, asked for **500m CPU and 512Mi memory** per
Pod. In `kubectl top` it uses **1m and 3Mi**.

| Guess | Consequence |
|---|---|
| Requests **too high** (the usual case) | Each Pod reserves capacity it never uses. Nodes look "full" to the scheduler while idle in `kubectl top`. You pay for extra EC2 nodes. |
| Requests **too low** | CPU throttling, `OOMKilled`, and an HPA that scales on a misleading percentage |
| Requests **right today** | Wrong after the next release, or the next traffic pattern |

We need something that **watches real usage over time** and says what the requests should be, and optionally applies
it. That's the **VerticalPodAutoscaler (VPA)**: vertical = **bigger or smaller** Pods, not more of them.

---

## The idea in one picture

```mermaid
flowchart LR
    MS["Metrics Server<br/>usage samples"]:::network
    subgraph VPA["VPA components (kube-system)"]
        REC["Recommender<br/>builds usage histograms<br/>→ target / lower / upper bound"]:::control
        UPD["Updater<br/>evicts Pods whose requests are<br/>outside the recommended range"]:::control
        ADM["Admission controller (webhook)<br/>rewrites requests on NEW Pods"]:::control
    end
    OBJ["VerticalPodAutoscaler/catalog<br/>updateMode: Off | Initial | Recreate | InPlaceOrRecreate"]:::workload
    DEP["Deployment/catalog<br/>template asks 500m / 512Mi<br/>(never changed by VPA)"]:::workload
    POD["New Pod catalog-…<br/>actually gets 25m / 250Mi"]:::pod

    MS --> REC --> OBJ
    OBJ -.-> UPD -.->|"evict (Recreate mode)"| POD
    DEP -->|"creates Pod"| ADM -->|"patched requests"| POD

    classDef network  fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef workload fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12
    classDef pod      fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    classDef control  fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a
```

---

## How it works

### Three components

| Component | Job |
|---|---|
| **Recommender** | Reads usage, keeps a decaying histogram per container, publishes a recommendation in the VPA's `status` |
| **Updater** | In `Recreate` / `InPlaceOrRecreate` modes, evicts (or resizes) Pods whose requests are far from the recommendation |
| **Admission controller** | A mutating webhook: when a Pod is **created**, it replaces the requests with the recommendation |

The VPA is **not** built into Kubernetes or EKS: it's a project from the Kubernetes autoscaling SIG, installed with
Helm (step 1).

### The recommendation

| Field | Meaning |
|---|---|
| `target` | What the requests should be |
| `lowerBound` / `upperBound` | The range the recommender is confident about. Wide at first, narrows as data builds up over hours and days. |
| `uncappedTarget` | The target before your `minAllowed` / `maxAllowed` caps |

> **Note:** The recommender has **floors**: by default it never recommends less than **25m CPU** or **250Mi memory**
> per Pod. That's why tiny apps get exactly those numbers.

### Update modes

| `updateMode` | What VPA does | Use it when |
|---|---|---|
| `Off` | Recommends only. Nothing changes. | **Always start here.** Read the numbers, put them in your YAML yourself. |
| `Initial` | Sets requests on Pods **at creation**; never touches running ones | You're happy with the numbers, but no surprise restarts |
| `Recreate` | Also **evicts** running Pods whose requests are outside `lowerBound`–`upperBound` (or off by >10% after 12 h) | Batch / tolerant workloads with ≥ 2 replicas |
| `InPlaceOrRecreate` | Tries an **in-place resize** of the running Pod first, evicts only if that fails | Newer clusters and VPA versions that support in-place Pod resize |

> ⚠️ **Warning:** **Don't let a VPA and an HPA act on the same metric.** If VPA lowers the CPU request, the HPA's
> "CPU % of request" jumps, so it adds replicas, so per-Pod CPU drops, so VPA lowers requests again… Use VPA in `Off`
> mode next to a CPU HPA, or let the HPA scale on a different metric (requests per second, queue length: page 04).

### What VPA changes, and what it doesn't

- It changes the **Pod**, not the **Deployment**. `kubectl get deploy -o yaml` still shows your original numbers.
- It keeps your **limit-to-request ratio**: request 512Mi / limit 1Gi becomes 250Mi / 500Mi.
- It respects `minAllowed` / `maxAllowed` per container, and `controlledResources` if you only want CPU or memory.

---

## Try it

> 🧪 **Try it:** Do the [Before you start](README.md#before-you-start) block first.

**1. Install the VPA with Helm:**

```bash
helm upgrade --install vpa vertical-pod-autoscaler \
  --repo https://kubernetes.github.io/autoscaler --version 0.18.0 \
  --namespace kube-system --wait --timeout 5m
kubectl get pods -n kube-system | grep vertical-pod-autoscaler
kubectl get crd | grep autoscaling.k8s.io
```

Expected: `admission-controller`, `recommender` and `updater` Pods (two of each) `Running`, and the CRDs
`verticalpodautoscalers.autoscaling.k8s.io` and `verticalpodautoscalercheckpoints.autoscaling.k8s.io`.

**2. Deploy an over-provisioned app, with a VPA in recommendation mode:**

```bash
kubectl apply -n shop -f - <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata: {name: catalog, labels: {app: catalog}}
spec:
  replicas: 2
  selector: {matchLabels: {app: catalog}}
  template:
    metadata: {labels: {app: catalog}}
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          resources:
            requests: {cpu: 500m, memory: 512Mi}   # the "to be safe" guess
            limits:   {memory: 1Gi}
---
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata: {name: catalog}
spec:
  targetRef:                       # which workload to watch
    apiVersion: apps/v1
    kind: Deployment
    name: catalog
  updatePolicy:
    updateMode: "Off"              # recommend only (quoted: Off is a YAML boolean otherwise)
  resourcePolicy:
    containerPolicies:
      - containerName: nginx
        minAllowed: {cpu: 10m, memory: 16Mi}
        maxAllowed: {cpu: "1", memory: 512Mi}
EOF
kubectl top pod -n shop -l app=catalog
```

Expected: two `catalog` Pods using about `0m`–`1m` CPU and `3Mi` memory, against **500m / 512Mi** requested.

**3. Read the recommendation** (wait about 2 minutes for the first one):

```bash
sleep 120
kubectl get vpa catalog -n shop
kubectl describe vpa catalog -n shop | sed -n '/Recommendation/,$p'
```

Expected:

```
NAME      MODE   CPU   MEM     PROVIDED   AGE
catalog   Off    25m   250Mi   True       2m

  Recommendation:
    Container Recommendations:
      Container Name:  nginx
      Lower Bound:     Cpu: 25m   Memory: 250Mi
      Target:          Cpu: 25m   Memory: 250Mi
      Upper Bound:     Cpu: 1     Memory: 512Mi
```

`25m` / `250Mi` are the recommender's floors: this nginx uses less than that. The **upper bound** is still wide
because the recommender has only a couple of minutes of data. Each Pod could release **475m CPU and 262Mi** of
reserved capacity: across a fleet that's whole nodes.

**4. Let VPA apply it.** Switch to `Recreate`, then restart the Deployment so new Pods pass through the admission
controller:

```bash
kubectl patch vpa catalog -n shop --type=merge -p '{"spec":{"updatePolicy":{"updateMode":"Recreate"}}}'
kubectl rollout restart deployment/catalog -n shop
kubectl rollout status deployment/catalog -n shop
kubectl get pods -n shop -l app=catalog \
  -o jsonpath='{range .items[*]}{.metadata.name}{"  "}{.spec.containers[0].resources}{"\n"}{end}'
kubectl get pod -n shop -l app=catalog -o jsonpath='{.items[0].metadata.annotations.vpaUpdates}{"\n"}'
kubectl get deployment catalog -n shop -o jsonpath='{.spec.template.spec.containers[0].resources}{"\n"}'
```

Expected:

```
catalog-c94f6d995-t5m7h  {"limits":{"cpu":"50m","memory":"500Mi"},"requests":{"cpu":"25m","memory":"250Mi"}}
catalog-c94f6d995-x57fd  {"limits":{"cpu":"50m","memory":"500Mi"},"requests":{"cpu":"25m","memory":"250Mi"}}
Pod resources updated by catalog: container 0: memory request, cpu request, memory limit, cpu limit
{"limits":{"memory":"1Gi"},"requests":{"cpu":"500m","memory":"512Mi"}}
```

The **Pods** got the recommendation, and the **Deployment** didn't change. The limits moved too, keeping their
ratio to the requests: memory 512Mi:1Gi became 250Mi:500Mi.

Where did a **CPU limit** come from? The Deployment never set one. The `shop` LimitRange from
[page 01](01-requests-limits-and-qos.md#try-it) filled in `cpu: 1` (its `max`). Request 500m with limit 1 is a 1:2
ratio, so VPA shrank the limit to **50m** along with the request (tested on EKS 2026-12-12; a namespace without a
LimitRange shows no CPU limit).

> ⚠️ **Warning:** A 50m CPU **limit** means the container is **throttled** at 0.05 cores, even on an idle node. The
> first traffic spike makes it slow. If you want VPA to right-size requests but leave limits alone, add
> `controlledValues: RequestsOnly` to the container policy:
>
> ```yaml
>   resourcePolicy:
>     containerPolicies:
>       - containerName: nginx
>         controlledValues: RequestsOnly   # change requests, never limits
> ```

> **Note:** Why the restart? In `Recreate` mode the updater only evicts Pods whose requests fall **outside** the
> recommended range, or that differ by more than 10% and have run for 12 hours. Our 500m is inside the still-wide
> 25m–1 range, so on a 2-minute-old VPA nothing would happen yet. In a real cluster, wait: the range narrows by
> itself.

**5. Clean up** (keep the VPA installed if you want to use it on your own apps):

```bash
kubectl delete vpa catalog -n shop
kubectl delete deployment catalog -n shop
# to remove VPA completely:
# helm uninstall vpa -n kube-system
# kubectl delete crd verticalpodautoscalers.autoscaling.k8s.io verticalpodautoscalercheckpoints.autoscaling.k8s.io
```

> **Note:** `helm uninstall` prints `These resources were kept due to the resource policy` and leaves the two VPA
> CRDs behind, so you don't lose VPA objects by accident. Delete them with the last line if you want VPA fully gone.

---

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| `updateMode: Off` without quotes | VPA rejected or read as `false` | Quote it: `"Off"` |
| VPA `Recreate` on a single-replica Deployment | Nothing happens (the updater won't evict the only replica by default), or downtime if it does | ≥ 2 replicas plus a PDB (page 06), or use `Initial` |
| VPA and HPA both on CPU | Replicas and requests oscillate | VPA `Off` next to a CPU HPA; or HPA on a non-CPU metric |
| Reading recommendations after 2 minutes as final | Requests too low for real peaks | Let it observe a full business cycle (days) |
| Expecting the Deployment YAML to change | Confusion: "VPA did nothing" | Look at the **Pods'** resources and the `vpaUpdates` annotation |
| No `maxAllowed` | One memory spike recommends a huge request that no node fits (Pending) | Cap with `maxAllowed` below your node size |

---

## Quick recap

- **VPA** right-sizes **requests** from real usage: recommender → updater → admission controller.
- Start with **`updateMode: "Off"`** and copy the numbers into your manifests.
- `Initial` applies at creation; `Recreate` / `InPlaceOrRecreate` also change running Pods.
- VPA changes **Pods**, not the Deployment, and keeps the limit/request ratio.
- Default floors: **25m CPU, 250Mi memory**.
- **Never** VPA + HPA on the same CPU metric.

**Next problem:** CPU is a good signal for a web storefront. It's a poor one for an **order-processing worker**: a
worker waiting on an empty queue uses no CPU, and a worker with 10,000 queued orders may still look calm. And the HPA
can never go below **1** replica, so idle workers cost money all night. We need to scale on **events** (queue length,
schedules), and all the way to **zero**. → [04 · Event-Driven Scaling with KEDA](04-event-driven-scaling-with-keda.md)

---

## 📚 Official documentation

| Reference | What it adds |
|---|---|
| [Vertical Pod Autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/vertical-pod-autoscale/) | Concepts, modes and limitations |
| [VPA on GitHub (kubernetes/autoscaler)](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler) | Installation, flags, recommender floors, in-place updates |
| [Adjust pod resources with Vertical Pod Autoscaler (EKS)](https://docs.aws.amazon.com/eks/latest/userguide/vertical-pod-autoscaler.html) | The EKS guide to VPA |
| [Resize CPU and Memory Resources assigned to Containers](https://kubernetes.io/docs/tasks/configure-pod-container/resize-container-resources/) | In-place Pod resize, which `InPlaceOrRecreate` builds on |

*Links verified 2026-12-12.*

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[02 HPA](02-horizontal-pod-autoscaler.md)** | [Module 5](README.md) · [🏠 Reference home](../README.md) | **[04 KEDA](04-event-driven-scaling-with-keda.md)** ▶ |
