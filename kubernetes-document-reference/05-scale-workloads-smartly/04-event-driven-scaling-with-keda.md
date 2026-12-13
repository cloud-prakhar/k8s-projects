# 04 · Event-Driven Scaling with KEDA

[⬅ Module 5](README.md) · Page 4 of 6 · [🏠 Reference home](../README.md)

[01 Requests & Limits](01-requests-limits-and-qos.md) › [02 HPA](02-horizontal-pod-autoscaler.md) › [03 VPA](03-vertical-pod-autoscaler.md) › **04 KEDA** › [05 Node Autoscaling](05-node-autoscaling.md) › [06 Scale Safely](06-scale-safely.md)

---

## The problem: CPU is the wrong signal for workers, and 1 is not zero

The checkout flow puts each order on an **Amazon SQS queue**; an `order-worker` Deployment takes them off and
processes them. Scale it with a CPU HPA and:

| Situation | CPU HPA does | What we wanted |
|---|---|---|
| 10,000 orders queued; each worker mostly waits on the payment API | Little: CPU looks calm | Many workers, now |
| Queue empty all night | Keeps **≥ 1** replica (HPA minimum) | **Zero** workers |
| A report must run every hour on the hour | Nothing until CPU rises *after* it started | Workers ready *at* 09:00 |

We need to scale on **events outside the cluster**, like queue length or a clock, and to scale to **zero**. That's
**KEDA** (Kubernetes Event-Driven Autoscaling), a CNCF project.

---

## The idea in one picture

```mermaid
flowchart LR
    SQS[("☁️ SQS queue<br/>bookstore-orders<br/>ApproximateNumberOfMessages: 42")]:::external
    subgraph KEDA["Namespace keda"]
        OP["keda-operator<br/>polls triggers every 30 s<br/>own IAM role (Pod Identity)"]:::control
        MA["keda-operator-metrics-apiserver<br/>serves external metrics"]:::control
    end
    subgraph SHOP["Namespace shop"]
        SO["ScaledObject/order-worker<br/>trigger aws-sqs-queue<br/>queueLength 5 · min 0 · max 10"]:::workload
        HPA["HPA/keda-hpa-order-worker<br/>(created and owned by KEDA)"]:::workload
        DEP["Deployment/order-worker<br/>0 ↔ 1 by KEDA · 1 ↔ N by HPA"]:::workload
    end

    SQS -->|"GetQueueAttributes"| OP
    OP --> SO
    OP -->|"0 → 1 and 1 → 0"| DEP
    SO -.-> HPA
    MA -->|"external metric"| HPA -->|"1 → 9"| DEP

    classDef external fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0c4a6e
    classDef workload fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12
    classDef control  fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a
```

KEDA doesn't replace the HPA, it **feeds** it. You write a **ScaledObject**; KEDA creates an HPA behind it, serves the
event source as an external metric, and handles the **0 ↔ 1** step the HPA can't.

---

## How it works

### The pieces

| Piece | Job |
|---|---|
| **keda-operator** | Watches ScaledObjects, polls each trigger (every `pollingInterval`, default 30 s), activates (0 → 1) and deactivates (1 → 0) the workload |
| **metrics API server** | Exposes trigger values as Kubernetes **external metrics**, which the generated HPA reads |
| **ScaledObject** | "Scale *this* Deployment on *these* triggers, between min and max" |
| **TriggerAuthentication** | How KEDA authenticates to the event source. On EKS: **Pod Identity** (`provider: aws`) |
| **Scalers** | 70+ built-in event sources: `aws-sqs-queue`, `cron`, `kafka`, `prometheus`, `aws-cloudwatch`, `redis`… |

### The maths (same as the HPA)

For `aws-sqs-queue` with `queueLength: "5"`, KEDA targets **5 messages per replica**:

**desired = ceil( messages ÷ queueLength )** → 42 messages ÷ 5 = **9** replicas (capped at `maxReplicaCount`).

