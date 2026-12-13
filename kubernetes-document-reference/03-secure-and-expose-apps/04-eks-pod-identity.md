# 04 · EKS Pod Identity

[⬅ Module 3](README.md) · Page 4 of 6 · [🏠 Reference home](../README.md)

[01 Services](01-services.md) › [02 Ingress & ALB](02-ingress-and-alb.md) › [03 RBAC & EKS Access](03-serviceaccounts-rbac-and-eks-access.md) › **04 Pod Identity** › [05 Network Policies](05-network-policies.md) › [06 Pod Security](06-pod-security.md)

---

## The problem: a Pod needs AWS, and every easy answer is unsafe

The Bookstore `api` must read book-cover images from an **S3 bucket**. S3 is an AWS service, so the Pod needs **AWS
credentials**. RBAC (page 03) can't help: it only controls the *Kubernetes* API.

| Easy answer | Why it's dangerous |
|---|---|
| Put an IAM user's **access key** in a Secret | Long-lived keys that never expire. Copied into laptops, logs, Git. Rotating them is manual. |
| Give the **node's IAM role** S3 permissions | **Every Pod on that node** (and every future Pod) gets S3 access, not just `api` |
| Give the node role `AdministratorAccess` "temporarily" | One hacked Pod owns your AWS account |

We want: **this one app** gets **exactly** these AWS permissions, with **short-lived credentials** that rotate by
themselves, and **no keys stored anywhere**. On EKS that's **EKS Pod Identity**.

---

## The idea in one picture

```mermaid
sequenceDiagram
    autonumber
    participant Pod as Pod api (ServiceAccount covers-reader)
    participant Agent as eks-pod-identity-agent (same node)
    participant Auth as EKS Auth API
    participant S3 as Amazon S3
    Note over Pod: At Pod creation EKS injected two env vars and a token file
    Pod->>Agent: SDK asks for credentials and sends the ServiceAccount token
    Agent->>Auth: AssumeRoleForPodIdentity with the token
    Auth->>Auth: token valid? association for bookstore/covers-reader? which role?
    Auth-->>Agent: temporary credentials for role bookstore-covers-reader
    Agent-->>Pod: AccessKeyId, SecretAccessKey, SessionToken, Expiration
    Pod->>S3: GetObject cover.txt signed with temporary credentials
    S3-->>Pod: 200 OK
    Note over Pod,Agent: The SDK refreshes credentials automatically before they expire
```

A **Pod Identity association** says: "Pods in namespace `bookstore` using ServiceAccount `covers-reader` may use IAM
role `bookstore-covers-reader`." The **agent** on each node swaps the Pod's ServiceAccount token for **temporary**
credentials for that role. The AWS SDK and CLI pick them up automatically.

---

## How it works

### The four pieces

| Piece | Where it lives | Job |
|---|---|---|
| **IAM role** with trust principal `pods.eks.amazonaws.com` | IAM | Holds the AWS permissions (e.g. read one S3 bucket) |
| **Pod Identity association** | EKS API | Links *cluster + namespace + ServiceAccount* → *IAM role* |
| **ServiceAccount** | Kubernetes | The identity the Pod runs as (page 03) |
| **eks-pod-identity-agent** | DaemonSet on every node (lab add-on) | Exchanges the token for credentials on the Pod's behalf |

### What EKS changes in your Pod

When a Pod using an associated ServiceAccount is **created**, EKS adds to every container:

| Injected | Value | Read by |
|---|---|---|
| env `AWS_CONTAINER_CREDENTIALS_FULL_URI` | `http://169.254.170.23/v1/credentials` (the agent, on a link-local address) | AWS SDKs / CLI |
| env `AWS_CONTAINER_AUTHORIZATION_TOKEN_FILE` | `/var/run/secrets/pods.eks.amazonaws.com/serviceaccount/eks-pod-identity-token` | AWS SDKs / CLI |
| A projected token volume | A ServiceAccount token whose audience is `pods.eks.amazonaws.com` | The agent |

> ⚠️ **Warning:** The injection happens **only when the Pod is created**. Create the association first, *then* start
> (or restart) the Pods. Existing Pods keep running without credentials until replaced:
> `kubectl rollout restart deployment/<name>`.

### The IAM role's trust policy

