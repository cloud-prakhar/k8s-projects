# 05 · Network Policies

[⬅ Module 3](README.md) · Page 5 of 6 · [🏠 Reference home](../README.md)

[01 Services](01-services.md) › [02 Ingress & ALB](02-ingress-and-alb.md) › [03 RBAC & EKS Access](03-serviceaccounts-rbac-and-eks-access.md) › [04 Pod Identity](04-eks-pod-identity.md) › **05 Network Policies** › [06 Pod Security](06-pod-security.md)

---

## The problem: every Pod can talk to every Pod

Kubernetes networking is **flat and open** by default: any Pod, in any namespace, can open a connection to any other
Pod's IP and port. For the Bookstore that means:

| Who | Can reach | Should they? |
|---|---|---|
| `web` | `api` | ✅ Yes, that's the design |
| The internet, through the ALB | `web` and `api` | ✅ Yes |
| A random Pod in **another namespace** | `api`, and later the **database** | ❌ No |
| A hacked `web` Pod | Anything in the cluster, and the internet | ❌ It should reach only `api` and DNS |

A firewall at the VPC edge (security groups) doesn't help here: all these Pods are **inside** the same VPC. We need a
firewall **between Pods**. That's a **NetworkPolicy**.

---

## The idea in one picture

```mermaid
flowchart LR
    ALB["ALB<br/>(VPC IPs 192.168.x.x)"]:::external
    OTHER["Pod in namespace default<br/>(intruder)"]:::problem

    subgraph NS["Namespace bookstore · default deny (in AND out)"]
        direction LR
        W["Pod web<br/>app=web"]:::pod
        A["Pod api<br/>app=api"]:::pod
    end

    subgraph KS["Namespace kube-system"]
        DNS["CoreDNS<br/>k8s-app=kube-dns"]:::network
    end

    ALB -->|"✅ allow-from-vpc :80 / :5678"| W
    ALB -->|"✅"| A
    W -->|"✅ web-to-api :5678"| A
    W -->|"✅ allow-dns :53"| DNS
    A -->|"✅ allow-dns :53"| DNS
    OTHER -. "❌ dropped" .-> A
    W -. "❌ dropped (internet)" .-> OUT["🌍 Internet"]:::external

    classDef external fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0c4a6e
    classDef network  fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef pod      fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    classDef problem  fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
```

A **NetworkPolicy** selects some Pods and lists the traffic **allowed** to (ingress) or from (egress) them. Once any
policy selects a Pod for a direction, **everything not listed is dropped** in that direction.

---

## How it works

### The rules of the game

| Rule | Meaning |
|---|---|
| Pods start **non-isolated** | No policy selects them → all traffic allowed |
| A policy with `policyTypes: [Ingress]` selecting a Pod makes it **isolated for ingress** | Only listed sources may connect in |
| Same for `Egress` | Only listed destinations may be reached |
| Policies are **allow-lists that add up** | Two policies selecting a Pod = the union of both. There are no "deny" rules. |
| Replies are automatic | If a connection is allowed one way, its return packets are allowed too |
| Ports are **Pod ports** | The rule sees the Pod's `5678`, not the Service's `80`. The Service's address is translated before the policy is checked. |

### Who enforces it on EKS

A NetworkPolicy is just a record in the API. The **CNI plugin** has to turn it into packet filtering. On EKS the
**Amazon VPC CNI** does it with **eBPF** programs attached to each Pod's network interface, but **only** when
`enableNetworkPolicy: "true"` is set (our lab sets it).

| Component | Job |
|---|---|
| Network policy controller (run by EKS in the control plane) | Watches NetworkPolicies and resolves them into `PolicyEndpoint` objects (which Pod IPs, which ports) |
| `aws-network-policy-agent` (container inside the `aws-node` DaemonSet) | Loads the matching eBPF filters on each node |