When the queue is empty for `cooldownPeriod` seconds (default 300), KEDA scales to `minReplicaCount`: **0**.

### The two triggers we'll use

```yaml
# Scale on a schedule: 3 replicas during business hours, 0 otherwise.
triggers:
  - type: cron
    metadata:
      timezone: Europe/London            # an IANA time-zone name
      start: "0 9 * * 1-5"               # 09:00 Mon–Fri
      end:   "0 18 * * 1-5"              # 18:00 Mon–Fri
      desiredReplicas: "3"
```

```yaml
# Scale on queue length: one worker per 5 waiting orders.
triggers:
  - type: aws-sqs-queue
    authenticationRef:
      name: keda-aws                     # TriggerAuthentication below
    metadata:
      queueURL: https://sqs.us-east-1.amazonaws.com/<ACCOUNT_ID>/bookstore-orders
      queueLength: "5"
      awsRegion: us-east-1
---
apiVersion: keda.sh/v1alpha1
kind: TriggerAuthentication
metadata:
  name: keda-aws
spec:
  podIdentity:
    provider: aws                        # use the KEDA operator's own AWS identity (EKS Pod Identity)
```

> **Note:** With `provider: aws`, the **KEDA operator** reads the queue using **its** IAM role, not the worker's. So
> the operator's ServiceAccount (`keda/keda-operator`) needs a Pod Identity association with
> `sqs:GetQueueAttributes`. The workers need their own role (`sqs:ReceiveMessage`, `sqs:DeleteMessage`) to actually
> process messages: Module 3, page 04.

### HPA vs KEDA at a glance

| | HPA alone | KEDA ScaledObject |
|---|---|---|
| Signals | CPU, memory; custom metrics only with an adapter | 70+ event sources out of the box |
| Minimum replicas | 1 | **0** |
| Under the hood | — | An HPA it creates (`keda-hpa-<name>`) |
| Use for | Web/API tiers driven by request load | Queue workers, stream consumers, scheduled peaks, anything idle most of the time |

> ⚠️ **Warning:** Don't create your own HPA for a Deployment that has a ScaledObject: two HPAs on one target fight.
> Delete page 02's HPA if you point KEDA at `storefront`.

---

## Try it

