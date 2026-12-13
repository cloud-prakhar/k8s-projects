# 05 · Node Autoscaling

[⬅ Module 5](README.md) · Page 5 of 6 · [🏠 Reference home](../README.md)

[01 Requests & Limits](01-requests-limits-and-qos.md) › [02 HPA](02-horizontal-pod-autoscaler.md) › [03 VPA](03-vertical-pod-autoscaler.md) › [04 KEDA](04-event-driven-scaling-with-keda.md) › **05 Node Autoscaling** › [06 Scale Safely](06-scale-safely.md)

---

## The problem: Pods scale, nodes don't

The HPA and KEDA happily ask for more Pods. Each Pod has **requests**, and our node group has a fixed **3 nodes**:

| Situation | Result |
|---|---|
| The sum of requests exceeds what 3 nodes can allocate | New Pods: `Pending`, `0/3 nodes are available: 3 Insufficient cpu` |
| The 17-Pods-per-`t3.medium` limit is reached | `Pending`: `Too many pods` |
| Load drops at night | Pods scale down, the nodes **don't**: three EC2 instances running nearly empty |
| You raise the node group size by hand | Someone has to be awake, and remember to lower it again |

The missing layer is a controller that **watches for `Pending` Pods** and adds EC2 capacity, and **removes** nodes
nobody needs. On EKS that's the **Cluster Autoscaler**, **Karpenter**, or **EKS Auto Mode**.

---

## The idea in one picture

```mermaid
sequenceDiagram
    autonumber
    participant HPA as HPA / KEDA
    participant S as kube-scheduler
    participant CA as Cluster Autoscaler
    participant ASG as EC2 Auto Scaling group (node group)
    participant N as New EC2 node
    HPA->>S: 8 new Pods (500m CPU each)
    S-->>S: no node fits - Pods stay Pending (Insufficient cpu)
    CA->>S: sees unschedulable Pods (every 10 s)
    CA->>CA: simulates - would one more t3.medium fit them? yes
    CA->>ASG: SetDesiredCapacity 3 → 5 (capped at maxSize)
    ASG->>N: launch instances (≈ 1–2 min)
    N->>S: node Ready - Pending Pods scheduled
    Note over CA,ASG: Later the load drops and a node stays under 50% requested for 10 min
    CA->>N: cordon and drain it (respecting PodDisruptionBudgets)
    CA->>ASG: TerminateInstanceInAutoScalingGroup, desired - 1
```

Node autoscalers react to **requests** of **Pending Pods**, not to CPU usage. A node that's 100% busy but has room in
its requests gets no help; a node that's idle but full of requests looks "used". Page 01 is the foundation again.

---

## How it works

### Three options on EKS

| | **Cluster Autoscaler (CA)** | **Karpenter** | **EKS Auto Mode** |
|---|---|---|---|
| What it scales | Existing **node groups** (Auto Scaling groups), up to their `maxSize` | Launches **individual EC2 instances** directly, choosing the type per batch of Pods | AWS runs Karpenter-based provisioning **for you** |
| Instance types | Fixed per node group | Any type allowed by a `NodePool` (e.g. "c, m, r families, spot or on-demand") | Managed `NodePools` |
| Speed | Minutes (ASG round-trip) | Usually faster (calls EC2 Fleet directly) | Same as Karpenter |
| Consolidation (repacking Pods onto fewer, cheaper nodes) | Scale-down of under-used nodes only | ✅ Active consolidation | ✅ |
| Who installs/patches it | You (Helm) | You (Helm, IAM, SQS interruption queue) | AWS |
| Best for | Simple, predictable node groups; this lab | Most production EKS clusters today | Teams who want AWS to own the data plane |

