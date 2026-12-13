# 01 · Services

[⬅ Module 3](README.md) · Page 1 of 6 · [🏠 Reference home](../README.md)

**01 Services** › [02 Ingress & ALB](02-ingress-and-alb.md) › [03 RBAC & EKS Access](03-serviceaccounts-rbac-and-eks-access.md) › [04 Pod Identity](04-eks-pod-identity.md) › [05 Network Policies](05-network-policies.md) › [06 Pod Security](06-pod-security.md)

---

## The problem: Pod IPs are not addresses you can rely on

The Bookstore has a `web` Deployment (nginx) and an `api` Deployment. On EKS every Pod gets a real VPC IP, for example
`192.168.34.17`. It's tempting to just use it. Here is what goes wrong:

| What you try | What happens |
|---|---|
| Point `web` at the `api` Pod's IP | The Pod restarts or is rescheduled → **new IP** → `web` breaks |
| Run 2 `api` replicas | Now there are **2 IPs**. Who chooses between them? Who stops sending to a dead one? |
| Give the IP to a customer | Pod IPs are private VPC addresses: **unreachable from the internet** |

We need **one stable name and address** in front of a changing group of Pods, plus a way in from outside. That's a
**Service**.

---

## The idea in one picture

```mermaid
flowchart LR
    C["Client Pod<br/>curl http://api"]:::pod
    DNS["CoreDNS<br/>api.bookstore.svc.cluster.local<br/>→ 10.100.42.7"]:::network
    SVC["Service/api<br/>ClusterIP 10.100.42.7 : 80<br/>selector app=api"]:::network
    ES["EndpointSlice/api-xxxxx<br/>192.168.34.17:5678 ✅<br/>192.168.71.4:5678 ✅"]:::network
    KP["kube-proxy on every node<br/>rewrites 10.100.42.7 →<br/>one ready Pod IP"]:::control
    P1["Pod api-…-a<br/>192.168.34.17"]:::pod
    P2["Pod api-…-b<br/>192.168.71.4"]:::pod

    C -->|"1 · look up name"| DNS
    C -->|"2 · connect to ClusterIP"| KP
    SVC -.->|"selector finds Pods"| ES
    ES -.->|"programs rules"| KP
    KP -->|"3 · forwarded"| P1
    KP -.-> P2

    classDef network  fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef pod      fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    classDef control  fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a
```

A **Service** is a stable virtual IP and DNS name. It **selects Pods by label**, keeps a live list of the healthy
ones, and spreads connections across them.

---

## How it works

### The mechanism, step by step

1. You create `Service/api` with `selector: app: api`. The API server gives it a **ClusterIP** from the Service CIDR
   (on EKS, `10.100.0.0/16` by default).
2. The **EndpointSlice controller** watches Pods with label `app=api`. Every Pod that is **Ready** goes into an
   **EndpointSlice**: a list of `IP:port` pairs. A Pod that fails its readiness check is removed.
3. **kube-proxy** on every node watches Services and EndpointSlices and writes **iptables** rules: "traffic to
   `10.100.42.7:80` → pick one of these Pod IPs, port 5678".
4. **CoreDNS** answers `api` (inside the same namespace) or `api.bookstore.svc.cluster.local` (from anywhere) with
   the ClusterIP.

> **Mental model:** the ClusterIP is not on any machine. No process listens on it. It's a **forwarding rule** that
> exists on every node. That's why you can't `ping` a ClusterIP, but you *can* connect to its port.

### The Service manifest

```yaml
# service-api.yaml
# WHY: give the changing set of api Pods ONE stable name and address.
apiVersion: v1
kind: Service
metadata:
  name: api                 # becomes the DNS name: api.bookstore.svc.cluster.local
  namespace: bookstore
spec:
  type: ClusterIP           # the default: reachable only inside the cluster
  selector:
    app: api                # send traffic to Pods carrying this label
  ports:
    - name: http
      port: 80              # the port clients connect to on the Service
      targetPort: 5678      # the port the container actually listens on
      protocol: TCP
```

| Field | Meaning | Beginner trap |
|---|---|---|
| `selector` | Which Pods receive traffic, by label | Must match the **Pod template labels**, not the Deployment's own labels |
| `port` | What clients use | Can differ from the container port |
| `targetPort` | Where the container listens | Wrong value → connections refused, though endpoints exist |
| `type` | How far the Service is exposed (next table) | |

### The four Service types

| `type` | Reachable from | On EKS, what gets created |
|---|---|---|
| `ClusterIP` | Inside the cluster only | Just iptables rules on each node |
| `NodePort` | `<any node IP>:30000–32767` | A port opened on every node. Nodes are in a security group, so it's still blocked from the internet unless you open it. |
| `LoadBalancer` | The internet (or your VPC) | A real **AWS Network Load Balancer (NLB)**, created by the AWS Load Balancer Controller |
| `ExternalName` | — | Just a DNS alias (CNAME) to an outside name, e.g. an RDS endpoint |

