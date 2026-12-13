# 03 · ServiceAccounts, RBAC & EKS Access

[⬅ Module 3](README.md) · Page 3 of 6 · [🏠 Reference home](../README.md)

[01 Services](01-services.md) › [02 Ingress & ALB](02-ingress-and-alb.md) › **03 RBAC & EKS Access** › [04 Pod Identity](04-eks-pod-identity.md) › [05 Network Policies](05-network-policies.md) › [06 Pod Security](06-pod-security.md)

---

## The problem: everyone has the master key

Right now exactly one identity uses the cluster: **you**, and eksctl made you **cluster admin**. That's fine for a
lab, and dangerous everywhere else:

| Situation | What goes wrong |
|---|---|
| A new teammate needs to see Bookstore Pods and logs | The only option is to make them admin too. One typo deletes `kube-system`. |
| A CI pipeline deploys the Bookstore | It gets the power to read every Secret in every namespace |
| An app Pod is hacked | Every Pod gets a Kubernetes API token by default. If that token has broad rights, the attacker does too. |

We need two things: a way to say **who** someone is (people *and* Pods), and rules for **what** each of them may do.

---

## The idea in one picture

```mermaid
flowchart LR
    subgraph WHO["Who is calling? (authentication)"]
        direction TB
        H["👩‍💻 Person or CI<br/>IAM role bookstore-dev"]:::external
        P["Pod using<br/>ServiceAccount/book-lister"]:::pod
    end

    subgraph EKS["EKS maps the identity"]
        AE["Access entry<br/>IAM role → group bookstore-devs"]:::control
        TOK["ServiceAccount token<br/>system:serviceaccount:bookstore:book-lister"]:::control
    end

    subgraph RBAC["What may it do? (authorization · RBAC)"]
        direction TB
        RB1["RoleBinding/devs-edit<br/>group bookstore-devs → ClusterRole edit"]:::config
        RB2["RoleBinding/book-lister<br/>SA book-lister → Role pod-reader"]:::config
        R2["Role/pod-reader<br/>get, list, watch pods"]:::config
    end

    API["API server<br/>✅ allow or ❌ 403 Forbidden"]:::control

    H -->|"aws eks get-token"| AE --> RB1 --> API
    P -->|"mounted token"| TOK --> RB2 --> R2 --> API

    classDef external fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0c4a6e
    classDef pod      fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    classDef config   fill:#fce7f3,stroke:#db2777,stroke-width:2px,color:#831843
    classDef control  fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a
```

Every API request answers two questions in order: **who are you?** (authentication) and **are you allowed?**
(authorization). Kubernetes has no "user" objects: people come from outside (on EKS, from **IAM**), and Pods use
**ServiceAccounts**. **RBAC** (role-based access control) rules decide what each may do.

---

## How it works

### Step 1 — Who are you? (authentication)

| Caller | How it proves its identity | Name Kubernetes sees |
|---|---|---|
| A person / CI on EKS | `kubectl` runs `aws eks get-token`, which signs a request with your **IAM** credentials. EKS checks it with AWS STS. | Your IAM ARN, e.g. `arn:aws:sts::<acct>:assumed-role/bookstore-dev/<session>` |
| A Pod | The kubelet mounts a short-lived **ServiceAccount token** at `/var/run/secrets/kubernetes.io/serviceaccount/token` | `system:serviceaccount:<namespace>:<name>` |

**Access entries** are EKS's map from an IAM identity to Kubernetes. Each entry links an **IAM principal** (user or
role) to a **username** and optional **Kubernetes groups**, and may attach AWS-managed **access policies**.

> **Note:** Older clusters used a ConfigMap called `aws-auth` in `kube-system` for this mapping. Access entries replace
> it: they're managed through the EKS API (so you can't lock yourself out by breaking a YAML file) and auditable in
> CloudTrail. Our lab uses `authenticationMode: API_AND_CONFIG_MAP`, which accepts both.

### Step 2 — Are you allowed? (authorization)

RBAC uses four objects. Two say **what**, two say **who gets it**:

| Object | Scope | Contains |
|---|---|---|
| **Role** | One namespace | Rules: *these verbs* on *these resources* |
| **ClusterRole** | Whole cluster (or reusable in any namespace) | Same, cluster-wide |
| **RoleBinding** | One namespace | Gives a Role **or** ClusterRole to subjects, **only inside this namespace** |
| **ClusterRoleBinding** | Whole cluster | Gives a ClusterRole to subjects **everywhere** |

