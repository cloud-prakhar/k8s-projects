# 02 · Ingress & the AWS Load Balancer Controller

[⬅ Module 3](README.md) · Page 2 of 6 · [🏠 Reference home](../README.md)

[01 Services](01-services.md) › **02 Ingress & ALB** › [03 RBAC & EKS Access](03-serviceaccounts-rbac-and-eks-access.md) › [04 Pod Identity](04-eks-pod-identity.md) › [05 Network Policies](05-network-policies.md) › [06 Pod Security](06-pod-security.md)

---

## The problem: one load balancer per Service doesn't scale

On page 01 we exposed `web` with a `LoadBalancer` Service and got an NLB. Now the Bookstore wants `api` public too.

| Approach | Result |
|---|---|
| Another `LoadBalancer` Service | A **second** NLB and a second DNS name. Ten microservices = ten bills. |
| "Send `/api/*` to api, everything else to web" | An NLB works at the **TCP** level (layer 4). It never reads the URL, so it can't route by path. |
| "`books.example.com` → web, `admin.example.com` → admin" | Same: an NLB can't see the HTTP `Host` header |
| HTTPS with a certificate | Each app would have to manage its own certificate |

We want **one** entrance that understands **HTTP**: route by path and host, terminate HTTPS, and send each request to
the right Service. In Kubernetes that's an **Ingress**; on EKS the thing that makes it real is an **Application
Load Balancer (ALB)**.

---

## The idea in one picture

```mermaid
flowchart LR
    U["🌍 Browser<br/>http://k8s-bookstore-….elb.amazonaws.com"]:::external
    subgraph AWS["☁️ AWS"]
        ALB["ALB (layer 7)<br/>listener :80 (and :443)<br/>rules: /api → tg-api · / → tg-web"]:::network
        TGW["Target group web<br/>Pod IPs :80"]:::network
        TGA["Target group api<br/>Pod IPs :5678"]:::network
    end
    subgraph K8S["EKS cluster · namespace bookstore"]
        ING["Ingress/bookstore<br/>ingressClassName: alb"]:::network
        LBC["AWS Load Balancer Controller<br/>(kube-system)"]:::workload
        W1["Pod web"]:::pod
        W2["Pod web"]:::pod
        A1["Pod api"]:::pod
        A2["Pod api"]:::pod
    end

    U --> ALB
    ALB -->|"path /"| TGW --> W1 & W2
    ALB -->|"path /api"| TGA --> A1 & A2
    ING -.->|"watched by"| LBC
    LBC -.->|"creates and keeps in sync"| ALB

    classDef external fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0c4a6e
    classDef network  fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef workload fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12
    classDef pod      fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
```

An **Ingress** is a list of **HTTP routing rules** (host + path → Service). It does nothing by itself: an **Ingress
controller** reads it and configures a real proxy. On EKS the **AWS Load Balancer Controller** turns each Ingress into
an **ALB** with listeners, rules and target groups.

---

## How it works

### Three objects, three jobs

| Object | Who creates it | Job |
|---|---|---|
| **IngressClass** `alb` | Installed with the controller (lab setup, step 7) | Says "Ingresses with `ingressClassName: alb` belong to the AWS Load Balancer Controller" |
| **Ingress** | You | The routing rules for your app |
| **ALB + target groups** | The controller, in AWS | The real load balancer that receives internet traffic |

### What happens after `kubectl apply`

1. The controller sees a new Ingress with class `alb`.
2. It finds the **public subnets** (tagged `kubernetes.io/role/elb=1` by eksctl) and creates an **ALB** there, plus a
   security group.
3. For each backend Service it creates a **target group** and registers the **Pod IPs** from the Service's
   EndpointSlice (target type `ip`). The Service is used only to *find* the Pods: traffic does **not** go through
   kube-proxy.
4. It writes a **listener rule** per path/host.
5. It writes the ALB's DNS name into the Ingress `status`. `kubectl get ingress` shows it under `ADDRESS`.
6. From now on it keeps watching: Pods come and go → targets are registered and deregistered.

### The Ingress manifest

```yaml
# ingress.yaml
# WHY: one ALB for the whole Bookstore, routing by URL path.
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: bookstore
  namespace: bookstore
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing   # public ALB (internal = VPC only)
    alb.ingress.kubernetes.io/target-type: ip           # targets are Pod IPs, not nodes
    alb.ingress.kubernetes.io/healthcheck-path: /       # ALB checks each Pod here
    alb.ingress.kubernetes.io/group.name: bookstore     # Ingresses with the same group share ONE ALB
spec:
  ingressClassName: alb             # hand this Ingress to the AWS Load Balancer Controller
  rules:
    - http:
        paths:
          - path: /api              # /api, /api/, /api/books …
            pathType: Prefix
            backend:
              service:
                name: api
                port:
                  number: 80
          - path: /                 # everything else
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
```