> 🧪 **Try it:** Do the [Before you start](README.md#before-you-start) block first. This page creates an SQS queue, an
> IAM policy and a Pod Identity association; step 7 removes them.

**1. Give KEDA's operator an AWS identity, *then* install KEDA** (the association must exist before the Pod starts):

```bash
export QUEUE=bookstore-orders
QUEUE_URL=$(aws sqs create-queue --queue-name $QUEUE --region $REGION --query QueueUrl --output text)
QUEUE_ARN=$(aws sqs get-queue-attributes --queue-url $QUEUE_URL --region $REGION \
  --attribute-names QueueArn --query Attributes.QueueArn --output text)
echo "$QUEUE_URL"

cat > /tmp/keda-sqs-read.json <<EOF
{"Version":"2012-10-17","Statement":[{"Effect":"Allow",
  "Action":["sqs:GetQueueAttributes","sqs:GetQueueUrl"],"Resource":"${QUEUE_ARN}"}]}
EOF
aws iam create-policy --policy-name keda-sqs-read --policy-document file:///tmp/keda-sqs-read.json \
  --query Policy.Arn --output text

eksctl create podidentityassociation --cluster $CLUSTER --region $REGION \
  --namespace keda --service-account-name keda-operator \
  --role-name ${CLUSTER}-keda-operator \
  --permission-policy-arns arn:aws:iam::${ACCOUNT_ID}:policy/keda-sqs-read

helm upgrade --install keda keda --repo https://kedacore.github.io/charts --version 2.21.1 \
  --namespace keda --create-namespace --wait --timeout 5m
kubectl get pods -n keda
```

Expected: the queue URL, the policy ARN, the association, and three `Running` Pods: `keda-operator-…`,
`keda-operator-metrics-apiserver-…` and `keda-admission-webhooks-…`. `keda-operator` showing `RESTARTS 1` is
normal: it restarts once while its webhook certificates are generated on first install (seen on EKS 2026-12-12).

**2. A worker that starts at zero:**

```bash
kubectl apply -n shop -f - <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata: {name: order-worker, labels: {app: order-worker}}
spec:
  replicas: 0                          # KEDA decides from here on
  selector: {matchLabels: {app: order-worker}}
  template:
    metadata: {labels: {app: order-worker}}
    spec:
      containers:
        - name: worker
          image: busybox:1.36
          command: ["sh", "-c", "echo 'processing orders…'; sleep 3600"]   # stands in for a real consumer
          resources:
            requests: {cpu: 10m, memory: 16Mi}
            limits:   {memory: 32Mi}
EOF
```

**3. Scale it on the queue:**

```bash
kubectl apply -n shop -f - <<EOF
apiVersion: keda.sh/v1alpha1
kind: TriggerAuthentication
metadata: {name: keda-aws}
spec:
  podIdentity:
    provider: aws
---
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata: {name: order-worker}
spec:
  scaleTargetRef: {name: order-worker}   # the Deployment
  minReplicaCount: 0
  maxReplicaCount: 10
  pollingInterval: 10                    # lab value; default 30 s
  cooldownPeriod: 60                     # lab value; default 300 s
  triggers:
    - type: aws-sqs-queue
      authenticationRef: {name: keda-aws}
      metadata:
        queueURL: ${QUEUE_URL}
        queueLength: "5"
        awsRegion: ${REGION}
EOF
sleep 20
kubectl get scaledobject order-worker -n shop
kubectl get hpa -n shop
```

Expected: `READY True`, `ACTIVE False` (queue empty), and an HPA named `keda-hpa-order-worker` that KEDA created.
`kubectl get deploy order-worker -n shop` shows `0/0`.

**4. Black Friday: 42 orders arrive.**

```bash
for i in $(seq 1 42); do
  aws sqs send-message --queue-url $QUEUE_URL --region $REGION --message-body "order-$i" >/dev/null
done
aws sqs get-queue-attributes --queue-url $QUEUE_URL --region $REGION \
  --attribute-names ApproximateNumberOfMessages --query Attributes --output text
kubectl get deployment order-worker -n shop -w
```

Expected: `42`, then within ~30–60 s the Deployment goes `0 → 1` (KEDA activation) and then to **`9`** (the HPA:
`ceil(42 / 5)`). Press `Ctrl+C`.

```bash
kubectl get hpa keda-hpa-order-worker -n shop
```

Expected: `TARGETS 4667m/5 (avg)` or similar: 42 messages ÷ 9 replicas ≈ 4.67 per replica, under the target of 5.

**5. The queue drains → back to zero.** Our fake worker doesn't consume, so purge the queue:

```bash
aws sqs purge-queue --queue-url $QUEUE_URL --region $REGION
kubectl get deployment order-worker -n shop -w
```

Expected: after the HPA's scale-down window the count drops, and after `cooldownPeriod` (60 s) with an empty queue,
**`0/0`**. SQS reports approximate counts, so allow a minute or two. Press `Ctrl+C`.

**6. A schedule instead of a queue.** Replace the trigger with a cron window that is "on" for 2 minutes out of every 4:

```bash
kubectl patch scaledobject order-worker -n shop --type=merge -p '{"spec":{"triggers":[{"type":"cron",
  "metadata":{"timezone":"Etc/UTC","start":"*/4 * * * *","end":"2-59/4 * * * *","desiredReplicas":"3"}}]}}'
for i in $(seq 1 10); do echo "$(date -u +%T) replicas=$(kubectl get deploy order-worker -n shop -o jsonpath='{.status.replicas}')"; sleep 30; done
```

Expected: `replicas=3` during minutes 0–1, 4–5, 8–9… of each hour, and back to `0` (empty) after each window plus
the cooldown. In real life: `start: "0 9 * * 1-5"`, `end: "0 18 * * 1-5"`.

> **Note:** When tested (2026-12-12), the **first** window right after the patch briefly showed `replicas=9`, the old
> queue-based answer: the HPA still had the SQS metric for a moment. From the next window on it was exactly `3`. If
> you see a leftover number like that, wait for the next window.

**7. Clean up:**

```bash
kubectl delete scaledobject order-worker -n shop
kubectl delete triggerauthentication keda-aws -n shop
kubectl delete deployment order-worker -n shop
helm uninstall keda -n keda
kubectl delete namespace keda
eksctl delete podidentityassociation --cluster $CLUSTER --region $REGION \
  --namespace keda --service-account-name keda-operator
aws iam delete-policy --policy-arn arn:aws:iam::${ACCOUNT_ID}:policy/keda-sqs-read
aws sqs delete-queue --queue-url $QUEUE_URL --region $REGION
```

---

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| KEDA installed **before** the Pod Identity association | ScaledObject `READY False`; operator logs `AccessDenied` / `no EC2 IMDS role found` | `kubectl rollout restart deployment/keda-operator -n keda` |
| Policy on the worker's role, not the operator's | Same as above | With `provider: aws`, the **operator** reads the queue |
| Your own HPA plus a ScaledObject on one Deployment | Replicas flap; KEDA reports a conflict | One autoscaler per workload |
| `cooldownPeriod` too short for slow consumers | Workers scale to 0 mid-batch | Size it to your longest job, or use a `ScaledJob` for run-to-completion work |
| Expecting exact counts from SQS | Replicas off by one for a minute | `ApproximateNumberOfMessages` is approximate by design |
| Scaling a web tier to zero | First request after idle waits for a cold start, or fails | Keep `minReplicaCount ≥ 1` for anything users wait on |

---

## Quick recap

- **KEDA** scales on **events** (queues, streams, schedules, metrics) and down to **zero**.
- A **ScaledObject** → KEDA creates an **HPA** for 1 ↔ N and handles **0 ↔ 1** itself.
- `aws-sqs-queue`: **desired = ceil(messages ÷ queueLength)**.
- On EKS, authenticate with **`TriggerAuthentication` + `provider: aws`**: the operator's ServiceAccount gets an IAM
  role through **Pod Identity**.
- `cron` scales for known peaks; `cooldownPeriod` controls how long to wait before going to zero.
- One autoscaler per workload.

**Next problem:** KEDA asked for 9 workers, the HPA for 8 storefronts. Each Pod has requests, and our **3 nodes** have
only so much allocatable CPU and room for 17 Pods each. Past that, new Pods sit **`Pending`** forever, and at night
the nodes stay up, idle and billed. Pods scale; now **nodes** must too. → [05 · Node Autoscaling](05-node-autoscaling.md)

---

## 📚 Official documentation

| Reference | What it adds |
|---|---|
| [KEDA: Concepts / Scaling Deployments](https://keda.sh/docs/2.21/concepts/scaling-deployments/) | ScaledObject fields, activation and cooldown |
| [KEDA scaler: AWS SQS Queue](https://keda.sh/docs/2.21/scalers/aws-sqs/) | Every SQS trigger option |
| [KEDA scaler: Cron](https://keda.sh/docs/2.21/scalers/cron/) | Schedule syntax and time zones |
| [KEDA authentication provider: AWS (EKS Pod Identity)](https://keda.sh/docs/2.21/authentication-providers/aws/) | `podIdentity.provider: aws` and `identityOwner` |
| [Horizontal Pod Autoscaling: external metrics](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/#scaling-on-custom-metrics) | How the HPA consumes the metrics KEDA serves |

*Links verified 2026-12-12.*

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[03 VPA](03-vertical-pod-autoscaler.md)** | [Module 5](README.md) · [🏠 Reference home](../README.md) | **[05 Node Autoscaling](05-node-autoscaling.md)** ▶ |