**Subjects** are users, groups or ServiceAccounts. **Verbs** are `get`, `list`, `watch`, `create`, `update`,
`patch`, `delete`. RBAC is **allow-only**: there are no "deny" rules, and anything not allowed is forbidden.

Kubernetes ships useful ClusterRoles: `view` (read most things, **not** Secrets), `edit` (change most things in a
namespace, no RBAC), `admin` (everything in a namespace), `cluster-admin` (everything).

> 💡 **Mental model:** a Role is a **job description**, a RoleBinding is the **employment contract** that gives that
> job to someone, *in one office (namespace)*.

On EKS you can grant access two ways, and they add together:

| | Kubernetes RBAC (group in the access entry) | EKS access policy (attached to the access entry) |
|---|---|---|
| Defined in | Role / RoleBinding YAML in the cluster | The EKS API (`aws eks associate-access-policy`) |
| Choices | Anything you can write | `AmazonEKSClusterAdminPolicy`, `AmazonEKSAdminPolicy`, `AmazonEKSEditPolicy`, `AmazonEKSViewPolicy` (+ a few more) |
| Scope | Namespace or cluster | Cluster, or a list of namespaces |
| Best for | Fine-grained, app-specific rules | Quick, standard access managed with your AWS tooling |

### The manifests

```yaml
# rbac-book-lister.yaml
# WHY: a Pod that needs to list Pods in its own namespace (e.g. a small dashboard)
#      should get exactly that, and nothing else.
apiVersion: v1
kind: ServiceAccount
metadata:
  name: book-lister
  namespace: bookstore
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: bookstore
rules:
  - apiGroups: [""]                 # "" = the core group (Pods, Services, Secrets…)
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"] # read-only
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: book-lister
  namespace: bookstore
subjects:
  - kind: ServiceAccount
    name: book-lister
    namespace: bookstore
roleRef:                            # immutable after creation
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

```yaml
# rbac-devs.yaml
# WHY: anyone in the Kubernetes group "bookstore-devs" may change apps in the bookstore
#      namespace, and nowhere else. The built-in ClusterRole "edit" is reused,
#      but a RoleBinding limits it to this one namespace.
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: devs-edit
  namespace: bookstore
subjects:
  - kind: Group
    name: bookstore-devs            # the group the EKS access entry will assign
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: edit
  apiGroup: rbac.authorization.k8s.io
```

### ServiceAccounts in one table

| Fact | Detail |
|---|---|
| Every namespace has a `default` ServiceAccount | Pods use it unless they set `serviceAccountName` |
| `default` has **no** RBAC permissions | But its token is still mounted, and still proves the Pod's identity |
| Tokens are **short-lived** and refreshed by the kubelet | Bound to the Pod: when the Pod dies, the token stops working |
| `automountServiceAccountToken: false` | Don't mount a token at all. Use it for apps that never call the Kubernetes API. |
| One ServiceAccount **per app** | So permissions (here, and IAM on page 04) are per app |

---

## Try it

> 🧪 **Try it:** Starting here? Run the [catch-up block](README.md#-catch-up-block-starting-on-page-02-or-later) first.

**1. Who am I?**

```bash
kubectl auth whoami
kubectl auth can-i '*' '*' --all-namespaces
```

Expected: your IAM ARN as `Username`, groups including `system:authenticated`, and `yes`: you are cluster admin
(through the access entry eksctl created for the cluster creator).

**2. See what a Pod's default identity can do:**

```bash
kubectl auth can-i list pods -n bookstore --as=system:serviceaccount:bookstore:default
```

Expected: `no`. `--as` **impersonates** another identity, so you can test permissions without logging in as it.

**3. Create the `book-lister` ServiceAccount, Role and RoleBinding:**

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: ServiceAccount
metadata: {name: book-lister, namespace: bookstore}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: {name: pod-reader, namespace: bookstore}
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: {name: book-lister, namespace: bookstore}
subjects:
  - {kind: ServiceAccount, name: book-lister, namespace: bookstore}
roleRef: {kind: Role, name: pod-reader, apiGroup: rbac.authorization.k8s.io}
EOF
SA=system:serviceaccount:bookstore:book-lister
kubectl auth can-i list pods      -n bookstore   --as=$SA
kubectl auth can-i delete pods    -n bookstore   --as=$SA
kubectl auth can-i get secrets    -n bookstore   --as=$SA
kubectl auth can-i list pods      -n kube-system --as=$SA
```

Expected: `yes`, `no`, `no`, `no`. Exactly the job description, in exactly one namespace.