The trust policy says *who* may use the role. For Pod Identity it's always the same, for every role:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "pods.eks.amazonaws.com" },
    "Action": ["sts:AssumeRole", "sts:TagSession"]
  }]
}
```

Which *Pods* may use it is decided by the **association**, not the trust policy. (`eksctl` writes this trust policy
for you.) `sts:TagSession` lets EKS attach tags like `kubernetes-namespace` and `kubernetes-service-account` to the
session, which you can use in IAM conditions and see in CloudTrail.

### The ways a Pod can get AWS credentials

| Method | Credentials | Scope | Verdict |
|---|---|---|---|
| Access keys in a Secret | Long-lived | Whatever the IAM user has | ❌ Avoid |
| Node IAM role | Temporary | **Every Pod on the node** | ❌ Only for node-level agents |
| **IRSA** (IAM Roles for Service Accounts) | Temporary | One ServiceAccount | ✅ Works, but needs an OIDC provider per cluster and a trust policy per cluster |
| **EKS Pod Identity** | Temporary | One ServiceAccount | ✅ **Recommended on EKS**: no OIDC setup, one trust policy for all clusters, managed in the EKS API |

> 🎯 **Interview:** *"How does a Pod on EKS get AWS permissions without keys?"* A ServiceAccount is associated with an
> IAM role (Pod Identity or IRSA). The Pod's ServiceAccount token is exchanged for temporary STS credentials for that
> role. The SDK refreshes them automatically. No secret is ever stored.

---

## Try it

> 🧪 **Try it:** Create a bucket, prove a normal Pod can't read it, then give **one** ServiceAccount read-only access.
> Starting here? Run the [catch-up block](README.md#-catch-up-block-starting-on-page-02-or-later) first.

**1. Check the agent is running:**

```bash
kubectl get daemonset eks-pod-identity-agent -n kube-system
```

Expected: `DESIRED 3  READY 3`, one agent per node.

**2. Create a bucket with one "cover":**

```bash
export BUCKET=bookstore-covers-${ACCOUNT_ID}
aws s3 mb s3://$BUCKET --region $REGION
echo "cover of 'Kubernetes for Beginners'" > /tmp/cover.txt
aws s3 cp /tmp/cover.txt s3://$BUCKET/cover.txt
```

Expected: `make_bucket: bookstore-covers-<acct>` and `upload: … to s3://…/cover.txt`.

**3. The problem: a Pod with the default ServiceAccount.**

```bash
kubectl run s3-default -n bookstore --restart=Never --image=amazon/aws-cli:2.43.7 -- s3 ls s3://$BUCKET
sleep 20; kubectl logs s3-default -n bookstore; kubectl delete pod s3-default -n bookstore
```

Expected: an error, one of these two:

| Error | What it means |
|---|---|
| `Unable to locate credentials` | The Pod has no AWS identity at all. Safe, but useless. |
| `AccessDenied … assumed-role/eksctl-reference-lab-nodegroup-…-NodeInstanceRole-…/i-0abc…` | ⚠️ The Pod **borrowed the node's IAM role** through the EC2 metadata service. It's denied only because the node role lacks S3 rights. Add S3 to the node role and **every Pod** could read the bucket. |

**4. Write a least-privilege IAM policy** (read one bucket, nothing else):

```bash
cat > /tmp/covers-read.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {"Effect": "Allow", "Action": "s3:ListBucket", "Resource": "arn:aws:s3:::${BUCKET}"},
    {"Effect": "Allow", "Action": "s3:GetObject",  "Resource": "arn:aws:s3:::${BUCKET}/*"}
  ]
}
EOF
aws iam create-policy --policy-name bookstore-covers-read \
  --policy-document file:///tmp/covers-read.json --query Policy.Arn --output text
```

Expected: `arn:aws:iam::<acct>:policy/bookstore-covers-read`.

**5. Create the ServiceAccount, then the association (role + link) with eksctl:**

```bash
kubectl create serviceaccount covers-reader -n bookstore
eksctl create podidentityassociation --cluster $CLUSTER --region $REGION \
  --namespace bookstore --service-account-name covers-reader \
  --role-name bookstore-covers-reader \
  --permission-policy-arns arn:aws:iam::${ACCOUNT_ID}:policy/bookstore-covers-read
aws eks list-pod-identity-associations --cluster-name $CLUSTER --region $REGION --namespace bookstore --output table
```

**What it does:** eksctl creates IAM role `bookstore-covers-reader` with the `pods.eks.amazonaws.com` trust policy,
attaches our policy, and creates the association. **Expected:** a table row with namespace `bookstore`,
service account `covers-reader` and an `associationId`.

**6. Run a Pod as `covers-reader`:**

```bash
kubectl run s3-reader -n bookstore --restart=Never --image=amazon/aws-cli:2.43.7 \
  --overrides='{"spec":{"serviceAccountName":"covers-reader"}}' \
  --command -- sh -c "aws sts get-caller-identity --query Arn --output text; \
                       aws s3 cp s3://$BUCKET/cover.txt -; \
                       aws s3 rm s3://$BUCKET/cover.txt || echo DELETE-DENIED"
sleep 25; kubectl logs s3-reader -n bookstore
```

