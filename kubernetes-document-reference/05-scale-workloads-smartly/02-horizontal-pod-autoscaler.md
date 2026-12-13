# 02 · Horizontal Pod Autoscaler

[⬅ Module 5](README.md) · Page 2 of 6 · [🏠 Reference home](../README.md)

[01 Requests & Limits](01-requests-limits-and-qos.md) › **02 HPA** › [03 VPA](03-vertical-pod-autoscaler.md) › [04 KEDA](04-event-driven-scaling-with-keda.md) › [05 Node Autoscaling](05-node-autoscaling.md) › [06 Scale Safely](06-scale-safely.md)

---

## The problem: load changes, replicas don't

`storefront` runs 1 replica. Traffic over a Black Friday:

| Time | Load | With a fixed `replicas: 1` |
|---|---|---|
| 03:00 | Almost none | Fine (but we'd happily pay for even less) |
| 12:00 | 10× normal | CPU pinned at its limit, requests queue, checkout times out |
| 12:05 | Someone notices and runs `kubectl scale --replicas=8` | Better… until they go to lunch and the load moves |
| 22:00 | Load drops | Still 8 replicas, all night, because nobody scaled back down |

We want Kubernetes to **watch a metric** and **change `replicas`** for us, both ways. That's the
**HorizontalPodAutoscaler (HPA)**: horizontal = more or fewer **copies** of a Pod.

---

## The idea in one picture

```mermaid
flowchart LR
    LG["🛒 Load<br/>(loadgen Pods)"]:::external
    subgraph SHOP["Namespace shop"]
        DEP["Deployment/storefront<br/>replicas: 1 → 5 → 8"]:::workload
        P["Pods storefront ×N<br/>request cpu 50m"]:::pod
        HPA["HPA/storefront<br/>target: avg CPU 50% of request<br/>min 1 · max 10"]:::workload
    end
    KL["kubelet (cAdvisor)<br/>per-container usage"]:::control
    MS["Metrics Server<br/>metrics.k8s.io API"]:::network

    LG --> P
    P -.-> KL -->|"every ~15 s"| MS
    MS -->|"1 · current: 194%"| HPA
    HPA -->|"2 · desired = ceil(1 × 194 / 50) = 4"| DEP
    DEP -->|"3 · more Pods"| P

    classDef external fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0c4a6e
    classDef network  fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef workload fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12
    classDef pod      fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    classDef control  fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a
```

---

## How it works

### The control loop

Every **15 seconds** the HPA controller (inside the controller manager):

1. Reads the metric for every Pod of the target from the **metrics API** (CPU/memory come from **Metrics Server**).
2. Computes **utilization = usage ÷ request** per Pod, then the average. *That's why page 01's requests matter.*
3. Calculates:

   **desiredReplicas = ceil( currentReplicas × currentValue ÷ targetValue )**

   Example: 2 Pods averaging 150% with target 50% → `ceil(2 × 150 / 50)` = **6**.
4. Does nothing if the ratio is within **10%** of 1.0 (the tolerance), so it doesn't flap.
5. Clamps to `minReplicas` / `maxReplicas`, applies the **behavior** rules, and writes `replicas` on the Deployment.

### The HPA manifest

```yaml
# hpa-storefront.yaml
# WHY: let the number of storefront replicas follow CPU load, between 1 and 10.
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: storefront
  namespace: shop
spec:
  scaleTargetRef:                   # WHAT to scale: anything with a /scale subresource
    apiVersion: apps/v1
    kind: Deployment
    name: storefront
  minReplicas: 1
  maxReplicas: 10                   # hard ceiling: protects your bill and your database
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization         # percentage of the Pods' CPU REQUEST
          averageUtilization: 50
  behavior:                         # HOW FAST to scale
    scaleUp:
      stabilizationWindowSeconds: 0     # react immediately to load
      policies:
        - {type: Percent, value: 100, periodSeconds: 15}   # at most double every 15 s
    scaleDown:
      stabilizationWindowSeconds: 60    # lab value; default 300: wait before shrinking
      policies:
        - {type: Percent, value: 50, periodSeconds: 30}    # at most halve every 30 s
```

| Field | Meaning |
|---|---|
| `scaleTargetRef` | The Deployment (or StatefulSet, or anything with a scale subresource) to resize |
| `metrics[].type: Resource` | CPU or memory from Metrics Server. Other types: `Pods`, `Object`, `External` (custom metrics, e.g. via KEDA, page 04) |
| `target.type: Utilization` | Percent **of request**. `AverageValue` uses an absolute number instead (e.g. `200m`) |
| `behavior.scaleDown.stabilizationWindowSeconds` | Use the **highest** recommendation of the last N seconds, so a brief dip doesn't remove Pods |
| `policies` | Rate limits: how many Pods (or what %) may be added/removed per period |

> **Note:** Don't also set `replicas:` in the Deployment YAML you keep re-applying. Every `kubectl apply` would reset
> the count the HPA chose. Leave `replicas` out once an HPA owns it.

### Memory as a metric?

Possible, but tricky: many apps (JVM, caches) **don't give memory back** when load drops, so memory-based HPAs scale
up and never down. CPU or requests-per-second are usually better signals for web apps.

---

## Try it

> 🧪 **Try it:** Starting here? Run the [catch-up block](README.md#-catch-up-block-starting-on-page-02-or-later) first.

**1. The classic failure: an HPA for Pods without requests.** We use the `default` namespace, which has no
LimitRange:

```bash
kubectl create deployment no-requests -n default --image=nginx:1.27-alpine
kubectl autoscale deployment no-requests -n default --cpu=50% --min=1 --max=5
sleep 100; kubectl get hpa no-requests -n default
kubectl describe hpa no-requests -n default | grep -i "missing request" | head -1
kubectl delete hpa no-requests -n default; kubectl delete deployment no-requests -n default
```

Expected: `TARGETS cpu: <unknown>/50%`, and `failed to get cpu utilization: missing request for cpu in container
nginx of Pod no-requests-…`. No request = no denominator = no autoscaling. (During the first minute the event says
`did not receive metrics for targeted pods` instead: that's just metrics warming up.)

**2. Create the real HPA:**

```bash
kubectl apply -n shop -f - <<'EOF'
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: {name: storefront}
spec:
  scaleTargetRef: {apiVersion: apps/v1, kind: Deployment, name: storefront}
  minReplicas: 1
  maxReplicas: 10
  metrics:
    - type: Resource
      resource: {name: cpu, target: {type: Utilization, averageUtilization: 50}}
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 60
EOF
sleep 45; kubectl get hpa storefront -n shop
```

Expected: `cpu: 0%/50%`, `REPLICAS 1`. (`<unknown>` for the first 15–60 s is normal while the first metrics arrive.)

**3. Start the Black Friday traffic** (two load-generator Pods hammering the Service, each capped at half a CPU):

```bash
kubectl apply -n shop -f - <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata: {name: loadgen}
spec:
  replicas: 2
  selector: {matchLabels: {app: loadgen}}
  template:
    metadata: {labels: {app: loadgen}}
    spec:
      containers:
        - name: wget
          image: busybox:1.36
          command: ["sh", "-c", "while true; do wget -q -O /dev/null http://storefront; done"]
          resources:
            requests: {cpu: 100m, memory: 16Mi}
            limits:   {cpu: 500m, memory: 32Mi}
EOF
kubectl get hpa storefront -n shop -w
```

Expected over 2–3 minutes (press `Ctrl+C` when it settles):

```
NAME         REFERENCE               TARGETS         MINPODS   MAXPODS   REPLICAS
storefront   Deployment/storefront   cpu: 0%/50%     1         10        1
storefront   Deployment/storefront   cpu: 194%/50%   1         10        1
storefront   Deployment/storefront   cpu: 194%/50%   1         10        4
storefront   Deployment/storefront   cpu: 88%/50%    1         10        8
storefront   Deployment/storefront   cpu: 45%/50%    1         10        8
```

The exact numbers vary with node speed; the pattern doesn't: CPU jumps, replicas follow, the average drops toward
the 50% target. You may also see it **overshoot** and trim back while the load is still running (tested 2026-12-12:
1 → 2 → 4 → 7, then 5 a minute later). New Pods report no CPU at first, so the HPA briefly over-estimates. The 60 s
scale-down window then removes the extras.

**4. Read the HPA's reasoning:**

```bash
kubectl describe hpa storefront -n shop | tail -5
kubectl top pod -n shop -l app=storefront
```

Expected: events like `New size: 4; reason: cpu resource utilization (percentage of request) above target`, and each
`storefront` Pod using roughly 20–30m of its 50m request.

**5. End the sale and watch it scale down:**

```bash
kubectl delete deployment loadgen -n shop
kubectl get hpa storefront -n shop -w
```

Expected: CPU drops to `0%` at once, but replicas stay for the **60 s** stabilization window, then shrink in steps
(`All metrics below target` events) back to **1**. With the default window (300 s) it would wait five minutes. Press
`Ctrl+C`.

> 🧪 **Watch for this:** if your load generator is still running when Pods are removed, a few requests may fail with
> `Connection refused`. A Pod was killed while still receiving traffic. [Page 06](06-scale-safely.md) fixes exactly
> that.

**6. Scale manually and see who wins:**

```bash
kubectl scale deployment storefront -n shop --replicas=6
sleep 30; kubectl get deployment storefront -n shop
```

Expected: back to `1/1` within a minute or so. While an HPA exists, **it** owns the replica count. Keep the HPA for
the next pages.

---

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| No CPU request | `<unknown>/50%`, `missing request for cpu` | Set requests (page 01) |
| Metrics Server missing | `<unknown>`, `unable to get metrics … the server could not find the requested resource` | Install the `metrics-server` add-on |
| `replicas:` in a manifest you keep re-applying | Replicas jump back to the YAML value after every deploy, then the HPA corrects | Remove `replicas` once an HPA manages the Deployment |
| `maxReplicas` too high | Replicas overwhelm the database, or nodes can't fit them (Pending) | Pick a ceiling the downstream and the cluster can take |
| Scale-down window too short | Replicas flap up and down every minute | Keep the default 300 s in production |
| CPU limit = request on a bursty app | Pods throttled before the HPA reacts | Leave CPU headroom above the request |
| HPA and VPA both acting on CPU | They fight: one changes requests, the other reacts to the new % | Page 03: use VPA in recommendation mode with an HPA |

---

## Quick recap

- The **HPA** changes `replicas` on a Deployment/StatefulSet based on a **metric**, every 15 s.
- **desired = ceil(current × currentValue ÷ target)**, with a 10% tolerance and min/max clamps.
- CPU `Utilization` is a **percentage of the request**: no request, no autoscaling.
- **Metrics Server** provides CPU/memory; other metrics need an adapter (KEDA, page 04).
- **`behavior`** controls speed: fast up, slow down (default 300 s stabilization).
- Once an HPA exists, **it** owns the replica count.

**Next problem:** the HPA multiplies Pods sized by **our guess** of 50m CPU and 32Mi memory. If the guess is too
small, Pods get throttled or OOMKilled; if it's too big (the usual case), every extra replica reserves capacity it
never uses, and we pay for nodes that sit idle. What *should* the requests be? →
[03 · Vertical Pod Autoscaler](03-vertical-pod-autoscaler.md)

---

## 📚 Official documentation

| Reference | What it adds |
|---|---|
| [Horizontal Pod Autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/) | The algorithm, metric types and `behavior` in full |
| [HorizontalPodAutoscaler Walkthrough](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/) | The official hands-on tutorial |
| [Resource metrics pipeline](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/) | How Metrics Server collects CPU/memory |
| [Scale pod deployments with Horizontal Pod Autoscaler (EKS)](https://docs.aws.amazon.com/eks/latest/userguide/horizontal-pod-autoscaler.html) | The EKS guide to HPA |
| [Metrics Server (EKS)](https://docs.aws.amazon.com/eks/latest/userguide/metrics-server.html) | Installing Metrics Server on EKS |

*Links verified 2026-12-12.*

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[01 Requests & Limits](01-requests-limits-and-qos.md)** | [Module 5](README.md) · [🏠 Reference home](../README.md) | **[03 VPA](03-vertical-pod-autoscaler.md)** ▶ |