> ⚠️ **Warning:** On a cluster where the CNI does *not* enforce policies, `kubectl apply` of a NetworkPolicy **succeeds
> and does nothing**. Always *test* a policy, never assume it.

### Selecting sources and destinations

| Selector | Matches |
|---|---|
| `podSelector: {matchLabels: {app: web}}` | Pods with that label **in the policy's own namespace** |
| `namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: kube-system}}` | All Pods in that namespace (every namespace carries this label automatically) |
| `namespaceSelector` **and** `podSelector` in the **same** list item | Those Pods, in those namespaces (AND) |
| `ipBlock: {cidr: 192.168.0.0/16}` | IP ranges: load balancers, VPC resources, the internet |
| `podSelector: {}` | **Every** Pod in the namespace |

### The four Bookstore policies

```yaml
# 1-default-deny.yaml
# WHY: start from zero. Every Pod in bookstore is isolated in both directions.
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: bookstore
spec:
  podSelector: {}                 # all Pods in this namespace
  policyTypes: [Ingress, Egress]  # and no rules → nothing allowed
---
# 2-allow-dns.yaml
# WHY: with egress denied, Pods can't even resolve "api". Allow DNS to CoreDNS only.
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: bookstore
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels: {kubernetes.io/metadata.name: kube-system}
          podSelector:                         # same list item → AND
            matchLabels: {k8s-app: kube-dns}
      ports:
        - {protocol: UDP, port: 53}
        - {protocol: TCP, port: 53}
---
# 3-web-to-api.yaml
# WHY: the one internal flow the design needs. Both sides must allow it:
#      web may SEND to api (egress), api may RECEIVE from web (ingress).
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-to-api
  namespace: bookstore
spec:
  podSelector:
    matchLabels: {app: api}
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels: {app: web}
      ports:
        - {protocol: TCP, port: 5678}          # the POD port, not the Service port 80
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-egress-to-api
  namespace: bookstore
spec:
  podSelector:
    matchLabels: {app: web}
  policyTypes: [Egress]
  egress:
    - to:
        - podSelector:
            matchLabels: {app: api}
      ports:
        - {protocol: TCP, port: 5678}
---
# 4-allow-from-vpc.yaml
# WHY: the ALB sends requests (and health checks) straight to Pod IPs from its own
#      VPC addresses. Without this, default-deny blocks the ALB and the site goes down.
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-from-vpc
  namespace: bookstore
spec:
  podSelector:
    matchExpressions:
      - {key: app, operator: In, values: [web, api]}
  policyTypes: [Ingress]
  ingress:
    - from:
        - ipBlock:
            cidr: 192.168.0.0/16               # the lab VPC's CIDR (eksctl default)
      ports:
        - {protocol: TCP, port: 80}
        - {protocol: TCP, port: 5678}
```

> 🏭 **Production:** `192.168.0.0/16` is the whole VPC, which also contains your nodes and **every Pod** (step 6 of
> Try it shows the consequence). For a tighter rule, allow only the **subnets** the ALB lives in, or use
> **Security Groups for Pods**.

---

## Try it