This page runs **Cluster Autoscaler** hands-on (it works with the lab's managed node group as-is) and shows the
Karpenter equivalent.

### How Cluster Autoscaler finds your node groups

EKS **managed node groups** tag their Auto Scaling groups automatically with:

```
k8s.io/cluster-autoscaler/enabled = true
k8s.io/cluster-autoscaler/<cluster-name> = owned
```

With `autoDiscovery.clusterName` set, CA looks for exactly those tags, and scales each group between its **minSize**
and **maxSize** (our lab: 2 and 5).

### Scale-down rules (defaults)

| Rule | Default | Lab value below |
|---|---|---|
| A node is "unneeded" when the sum of its Pods' requests is below… | 50% of allocatable | 50% |
| …for at least | 10 minutes (`scale-down-unneeded-time`) | 2 minutes |
| No scale-down for this long after a scale-up | 10 minutes (`scale-down-delay-after-add`) | 2 minutes |
| Pods that **block** removal | PDB would be violated · local storage (`emptyDir`, unless allowed) · kube-system Pods without a PDB · annotation `cluster-autoscaler.kubernetes.io/safe-to-evict: "false"` | — |

### Karpenter in one manifest

With Karpenter you describe **what kind of capacity is allowed**, not node groups:

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: general
spec:
  template:
    spec:
      requirements:
        - {key: karpenter.sh/capacity-type,        operator: In, values: [spot, on-demand]}
        - {key: karpenter.k8s.aws/instance-category, operator: In, values: [c, m, r]}
        - {key: kubernetes.io/arch,                operator: In, values: [amd64, arm64]}
      nodeClassRef: {group: karpenter.k8s.aws, kind: EC2NodeClass, name: default}   # AMI, subnets, SGs
  limits:
    cpu: "100"                                   # never more than 100 vCPU in total
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 1m
```

Karpenter then picks the **cheapest instance type that fits** each batch of Pending Pods, and keeps repacking.
Installing it needs IAM roles, an SQS queue for spot interruptions and an `EC2NodeClass`: follow the official guide
linked below.

> 🎯 **Interview:** *"HPA vs Cluster Autoscaler?"* The HPA changes the number of **Pods** based on **metrics**. The
> Cluster Autoscaler changes the number of **nodes** based on **Pending Pods' requests**. They work together: HPA
> creates Pods, CA makes room for them.

---

## Try it

> 🧪 **Try it:** Do the [Before you start](README.md#before-you-start) block first. This page **adds EC2 instances**:
> finish step 7 so the node group shrinks back and the IAM pieces are removed.

**1. Look at the node group's limits and its auto-discovery tags:**

```bash
NG=$(aws eks list-nodegroups --cluster-name $CLUSTER --region $REGION --query 'nodegroups[0]' --output text)
aws eks describe-nodegroup --cluster-name $CLUSTER --nodegroup-name $NG --region $REGION \
  --query 'nodegroup.scalingConfig' --output table
ASG=$(aws eks describe-nodegroup --cluster-name $CLUSTER --nodegroup-name $NG --region $REGION \
  --query 'nodegroup.resources.autoScalingGroups[0].name' --output text)
aws autoscaling describe-tags --region $REGION --filters Name=auto-scaling-group,Values=$ASG \
  --query "Tags[?starts_with(Key,'k8s.io/cluster-autoscaler')].[Key,Value]" --output table
```

Expected on the lab cluster: `desiredSize 3`, `minSize 2`, `maxSize 5`, and the two `k8s.io/cluster-autoscaler/…`
tags (`…/enabled = true` and `…/<cluster> = owned`). EKS managed node groups add those tags for you. Using your own
cluster? Note your three numbers: the room CA has is `maxSize − desiredSize`, and you'll restore `desiredSize` in
step 7.

> ⚠️ **Warning:** If `maxSize` equals `desiredSize`, the autoscaler has no room to add nodes. In your own cluster,
> raise it with `eksctl scale nodegroup --cluster $CLUSTER --name $NG --nodes-max 5`.

**2. Fill the cluster until Pods go Pending.** Each `inflate` Pod requests half a CPU and does nothing:

```bash
kubectl apply -n shop -f - <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata: {name: inflate}
spec:
  replicas: 0
  selector: {matchLabels: {app: inflate}}
  template:
    metadata: {labels: {app: inflate}}
    spec:
      terminationGracePeriodSeconds: 0
      containers:
        - name: pause
          image: registry.k8s.io/pause:3.10       # a container that only sleeps
          resources:
            requests: {cpu: 500m, memory: 64Mi}
EOF
kubectl scale deployment inflate -n shop --replicas=10
sleep 15
kubectl get pods -n shop -l app=inflate --field-selector=status.phase=Pending
kubectl describe pod -n shop -l app=inflate | grep -m1 -A1 FailedScheduling
```

Expected: several Pods `Pending` with `Insufficient cpu`. Nobody is coming to help: no autoscaler yet. **10 × 500m =
5 CPU** of requests won't fit into the leftover room on 3 × 1930m nodes.

**3. Give Cluster Autoscaler an IAM role** (it calls the Auto Scaling and EC2 APIs):

```bash
cat > /tmp/ca-policy.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {"Effect": "Allow",
     "Action": ["autoscaling:DescribeAutoScalingGroups", "autoscaling:DescribeAutoScalingInstances",
                "autoscaling:DescribeLaunchConfigurations", "autoscaling:DescribeScalingActivities",
                "autoscaling:DescribeTags", "ec2:DescribeImages", "ec2:DescribeInstanceTypes",
                "ec2:DescribeLaunchTemplateVersions", "ec2:GetInstanceTypesFromInstanceRequirements",
                "eks:DescribeNodegroup"],
     "Resource": "*"},
    {"Effect": "Allow",
     "Action": ["autoscaling:SetDesiredCapacity", "autoscaling:TerminateInstanceInAutoScalingGroup"],
     "Resource": "*",
     "Condition": {"StringEquals": {"aws:ResourceTag/k8s.io/cluster-autoscaler/enabled": "true"}}}
  ]
}
EOF
aws iam create-policy --policy-name ${CLUSTER}-cluster-autoscaler \
  --policy-document file:///tmp/ca-policy.json --query Policy.Arn --output text