### `type: LoadBalancer` on EKS: who does what

```mermaid
sequenceDiagram
    autonumber
    participant You as 👩‍💻 You
    participant API as API server
    participant LBC as AWS Load Balancer Controller
    participant AWS as AWS (ELB API)
    You->>API: apply Service type LoadBalancer
    API-->>LBC: watch event - new LoadBalancer Service
    LBC->>AWS: create NLB + target group + security group rules
    LBC->>AWS: register Pod IPs as targets (target type ip)
    AWS-->>LBC: DNS name k8s-bookstor-web-xxxx.elb.us-east-1.amazonaws.com
    LBC->>API: write the DNS name into Service status
    You->>API: kubectl get svc - EXTERNAL-IP shows the DNS name
```

The **annotations** tell the controller what kind of load balancer you want:

```yaml
# service-web-nlb.yaml
# WHY: let people on the internet reach the web Pods.
apiVersion: v1
kind: Service
metadata:
  name: web-public
  namespace: bookstore
  annotations:
    # Hand this Service to the AWS Load Balancer Controller (not the legacy built-in code)
    service.beta.kubernetes.io/aws-load-balancer-type: external
    # Send traffic straight to Pod IPs (possible because VPC CNI gives Pods VPC IPs)
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip
    # internet-facing = public; internal = only inside the VPC
    service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

| Target type | Path a packet takes | When to use |
|---|---|---|
| `ip` | NLB → **Pod IP** directly | The default choice on EKS with the VPC CNI. Fewer hops, and the NLB health-checks each Pod. |
| `instance` | NLB → **NodePort** on a node → kube-proxy → Pod (maybe on another node) | Pods without VPC IPs (other CNIs) |

> ⚠️ **Warning:** Every `type: LoadBalancer` Service creates **one billed NLB**. Ten Services = ten load balancers.
> Page 02 fixes this with Ingress.

> **Note:** Without the `aws-load-balancer-type: external` annotation, EKS's built-in cloud integration creates an
> older **Classic Load Balancer** instead. It works, but it's the legacy path: always use the controller.

---

## Try it

> 🧪 **Try it:** Deploy the two Bookstore apps, connect through a ClusterIP, watch endpoints change, then expose `web`
> to the internet through an NLB.

**1. Create the namespace and the two apps:**

```bash
kubectl create namespace bookstore
kubectl apply -n bookstore -f - <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-page
data:
  index.html: |
    <h1>📚 Bookstore</h1><p>served by nginx on EKS</p>
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels: {app: web}
spec:
  replicas: 2
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}        # ← the Service selects this label
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
          volumeMounts:
            - name: page
              mountPath: /usr/share/nginx/html
      volumes:
        - name: page
          configMap:
            name: web-page
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  labels: {app: api}
spec:
  replicas: 2
  selector:
    matchLabels: {app: api}
  template:
    metadata:
      labels: {app: api}
    spec:
      containers:
        - name: echo
          image: hashicorp/http-echo:1.0.0   # tiny server that returns fixed text
          args: ["-listen=:5678", "-text={\"books\": 3}"]
          ports:
            - containerPort: 5678
EOF
kubectl get pods -n bookstore -o wide
```

Expected: four Pods `Running`, each with a `192.168.x.x` IP (a real VPC address), spread across nodes.

**2. Create ClusterIP Services for both:**

```bash
kubectl apply -n bookstore -f - <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector: {app: web}
  ports:
    - port: 80
      targetPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector: {app: api}
  ports:
    - port: 80
      targetPort: 5678
EOF
kubectl get svc,endpointslices -n bookstore
```

Expected: `service/web` and `service/api` with a `10.100.x.x` CLUSTER-IP, and one EndpointSlice each listing **two**
Pod IPs.

**3. Connect by name from inside the cluster:**

```bash
kubectl run client -n bookstore --rm -it --restart=Never --image=busybox:1.36 -- \
  sh -c 'nslookup api; wget -qO- http://api; echo; wget -qO- http://web'
```

Expected:

```
Name:   api.bookstore.svc.cluster.local
Address: 10.100.42.7
{"books": 3}
<h1>📚 Bookstore</h1><p>served by nginx on EKS</p>
```

> **Note:** busybox's `nslookup` also prints lines like `** server can't find api.svc.cluster.local: NXDOMAIN` and
> `api.us-east-1.compute.internal: NXDOMAIN` (tested 2026-12-12). That's normal: it tries every **search domain**
> in the Pod's `/etc/resolv.conf` in turn. The line that matters is the one with `Name: api.bookstore.svc.cluster.local`
> and an `Address`.

**4. Watch the Service follow the Pods.** In a second terminal run
`kubectl get endpointslices -n bookstore -l kubernetes.io/service-name=api -w`, then in the first:

