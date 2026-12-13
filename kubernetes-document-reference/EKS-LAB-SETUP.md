# ☁️ EKS Lab Setup — the cluster for Modules 3, 4 and 5

[🏠 Reference home](README.md) · Read this once, before [Module 3](03-secure-and-expose-apps/README.md)

[Module 1 — Control Room](01-control-room-for-containers/README.md) › [Module 2 — Deploy Apps](02-deploy-apps-the-kubernetes-way/README.md) › **☁️ EKS Lab Setup** › [Module 3 — Secure & Expose](03-secure-and-expose-apps/README.md) › [Module 4 — Stateful Apps](04-run-stateful-apps/README.md) › [Module 5 — Scale Smartly](05-scale-workloads-smartly/README.md)

---

## The problem: a laptop cluster can't show you the cloud

Modules 1 and 2 ran on Kind, a cluster inside Docker on your laptop. That was perfect for learning objects. The next
three modules teach things that only behave for real on a cloud cluster:

| Topic | What Kind gives you | What a real EKS cluster gives you |
|---|---|---|
| Exposing apps | A port on `localhost` | A real AWS **load balancer** with a public DNS name |
| Pods calling AWS | Nothing: there is no AWS | **IAM permissions** handed to one Pod, not the whole machine |
| Disks | A folder on your laptop | **EBS volumes** that live in **one availability zone** and can block a Pod from moving |
| Shared files | Nothing similar | **EFS**, a network file system many Pods can write at once |
| Adding machines | Impossible: Kind nodes are fixed | **Node autoscaling**: AWS starts and stops EC2 instances for you |

So Modules 3, 4 and 5 all run on **one small Amazon EKS cluster** that you create on this page.