**4. Prove it from inside a real Pod** that uses that ServiceAccount:

```bash
kubectl run sa-test -n bookstore --restart=Never --image=registry.k8s.io/kubectl:v1.36.8 \
  --overrides='{"spec":{"serviceAccountName":"book-lister"}}' -- get pods -n bookstore
sleep 10; kubectl logs sa-test -n bookstore; kubectl delete pod sa-test -n bookstore

kubectl run sa-test2 -n bookstore --restart=Never --image=registry.k8s.io/kubectl:v1.36.8 \
  --overrides='{"spec":{"serviceAccountName":"book-lister"}}' -- get secrets -n bookstore
sleep 10; kubectl logs sa-test2 -n bookstore; kubectl delete pod sa-test2 -n bookstore
```

Expected: the first prints the Bookstore Pods. The second prints
`Error from server (Forbidden): secrets is forbidden: User "system:serviceaccount:bookstore:book-lister" cannot
list resource "secrets" … in the namespace "bookstore"`. Inside a Pod, `kubectl` finds the mounted token on its own.

**5. Give a teammate access through IAM.** We create an IAM role `bookstore-dev` that stands in for a teammate (you're
allowed to assume it because it trusts your account).

```bash
# 5a. The IAM role (no AWS permissions needed: it's only used to log in to Kubernetes)
cat > /tmp/bookstore-dev-trust.json <<EOF
{"Version":"2012-10-17","Statement":[{"Effect":"Allow",
  "Principal":{"AWS":"arn:aws:iam::${ACCOUNT_ID}:root"},"Action":"sts:AssumeRole"}]}
EOF
aws iam create-role --role-name bookstore-dev \
  --assume-role-policy-document file:///tmp/bookstore-dev-trust.json --query Role.Arn --output text
aws iam wait role-exists --role-name bookstore-dev
sleep 10                     # IAM is eventually consistent: give EKS a moment to "see" the new role

# 5b. The EKS access entry: IAM role → Kubernetes group "bookstore-devs"
aws eks create-access-entry --cluster-name $CLUSTER --region $REGION \
  --principal-arn arn:aws:iam::${ACCOUNT_ID}:role/bookstore-dev \
  --kubernetes-groups bookstore-devs \
  --query accessEntry.[principalArn,username,kubernetesGroups] --output text

# 5c. The RBAC rule for that group: "edit", only in bookstore
kubectl apply -f - <<'EOF'
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: {name: devs-edit, namespace: bookstore}
subjects:
  - {kind: Group, name: bookstore-devs, apiGroup: rbac.authorization.k8s.io}
roleRef: {kind: ClusterRole, name: edit, apiGroup: rbac.authorization.k8s.io}
EOF
```

Expected: the role ARN; then the access entry with username
`arn:aws:sts::<acct>:assumed-role/bookstore-dev/{{SessionName}}` and group `bookstore-devs`.

> **Note:** If `create-access-entry` fails with `InvalidParameterException … principalArn … is invalid` right after
> `create-role`, IAM hasn't finished spreading the new role around AWS yet (it's **eventually consistent**). That's
> why 5a waits. Wait a few seconds and run 5b again (tested 2026-12-12).

**6. Log in *as* the teammate** with a second kube-context that assumes the role:

```bash
aws eks update-kubeconfig --name $CLUSTER --region $REGION --alias bookstore-dev \
  --user-alias bookstore-dev \
  --role-arn arn:aws:iam::${ACCOUNT_ID}:role/bookstore-dev
kubectl --context bookstore-dev auth whoami
kubectl --context bookstore-dev get pods -n bookstore
kubectl --context bookstore-dev scale deployment web -n bookstore --replicas=2
kubectl --context bookstore-dev get pods -n kube-system
kubectl --context bookstore-dev get nodes
kubectl config use-context reference-lab        # ⚠️ switch back to your admin context
```

Expected: `whoami` shows the `assumed-role/bookstore-dev/…` user in group `bookstore-devs`; Pods are listed; the
scale works; `kube-system` and `nodes` are **Forbidden**. The teammate can work on the Bookstore and nothing else.

> **Note:** `update-kubeconfig` makes the new context current. That's why the last line switches back. Check with
> `kubectl config current-context`.