```bash
kubectl delete pod -n bookstore -l app=api --wait=false
```

Expected: the old IPs disappear from the EndpointSlice and two **new** IPs appear within seconds. The name `api` and
the ClusterIP never changed. Press `Ctrl+C` to stop watching.

**5. Break it on purpose: a selector typo.**

```bash
kubectl patch svc api -n bookstore -p '{"spec":{"selector":{"app":"apii"}}}'
kubectl get endpointslices -n bookstore -l kubernetes.io/service-name=api
kubectl patch svc api -n bookstore -p '{"spec":{"selector":{"app":"api"}}}'    # fix it again
```

Expected (before the fix): `ENDPOINTS` is `<unset>`. The Service exists, DNS works, but **no Pod matches**, so every
connection fails. This is the #1 Service bug.

**6. Expose `web` to the internet with an NLB:**

```bash
kubectl apply -n bookstore -f - <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: web-public
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: external
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip
    service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing
spec:
  type: LoadBalancer
  selector: {app: web}
  ports:
    - port: 80
      targetPort: 80
EOF
kubectl get svc web-public -n bookstore -w
```

Expected: `EXTERNAL-IP` changes from `<pending>` to a DNS name like
`k8s-bookstor-webpubli-1a2b3c4d5e-0123456789abcdef.elb.us-east-1.amazonaws.com`. Press `Ctrl+C`, then:

```bash
NLB=$(kubectl get svc web-public -n bookstore -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
echo "$NLB"
curl -s --retry 30 --retry-delay 10 --retry-all-errors "http://$NLB"
```

Expected (after 2–4 minutes while AWS provisions the NLB and DNS spreads): the Bookstore HTML. Open the same URL in
your browser.

> **Tip:** Stuck at `<pending>`? `kubectl describe svc web-public -n bookstore` shows the controller's events, and
> `kubectl logs -n kube-system deploy/aws-load-balancer-controller | tail` shows why AWS refused.

**7. Delete the NLB now (it costs money, and page 02 replaces it):**

```bash
kubectl delete svc web-public -n bookstore
```

Keep the namespace, the Deployments and the two ClusterIP Services: page 02 uses them.

---

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Selector doesn't match Pod labels | Endpoints `<unset>`; connection refused or timeout | `kubectl get pods --show-labels`; fix the selector |
| `targetPort` ≠ container port | Endpoints exist but `connection refused` | Match the `containerPort` (or use a named port) |
| Connecting to a Service in another namespace by short name | `bad address 'api'` | Use `api.<namespace>` or the full `…svc.cluster.local` name |
| Expecting `ping` to a ClusterIP to work | 100% packet loss | ClusterIPs only forward their ports. Test with `wget`/`curl`. |
| Forgetting the `aws-load-balancer-type: external` annotation | A Classic Load Balancer appears | Add the annotation; recreate the Service |
| Deleting the cluster with LoadBalancer Services still present | Orphaned NLBs keep billing | Delete Services (or the namespace) before the cluster |
| Pods not Ready | Endpoints list is empty or short | Readiness controls endpoints. Fix the probe or the app. |

---

## Quick recap

- A **Service** gives a changing set of Pods **one stable DNS name and virtual IP**.
- It finds Pods by **label selector**; only **Ready** Pods land in its **EndpointSlice**.
- **kube-proxy** programs forwarding rules on every node; **CoreDNS** turns the name into the ClusterIP.
- `ClusterIP` is internal; `NodePort` opens a port on every node; `LoadBalancer` creates a real cloud load balancer.
- On EKS, the **AWS Load Balancer Controller** turns a `LoadBalancer` Service into an **NLB**; `target-type: ip`
  sends traffic straight to Pod IPs.
- One `LoadBalancer` Service = one billed NLB.

**Next problem:** exposing `web` and `api` this way means **two** NLBs, with no way to say "`/api` goes to the api,
everything else to web", and no place to terminate HTTPS for a hostname. We need **one smart entrance** that routes
by path and host. → [02 · Ingress & the AWS Load Balancer Controller](02-ingress-and-alb.md)

---

## 📚 Official documentation

| Reference | What it adds |
|---|---|
| [Service](https://kubernetes.io/docs/concepts/services-networking/service/) | Every Service type, ports, headless Services, session affinity |
| [EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/) | How the list of ready Pods is stored and scaled |
| [DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/) | The exact DNS names Kubernetes creates |
| [Route TCP and UDP traffic with Network Load Balancers (EKS)](https://docs.aws.amazon.com/eks/latest/userguide/network-load-balancing.html) | NLB annotations, target types and subnets on EKS |

*Links verified 2026-12-12.*

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[☁️ EKS Lab Setup](../EKS-LAB-SETUP.md)** | [Module 3](README.md) · [🏠 Reference home](../README.md) | **[02 Ingress & ALB](02-ingress-and-alb.md)** ▶ |