> 🧪 **Try it:** Starting here? Run the [catch-up block](README.md#-catch-up-block-starting-on-page-02-or-later) **and**
> step 2 of [page 02](02-ingress-and-alb.md#try-it) (the Ingress).

**1. Confirm enforcement is switched on:**

```bash
kubectl get crd policyendpoints.networking.k8s.aws
kubectl get daemonset aws-node -n kube-system -o jsonpath='{.spec.template.spec.containers[*].name}{"\n"}'
VPC_ID=$(aws eks describe-cluster --name $CLUSTER --region $REGION --query cluster.resourcesVpcConfig.vpcId --output text)
aws ec2 describe-vpcs --vpc-ids $VPC_ID --region $REGION --query 'Vpcs[0].CidrBlock' --output text
```

Expected: the `PolicyEndpoint` CRD exists, `aws-node` lists `aws-node aws-eks-nodeagent` (the policy agent), and the
VPC CIDR is `192.168.0.0/16`. If yours differs, use your CIDR in policy 4.

**2. Before: everything is open.** An "intruder" Pod in `default` reaches the api:

```bash
kubectl run intruder -n default --rm -it --restart=Never --image=busybox:1.36 -- \
  wget -qO- -T 3 http://api.bookstore
ALB=$(kubectl get ingress bookstore -n bookstore -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
curl -s -o /dev/null -w "ALB: %{http_code}\n" http://$ALB/
```

Expected: `{"books": 3}` and `ALB: 200`.

**3. Apply default deny and watch everything stop:**

```bash
kubectl apply -n bookstore -f - <<'EOF'
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: default-deny}
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
EOF
kubectl run intruder -n default --rm -it --restart=Never --image=busybox:1.36 -- wget -qO- -T 3 http://api.bookstore
kubectl exec -n bookstore deploy/web -- wget -qO- -T 3 http://api
sleep 60; curl -s -o /dev/null -w "ALB: %{http_code}\n" --max-time 15 http://$ALB/
```

Expected:

| Test | Result | Why |
|---|---|---|
| intruder → api | `wget: download timed out` | api ingress is denied |
| web → api | `wget: bad address 'api'` | web's egress is denied, **including DNS** |
| ALB | `ALB: 504` or `503` | The ALB's health checks are dropped; targets go unhealthy |

Dropped packets **time out**; they're not refused. "It hangs" is the classic NetworkPolicy symptom.

**4. Allow DNS:**

```bash
kubectl apply -n bookstore -f - <<'EOF'
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: allow-dns}
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: kube-system}}
          podSelector: {matchLabels: {k8s-app: kube-dns}}
      ports:
        - {protocol: UDP, port: 53}
        - {protocol: TCP, port: 53}
EOF
kubectl exec -n bookstore deploy/web -- wget -qO- -T 3 http://api
```

Expected: now `wget: download timed out`. The name resolves; the connection is still blocked. Progress.

**5. Allow web → api (both directions of the rule):**

```bash
kubectl apply -n bookstore -f - <<'EOF'
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: web-to-api}
spec:
  podSelector: {matchLabels: {app: api}}
  policyTypes: [Ingress]
  ingress:
    - from: [{podSelector: {matchLabels: {app: web}}}]
      ports: [{protocol: TCP, port: 5678}]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: web-egress-to-api}
spec:
  podSelector: {matchLabels: {app: web}}
  policyTypes: [Egress]
  egress:
    - to: [{podSelector: {matchLabels: {app: api}}}]
      ports: [{protocol: TCP, port: 5678}]
EOF
kubectl exec -n bookstore deploy/web -- wget -qO- -T 3 http://api
kubectl exec -n bookstore deploy/web -- wget -qO- -T 3 http://example.com || echo "internet blocked ✅"
kubectl run intruder -n default --rm -it --restart=Never --image=busybox:1.36 -- wget -qO- -T 3 http://api.bookstore
```

Expected: `{"books": 3}`; `internet blocked ✅`; the intruder still times out.

**6. Let the ALB back in:**

```bash
kubectl apply -n bookstore -f - <<'EOF'
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: allow-from-vpc}
spec:
  podSelector:
    matchExpressions: [{key: app, operator: In, values: [web, api]}]
  policyTypes: [Ingress]
  ingress:
    - from: [{ipBlock: {cidr: 192.168.0.0/16}}]
      ports: [{protocol: TCP, port: 80}, {protocol: TCP, port: 5678}]
EOF
sleep 45; curl -s -o /dev/null -w "ALB: %{http_code}\n" http://$ALB/ ; curl -s http://$ALB/api
kubectl get networkpolicy -n bookstore
kubectl run intruder -n default --rm -it --restart=Never --image=busybox:1.36 -- wget -qO- -T 3 http://api.bookstore
```

Expected: `ALB: 200`, `{"books": 3}`, five policies listed, and then a surprise: **the intruder gets in again**
(`{"books": 3}`).

> ⚠️ **Warning:** That last result is the lesson of this step. On EKS **every Pod IP is a VPC IP**, so an `ipBlock`
> for the whole VPC also matches every Pod in the cluster, including the intruder. `ipBlock` is meant for addresses
> *outside* the cluster. In this lab nodes, Pods and the ALB all share the same public subnets, so there's no
> narrower range to pick. 🏭 In production, put the ALB in its own subnets and allow only those CIDRs, or use
> **Security Groups for Pods** so the ALB's security group is the only thing allowed in. Delete `allow-from-vpc` and
> the intruder is blocked again (and so is the ALB).

**7. Inspect what EKS computed:**

```bash
kubectl get policyendpoints -n bookstore
kubectl get policyendpoint -n bookstore -o yaml | grep -A3 "podSelectorEndpoints" | head -12
```

Expected: one `PolicyEndpoint` per policy, listing the actual Pod IPs each rule applies to.

Keep the policies: page 06 works fine with them in place.

---

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| CNI doesn't enforce policies | Policies exist, traffic flows anyway | On EKS set `enableNetworkPolicy: "true"` on the VPC CNI; then **test** |
| Default deny for egress without a DNS rule | `bad address` for every name | Always pair egress deny with `allow-dns` |
| Writing the **Service** port (80) in the rule | Connections time out | Use the **Pod / container** port (5678) |
| Allowing only one side of a flow | Still times out | Egress on the client **and** ingress on the server (when both are isolated) |
| `namespaceSelector` and `podSelector` as **two** list items | Allows *all* of kube-system **or** any kube-dns Pod (OR) | Put both in the **same** item for AND |
| Forgetting the load balancer | ALB returns 502/503/504 after default deny | Allow the ALB's source range (or security group) to the Pod ports |
| Testing only by reading the YAML | False sense of security | Prove it with `wget -T 3` from an allowed **and** a forbidden Pod |

---

## Quick recap

- By default **all Pods can reach all Pods**. A NetworkPolicy is a firewall **between Pods**.
- Selecting a Pod for a direction makes it **isolated**: only listed traffic is allowed; replies flow automatically.
- Policies are **allow-lists** that **add up**; there's no deny rule. Start with **default deny**, then allow.
- Rules use **labels** (`podSelector`, `namespaceSelector`) or **IP ranges** (`ipBlock`), and **Pod ports**.
- On EKS the **VPC CNI** enforces policies with eBPF, only when `enableNetworkPolicy` is on.
- Egress deny needs an explicit **DNS** allow; a target-type-`ip` **ALB** needs an explicit ingress allow.

**Next problem:** traffic is controlled. But what about what happens **inside** a container? Our nginx runs as
**root**, can write anywhere in its filesystem and holds Linux capabilities it never uses. If an attacker gets in,
they start with all of that. And nothing stops a teammate deploying a Pod with `privileged: true`. →
[06 · Pod Security](06-pod-security.md)

---

## 📚 Official documentation

| Reference | What it adds |
|---|---|
| [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/) | Every field, isolation rules, and worked examples |
| [Declare Network Policy](https://kubernetes.io/docs/tasks/administer-cluster/declare-network-policy/) | The official step-by-step tutorial |
| [Limit pod traffic with Kubernetes network policies (EKS)](https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy.html) | How the VPC CNI enforces policies and its limitations |
| [Troubleshoot Kubernetes network policies for Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/network-policies-troubleshooting.html) | Policy logs, PolicyEndpoints and common issues |

*Links verified 2026-12-12.*

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[04 Pod Identity](04-eks-pod-identity.md)** | [Module 3](README.md) · [🏠 Reference home](../README.md) | **[06 Pod Security](06-pod-security.md)** ▶ |