> ⚠️ **Warning:** Don't drop `--user-alias bookstore-dev`. Without it, the teammate's credentials are saved under the
> **same user name** as your admin context (the cluster ARN), **overwriting** it. Your `reference-lab` context then
> silently assumes `bookstore-dev` too, and after clean-up step 8 deletes the role, every command fails with
> `AccessDenied … sts:AssumeRole`. Fix it by re-running `aws eks update-kubeconfig --name $CLUSTER --region $REGION
> --alias reference-lab --user-alias reference-lab`.

**7. (Alternative) Use an EKS access policy instead of RBAC YAML:**

```bash
aws eks associate-access-policy --cluster-name $CLUSTER --region $REGION \
  --principal-arn arn:aws:iam::${ACCOUNT_ID}:role/bookstore-dev \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSViewPolicy \
  --access-scope type=namespace,namespaces=bookstore
aws eks list-associated-access-policies --cluster-name $CLUSTER --region $REGION \
  --principal-arn arn:aws:iam::${ACCOUNT_ID}:role/bookstore-dev --output table
```

This adds AWS-managed "view" rights in `bookstore` without any YAML. RBAC and access policies **add up**.

**8. Clean up the IAM pieces** (the Kubernetes objects go with the namespace):

```bash
aws eks delete-access-entry --cluster-name $CLUSTER --region $REGION \
  --principal-arn arn:aws:iam::${ACCOUNT_ID}:role/bookstore-dev
aws iam delete-role --role-name bookstore-dev
kubectl config delete-context bookstore-dev
kubectl config delete-user bookstore-dev
```

Keep `ServiceAccount/book-lister` if you like; nothing later depends on it.

---

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| A RoleBinding in the wrong namespace | `Forbidden` even though "the binding exists" | A RoleBinding only grants rights **in its own namespace** |
| ClusterRoleBinding to `edit` "to be quick" | The subject can edit **every** namespace | Use a **RoleBinding** to the ClusterRole instead |
| Wrong `apiGroups` (e.g. `""` for Deployments) | Rule never matches | Deployments are `apps`; `kubectl api-resources` shows each group |
| Granting `list secrets` | `list` returns the **values** of all Secrets | Treat `get`/`list`/`watch` on Secrets as reading the passwords |
| Group name starting with `system:` in an access entry | EKS rejects the entry | Choose your own group names (`bookstore-devs`) |
| Forgetting to switch back from a test context | Your next command runs with the wrong identity | `kubectl config current-context` |
| Using the `default` ServiceAccount for every app | Can't give apps different rights (here or in IAM) | One ServiceAccount per app |

---

## Quick recap

- Every API call: **authentication** (who?) then **authorization** (allowed?).
- People on EKS log in with **IAM**; **access entries** map an IAM principal to a Kubernetes username and groups.
- Pods log in with **ServiceAccount tokens**: short-lived, mounted automatically, named
  `system:serviceaccount:<ns>:<name>`.
- **RBAC**: Role / ClusterRole say *what*; RoleBinding / ClusterRoleBinding say *who* and *where*. Allow-only.
- Prefer a **RoleBinding to a built-in ClusterRole** (`view`, `edit`, `admin`) for namespace access.
- EKS **access policies** are a YAML-free alternative; they add to RBAC.
- Test with `kubectl auth can-i … --as=…` and `kubectl auth whoami`.

**Next problem:** RBAC controls what a Pod may do *inside Kubernetes*. But the Bookstore `api` now needs to read book
cover images from **S3**, which is *AWS*, not Kubernetes. Putting AWS access keys in a Secret means long-lived keys
that leak; letting it use the node's IAM role gives the same power to **every Pod on that node**. →
[04 · EKS Pod Identity](04-eks-pod-identity.md)

---

## 📚 Official documentation

| Reference | What it adds |
|---|---|
| [Using RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) | Every RBAC field, default roles, aggregation |
| [Service Accounts](https://kubernetes.io/docs/concepts/security/service-accounts/) | How ServiceAccount tokens are issued and bound |
| [RBAC Good Practices](https://kubernetes.io/docs/concepts/security/rbac-good-practices/) | The official least-privilege checklist |
| [Grant IAM users access to Kubernetes with EKS access entries](https://docs.aws.amazon.com/eks/latest/userguide/access-entries.html) | Creating, scoping and auditing access entries |
| [Review access policy permissions](https://docs.aws.amazon.com/eks/latest/userguide/access-policy-permissions.html) | What each `AmazonEKS*Policy` allows |

*Links verified 2026-12-12.*

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[02 Ingress & ALB](02-ingress-and-alb.md)** | [Module 3](README.md) · [🏠 Reference home](../README.md) | **[04 Pod Identity](04-eks-pod-identity.md)** ▶ |