Expected:

```
arn:aws:sts::<acct>:assumed-role/bookstore-covers-reader/eks-reference-l-s3-reader-…
cover of 'Kubernetes for Beginners'
delete failed: s3://bookstore-covers-<acct>/cover.txt An error occurred (AccessDenied) …
DELETE-DENIED
```

The Pod **is** the role, can **read**, and can **not** delete. Least privilege, no keys.

**7. See what EKS injected:**

```bash
kubectl get pod s3-reader -n bookstore -o jsonpath='{range .spec.containers[0].env[*]}{.name}={.value}{"\n"}{end}'
kubectl delete pod s3-reader -n bookstore
```

Expected: `AWS_CONTAINER_CREDENTIALS_FULL_URI=http://169.254.170.23/v1/credentials` and
`AWS_CONTAINER_AUTHORIZATION_TOKEN_FILE=/var/run/secrets/pods.eks.amazonaws.com/serviceaccount/eks-pod-identity-token`.
You never wrote either.

**8. Give the real `api` Deployment this identity:**

```bash
kubectl set serviceaccount deployment/api covers-reader -n bookstore
kubectl rollout status deployment/api -n bookstore
```

Changing the ServiceAccount changes the Pod template, so new Pods are created, and they get credentials.

**9. Clean up the AWS pieces:**

```bash
eksctl delete podidentityassociation --cluster $CLUSTER --region $REGION \
  --namespace bookstore --service-account-name covers-reader
aws iam delete-policy --policy-arn arn:aws:iam::${ACCOUNT_ID}:policy/bookstore-covers-read
aws s3 rb s3://$BUCKET --force
```

`eksctl delete podidentityassociation` also deletes the IAM role it created. If `delete-policy` says the policy is
still attached, wait a minute for the role's stack to finish deleting and retry.

---

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Pod started **before** the association existed | `Unable to locate credentials` (or the node role appears) | `kubectl rollout restart` the Deployment |
| `eks-pod-identity-agent` add-on not installed | Env vars injected, but credential calls time out | Install the add-on; check its DaemonSet is ready on every node |
| Association for the wrong namespace or ServiceAccount name | The Pod runs as the node role or has no credentials | `aws eks list-pod-identity-associations`; names must match exactly |
| Pod uses `default` ServiceAccount | No identity, or a shared identity | One ServiceAccount per app, set `serviceAccountName` |
| Policy with `"Resource": "*"` | The app can read **every** bucket | Name the exact bucket ARNs |
| Very old AWS SDK in the image | SDK ignores `AWS_CONTAINER_CREDENTIALS_FULL_URI` | Use an SDK version that supports EKS Pod Identity (see AWS docs) |
| Copying the temporary keys out "for testing" | Leaked credentials (they still work until they expire) | Never print `env` or the credential endpoint's response in logs |

---

## Quick recap

- RBAC controls the **Kubernetes** API. AWS APIs need **IAM** credentials.
- **Never** use long-lived access keys in Pods; **don't** grant app permissions to the **node role**.
- **EKS Pod Identity** = IAM role + **association** (namespace + ServiceAccount → role) + the **agent** on each node.
- EKS injects `AWS_CONTAINER_CREDENTIALS_FULL_URI` and a token file **at Pod creation**; the SDK does the rest.
- Credentials are **temporary** and refreshed automatically. Nothing secret is stored.
- **IRSA** is the older equivalent (OIDC-based). Pod Identity is simpler and recommended on EKS.

**Next problem:** identities and permissions are now tight. But the **network** is still wide open: any Pod in the
cluster, including a compromised one in another namespace, can open a TCP connection to the `api` Pods or to a
database. Kubernetes allows all Pod-to-Pod traffic by default. → [05 · Network Policies](05-network-policies.md)

---

## 📚 Official documentation

| Reference | What it adds |
|---|---|
| [Learn how EKS Pod Identity grants pods access to AWS services](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html) | The full Pod Identity guide, including supported SDK versions |
| [Assign an IAM role to a Kubernetes service account](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-association.html) | Creating associations with the console and CLI |
| [IAM roles for service accounts (IRSA)](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html) | The OIDC-based alternative, for comparison |
| [Service Accounts](https://kubernetes.io/docs/concepts/security/service-accounts/) | How projected ServiceAccount tokens and audiences work |

*Links verified 2026-12-12.*

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[03 RBAC & EKS Access](03-serviceaccounts-rbac-and-eks-access.md)** | [Module 3](README.md) · [🏠 Reference home](../README.md) | **[05 Network Policies](05-network-policies.md)** ▶ |
