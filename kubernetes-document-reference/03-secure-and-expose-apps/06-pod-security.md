# 06 · Pod Security

[⬅ Module 3](README.md) · Page 6 of 6 · [🏠 Reference home](../README.md)

[01 Services](01-services.md) › [02 Ingress & ALB](02-ingress-and-alb.md) › [03 RBAC & EKS Access](03-serviceaccounts-rbac-and-eks-access.md) › [04 Pod Identity](04-eks-pod-identity.md) › [05 Network Policies](05-network-policies.md) › **06 Pod Security**

---

## The problem: containers get far more power than they need

Ask the running `web` container who it is:

```bash
kubectl exec -n bookstore deploy/web -- id
# uid=0(root) gid=0(root) groups=0(root),1(bin),2(daemon),3(sys),4(adm),6(disk),10(wheel),…
```

**Root.** And that's only the start:

| By default a container… | If an attacker gets in, they can… |
|---|---|
| Runs as **root** (UID 0) | Install tools, read every file in the image, and they're one kernel bug away from root on the **node** |
| Has a **writable** filesystem | Drop malware, change the web page, edit config |
| Keeps a set of **Linux capabilities** (e.g. `NET_RAW`, `CHOWN`, `SETUID`) | Craft raw packets, change file owners, switch users |
| Can **escalate privileges** through `setuid` binaries | Gain more rights than the process started with |
| Is allowed `privileged: true`, `hostNetwork`, `hostPath: /` if someone writes it | **Take over the node**, and from there every Pod on it |

Two fixes are needed: **lock down each container** (security context), and make the namespace **refuse** Pods that
aren't locked down (Pod Security Admission).

---

## The idea in one picture

```mermaid
flowchart LR
    DEV["👩‍💻 kubectl apply<br/>Deployment/web"]:::external
    subgraph CP["API server"]
        PSA["Pod Security Admission<br/>namespace label:<br/>enforce = restricted"]:::control
    end
    BAD["❌ Rejected<br/>violates PodSecurity restricted<br/>runAsNonRoot != true …"]:::problem
    subgraph NODE["Node"]
        subgraph POD["Pod/web · runs as UID 101"]
            C["container nginx-unprivileged<br/>readOnlyRootFilesystem ✅<br/>capabilities: drop ALL ✅<br/>allowPrivilegeEscalation: false ✅<br/>seccomp: RuntimeDefault ✅"]:::pod
            TMP[("emptyDir /tmp<br/>the only writable place")]:::storage
        end
    end

    DEV --> PSA
    PSA -->|"Pod spec breaks the rules"| BAD
    PSA -->|"Pod spec follows the rules"| C
    C --- TMP

    classDef external fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0c4a6e
    classDef pod      fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    classDef storage  fill:#e0e7ff,stroke:#4f46e5,stroke-width:2px,color:#312e81
    classDef control  fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a
    classDef problem  fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
```

---

## How it works

### Part 1 — The security context: what a container may do

`securityContext` can be set for the whole Pod (`spec.securityContext`) and per container
(`containers[].securityContext`). Container settings win when both are set.

| Field | Level | What it does | Why |
|---|---|---|---|
| `runAsNonRoot: true` | Pod or container | The kubelet **refuses to start** the container if it would run as UID 0 | Root inside is the attacker's best starting point |
| `runAsUser: 101` / `runAsGroup: 101` | Pod or container | Run the process as this UID / GID | Images like `nginx:1.27-alpine` default to root; this overrides it |
| `allowPrivilegeEscalation: false` | Container | Sets Linux `no_new_privs`: `setuid` binaries can't gain rights | Blocks a whole class of exploits |
| `capabilities: {drop: ["ALL"]}` | Container | Removes every Linux capability | A web server needs none of them (if it listens on a port ≥ 1024) |
| `readOnlyRootFilesystem: true` | Container | The image's filesystem is mounted read-only | Attackers can't drop files; mount an `emptyDir` where the app must write |
| `seccompProfile: {type: RuntimeDefault}` | Pod or container | The container runtime's default **syscall filter** | Blocks rarely-needed, dangerous kernel calls |
| `privileged: true` | Container | ⚠️ Near-full access to the host | Only for node-level system agents, never for apps |

> **Note:** Not every image can run locked down. `nginx:1.27-alpine` starts as root and listens on port 80. Its sibling
> `nginxinc/nginx-unprivileged:1.27-alpine` runs as UID **101** and listens on **8080**, which is why we switch
> images below. Ports below 1024 need a capability we're dropping.

### Part 2 — Pod Security Admission: make the namespace enforce it