eksctl create podidentityassociation --cluster $CLUSTER --region $REGION \
  --namespace kube-system --service-account-name cluster-autoscaler \
  --role-name ${CLUSTER}-cluster-autoscaler \
  --permission-policy-arns arn:aws:iam::${ACCOUNT_ID}:policy/${CLUSTER}-cluster-autoscaler
```

The `Condition` lets CA **change** only Auto Scaling groups tagged for the autoscaler: it can read everything, but
resize only node groups that opted in.

**4. Install Cluster Autoscaler** (its image version must match the cluster's Kubernetes minor version):

```bash
K8S_MINOR=$(kubectl version -o json | python3 -c "import json,sys;v=json.load(sys.stdin)['serverVersion'];print(v['major']+'.'+v['minor'].rstrip('+'))")
CA_TAG=v${K8S_MINOR}.0             # the first CA release for your minor (e.g. 1.37 → v1.37.0)
echo "cluster is $K8S_MINOR → Cluster Autoscaler $CA_TAG"
helm upgrade --install cluster-autoscaler cluster-autoscaler \
  --repo https://kubernetes.github.io/autoscaler --version 9.61.0 \
  --namespace kube-system \
  --set autoDiscovery.clusterName=$CLUSTER \
  --set awsRegion=$REGION \
  --set image.tag=$CA_TAG \
  --set rbac.serviceAccount.name=cluster-autoscaler \
  --set extraArgs.scale-down-unneeded-time=2m \
  --set extraArgs.scale-down-delay-after-add=2m \
  --set extraArgs.balance-similar-node-groups=true \
  --wait --timeout 5m
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-cluster-autoscaler
```

| Setting | Why |
|---|---|
| `image.tag=$CA_TAG` | CA is released **per Kubernetes minor version**, and a mismatched one can mis-schedule Pods in its simulations. `v<minor>.0` always exists once that minor is supported. 🏭 Use the newest patch from the [releases page](https://github.com/kubernetes/autoscaler/releases). |
| `rbac.serviceAccount.name=cluster-autoscaler` | Must match the Pod Identity association, or CA gets no AWS permissions |
| `scale-down-*=2m` | 🧪 Lab values so you see scale-down within minutes. 🏭 Keep the 10-minute defaults. |
| `balance-similar-node-groups` | Keep similar node groups (e.g. one per zone) the same size |

Expected: one `cluster-autoscaler-aws-cluster-autoscaler-…` Pod `Running`.

**5. Watch it add nodes:**

```bash
kubectl logs -n kube-system -l app.kubernetes.io/name=aws-cluster-autoscaler --tail=200 | grep -iE "scale-up|Final scale-up plan|Setting asg"
kubectl get nodes -w
```

Expected: log lines like these (tested on a 2-node group with `maxSize: 3`, 2026-12-12):

```
"Final scale-up plan" scaleUpInfos="[{eks-ng-lab-1ad1… 2->3 (max: 3)}]"
Setting asg eks-ng-lab-1ad1… size to 3
```

Then, within about 1–2 minutes, one or two new nodes appear and become `Ready` (press `Ctrl+C`). Then:

```bash
kubectl get pods -n shop -l app=inflate --field-selector=status.phase=Pending
kubectl get pods -n shop -l app=inflate -o wide | awk '{print $7}' | sort | uniq -c
```

Expected: fewer (or no) Pending Pods, spread over the new nodes. If some remain Pending, the node group hit its
`maxSize`, and CA logs `"Skipping node group - max size reached"` every 10 seconds. That ceiling is your cost
protection.

**6. Remove the load and watch nodes go away:**

```bash
kubectl scale deployment inflate -n shop --replicas=0
kubectl get nodes -w
```

Expected: once a node has been under 50% requested for ~2 minutes (lab settings), CA puts the taint
`ToBeDeletedByClusterAutoscaler` on it. It shows as `SchedulingDisabled`, then the instance is terminated and the node
disappears. The group returns toward 3 nodes, never below `minSize`. This takes 3–6 minutes (4 when tested); press
`Ctrl+C` when done. To see which nodes CA picked:

```bash
kubectl get nodes -o custom-columns='NAME:.metadata.name,TAINTS:.spec.taints[*].key'
```

> **Note:** CA picks **any** underused node, not necessarily the newest one. If that node runs the Cluster
> Autoscaler Pod itself, CA gets evicted, restarts on another node, and carries on (seen on a cluster with
> `minSize: 1`). 🏭 In production, give critical add-ons a PodDisruptionBudget or the annotation
> `cluster-autoscaler.kubernetes.io/safe-to-evict: "false"` so CA moves them only when it's safe.

**7. Clean up** (wait until the node count is back where it started first):

```bash
kubectl delete deployment inflate -n shop
helm uninstall cluster-autoscaler -n kube-system
eksctl delete podidentityassociation --cluster $CLUSTER --region $REGION \
  --namespace kube-system --service-account-name cluster-autoscaler