| Field | Meaning |
|---|---|
| `ingressClassName: alb` | Which controller owns this Ingress. Leave it out and nothing happens. |
| `pathType: Prefix` | Match the path and anything below it, split on `/`. `Exact` matches only that exact path. |
| `backend.service` | Which Service (and port) receives matching requests |
| `host:` *(optional, per rule)* | Match only requests for this hostname, e.g. `books.example.com` |
| `group.name` annotation | Several Ingresses (even in different namespaces) merge into **one** ALB: a big cost saving |

> **Note:** The **most specific** rule wins: `/api` is checked before `/`. The ALB evaluates rules in priority order,
> and the controller sorts longer paths first.

### NLB vs ALB at a glance

| | NLB (`Service type: LoadBalancer`) | ALB (`Ingress`) |
|---|---|---|
| Layer | 4: TCP/UDP | 7: HTTP/HTTPS |
| Routes by path / host | ❌ | ✅ |
| Terminates HTTPS with an ACM certificate | Possible (TLS listener), no HTTP routing | ✅ The common case |
| Many apps behind one load balancer | ❌ One per Service | ✅ With `group.name` |
| Use for | Databases, gRPC/TCP, non-HTTP, static IPs | Websites and HTTP APIs |

### HTTPS with AWS Certificate Manager (optional, needs a domain)

The ALB terminates HTTPS using a certificate from **AWS Certificate Manager (ACM)**: free, auto-renewed, and the
private key never touches your cluster.

```yaml
metadata:
  annotations:
    # …the four annotations above, plus:
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:us-east-1:<ACCOUNT_ID>:certificate/<CERT_ID>
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS": 443}]'
    alb.ingress.kubernetes.io/ssl-redirect: '443'     # every http:// request → 301 to https://
spec:
  ingressClassName: alb
  rules:
    - host: books.example.com                         # the name on the certificate
      http:
        paths: [ … same paths as above … ]
```

The steps, if you own a domain:

1. `aws acm request-certificate --domain-name books.example.com --validation-method DNS --region $REGION`
2. Add the CNAME record ACM gives you (`aws acm describe-certificate --certificate-arn <arn>`) to your DNS.
3. Wait until the status is `ISSUED`, put the ARN in the annotation, and apply.
4. Point `books.example.com` (CNAME or Route 53 alias) at the ALB's DNS name.

> 🏭 **Production:** in production you'd also install **ExternalDNS** so Route 53 records are created from the Ingress
> automatically, and add the `alb.ingress.kubernetes.io/wafv2-acl-arn` annotation to put AWS WAF in front.

### Zero-downtime deploys: Pod readiness gates

When a Pod is replaced, the ALB may still send it requests for a few seconds. The controller can make a new Pod
**not Ready** until the ALB says its target is **healthy**. Turn it on per namespace:

```bash
kubectl label namespace bookstore elbv2.k8s.aws/pod-readiness-gate-inject=enabled
```

New Pods then carry a readiness gate, and a rolling update waits for the ALB, not just the container.

---

## Try it