**Pod Security Admission (PSA)** is built into the API server. You turn it on per namespace with **labels**. It checks
every new Pod against one of three **Pod Security Standards**:

| Level | Allows | Use for |
|---|---|---|
| `privileged` | Everything | `kube-system`, CNI/storage agents |
| `baseline` | Blocks the known-dangerous things: `privileged`, `hostNetwork`, `hostPath`, host ports, extra capabilities | A sensible minimum for any app namespace |
| `restricted` | Baseline **plus**: must run as non-root, `allowPrivilegeEscalation: false`, drop `ALL` capabilities, seccomp `RuntimeDefault` | App namespaces you control (the goal) |

…in one of three **modes**:

| Label | Effect when a Pod breaks the level |
|---|---|
| `pod-security.kubernetes.io/enforce: <level>` | **Rejected** by the API server |
| `pod-security.kubernetes.io/warn: <level>` | Accepted, but `kubectl` prints a **warning** |
| `pod-security.kubernetes.io/audit: <level>` | Accepted, and recorded in the **audit log** (on EKS: CloudWatch, if control-plane logging is on) |

Add `…-version: v1.36` to each label to pin the rules to a Kubernetes version, so a cluster upgrade can't suddenly
change what's allowed.

> ⚠️ **Warning:** PSA checks **Pods**, at **creation**. A Deployment that breaks the rules is accepted (with a
> warning); its **ReplicaSet** then fails to create Pods, and the error only shows up in **events**. Existing Pods are
> never evicted, so turning on `enforce` doesn't take anything down... until the next restart.

### The locked-down `web` Deployment

```yaml
# web-secure.yaml
# WHY: run nginx as a non-root user, with a read-only filesystem and no capabilities,
#      so it passes the "restricted" Pod Security Standard.
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: bookstore
  labels: {app: web}
spec:
  replicas: 2
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}
    spec:
      automountServiceAccountToken: false   # nginx never calls the Kubernetes API (page 03)
      securityContext:                      # Pod level: applies to every container
        runAsNonRoot: true
        runAsUser: 101                      # the "nginx" user in this image
        runAsGroup: 101
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: nginx
          image: nginxinc/nginx-unprivileged:1.27-alpine   # non-root variant, listens on 8080
          ports:
            - containerPort: 8080
          securityContext:                  # container level
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: page
              mountPath: /usr/share/nginx/html
            - name: tmp                     # nginx writes its PID file and caches here
              mountPath: /tmp
      volumes:
        - name: page
          configMap:
            name: web-page
        - name: tmp
          emptyDir: {}                      # writable scratch space, deleted with the Pod
```

### Security on EKS: who covers which layer

| Layer | Tool | Covered on |
|---|---|---|
| Who may call the API | IAM + access entries + RBAC | Page 03 |
| What Pods may do in AWS | EKS Pod Identity | Page 04 |
| Pod-to-Pod traffic | NetworkPolicy (VPC CNI) | Page 05 |
| What a container may do | securityContext + Pod Security Admission | This page |
| Secrets at rest in etcd | EKS **envelope encryption with AWS KMS**: on by default for all Kubernetes API data on Kubernetes 1.28+; you can bring your own KMS key | (no action needed) |
| Threat detection at runtime | Amazon GuardDuty EKS Protection / Runtime Monitoring | 🏭 Production add-on |

---

## Try it