> **Tip:** Two paths: create a fresh cluster with steps 1–8 (**Option A**, recommended), or reuse a lab cluster you
> already have with [Option B](#option-b--use-an-eks-cluster-you-already-have). Either way, the table
> [Everything the pages install](#everything-the-pages-install-and-how-to-remove-it) lists each extra component a page
> adds, with its remove command.

> **Note:** **EKS** (Amazon Elastic Kubernetes Service) is Kubernetes where AWS runs the control plane for you. You
> never see the API server or etcd machines: AWS keeps them highly available across availability zones. You only
> manage the **worker nodes** (EC2 instances) and what runs on them.

---

## The idea in one picture

```mermaid
flowchart TB
    YOU["👩‍💻 You<br/>eksctl · kubectl · helm · aws"]:::external

    subgraph AWS["☁️ Your AWS account · region us-east-1"]
        direction TB
        CP["EKS control plane<br/>run and patched by AWS<br/>(API server · etcd · scheduler)"]:::control
        subgraph VPC["VPC 192.168.0.0/16 (created by eksctl)"]
            direction LR
            subgraph AZA["Availability zone A"]
                N1["EC2 node 1<br/>t3.medium"]:::pod
            end
            subgraph AZB["Availability zone B"]
                N2["EC2 node 2<br/>t3.medium"]:::pod
            end
            subgraph AZC["Availability zone C"]
                N3["EC2 node 3<br/>t3.medium"]:::pod
            end
        end
        ADD["Add-ons on every node<br/>VPC CNI (+ NetworkPolicy) · CoreDNS · kube-proxy<br/>Pod Identity agent · EBS CSI · Metrics Server"]:::network
        LBC["AWS Load Balancer Controller<br/>(installed with Helm, step 7)"]:::workload
        IAM["IAM role for the controller<br/>(EKS Pod Identity)"]:::config
    end

    YOU -->|"eksctl create cluster"| CP
    CP --> N1 & N2 & N3
    ADD -.-> N1 & N2 & N3
    IAM -.-> LBC

    classDef external fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0c4a6e
    classDef network  fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef workload fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12
    classDef pod      fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    classDef config   fill:#fce7f3,stroke:#db2777,stroke-width:2px,color:#831843
    classDef control  fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a
```

---

## How it works

### What `eksctl` does for you

**eksctl** is the official command-line tool for EKS. You give it one YAML file describing the cluster; it turns that
into **CloudFormation stacks** (AWS's own "desired state" engine) and waits until everything exists.

| eksctl creates… | Why we need it |
|---|---|
| A **VPC** with public and private subnets in 3 availability zones | The private network the nodes and Pods live in. Public subnets are tagged so load balancers can find them. |
| The **EKS control plane** | The Kubernetes brain, run by AWS |
| A **managed node group** of 3 × `t3.medium` | The worker machines. "Managed" means AWS handles their creation, draining and replacement. |
| **Add-ons** (VPC CNI, CoreDNS, kube-proxy, Pod Identity agent, EBS CSI driver, Metrics Server) | Networking, DNS, AWS permissions for Pods, disks, and CPU/memory metrics |
| An **IAM role + Pod Identity association** for the load balancer controller | Lets one Pod, and only that Pod, create load balancers in your account |
| A **kubeconfig** entry | So `kubectl` can talk to the new cluster |

### ⚠️ What it costs

| Item | Approx. price (us-east-1) | When |
|---|---|---|
| EKS control plane | ~$0.10 / hour | While the cluster exists |
| 3 × t3.medium nodes | ~$0.12 / hour | While the cluster exists (more if Module 5 scales out) |
| Each load balancer (ALB / NLB) | ~$0.02–0.03 / hour | While a Service or Ingress that created it exists |
| EBS volumes / EFS | A few cents per GB-month | While PVCs exist |

A full day of practice is roughly **$3–5**. Leaving it running for a month is roughly **$170+**.

> ⚠️ **Warning:** **Delete the cluster the same day.** And read [Clean up](#clean-up-do-this-every-time) first:
> load balancers and volumes created *by Kubernetes* must be deleted *through Kubernetes* before the cluster is
> deleted, or they are orphaned and keep billing with nothing left that knows they exist.

> 🧪 **Demo vs 🏭 production:** to keep cost down this lab has **no NAT gateway** and puts nodes in **public subnets**
> so they can pull images. 🏭 In production, nodes live in **private subnets** and reach the internet through a NAT
> gateway or VPC endpoints.

---

## Try it

### Step 1 — Install the tools (both options)

| Tool | Check it works | Install guide |
|---|---|---|
| AWS CLI v2 | `aws --version` | [AWS CLI install](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) |
| eksctl | `eksctl version` | [eksctl install](https://eksctl.io/installation/) |
| kubectl | `kubectl version --client` | [Install kubectl](https://kubernetes.io/docs/tasks/tools/) |
| Helm 3 | `helm version` | [Installing Helm](https://helm.sh/docs/intro/install/) |

> **Note:** **Helm** is a package manager for Kubernetes. A **chart** is a bundle of templated YAML; `helm install`
> fills in your settings and applies it. We use it for add-ons that AWS doesn't ship as EKS add-ons.

### Step 2 — Check *which* AWS account you are in

```bash
export AWS_PROFILE=<your-lab-profile>     # skip if you use the default profile
aws sts get-caller-identity
```

**What it does:** asks AWS "who am I?". **Expected output:** JSON with `Account`, `UserId` and `Arn`.

> ⚠️ **Warning:** Use a **lab / sandbox account**, never a production one. Everything on these pages creates and
> deletes real AWS resources.

### Step 3 — Set the variables every page uses

```bash
export CLUSTER=reference-lab
export REGION=us-east-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
echo "$CLUSTER in $REGION, account $ACCOUNT_ID"
```

> **Tip:** Open a new terminal later? Run this block again. Every page in Modules 3–5 uses `$CLUSTER`, `$REGION`
> and `$ACCOUNT_ID`.

### Step 4 — Write the cluster file

Save this as `eks-reference-lab.yaml` in any folder:

```yaml
# eks-reference-lab.yaml
# WHY: one cluster that can demonstrate everything in Modules 3–5:
#      load balancers, Pod-level AWS permissions, NetworkPolicy, EBS/EFS storage,
#      metrics-based autoscaling and node autoscaling.
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: reference-lab
  region: us-east-1               # must match $REGION
  version: "1.36"                 # Kubernetes version
  tags:
    purpose: kubernetes-reference-lab   # find everything this lab created in the console

accessConfig:
  # Who may use the cluster is managed by "access entries" in the EKS API
  # (Module 3 · page 03). Your own identity is added as cluster admin automatically.
  authenticationMode: API_AND_CONFIG_MAP

vpc:
  nat:
    gateway: Disable              # 🧪 lab saving: no NAT gateway (see the callout above)

iam:
  # EKS Pod Identity: map ONE Kubernetes ServiceAccount to ONE IAM role.
  # Explained in Module 3 · page 04.
  podIdentityAssociations:
    - namespace: kube-system
      serviceAccountName: aws-load-balancer-controller
      createServiceAccount: true
      wellKnownPolicies:
        awsLoadBalancerController: true   # eksctl knows the exact IAM policy this controller needs

addons:
  - name: vpc-cni                 # Pods get real VPC IP addresses
    resolveConflicts: overwrite   # required when configurationValues are set
    configurationValues: |-
      enableNetworkPolicy: "true"
    # ↑ quoted on purpose: the add-on expects the STRING "true".
    #   Without this line, NetworkPolicies are accepted but NEVER enforced (Module 3 · page 05).
  - name: coredns                 # cluster DNS
  - name: kube-proxy              # Service routing rules on every node
  - name: eks-pod-identity-agent  # hands AWS credentials to Pods (Module 3 · page 04)
  - name: aws-ebs-csi-driver      # creates EBS disks for PVCs (Module 4)
    useDefaultPodIdentityAssociations: true   # gives the driver its own IAM role
  - name: metrics-server          # CPU/memory metrics for kubectl top and autoscaling (Module 5)

managedNodeGroups:
  - name: workers
    instanceType: t3.medium       # 2 vCPU · 4 GiB RAM · up to 17 Pods (VPC CNI limit)
    desiredCapacity: 3            # one node per availability zone
    minSize: 2
    maxSize: 5                    # headroom for node autoscaling (Module 5 · page 05)
    volumeSize: 20
    volumeType: gp3
    privateNetworking: false      # 🧪 public subnets, because there is no NAT
    labels:
      lab/pool: general
```

| Field | Why it's there |
|---|---|
| `version: "1.36"` | The Kubernetes version. Quoted, so YAML doesn't read `1.30` as the number `1.3`. |
| `accessConfig.authenticationMode` | Turns on **access entries**: IAM identities are mapped to Kubernetes permissions through the EKS API |
| `iam.podIdentityAssociations` | Pre-creates the IAM role the load balancer controller needs |
| `enableNetworkPolicy: "true"` | Makes the VPC CNI actually *enforce* NetworkPolicy objects |
| `aws-ebs-csi-driver` | Without it, every PersistentVolumeClaim stays `Pending` forever |
| `metrics-server` | Without it, `kubectl top` fails and autoscalers show `<unknown>` |
| `maxSize: 5` | The node group may grow to 5 nodes when Module 5 needs more room |

### Step 5 — Preview, then create (15–20 minutes)

```bash
eksctl create cluster --config-file eks-reference-lab.yaml --dry-run | head -30   # prints the plan, creates nothing
eksctl create cluster --config-file eks-reference-lab.yaml
```

**Expected output**, at the end:

```
created pod identity association for service account "aws-load-balancer-controller" in namespace "kube-system"
all EKS cluster resources for "reference-lab" have been created
EKS cluster "reference-lab" in "us-east-1" region is ready
```

**If it fails:** `AlreadyExistsException` means a cluster or stack with that name exists (`eksctl get cluster
--region $REGION`). `VpcLimitExceeded` means the account is at its VPC quota: delete an unused VPC. A failed create
leaves stacks behind; `eksctl delete cluster --config-file eks-reference-lab.yaml` removes them.

### Step 6 — Give the context a short name and check it

eksctl adds a kube-context with a long name. Give it a short, unmistakable one:

```bash
aws eks update-kubeconfig --name $CLUSTER --region $REGION --alias reference-lab --user-alias reference-lab
kubectl config use-context reference-lab
kubectl config current-context
kubectl get nodes -L topology.kubernetes.io/zone
```

**Expected output:**

```
reference-lab
NAME                             STATUS   ROLES    AGE   VERSION               ZONE
ip-192-168-12-34.ec2.internal    Ready    <none>   5m    v1.36.x-eks-…         us-east-1a
ip-192-168-45-67.ec2.internal    Ready    <none>   5m    v1.36.x-eks-…         us-east-1b
ip-192-168-78-90.ec2.internal    Ready    <none>   5m    v1.36.x-eks-…         us-east-1c
```

Three nodes, **three different zones**. Module 4 depends on that.

> ⚠️ **Warning:** If you also have access to other clusters, **always check `kubectl config current-context` before
> any command that creates or deletes something.** A wrong context is the most common way people break a cluster they
> did not mean to touch.

### Step 7 — Install the AWS Load Balancer Controller

**What:** a controller (a Pod in `kube-system`) that watches Services and Ingresses and creates **AWS load
balancers** for them. **Why:** without it, an Ingress does nothing at all on EKS. **How:**

```bash
VPC_ID=$(aws eks describe-cluster --name $CLUSTER --region $REGION \
           --query cluster.resourcesVpcConfig.vpcId --output text)
helm repo add eks https://aws.github.io/eks-charts
helm repo update eks
helm upgrade --install aws-load-balancer-controller eks/aws-load-balancer-controller \
  --version 3.5.0 --namespace kube-system \
  --set clusterName=$CLUSTER \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=$REGION \
  --set vpcId="$VPC_ID" \
  --wait --timeout 5m
kubectl get deployment aws-load-balancer-controller -n kube-system
kubectl get ingressclass
```

| Flag | Meaning |
|---|---|
| `--version 3.5.0` | Pins the chart version. Never install "whatever is newest" on a cluster you care about. |
| `serviceAccount.create=false` | Reuse the ServiceAccount eksctl created **with** its IAM role. Letting Helm create a new one would give the controller no AWS permissions. |
| `vpcId`, `region` | Tells the controller where to create load balancers without asking the EC2 metadata service |
| `--wait` | Don't return until the controller Pods are Ready |

**Expected output:**

```
NAME                           READY   UP-TO-DATE   AVAILABLE   AGE
aws-load-balancer-controller   2/2     2            2           40s
NAME   CONTROLLER            PARAMETERS   AGE
alb    ingress.k8s.aws/alb   <none>       40s
```

### Step 8 — Final health check

```bash
kubectl get pods -n kube-system
kubectl top nodes
```

Expected: every Pod `Running` (`aws-node`, `coredns`, `ebs-csi-*`, `eks-pod-identity-agent`, `kube-proxy`,
`metrics-server`, `aws-load-balancer-controller`), and `kubectl top nodes` prints CPU and memory per node.
`error: Metrics API not available` right after creation is normal: wait a minute and retry.

**You're ready for [Module 3](03-secure-and-expose-apps/README.md).**

---

## Option B — use an EKS cluster you already have

Already have a lab cluster (for example one made from a course template)? You don't need a new one. Bring it up to
the same state as steps 4–8. Every command below was run on an existing EKS 1.37 cluster on 2026-12-12.

> ⚠️ **Warning:** Do this only on a **lab** cluster you own. These commands change cluster-wide add-ons.

**B1. Point your tools at it.**

```bash
export CLUSTER=<your-cluster-name> REGION=<its-region>
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
aws eks update-kubeconfig --name $CLUSTER --region $REGION --alias reference-lab --user-alias reference-lab
kubectl config current-context                 # reference-lab
aws eks list-addons --cluster-name $CLUSTER --region $REGION
kubectl get nodes -L topology.kubernetes.io/zone
```

`--user-alias` gives the credentials entry its own name, so a later `update-kubeconfig` for another role (Module 3 ·
page 03) can't overwrite it. Note how many **zones** your nodes are in: two zones work everywhere, with small
differences that each page calls out.

**B2. Add the missing add-ons.** Run only the lines for add-ons the list above doesn't show:

```bash
eksctl create addon --cluster $CLUSTER --region $REGION --name eks-pod-identity-agent
eksctl create addon --cluster $CLUSTER --region $REGION --name aws-ebs-csi-driver \
  --auto-apply-pod-identity-associations       # creates the driver's IAM role and association
eksctl create addon --cluster $CLUSTER --region $REGION --name metrics-server
for A in eks-pod-identity-agent aws-ebs-csi-driver metrics-server; do
  aws eks wait addon-active --cluster-name $CLUSTER --addon-name $A --region $REGION && echo "$A ACTIVE"
done
```

Install the Pod Identity agent **first**: the EBS driver's association does nothing without it.

**B3. Turn on NetworkPolicy enforcement in the VPC CNI.** First check whether the CNI uses an IAM role (IRSA):

```bash
CNI_ROLE=$(aws eks describe-addon --cluster-name $CLUSTER --addon-name vpc-cni --region $REGION \
  --query addon.serviceAccountRoleArn --output text)
echo "CNI role: $CNI_ROLE"                     # "None" = the CNI uses the node role
aws eks describe-addon --cluster-name $CLUSTER --addon-name vpc-cni --region $REGION \
  --query addon.configurationValues --output text   # save this: it's what you restore later

if [ "$CNI_ROLE" = "None" ]; then
  aws eks update-addon --cluster-name $CLUSTER --addon-name vpc-cni --region $REGION \
    --configuration-values '{"enableNetworkPolicy":"true"}' --resolve-conflicts PRESERVE
else
  aws eks update-addon --cluster-name $CLUSTER --addon-name vpc-cni --region $REGION \
    --configuration-values '{"enableNetworkPolicy":"true"}' --resolve-conflicts PRESERVE \
    --service-account-role-arn "$CNI_ROLE"     # keep the CNI's IAM role
fi
aws eks wait addon-active --cluster-name $CLUSTER --addon-name vpc-cni --region $REGION
kubectl rollout status daemonset/aws-node -n kube-system --timeout=300s
kubectl get pods -n kube-system -l k8s-app=aws-node     # every Pod 2/2 Running
```

> ⚠️ **Warning (learned the hard way):** If the CNI uses an IAM role (eksctl clusters usually do), **never** run
> `update-addon` with `--resolve-conflicts OVERWRITE` and no `--service-account-role-arn`. That combination
> **removes the role annotation** from the `aws-node` ServiceAccount. The node role has no CNI permissions, so new
> `aws-node` Pods go into `CrashLoopBackOff`, and new Pods get no IP address. To fix it, re-run the command above
> with the role ARN, then `kubectl delete pod -n kube-system -l k8s-app=aws-node`.

**B4. The load balancer controller's IAM role**, the same thing step 4's `iam:` block does:

```bash
cat > lbc-podid.yaml <<EOF
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig
metadata: {name: ${CLUSTER}, region: ${REGION}}
iam:
  podIdentityAssociations:
    - namespace: kube-system
      serviceAccountName: aws-load-balancer-controller
      createServiceAccount: true
      wellKnownPolicies: {awsLoadBalancerController: true}
EOF
eksctl create podidentityassociation -f lbc-podid.yaml
kubectl get serviceaccount aws-load-balancer-controller -n kube-system
```

**B5.** Continue with [Step 7](#step-7--install-the-aws-load-balancer-controller) (Helm install of the controller)
and [Step 8](#step-8--final-health-check). The **default StorageClass** (`gp3`) is created at the start of
[Module 4](04-run-stateful-apps/README.md#before-you-start).

**Undo Option B** (after the [per-page clean-ups](#everything-the-pages-install-and-how-to-remove-it)):

```bash
kubectl delete storageclass gp3 --ignore-not-found      # Module 4's default class
helm uninstall aws-load-balancer-controller -n kube-system
kubectl delete crd targetgroupbindings.elbv2.k8s.aws ingressclassparams.elbv2.k8s.aws \
  albtargetcontrolconfigs.elbv2.k8s.aws                  # helm uninstall leaves the chart's CRDs behind
eksctl delete podidentityassociation --cluster $CLUSTER --region $REGION \
  --namespace kube-system --service-account-name aws-load-balancer-controller
eksctl delete addon --cluster $CLUSTER --region $REGION --name aws-ebs-csi-driver   # also deletes its IAM role
eksctl delete addon --cluster $CLUSTER --region $REGION --name eks-pod-identity-agent
# Put the CNI back the way you found it: '{}' if configurationValues was empty, otherwise what you saved in B3.
aws eks update-addon --cluster-name $CLUSTER --addon-name vpc-cni --region $REGION \
  --configuration-values '{}' --resolve-conflicts PRESERVE \
  --service-account-role-arn "$CNI_ROLE"       # drop this line if CNI_ROLE was None
```

Only remove add-ons **you** added in B2. If an add-on was there before, leave it. Afterwards, check that every
`aws-node` Pod is `2/2 Running` and that the ServiceAccount still has its role:
`kubectl get sa aws-node -n kube-system -o jsonpath='{.metadata.annotations}'`.

---

## Everything the pages install, and how to remove it

Beyond the cluster itself, some pages install extra pieces. Each page's own clean-up step removes them. This table
lets you check nothing is left behind, or remove something if you skipped a clean-up.

| Page | Installs | Where / name | Remove with |
|---|---|---|---|
| [M3 · 03 RBAC & EKS access](03-secure-and-expose-apps/03-serviceaccounts-rbac-and-eks-access.md#try-it) | IAM role + access entry | role `bookstore-dev` | Page 03's clean-up step (`delete-access-entry`, `delete-role`) |
| [M3 · 04 Pod Identity](03-secure-and-expose-apps/04-eks-pod-identity.md#try-it) | S3 bucket, IAM policy + role, Pod Identity association | `bookstore-covers-…`, `bookstore-covers-read`, `bookstore-covers-reader` | Page 04's clean-up step |
| [Module 4 · Before you start](04-run-stateful-apps/README.md#before-you-start) | Default StorageClass | `StorageClass/gp3` | `kubectl delete storageclass gp3` |
| [M4 · 04 EFS](04-run-stateful-apps/04-shared-storage-with-efs.md#try-it) | EFS CSI add-on + IAM role, EFS file system, mount targets, security group | add-on `aws-efs-csi-driver`, role `${CLUSTER}-efs-csi-driver`, SG `${CLUSTER}-efs` | Step 7 for the file system, then `eksctl delete addon --name aws-efs-csi-driver` and `eksctl delete podidentityassociation --namespace kube-system --service-account-name efs-csi-controller-sa` |
| [M4 · 05 Snapshots](04-run-stateful-apps/05-volume-snapshots.md#try-it) | Snapshot controller add-on, VolumeSnapshotClass | add-on `snapshot-controller`, `ebs-snapshots` | `kubectl delete volumesnapshotclass ebs-snapshots`, then `eksctl delete addon --name snapshot-controller` |
| [M5 · 03 VPA](05-scale-workloads-smartly/03-vertical-pod-autoscaler.md#try-it) | Helm chart `vertical-pod-autoscaler` 0.18.0 + 2 CRDs | release `vpa` in `kube-system` | `helm uninstall vpa -n kube-system`, then delete the two `verticalpodautoscaler…` CRDs |
| [M5 · 04 KEDA](05-scale-workloads-smartly/04-event-driven-scaling-with-keda.md#try-it) | Helm chart `keda` 2.21.1, SQS queue, IAM policy + role, association | ns `keda`, queue `bookstore-orders`, policy `keda-sqs-read`, role `${CLUSTER}-keda-operator` | Page 04's step 7 |
| [M5 · 05 Node autoscaling](05-scale-workloads-smartly/05-node-autoscaling.md#try-it) | Helm chart `cluster-autoscaler` 9.61.0, IAM policy + role, association | release `cluster-autoscaler`, policy/role `${CLUSTER}-cluster-autoscaler` | Page 05's step 7 |

> **Tip:** Pod slots run out before CPU does. A t3.medium holds only **17 Pods**, and every add-on in this table adds
> 1–6 of them. On a 2-node cluster, remove what a finished page installed before you move on (for example EFS and the
> snapshot controller after Module 4). Otherwise new Pods sit `Pending` with `Too many pods`.

**Final check that nothing is left** (all should print nothing, or only things that existed before you started):

```bash
helm list -A
aws eks list-pod-identity-associations --cluster-name $CLUSTER --region $REGION --query 'associations[].serviceAccount'
aws iam list-roles --query "Roles[?starts_with(RoleName,'bookstore') || starts_with(RoleName,'${CLUSTER}-')].RoleName"
aws iam list-policies --scope Local --query "Policies[?starts_with(PolicyName,'bookstore') || starts_with(PolicyName,'keda') || starts_with(PolicyName,'${CLUSTER}-')].PolicyName"
aws sqs list-queues --region $REGION --queue-name-prefix bookstore
aws efs describe-file-systems --region $REGION --query "FileSystems[?Name=='${CLUSTER}-uploads'].FileSystemId"
kubectl get pv
```

---

## Clean up (do this every time)

Order matters. Kubernetes created AWS things on your behalf; Kubernetes must delete them. First run each page's own
clean-up, or check with [Everything the pages install](#everything-the-pages-install-and-how-to-remove-it). On an
Option B cluster you keep, stop after step 2 and use [Undo Option B](#option-b--use-an-eks-cluster-you-already-have)
instead of deleting the cluster.

```bash
kubectl config current-context                     # must print reference-lab

# 1. Delete the app namespaces → removes Ingresses/Services (load balancers) and PVCs (EBS volumes)
kubectl delete namespace bookstore --ignore-not-found --wait=true

# 2. Check nothing billable is left that Kubernetes created
kubectl get ingress,svc -A | grep -iE "LoadBalancer|alb" || echo "no load balancers"
kubectl get pvc -A
kubectl get pv                                     # anything with RECLAIM POLICY Retain must be deleted by hand

# 3. Delete the cluster itself (10–15 minutes)
eksctl delete cluster --config-file eks-reference-lab.yaml --disable-nodegroup-eviction
```

Then check the AWS console (EC2 → Load Balancers, EC2 → Volumes, EFS) for anything tagged with the cluster name.

> **Note:** `--disable-nodegroup-eviction` skips politely draining every Pod first. It's safe here because we are
> throwing the whole cluster away.

---

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Deleting the cluster before the namespaces | Load balancers and EBS volumes keep billing in the console | Always run clean-up step 1 first. If you forgot, delete them in the EC2 console. |
| Wrong AWS profile | Cluster appears in an unexpected account | `aws sts get-caller-identity` before `eksctl create` |
| Wrong kube-context | You change a cluster you didn't mean to | `kubectl config current-context` before every write |
| `enableNetworkPolicy: true` without quotes | `eksctl` rejects the add-on configuration | It must be the string `"true"` |
| Letting Helm create the controller's ServiceAccount | Controller logs `AccessDenied` / `no EC2 IMDS role found` | `--set serviceAccount.create=false` and the name eksctl used |
| Leaving the lab running overnight | Surprise bill | Delete it at the end of every session |

---

## Quick recap

- Modules 3–5 run on **one EKS cluster**: 3 × t3.medium across **3 availability zones**.
- **eksctl** turns one YAML file into CloudFormation stacks: VPC, control plane, nodes, add-ons, IAM.
- The **add-ons** give us: Pod networking with NetworkPolicy, DNS, Pod-level AWS permissions, EBS disks, metrics.
- The **AWS Load Balancer Controller** turns Services and Ingresses into real AWS load balancers.
- Set `CLUSTER`, `REGION`, `ACCOUNT_ID` in every new terminal; check the **context** before every write.
- **Clean up in order:** namespaces first, cluster last.

---

## 📚 Official documentation

| Reference | What it adds |
|---|---|
| [What is Amazon EKS?](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) | What AWS runs for you and what you run yourself |
| [eksctl config file schema](https://eksctl.io/usage/schema/) | Every field the cluster YAML accepts |
| [Amazon EKS add-ons](https://docs.aws.amazon.com/eks/latest/userguide/eks-add-ons.html) | How add-ons are installed, versioned and updated |
| [Install the AWS Load Balancer Controller with Helm](https://docs.aws.amazon.com/eks/latest/userguide/lbc-helm.html) | The official install steps and IAM permissions |
| [Amazon EKS pricing](https://aws.amazon.com/eks/pricing/) | Current control-plane prices |

*Links verified 2026-12-12.*

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[Module 2 · 06 StatefulSets](02-deploy-apps-the-kubernetes-way/06-statefulsets.md)** | [🏠 Reference home](README.md) | **[Module 3 · 01 Services](03-secure-and-expose-apps/01-services.md)** ▶ |