> 🧪 **Try it:** Starting here? Run the [catch-up block](README.md#-catch-up-block-starting-on-page-02-or-later) first.

**1. Check the controller and the IngressClass are present:**

```bash
kubectl get deployment aws-load-balancer-controller -n kube-system
kubectl get ingressclass alb
```

Expected: `2/2` ready, and `alb  ingress.k8s.aws/alb`. Missing? Go back to step 7 of the
[lab setup](../EKS-LAB-SETUP.md#step-7--install-the-aws-load-balancer-controller).

**2. Create the Ingress:**

```bash
kubectl apply -n bookstore -f - <<'EOF'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: bookstore
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/healthcheck-path: /
    alb.ingress.kubernetes.io/group.name: bookstore
spec:
  ingressClassName: alb
  rules:
    - http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service: {name: api, port: {number: 80}}
          - path: /
            pathType: Prefix
            backend:
              service: {name: web, port: {number: 80}}
EOF
kubectl get ingress bookstore -n bookstore -w
```

Expected: after ~30 seconds, `ADDRESS` shows `k8s-bookstore-….us-east-1.elb.amazonaws.com`. Press `Ctrl+C`.

**3. Call both paths through the one ALB** (the first answer can take 2–4 minutes while the ALB becomes active):

```bash
ALB=$(kubectl get ingress bookstore -n bookstore -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
curl -s --retry 30 --retry-delay 10 --retry-all-errors "http://$ALB/"
curl -s "http://$ALB/api"
curl -s "http://$ALB/api/books/42"
```

Expected:

```
<h1>📚 Bookstore</h1><p>served by nginx on EKS</p>
{"books": 3}
{"books": 3}
```

One DNS name, two apps, routed by path.

**4. See what the controller built in AWS:**

```bash
kubectl describe ingress bookstore -n bookstore | tail -5
aws elbv2 describe-load-balancers --region $REGION \
  --query "LoadBalancers[?contains(LoadBalancerName,'bookstore')].[LoadBalancerName,Type,Scheme,State.Code]" --output table
aws elbv2 describe-target-groups --region $REGION \
  --query "TargetGroups[?contains(TargetGroupName,'bookstor')].[TargetGroupName,TargetType,Port]" --output table
```

Expected: an event `Successfully reconciled`; one `application` load balancer, `internet-facing`, `active`; two
target groups of type `ip` (ports 80 and 5678).

**5. Add host-based routing without a real domain.** Add a rule that only matches `Host: admin.bookstore.local`:

```bash
kubectl patch ingress bookstore -n bookstore --type=json -p '[
  {"op":"add","path":"/spec/rules/0","value":
    {"host":"admin.bookstore.local","http":{"paths":[
      {"path":"/","pathType":"Prefix","backend":{"service":{"name":"api","port":{"number":80}}}}]}}}]'
sleep 20
curl -s -H "Host: admin.bookstore.local" "http://$ALB/"
curl -s "http://$ALB/"
```

Expected: with the header you get `{"books": 3}` (the admin rule → api); without it you still get the web page. Real
browsers send the `Host` header from the URL, so with real DNS this is how many sites share one ALB.

**6. Watch targets follow Pods.** Scale `web` and look at the target group:

```bash
kubectl scale deployment web -n bookstore --replicas=3
TG=$(aws elbv2 describe-target-groups --region $REGION \
  --query "TargetGroups[?contains(TargetGroupName,'bookstor') && Port==\`80\`].TargetGroupArn" --output text)
sleep 30; aws elbv2 describe-target-health --target-group-arn "$TG" --region $REGION \
  --query "TargetHealthDescriptions[].[Target.Id,TargetHealth.State]" --output table
```

Expected: **three** Pod IPs, each `healthy` (or `initial` for a few seconds). Compare with
`kubectl get pods -n bookstore -l app=web -o wide`: same IPs.

**7. Break it on purpose: forget the class.**

```bash
kubectl apply -n bookstore -f - <<'EOF'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: no-class
spec:
  rules:
    - http:
        paths:
          - {path: /, pathType: Prefix, backend: {service: {name: web, port: {number: 80}}}}
EOF
sleep 30; kubectl get ingress no-class -n bookstore
kubectl delete ingress no-class -n bookstore
```

Expected: `ADDRESS` stays **empty forever**, with no error anywhere. No controller claimed the Ingress. This is the
most confusing Ingress failure because nothing complains.

Keep `Ingress/bookstore`: page 05 needs it. Scale web back with `kubectl scale deployment web -n bookstore
--replicas=2`.

---

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| No `ingressClassName` | `ADDRESS` empty forever, no events | Add `ingressClassName: alb` |
| Controller missing or crashing | `ADDRESS` empty; events say nothing | `kubectl get deploy -n kube-system aws-load-balancer-controller` and its logs |
| Public subnets not tagged `kubernetes.io/role/elb=1` | Event: `couldn't auto-discover subnets` | eksctl tags them; for your own VPC, add the tag |
| Backend Service has no ready Pods | ALB returns **503** | Fix the Pods / selector (see page 01) |
| Health check path returns 404 or 302 | ALB returns **502/503**; targets `unhealthy` | Set `alb.ingress.kubernetes.io/healthcheck-path` to a path that returns 200 |
| Every Ingress without `group.name` | One ALB per Ingress, multiplying cost | Share ALBs with `group.name` |
| Deleting the cluster before the Ingress | The ALB is orphaned and keeps billing | Delete Ingresses (or namespaces) first |

---

## Quick recap

- An **Ingress** holds **HTTP routing rules** (host + path → Service). An **Ingress controller** makes them real.
- On EKS, the **AWS Load Balancer Controller** turns each Ingress into an **ALB** with **target groups of Pod IPs**.
- `ingressClassName: alb` claims the Ingress; annotations choose scheme, target type, health checks and sharing.
- **ALB = layer 7** (paths, hosts, HTTPS with ACM). **NLB = layer 4** (TCP/UDP, fastest, static IPs).
- `group.name` puts many Ingresses behind **one ALB**.
- **Readiness gates** make rolling updates wait for the ALB to see the new Pod as healthy.

**Next problem:** the Bookstore is reachable. But look at *who* can change it: right now **you are cluster admin**, and
every Pod automatically gets a Kubernetes API token. A new teammate needs to view the `bookstore` namespace, not
delete the whole cluster. We need to control **who may do what**. →
[03 · ServiceAccounts, RBAC & EKS Access](03-serviceaccounts-rbac-and-eks-access.md)

---

## 📚 Official documentation

| Reference | What it adds |
|---|---|
| [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) | Rules, path types, default backends, TLS |
| [Ingress Controllers](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/) | What an IngressClass is and how controllers claim Ingresses |
| [Route application and HTTP traffic with Application Load Balancers (EKS)](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html) | The EKS guide to ALB Ingress |
| [AWS Load Balancer Controller: Ingress annotations](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/ingress/annotations/) | Every `alb.ingress.kubernetes.io/*` annotation |
| [AWS Certificate Manager: request a public certificate](https://docs.aws.amazon.com/acm/latest/userguide/acm-public-certificates.html) | Getting the HTTPS certificate the ALB uses |

*Links verified 2026-12-12.*

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[01 Services](01-services.md)** | [Module 3](README.md) · [🏠 Reference home](../README.md) | **[03 RBAC & EKS Access](03-serviceaccounts-rbac-and-eks-access.md)** ▶ |