> 🧪 **Try it:** Starting here? Run the [catch-up block](README.md#-catch-up-block-starting-on-page-02-or-later) first.
> If you kept the NetworkPolicies from page 05, step 5 updates the one port that changes.

**1. See the problem:**

```bash
kubectl exec -n bookstore deploy/web -- id
kubectl exec -n bookstore deploy/web -- sh -c 'echo hacked > /usr/share/nginx/html/x.html && echo WRITE-OK'
```

Expected: `uid=0(root)…`. The write fails only because the ConfigMap mount happens to be read-only; try
`/etc/nginx/hacked` instead and it succeeds.

**2. Preview what `restricted` would say, without changing anything:**

```bash
kubectl label --dry-run=server --overwrite namespace bookstore pod-security.kubernetes.io/enforce=restricted
```

Expected:

```
Warning: existing pods in namespace "bookstore" violate the new PodSecurity enforce level "restricted:latest"
Warning: api-745d6bf794-rp6mf (and 3 other pods): allowPrivilegeEscalation != false, unrestricted capabilities, runAsNonRoot != true, seccompProfile
namespace/bookstore labeled (server dry run)
```

A safe way to find out what would break **before** you enforce.

**3. Enforce it, then restart `web`:**

```bash
kubectl label --overwrite namespace bookstore \
  pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/enforce-version=v1.36 \
  pod-security.kubernetes.io/warn=restricted    pod-security.kubernetes.io/warn-version=v1.36
kubectl rollout restart deployment/web -n bookstore
sleep 10
kubectl get deploy,rs -n bookstore
kubectl get events -n bookstore --field-selector reason=FailedCreate -o custom-columns=MSG:.message | tail -1
```

Expected: the old Pods keep running (`web 2/2`, `UP-TO-DATE 0`), a **new ReplicaSet with 0 Pods**, and the event:

```
Error creating: pods "web-7d56c4dc87-sv5c8" is forbidden: violates PodSecurity "restricted:v1.36":
allowPrivilegeEscalation != false (container "nginx" must set securityContext.allowPrivilegeEscalation=false),
unrestricted capabilities (container "nginx" must set securityContext.capabilities.drop=["ALL"]),
runAsNonRoot != true (pod or container "nginx" must set securityContext.runAsNonRoot=true),
seccompProfile (pod or container "nginx" must set securityContext.seccompProfile.type to "RuntimeDefault" or "Localhost")
```

The message is a to-do list. Each item maps to one field in the table above.

**4. Try a privileged Pod:**

```bash
kubectl run priv -n bookstore --image=busybox:1.36 --restart=Never \
  --overrides='{"spec":{"containers":[{"name":"priv","image":"busybox:1.36","command":["sleep","3600"],"securityContext":{"privileged":true}}]}}'
```

Expected: `Error from server (Forbidden): pods "priv" is forbidden: violates PodSecurity "restricted:v1.36":
privileged (container "priv" must not set securityContext.privileged=true), …`. A bare Pod is rejected **directly**.

**5. Fix both apps** (web: non-root image on 8080; api: http-echo already runs as UID 65532, it just has to say so):

```bash
kubectl apply -n bookstore -f - <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata: {name: web, labels: {app: web}}
spec:
  replicas: 2
  selector: {matchLabels: {app: web}}
  template:
    metadata: {labels: {app: web}}
    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 101
        runAsGroup: 101
        seccompProfile: {type: RuntimeDefault}
      containers:
        - name: nginx
          image: nginxinc/nginx-unprivileged:1.27-alpine
          ports: [{containerPort: 8080}]
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: {drop: ["ALL"]}
          volumeMounts:
            - {name: page, mountPath: /usr/share/nginx/html}
            - {name: tmp, mountPath: /tmp}
      volumes:
        - {name: page, configMap: {name: web-page}}
        - {name: tmp, emptyDir: {}}
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: api, labels: {app: api}}
spec:
  replicas: 2
  selector: {matchLabels: {app: api}}
  template:
    metadata: {labels: {app: api}}
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 65532
        seccompProfile: {type: RuntimeDefault}
      containers:
        - name: echo
          image: hashicorp/http-echo:1.0.0
          args: ["-listen=:5678", "-text={\"books\": 3}"]
          ports: [{containerPort: 5678}]
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: {drop: ["ALL"]}
EOF
# web now listens on 8080: point the Service there (and the page-05 policy, if you kept it)
kubectl patch svc web -n bookstore -p '{"spec":{"ports":[{"port":80,"targetPort":8080}]}}'
kubectl patch networkpolicy allow-from-vpc -n bookstore --type=merge \
  -p '{"spec":{"ingress":[{"from":[{"ipBlock":{"cidr":"192.168.0.0/16"}}],"ports":[{"protocol":"TCP","port":8080},{"protocol":"TCP","port":5678}]}]}}' \
  2>/dev/null || echo "(no page-05 policies, skipped)"
kubectl rollout status deployment/web deployment/api -n bookstore
```

Expected: both roll out with **no warnings**. If you kept page 04's `serviceAccountName: covers-reader` on `api`, this
apply removes it; add it back with `kubectl set serviceaccount deployment/api covers-reader -n bookstore` if needed.

**6. Prove the lock-down:**

```bash
kubectl exec -n bookstore deploy/web -- id
kubectl exec -n bookstore deploy/web -- touch /etc/nginx/hacked
kubectl logs -n bookstore deploy/web | grep -i "read-only"
ALB=$(kubectl get ingress bookstore -n bookstore -o jsonpath='{.status.loadBalancer.ingress[0].hostname}' 2>/dev/null)
[ -n "$ALB" ] && sleep 30 && curl -s http://$ALB/ && curl -s http://$ALB/api
```

Expected:

```
uid=101(nginx) gid=101(nginx) groups=101(nginx)
touch: /etc/nginx/hacked: Read-only file system
command terminated with exit code 1
10-listen-on-ipv6-by-default.sh: info: can not modify /etc/nginx/conf.d/default.conf (read-only file system?)
<h1>📚 Bookstore</h1><p>served by nginx on EKS</p>
{"books": 3}
```

Same app, same URL, a fraction of the attack surface. The `info:` log line is harmless: the image's startup script
noticed it can't edit its config and moved on.

**7. Look at the other namespaces' levels:**

```bash
kubectl get namespaces -L pod-security.kubernetes.io/enforce
```

Only `bookstore` is enforced. `kube-system` must stay `privileged`: the VPC CNI, kube-proxy and the EBS CSI node
agent genuinely need host access.

**🧹 Module 3 clean-up** (also removes the ALB):

```bash
kubectl delete namespace bookstore
```

Then make sure the IAM pieces from pages 03 and 04 are gone (each page ends with its clean-up commands).

---

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| `runAsNonRoot: true` with an image whose user is root | `CreateContainerConfigError: container has runAsNonRoot and image will run as root` | Use a non-root image, or set `runAsUser` to a non-zero UID the image supports |
| `readOnlyRootFilesystem` without a writable mount | App crashes: `Read-only file system` writing `/tmp`, `/var/cache`… | Mount `emptyDir` volumes at the paths the app writes |
| Dropping `ALL` capabilities on a port-80 server | `bind() to 0.0.0.0:80 failed (13: Permission denied)` | Listen on a port ≥ 1024 (e.g. 8080) and let the Service map 80 → 8080 |
| Enforcing `restricted` and only checking `kubectl get deploy` | Deployment looks fine but never updates | `kubectl get events` / `kubectl describe rs`: PSA errors appear there |
| Enforcing `restricted` on `kube-system` | System DaemonSets can't be recreated | Leave system namespaces at `privileged` |
| No `-version` on PSA labels | Rules change silently after a cluster upgrade | Pin `enforce-version: v1.36` and bump it on purpose |
| Forgetting the Service/NetworkPolicy when the container port changes | ALB 502/504 | Update `targetPort` and policy ports together |

---

## Quick recap

- By default a container runs as **root**, with a **writable** filesystem and a set of Linux **capabilities**.
- A **securityContext** locks it down: `runAsNonRoot`, `allowPrivilegeEscalation: false`, `drop: ["ALL"]`,
  `readOnlyRootFilesystem`, `seccompProfile: RuntimeDefault`.
- Use **non-root images** and **emptyDir** for the few paths the app writes.
- **Pod Security Admission** enforces a standard per namespace with **labels**: `privileged`, `baseline`,
  `restricted` × `enforce`, `warn`, `audit`.
- PSA checks **Pods at creation**; Deployment failures show up as ReplicaSet **events**.
- Preview with `kubectl label --dry-run=server` before enforcing.
- EKS adds **envelope encryption** of all API data (Secrets included) with AWS KMS by default.

**🎉 Module 3 complete.** The Bookstore is reachable through one ALB, every person and Pod has only the permissions
it needs, Pods may only talk along the paths you named, and containers run without root.

**Next problem:** everything we've run so far is **stateless**: delete a Pod and nothing is lost. A real Bookstore
needs **orders, users and uploaded files that survive** Pod restarts, rescheduling, node failures and even zone
outages. On EKS that means EBS and EFS, and they come with rules of their own. →
[Module 4 · Run Stateful Apps](../04-run-stateful-apps/README.md)

---

## 📚 Official documentation

| Reference | What it adds |
|---|---|
| [Configure a Security Context for a Pod or Container](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) | Every securityContext field with examples |
| [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) | The exact rules of `privileged`, `baseline` and `restricted` |
| [Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/) | Modes, labels, versions and exemptions |
| [Enforce Pod Security Standards with Namespace Labels](https://kubernetes.io/docs/tasks/configure-pod-container/enforce-standards-namespace-labels/) | The official step-by-step task |
| [Default envelope encryption for all Kubernetes API data (EKS)](https://docs.aws.amazon.com/eks/latest/userguide/envelope-encryption.html) | How EKS encrypts etcd data with AWS KMS |
| [Amazon EKS security best practices](https://docs.aws.amazon.com/eks/latest/best-practices/security.html) | AWS's full security checklist for EKS |

*Links verified 2026-12-12.*

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[05 Network Policies](05-network-policies.md)** | [Module 3](README.md) · [🏠 Reference home](../README.md) | **[Module 4 · 01 Volumes](../04-run-stateful-apps/01-volumes-and-ephemeral-storage.md)** ▶ |