aws iam delete-policy --policy-arn arn:aws:iam::${ACCOUNT_ID}:policy/${CLUSTER}-cluster-autoscaler
aws eks describe-nodegroup --cluster-name $CLUSTER --nodegroup-name $NG --region $REGION \
  --query 'nodegroup.scalingConfig.desiredSize'
```

Compare `desiredSize` with what step 1 printed (3 on the lab cluster). If it differs **either way**, set it back:
`eksctl scale nodegroup --cluster $CLUSTER --name $NG --nodes 3`. Wait a minute and run the `describe-nodegroup` line
again, because the value can lag behind the Auto Scaling group.

> ⚠️ **Warning (seen when testing, 2026-12-12):** CA doesn't stop at "the size we started with". It keeps removing
> underused nodes **down to `minSize`**, including nodes that were there before you began. On a node group with
> `minSize: 1`, it removed one of the two original nodes a few minutes after the extra node was gone, and
> `describe-nodegroup` still said `2` for a short while. Uninstall CA as soon as the node count is back where it
> started, then check `kubectl get nodes` and the `desiredSize` once more.

---

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| CA image minor ≠ cluster minor | Odd scheduling simulation results, warnings in logs | `image.tag=v1.<cluster minor>.x` |
| ServiceAccount name ≠ Pod Identity association | Logs: `AccessDenied` / `failed to get ASGs` | Same name in Helm and in the association |
| `maxSize` = `desiredSize` | `max node group size reached`, Pods stay Pending | Raise `maxSize` |
| A Pod requesting more than any instance type offers | Pending forever; CA logs `pod didn't trigger scale-up` | Lower the request or add a bigger node group |
| Pods without requests | CA never sees a need for nodes; nodes overloaded | Requests (page 01) |
| Scale-down blocked | Node stays forever at low use; logs name the blocking Pod | A PDB, `emptyDir`, or a `safe-to-evict: "false"` annotation: fix or accept |
| Node group in one zone with zonal EBS volumes | New node in the wrong zone can't help a Pending StatefulSet Pod | One node group per zone + `balance-similar-node-groups`, or Karpenter |

---

## Quick recap

- Node autoscalers react to **Pending Pods' requests**, not to CPU usage.
- **Cluster Autoscaler** resizes **node groups** (ASGs) between `minSize` and `maxSize`, found by **tags**.
- It **scales down** nodes that are under-requested for a while, respecting **PDBs** and blockers.
- **Karpenter** launches the **right instance type per batch** and **consolidates**; **EKS Auto Mode** has AWS run it.
- CA needs an **IAM role** (Pod Identity) and an image matching the **cluster's minor version**.
- **HPA scales Pods, CA/Karpenter scale nodes**: together, capacity follows load end to end.

**Next problem:** everything now moves on its own: Pods appear and disappear, nodes are drained and terminated. Each
of those moments can **drop requests**: a Pod killed while still in the load balancer, a new Pod receiving traffic
before it's ready, a drain that takes the last two replicas at once, all replicas landing in one zone. Autoscaling is
only "smart" if it's **safe**. → [06 · Scale Safely](06-scale-safely.md)

---

## 📚 Official documentation

| Reference | What it adds |
|---|---|
| [Node Autoscaling (Kubernetes)](https://kubernetes.io/docs/concepts/cluster-administration/node-autoscaling/) | How node autoscalers work in general |
| [Scale cluster compute with Karpenter and Cluster Autoscaler (EKS)](https://docs.aws.amazon.com/eks/latest/userguide/autoscaling.html) | AWS's comparison and options, including Auto Mode |
| [Cluster Autoscaler on AWS](https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/cloudprovider/aws/README.md) | Auto-discovery, IAM policy, flags |
| [Cluster Autoscaler FAQ](https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/FAQ.md) | Scale-down rules and what blocks them |
| [Karpenter: Getting Started](https://karpenter.sh/docs/getting-started/) | Installing Karpenter on EKS |
| [Amazon EKS best practices: Cluster Autoscaler](https://docs.aws.amazon.com/eks/latest/best-practices/cas.html) | Production recommendations |

*Links verified 2026-12-12.*

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[04 KEDA](04-event-driven-scaling-with-keda.md)** | [Module 5](README.md) · [🏠 Reference home](../README.md) | **[06 Scale Safely](06-scale-safely.md)** ▶ |
