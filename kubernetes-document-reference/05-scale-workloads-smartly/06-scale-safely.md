# 06 · Scale Safely

[⬅ Module 5](README.md) · Page 6 of 6 · [🏠 Reference home](../README.md)

[01 Requests & Limits](01-requests-limits-and-qos.md) › [02 HPA](02-horizontal-pod-autoscaler.md) › [03 VPA](03-vertical-pod-autoscaler.md) › [04 KEDA](04-event-driven-scaling-with-keda.md) › [05 Node Autoscaling](05-node-autoscaling.md) › **06 Scale Safely**

---

## The problem: every scaling event is a chance to drop requests

With autoscaling, Pods and nodes come and go all day. Each moment of change can hurt users:

| Moment | What goes wrong |
|---|---|
| A Pod is **removed** (scale-down, rollout, drain) | It stops listening **before** every node and load balancer has stopped sending it traffic → `Connection refused`, 502s |
| A Pod is **added** | It gets traffic as soon as the container starts, **before** the app is ready → errors on cold start |
| A node is **drained** (upgrade, Cluster Autoscaler scale-down) | All replicas on it are evicted at once; if that was 2 of 3, capacity drops by two thirds |
| The scheduler **packs** replicas | All 3 replicas on nodes in one zone; one zone outage = full outage |
| A container **hangs** | It stays in the Service forever, swallowing a share of requests |

You may have seen the first one on page 02: `Connection refused` while the HPA scaled down. This page fixes all five
with **probes**, **graceful shutdown**, **PodDisruptionBudgets** and **topology spread**.

---

## The idea in one picture

```mermaid
sequenceDiagram
    autonumber
    participant K as kubelet
    participant P as Pod storefront (nginx)
    participant E as EndpointSlice controller
    participant X as kube-proxy / ALB on every node
    Note over K,X: Pod is being deleted (scale-down, rollout or drain)
    par at the same moment
        K->>P: run preStop hook - sleep 10
    and
        E->>X: remove Pod IP from endpoints
    end
    X-->>X: rules updated within a few seconds - no new traffic to this Pod
    Note over P: still serving the requests that were already on their way
    K->>P: preStop done - send STOPSIGNAL (SIGQUIT for nginx)
    P-->>K: finish in-flight requests and exit
    Note over K,P: if still running after terminationGracePeriodSeconds then SIGKILL
```

Deletion starts **two things in parallel**: the kubelet stops the container, and the endpoint machinery stops routing
to it. Without a delay, the container often wins the race. A short **`preStop` sleep** lets routing catch up first.

---

## How it works

### 1 · Probes: tell Kubernetes when a Pod can take traffic

| Probe | Question | On failure |
|---|---|---|
| **readinessProbe** | "Can you serve requests **right now**?" | Removed from Service endpoints (and ALB targets). **Not** restarted. |
| **livenessProbe** | "Are you **stuck**?" | Container **restarted** |
| **startupProbe** | "Have you **finished starting**?" | Liveness/readiness wait until it passes; restarted if it never does |

```yaml
readinessProbe:
  httpGet: {path: /, port: 80}
  periodSeconds: 5          # check every 5 s
  failureThreshold: 2       # 2 failures in a row → NotReady
livenessProbe:
  httpGet: {path: /, port: 80}
  initialDelaySeconds: 10
  periodSeconds: 10
  failureThreshold: 3       # 30 s of failures → restart
```

> ⚠️ **Warning:** A liveness probe that checks a **dependency** (the database) restarts **every** Pod when the
> database blips, turning a small outage into a big one. Liveness checks "is *this process* alive?" only.

### 2 · Graceful shutdown

| Setting | Job | Typical value |
|---|---|---|
| `lifecycle.preStop` | Runs **before** the stop signal. A `sleep` gives kube-proxy and the ALB time to stop routing here. | `sleep 10` (on EKS behind an ALB, also enable [readiness gates](../03-secure-and-expose-apps/02-ingress-and-alb.md#zero-downtime-deploys-pod-readiness-gates)) |
| Stop signal handling | The app finishes in-flight requests, then exits. nginx does this on `SIGQUIT` (its image's stop signal). | Built into most servers; check yours |
| `terminationGracePeriodSeconds` | Total budget for preStop + shutdown before `SIGKILL` | > preStop + longest request; default 30 |

> **Tip:** Images without a `sleep` binary (distroless) can use the built-in sleep action instead:
> `lifecycle: {preStop: {sleep: {seconds: 10}}}`.

### 3 · Rolling-update settings

| Field | Safe choice for a web tier | Meaning |
|---|---|---|
| `strategy.rollingUpdate.maxUnavailable` | `0` | Never go below the desired count during a rollout |
| `strategy.rollingUpdate.maxSurge` | `1` or `25%` | Start new Pods first, remove old ones after they're Ready |
| `minReadySeconds` | `5`–`10` | A new Pod must stay Ready this long before counting as available |

### 4 · PodDisruptionBudget (PDB)

A PDB limits **voluntary** disruptions: `kubectl drain`, node upgrades, Cluster Autoscaler / Karpenter scale-down.
They use the **eviction API**, which refuses an eviction that would break the budget. (Crashes and node failures are
*involuntary*: a PDB can't stop those.)

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: storefront
spec:
  minAvailable: 2           # or maxUnavailable: 1. Use one, not both.
  selector:
    matchLabels: {app: storefront}
```

| With 3 replicas | Allowed disruptions | Effect on a drain |
|---|---|---|
| No PDB | 3 | All three on one node can be evicted together |
| `minAvailable: 2` | 1 | One at a time: the drain waits until the evicted Pod's replacement is Ready elsewhere |
| `minAvailable: 3` (or `maxUnavailable: 0`) | 0 | Drains **never finish**: blocks node upgrades and autoscaler scale-down. Avoid for stateless apps. |

### 5 · Spread across zones and nodes

```yaml
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone   # one replica per zone first
    whenUnsatisfiable: ScheduleAnyway          # prefer, but don't block scaling
    labelSelector: {matchLabels: {app: storefront}}
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname        # and not all on one node
    whenUnsatisfiable: ScheduleAnyway
    labelSelector: {matchLabels: {app: storefront}}
```

> **Note:** Spread is evaluated **at scheduling time** only. After a scale-down or a zone recovers, replicas can end
> up uneven; the next scale-up or rollout evens them out again.

---

## Try it

> 🧪 **Try it:** Starting here? Run the [catch-up block](README.md#-catch-up-block-starting-on-page-02-or-later) first.
> If page 02's HPA still exists, remove it so replica counts stay fixed: `kubectl delete hpa storefront -n shop
> --ignore-not-found`.

**1. A prober that counts failed requests:**

```bash
kubectl scale deployment storefront -n shop --replicas=3
kubectl apply -n shop -f - <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata: {name: prober}
spec:
  replicas: 1
  selector: {matchLabels: {app: prober}}
  template:
    metadata: {labels: {app: prober}}
    spec:
      containers:
        - name: wget
          image: busybox:1.36
          command: ["sh", "-c"]
          args:
            - |
              while true; do
                wget -q -T 2 -O /dev/null http://storefront || echo "FAIL $(date +%T)"
                sleep 0.05
              done
          resources:
            requests: {cpu: 50m, memory: 16Mi}
            limits:   {cpu: 200m, memory: 32Mi}
EOF
kubectl rollout status deployment/prober -n shop
```

**2. The baseline: roll `storefront` as it is today and count failures:**

```bash
kubectl rollout restart deployment/prober -n shop; kubectl rollout status deployment/prober -n shop   # fresh log
sleep 10
kubectl rollout restart deployment/storefront -n shop
kubectl rollout status deployment/storefront -n shop
sleep 10
kubectl logs -n shop deploy/prober | grep -c FAIL
```

Expected: **more than zero** failures (typically a handful, e.g. `3`–`20`), and `kubectl logs -n shop deploy/prober
| head` shows lines like `wget: can't connect to remote host (10.100.x.x): Connection refused` or `wget: download
timed out`, each followed by `FAIL …` (tested on EKS 2026-12-12: 3 and 5 failures in two runs).
Each failure is a customer's error page.

**3. Make `storefront` safe:** readiness and liveness probes, a `preStop` sleep, a grace period, a no-downtime
rollout strategy, and zone spread:

```bash
kubectl apply -n shop -f - <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: storefront
  labels: {app: storefront}
spec:
  replicas: 3
  minReadySeconds: 5
  strategy:
    rollingUpdate: {maxUnavailable: 0, maxSurge: 1}
  selector:
    matchLabels: {app: storefront}
  template:
    metadata:
      labels: {app: storefront}
    spec:
      terminationGracePeriodSeconds: 30
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector: {matchLabels: {app: storefront}}
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
          resources:
            requests: {cpu: 50m, memory: 32Mi}
            limits:   {cpu: 200m, memory: 64Mi}
          readinessProbe:
            httpGet: {path: /, port: 80}
            periodSeconds: 5
            failureThreshold: 2
          livenessProbe:
            httpGet: {path: /, port: 80}
            initialDelaySeconds: 10
            periodSeconds: 10
          lifecycle:
            preStop:
              exec:
                command: ["sleep", "10"]     # keep serving while routing to this Pod is removed
EOF
kubectl rollout status deployment/storefront -n shop
```

**4. Roll it again and count:**

```bash
kubectl rollout restart deployment/prober -n shop; kubectl rollout status deployment/prober -n shop
sleep 10
kubectl rollout restart deployment/storefront -n shop
kubectl rollout status deployment/storefront -n shop
sleep 15
kubectl logs -n shop deploy/prober | grep -c FAIL
```

Expected: **`0`**. Same app, same rollout, no customer saw an error. The rollout is a little slower (each old Pod
waits 10 s), which is the price of safety.

**5. Check the spread across zones:**

```bash
for p in $(kubectl get pods -n shop -l app=storefront -o name); do
  N=$(kubectl get $p -n shop -o jsonpath='{.spec.nodeName}')
  echo "$p → $(kubectl get node $N -o jsonpath='{.metadata.labels.topology\.kubernetes\.io/zone}')"
done
```

Expected: three Pods in three different zones (on a 3-zone, 3-node lab). On two zones you'll see a 2-and-1 split
such as `1a, 1c, 1c`. `ScheduleAnyway` is a preference, not a rule: if only one node has room, all three land there.

**6. Add a PodDisruptionBudget and drain a node:**

```bash
kubectl apply -n shop -f - <<'EOF'
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: {name: storefront}
spec:
  minAvailable: 2
  selector: {matchLabels: {app: storefront}}
EOF
kubectl get pdb storefront -n shop
```

Expected: `MIN AVAILABLE 2`, `ALLOWED DISRUPTIONS 1`. Now force two replicas onto one node, then drain it:

```bash
PROBER_NODE=$(kubectl get pods -n shop -l app=prober -o jsonpath='{.items[0].spec.nodeName}')
NODE=$(kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{end}' | grep -v "$PROBER_NODE" | head -1)
echo "draining $NODE (the prober runs on $PROBER_NODE, so its log survives)"
kubectl patch deployment storefront -n shop --type=json \
  -p '[{"op":"add","path":"/spec/template/spec/nodeSelector","value":{"kubernetes.io/hostname":"'$NODE'"}}]'
kubectl rollout status deployment/storefront -n shop
kubectl get pods -n shop -l app=storefront -o wide          # all three on $NODE (we remove the pin after the drain)
BEFORE=$(kubectl logs -n shop deploy/prober | grep -c FAIL)
kubectl drain $NODE --ignore-daemonsets --delete-emptydir-data --timeout=180s
```

Expected: all three replicas are on `$NODE` after the first rollout. The drain then prints, repeatedly:

```
evicting pod shop/storefront-…
error when evicting pods/"storefront-…" -n "shop" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
```

…and finishes as soon as the first evicted Pod's replacement is Ready. Here the replacements have nowhere to go (the
`nodeSelector` pins them to the drained node), so the drain **stops at 1 evicted Pod and times out**: the PDB kept 2
replicas serving. Check:

```bash
kubectl get pods -n shop -l app=storefront -o wide
echo "new failures during the drain: $(( $(kubectl logs -n shop deploy/prober | grep -c FAIL) - BEFORE ))"
```

Expected: 2 `Running` (on `$NODE`, cordoned but still serving), 1 `Pending`, and `new failures during the drain: 0`. Now remove the pin and
let things recover:

```bash
kubectl patch deployment storefront -n shop --type=json -p '[{"op":"remove","path":"/spec/template/spec/nodeSelector"}]'
kubectl uncordon $NODE
kubectl rollout status deployment/storefront -n shop
```

> 🧪 **What you just saw:** without the PDB, `kubectl drain` would have evicted all three replicas at once (they were
> all on one node), and the prober would have logged failures until new Pods started elsewhere. This is exactly what
> Cluster Autoscaler and node upgrades do to an app with no PDB.

**🧹 Module 5 clean-up:**

```bash
kubectl delete namespace shop
kubectl get nodes          # back to the original count? (page 05 clean-up)
```

Also make sure pages 03–05 removed what they installed: `helm list -A` should show no `vpa`, `keda` or
`cluster-autoscaler` releases (unless you chose to keep them), and the IAM policies/associations from pages 04–05
are deleted.

---

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| No readiness probe | Errors right after each new Pod starts | Add a readiness probe on a real endpoint |
| Liveness probe checks the database | All Pods restart together during a DB blip | Liveness = "is this process alive" only |
| No `preStop` delay | `Connection refused` / 502 during scale-down and rollouts | `preStop` sleep 5–15 s; readiness gates behind an ALB |
| `terminationGracePeriodSeconds` < preStop + shutdown | Requests cut off by `SIGKILL` | Grace period comfortably larger |
| PDB `minAvailable` = replicas | Drains, upgrades and autoscaler scale-down hang forever | Allow at least 1 disruption |
| PDB selector matches nothing | `ALLOWED DISRUPTIONS 0` and `kubectl get pdb` shows 0 expected Pods | Match the Pod template labels |
| Hard zone spread (`DoNotSchedule`) on an autoscaled tier | Scale-ups stall when a zone has no room | `ScheduleAnyway` for stateless tiers |
| `maxUnavailable: 25%` with 2 replicas | Rollout briefly runs on 1 replica | `maxUnavailable: 0`, `maxSurge: 1` |

---

## Quick recap

- **Readiness** decides who gets traffic; **liveness** restarts stuck containers; **startup** protects slow starters.
- Deletion and de-routing happen **in parallel**: a **`preStop` sleep** + a proper **grace period** prevent dropped
  requests.
- **`maxUnavailable: 0`, `maxSurge: 1`, `minReadySeconds`** make rollouts zero-downtime.
- A **PodDisruptionBudget** keeps a minimum serving during **drains, upgrades and autoscaler scale-down**.
- **Topology spread** across **zones** and **nodes** stops one failure from taking every replica.
- Measure it: a prober counting failures turns "should be fine" into **`0`**.

**🎉 Module 5 complete, and with it the whole reference.** The Bookstore now sizes each Pod from real usage, adds and
removes Pods on CPU, queues and schedules, adds and removes **nodes** to match, and does all of it without dropping a
request. Revise any term in the [📖 Glossary](../GLOSSARY.md), or return to the [🏠 Reference home](../README.md).

> ⚠️ **Warning:** Done for the day? Follow the [EKS lab clean-up](../EKS-LAB-SETUP.md#clean-up-do-this-every-time)
> so nothing keeps billing.

---

## 📚 Official documentation

| Reference | What it adds |
|---|---|
| [Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) | Every probe type and field |
| [Pod Lifecycle: termination of Pods](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination) | The exact shutdown sequence |
| [Container Lifecycle Hooks](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/) | `preStop` exec, HTTP and sleep handlers |
| [Disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) | Voluntary vs involuntary disruptions and PDBs |
| [Specifying a Disruption Budget for your Application](https://kubernetes.io/docs/tasks/run-application/configure-pdb/) | Writing and testing PDBs |
| [Amazon EKS best practices: reliability (applications)](https://docs.aws.amazon.com/eks/latest/best-practices/application.html) | Probes, PDBs, spread and graceful shutdown on EKS |

*Links verified 2026-12-12.*

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[05 Node Autoscaling](05-node-autoscaling.md)** | [Module 5](README.md) · [🏠 Reference home](../README.md) | **[📖 Glossary](../GLOSSARY.md)** ▶ |
