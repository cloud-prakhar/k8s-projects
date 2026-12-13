# 📖 Glossary

[🏠 Reference home](README.md) · Every term used in all five modules, in plain language

[Module 1 — Control Room](01-control-room-for-containers/README.md) · [Module 2 — Deploy Apps](02-deploy-apps-the-kubernetes-way/README.md) · [☁️ EKS Lab Setup](EKS-LAB-SETUP.md) · [Module 3 — Secure & Expose](03-secure-and-expose-apps/README.md) · [Module 4 — Stateful Apps](04-run-stateful-apps/README.md) · [Module 5 — Scale Smartly](05-scale-workloads-smartly/README.md)

---

Each entry links to the page that explains it in depth.

## A–C

| Term | Plain-language meaning | Learn it on |
|---|---|---|
| **Access entry** | EKS mapping from an IAM user/role to a Kubernetes username and groups (replaces `aws-auth`) | [RBAC & EKS Access](03-secure-and-expose-apps/03-serviceaccounts-rbac-and-eks-access.md) |
| **Access mode** | How a volume may be mounted: `ReadWriteOnce`, `ReadWriteOncePod`, `ReadOnlyMany`, `ReadWriteMany` | [PV, PVC & StorageClasses](04-run-stateful-apps/02-persistent-volumes-and-storageclasses.md) |
| **Access point (EFS)** | A directory + fixed POSIX user inside an EFS file system; one per PVC with `efs-ap` | [Shared Storage (EFS)](04-run-stateful-apps/04-shared-storage-with-efs.md) |
| **Add-on (EKS)** | A cluster component AWS installs and versions for you, e.g. VPC CNI, EBS CSI driver, Metrics Server | [EKS Lab Setup](EKS-LAB-SETUP.md) |
| **ALB** | Application Load Balancer: AWS layer-7 (HTTP/HTTPS) load balancer, created from an Ingress | [Ingress & ALB](03-secure-and-expose-apps/02-ingress-and-alb.md) |
| **Annotation** | A free-text key/value note on an object, read by tools and humans, never used for selecting | [API Resources](01-control-room-for-containers/04-api-resources-and-object-definitions.md) |
| **API group** | A family of related object types, e.g. `apps` (Deployments) or the core group (Pods) | [API Resources](01-control-room-for-containers/04-api-resources-and-object-definitions.md) |
| **API server** (`kube-apiserver`) | The cluster's front door. Every request goes through it, and only it talks to etcd. | [Architecture](01-control-room-for-containers/02-kubernetes-architecture.md) |
| **`apiVersion`** | The `group/version` an object belongs to, e.g. `apps/v1` | [API Resources](01-control-room-for-containers/04-api-resources-and-object-definitions.md) |
| **AWS Load Balancer Controller** | Controller that turns Ingresses and LoadBalancer Services into ALBs and NLBs | [Ingress & ALB](03-secure-and-expose-apps/02-ingress-and-alb.md) |
| **base64** | A text *encoding* used in Secret YAML. Reversible by anyone; **not** encryption. | [Secrets](02-deploy-apps-the-kubernetes-way/05-secrets.md) |
| **Capabilities (Linux)** | Fine-grained root powers (e.g. `NET_RAW`); drop them all with `capabilities.drop: ["ALL"]` | [Pod Security](03-secure-and-expose-apps/06-pod-security.md) |
| **CIDR** | Notation for an address range, e.g. `10.244.0.0/16` (≈65k addresses) | [Networking & IPs](01-control-room-for-containers/06-cluster-networking-and-ip-allocation.md) |
| **Cluster** | A set of nodes managed together by Kubernetes | [Fundamentals](01-control-room-for-containers/01-kubernetes-fundamentals.md) |
| **Cluster Autoscaler** | Adds/removes nodes in node groups when Pods are Pending or nodes are under-used | [Node Autoscaling](05-scale-workloads-smartly/05-node-autoscaling.md) |
| **ClusterIP** | The default Service type: a stable virtual IP reachable only inside the cluster | [Services](03-secure-and-expose-apps/01-services.md) |
| **ClusterRole / ClusterRoleBinding** | RBAC rules and grants that apply cluster-wide (or reusable per namespace) | [RBAC & EKS Access](03-secure-and-expose-apps/03-serviceaccounts-rbac-and-eks-access.md) |
| **CNI** | Container Network Interface: the standard for plugins that give Pods IPs and connect them | [Networking & IPs](01-control-room-for-containers/06-cluster-networking-and-ip-allocation.md) |
| **ConfigMap** | An object holding non-sensitive settings, injected into Pods as env vars or files | [ConfigMaps](02-deploy-apps-the-kubernetes-way/04-configmaps.md) |
| **Container** | A running instance of an image: an isolated Linux process | [Images & Runtime](01-control-room-for-containers/03-images-and-container-runtime.md) |
| **Container runtime** | Node software that pulls images and runs containers, e.g. containerd, CRI-O | [Images & Runtime](01-control-room-for-containers/03-images-and-container-runtime.md) |
| **containerd** | The most common container runtime, used by Kind and EKS | [Images & Runtime](01-control-room-for-containers/03-images-and-container-runtime.md) |
| **Control loop / reconciliation** | Observe → compare desired vs actual → act → repeat | [Fundamentals](01-control-room-for-containers/01-kubernetes-fundamentals.md) |
| **Control plane** | The "brain" components: API server, etcd, scheduler, controller manager | [Architecture](01-control-room-for-containers/02-kubernetes-architecture.md) |
| **Controller** | A program running one control loop for one kind of object | [Architecture](01-control-room-for-containers/02-kubernetes-architecture.md) |
| **Controller manager** | One program bundling many controllers (Deployment, ReplicaSet, Node…) | [Architecture](01-control-room-for-containers/02-kubernetes-architecture.md) |
| **CrashLoopBackOff** | A container keeps crashing, and Kubernetes waits longer between restarts | [Pods](02-deploy-apps-the-kubernetes-way/02-pods.md) |
| **CRI** | Container Runtime Interface: the standard API between the kubelet and the runtime | [Images & Runtime](01-control-room-for-containers/03-images-and-container-runtime.md) |
| **CSI** | Container Storage Interface: the plug-in standard for storage drivers such as EBS and EFS | [PV, PVC & StorageClasses](04-run-stateful-apps/02-persistent-volumes-and-storageclasses.md) |

## D–I

| Term | Plain-language meaning | Learn it on |
|---|---|---|
| **Declarative** | Describe the end result ("3 replicas") and let the system get there | [Fundamentals](01-control-room-for-containers/01-kubernetes-fundamentals.md) |
| **Default deny** | A NetworkPolicy that selects all Pods and allows nothing; you then allow specific flows | [Network Policies](03-secure-and-expose-apps/05-network-policies.md) |
| **Deployment** | Keeps N identical Pods running; handles rolling updates and rollback | [Deployments](02-deploy-apps-the-kubernetes-way/03-deployments.md) |
| **Desired state** | What you asked for, in `spec` | [Fundamentals](01-control-room-for-containers/01-kubernetes-fundamentals.md) |
| **Digest** | `@sha256:…` — a content fingerprint of an image; can never point to different content | [Images & Runtime](01-control-room-for-containers/03-images-and-container-runtime.md) |
| **EBS** | Amazon Elastic Block Store: a virtual disk in ONE availability zone, attached to one node | [PV, PVC & StorageClasses](04-run-stateful-apps/02-persistent-volumes-and-storageclasses.md) |
| **EFS** | Amazon Elastic File System: a regional NFS file system many nodes can mount read-write | [Shared Storage (EFS)](04-run-stateful-apps/04-shared-storage-with-efs.md) |
| **eksctl** | The official CLI that creates EKS clusters from a YAML file via CloudFormation | [EKS Lab Setup](EKS-LAB-SETUP.md) |
| **emptyDir** | A volume that lives as long as its Pod; survives container restarts | [Volumes](04-run-stateful-apps/01-volumes-and-ephemeral-storage.md) |
| **EndpointSlice** | The live list of Ready Pod IPs behind a Service | [Services](03-secure-and-expose-apps/01-services.md) |
| **etcd** | The key-value database that stores all cluster state | [Architecture](01-control-room-for-containers/02-kubernetes-architecture.md) |
| **Events** | Timestamped notes about what happened to an object; the bottom of `kubectl describe` | [Architecture](01-control-room-for-containers/02-kubernetes-architecture.md) |
| **Eviction API** | The polite way to remove a Pod (used by drains and autoscalers); respects PodDisruptionBudgets | [Scale Safely](05-scale-workloads-smartly/06-scale-safely.md) |
| **Headless Service** | A Service with `clusterIP: None`, used here to give StatefulSet Pods stable DNS names | [StatefulSets](02-deploy-apps-the-kubernetes-way/06-statefulsets.md) |
| **High availability (HA)** | Running several copies of something so one failure doesn't stop it | [HA Control Plane](01-control-room-for-containers/05-high-availability-control-plane.md) |
| **HorizontalPodAutoscaler (HPA)** | Changes a workload's replica count from a metric (e.g. CPU % of request) | [HPA](05-scale-workloads-smartly/02-horizontal-pod-autoscaler.md) |
| **hostNetwork** | A Pod that uses its node's IP and ports instead of its own (control-plane Pods, kube-proxy, CNI agents) | [Networking & IPs](01-control-room-for-containers/06-cluster-networking-and-ip-allocation.md) |
| **Image** | A read-only, layered package of an app and everything it needs | [Images & Runtime](01-control-room-for-containers/03-images-and-container-runtime.md) |
| **ImagePullBackOff** | The node can't pull the image, and Kubernetes is retrying slower and slower | [Images & Runtime](01-control-room-for-containers/03-images-and-container-runtime.md) |
| **`imagePullPolicy`** | When to pull: `IfNotPresent`, `Always`, `Never` | [Images & Runtime](01-control-room-for-containers/03-images-and-container-runtime.md) |
| **Immutable** | Can't be changed after creation (e.g. a Deployment's selector, or a ConfigMap with `immutable: true`) | [ConfigMaps](02-deploy-apps-the-kubernetes-way/04-configmaps.md) |
| **Imperative** | Give step-by-step commands (`kubectl run`, `kubectl scale`) | [Fundamentals](01-control-room-for-containers/01-kubernetes-fundamentals.md) |
| **Ingress** | HTTP routing rules (host + path → Service), made real by an Ingress controller | [Ingress & ALB](03-secure-and-expose-apps/02-ingress-and-alb.md) |
| **IngressClass** | Says which controller owns an Ingress (`alb` on EKS) | [Ingress & ALB](03-secure-and-expose-apps/02-ingress-and-alb.md) |
| **IPAM** | IP Address Management: the part of a CNI plugin that picks a free IP for each Pod | [Networking & IPs](01-control-room-for-containers/06-cluster-networking-and-ip-allocation.md) |
| **IRSA** | IAM Roles for Service Accounts: the older, OIDC-based way to give Pods IAM roles on EKS | [Pod Identity](03-secure-and-expose-apps/04-eks-pod-identity.md) |

## K–O

| Term | Plain-language meaning | Learn it on |
|---|---|---|
| **Karpenter** | A node autoscaler that launches the best-fitting EC2 instances directly and consolidates | [Node Autoscaling](05-scale-workloads-smartly/05-node-autoscaling.md) |
| **KEDA** | Kubernetes Event-Driven Autoscaling: scales on queues, schedules and more, down to zero | [KEDA](05-scale-workloads-smartly/04-event-driven-scaling-with-keda.md) |
| **Kind** | "Kubernetes in Docker": a cluster whose nodes are Docker containers, for learning | [Fundamentals](01-control-room-for-containers/01-kubernetes-fundamentals.md) |
| **`kind`** (field) | The type of an object: `Pod`, `Deployment`… | [API Resources](01-control-room-for-containers/04-api-resources-and-object-definitions.md) |
| **kube-proxy** | Node component that programs network rules for Services | [Architecture](01-control-room-for-containers/02-kubernetes-architecture.md) |
| **kubectl** | The command-line client that talks to the API server | [Fundamentals](01-control-room-for-containers/01-kubernetes-fundamentals.md) |
| **kubelet** | The agent on every node that starts and watches that node's Pods | [Architecture](01-control-room-for-containers/02-kubernetes-architecture.md) |
| **Label / selector** | Key/value tags on objects, and the queries that find objects by those tags | [API Resources](01-control-room-for-containers/04-api-resources-and-object-definitions.md) |
| **Leader election** | Several copies of a component agree that only one is active at a time | [HA Control Plane](01-control-room-for-containers/05-high-availability-control-plane.md) |
| **Lease** | A small object used as a "talking stick" for leader election and node heartbeats | [HA Control Plane](01-control-room-for-containers/05-high-availability-control-plane.md) |
| **Limit** | The most CPU/memory a container may use; CPU over it is throttled, memory over it is OOMKilled | [Requests & Limits](05-scale-workloads-smartly/01-requests-limits-and-qos.md) |
| **LimitRange** | Namespace defaults and maximums for requests/limits | [Requests & Limits](05-scale-workloads-smartly/01-requests-limits-and-qos.md) |
| **LoadBalancer (Service type)** | A Service exposed through a cloud load balancer (an NLB on EKS) | [Services](03-secure-and-expose-apps/01-services.md) |
| **Manifest** | A YAML/JSON file describing one or more objects | [Fundamentals](01-control-room-for-containers/01-kubernetes-fundamentals.md) |
| **`maxSurge` / `maxUnavailable`** | How many extra or missing Pods a rolling update may use | [Deployments](02-deploy-apps-the-kubernetes-way/03-deployments.md) |
| **Metrics Server** | Collects CPU/memory per Pod and node for `kubectl top`, HPA and VPA | [HPA](05-scale-workloads-smartly/02-horizontal-pod-autoscaler.md) |
| **Mount target (EFS)** | An NFS endpoint for an EFS file system inside one subnet / zone | [Shared Storage (EFS)](04-run-stateful-apps/04-shared-storage-with-efs.md) |
| **Multi-master** | A cluster with several control-plane nodes (official term: HA control plane) | [HA Control Plane](01-control-room-for-containers/05-high-availability-control-plane.md) |
| **Namespace** | A virtual folder inside a cluster that scopes object names | [Namespaces](02-deploy-apps-the-kubernetes-way/01-namespaces.md) |
| **NetworkPolicy** | A firewall between Pods: allowed ingress/egress by label, namespace or IP range | [Network Policies](03-secure-and-expose-apps/05-network-policies.md) |
| **NLB** | Network Load Balancer: AWS layer-4 (TCP/UDP) load balancer | [Services](03-secure-and-expose-apps/01-services.md) |
| **Node** | One machine (VM or physical) in the cluster | [Architecture](01-control-room-for-containers/02-kubernetes-architecture.md) |
| **NodePort** | A Service type that opens the same port (30000–32767) on every node | [Services](03-secure-and-expose-apps/01-services.md) |
| **Object** | A persistent record of intent stored in etcd (a Pod, a Deployment…) | [API Resources](01-control-room-for-containers/04-api-resources-and-object-definitions.md) |
| **OCI** | Open Container Initiative: the open standard for image format and runtimes | [Images & Runtime](01-control-room-for-containers/03-images-and-container-runtime.md) |
| **OOMKilled** | A container killed for exceeding its memory limit (exit code 137) | [Requests & Limits](05-scale-workloads-smartly/01-requests-limits-and-qos.md) |
| **Owner reference** | A child object's pointer to its parent, which enables automatic clean-up | [API Resources](01-control-room-for-containers/04-api-resources-and-object-definitions.md) |

## P–Z

| Term | Plain-language meaning | Learn it on |
|---|---|---|
| **pause container** | A tiny container that holds a Pod's network namespace, so the IP survives app-container restarts | [Networking & IPs](01-control-room-for-containers/06-cluster-networking-and-ip-allocation.md) |
| **PersistentVolume (PV)** | The cluster object representing one real disk (e.g. one EBS volume) | [PV, PVC & StorageClasses](04-run-stateful-apps/02-persistent-volumes-and-storageclasses.md) |
| **PersistentVolumeClaim (PVC)** | A Pod's request for a disk that survives restarts | [StatefulSets](02-deploy-apps-the-kubernetes-way/06-statefulsets.md) |
| **Pod** | The smallest unit Kubernetes runs: one or more containers sharing an IP and volumes | [Pods](02-deploy-apps-the-kubernetes-way/02-pods.md) |
| **Pod CIDR** | The address range Pod IPs come from (Kind default `10.244.0.0/16`) | [Networking & IPs](01-control-room-for-containers/06-cluster-networking-and-ip-allocation.md) |
| **Pod Identity (EKS)** | Maps a ServiceAccount to an IAM role; Pods get temporary AWS credentials with no keys | [Pod Identity](03-secure-and-expose-apps/04-eks-pod-identity.md) |
| **Pod Security Admission (PSA)** | Built-in admission check that enforces `privileged` / `baseline` / `restricted` per namespace | [Pod Security](03-secure-and-expose-apps/06-pod-security.md) |
| **PodDisruptionBudget (PDB)** | The minimum number of Pods that must stay up during voluntary disruptions (drains) | [Scale Safely](05-scale-workloads-smartly/06-scale-safely.md) |
| **preStop hook** | A command or sleep that runs before a container is stopped, so routing can drain first | [Scale Safely](05-scale-workloads-smartly/06-scale-safely.md) |
| **Probe (readiness / liveness / startup)** | Health checks: ready for traffic? stuck? finished starting? | [Scale Safely](05-scale-workloads-smartly/06-scale-safely.md) |
| **QoS class** | Guaranteed, Burstable or BestEffort, computed from requests and limits; decides eviction order | [Requests & Limits](05-scale-workloads-smartly/01-requests-limits-and-qos.md) |
| **Quorum** | The majority of etcd members (`floor(N/2)+1`) needed to elect a leader and commit writes | [HA Control Plane](01-control-room-for-containers/05-high-availability-control-plane.md) |
| **Raft** | The consensus algorithm etcd uses to keep its members consistent | [HA Control Plane](01-control-room-for-containers/05-high-availability-control-plane.md) |
| **RBAC** | Role-based access control: Roles/ClusterRoles say what, (Cluster)RoleBindings say who and where | [RBAC & EKS Access](03-secure-and-expose-apps/03-serviceaccounts-rbac-and-eks-access.md) |
| **Reclaim policy** | What happens to the disk when its PVC is deleted: `Delete` or `Retain` | [PV, PVC & StorageClasses](04-run-stateful-apps/02-persistent-volumes-and-storageclasses.md) |
| **Registry** | A server that stores images (Docker Hub, GHCR, ECR…) | [Images & Runtime](01-control-room-for-containers/03-images-and-container-runtime.md) |
| **ReplicaSet** | Keeps N identical Pods running. Created by a Deployment, one per version. | [Deployments](02-deploy-apps-the-kubernetes-way/03-deployments.md) |
| **Request** | The CPU/memory reserved for a container; used by the scheduler and autoscalers | [Requests & Limits](05-scale-workloads-smartly/01-requests-limits-and-qos.md) |
| **Resource** (API) | An API endpoint holding objects of one kind, listed by `kubectl api-resources` | [API Resources](01-control-room-for-containers/04-api-resources-and-object-definitions.md) |
| **Role / RoleBinding** | RBAC rules and grants inside one namespace | [RBAC & EKS Access](03-secure-and-expose-apps/03-serviceaccounts-rbac-and-eks-access.md) |
| **Rollback** | Return a Deployment to a previous revision (`kubectl rollout undo`) | [Deployments](02-deploy-apps-the-kubernetes-way/03-deployments.md) |
| **Rolling update** | Replace old Pods with new ones gradually, without downtime | [Deployments](02-deploy-apps-the-kubernetes-way/03-deployments.md) |
| **runc** | The low-level runtime that asks the Linux kernel to create a container process | [Images & Runtime](01-control-room-for-containers/03-images-and-container-runtime.md) |
| **ScaledObject** | The KEDA object: scale this workload on these triggers, between min and max | [KEDA](05-scale-workloads-smartly/04-event-driven-scaling-with-keda.md) |
| **Scheduler** (`kube-scheduler`) | Picks a node for each new Pod (filter → score → bind) | [Architecture](01-control-room-for-containers/02-kubernetes-architecture.md) |
| **Secret** | An object for sensitive values (passwords, keys), handled more carefully than ConfigMaps | [Secrets](02-deploy-apps-the-kubernetes-way/05-secrets.md) |
| **securityContext** | Pod/container settings such as `runAsNonRoot`, `readOnlyRootFilesystem`, seccomp | [Pod Security](03-secure-and-expose-apps/06-pod-security.md) |
| **Service** | A stable name and virtual IP in front of a changing set of Pods | [Services](03-secure-and-expose-apps/01-services.md) |
| **Service CIDR** | The range virtual Service IPs come from (Kind `10.96.0.0/16`, kubeadm `10.96.0.0/12`) | [Networking & IPs](01-control-room-for-containers/06-cluster-networking-and-ip-allocation.md) |
| **ServiceAccount** | The identity a Pod uses to call the Kubernetes API (and, with Pod Identity, AWS) | [RBAC & EKS Access](03-secure-and-expose-apps/03-serviceaccounts-rbac-and-eks-access.md) |
| **Sidecar** | A helper container in the same Pod as the main app | [Pods](02-deploy-apps-the-kubernetes-way/02-pods.md) |
| **`spec` / `status`** | Desired state (written by you) / actual state (written by the cluster) | [API Resources](01-control-room-for-containers/04-api-resources-and-object-definitions.md) |
| **Split-brain** | Two halves of a cluster both acting as "in charge". Quorum prevents it. | [HA Control Plane](01-control-room-for-containers/05-high-availability-control-plane.md) |
| **StatefulSet** | Runs Pods with stable names, one disk each, and ordered operations | [StatefulSets](02-deploy-apps-the-kubernetes-way/06-statefulsets.md) |
| **Static Pod** | A Pod the kubelet starts from a file on the node, used for control-plane components | [Networking & IPs](01-control-room-for-containers/06-cluster-networking-and-ip-allocation.md) |
| **StorageClass** | How to create disks on demand: provisioner, parameters, binding mode, reclaim policy | [PV, PVC & StorageClasses](04-run-stateful-apps/02-persistent-volumes-and-storageclasses.md) |
| **Tag** | A movable, human-friendly image label (`:1.27-alpine`). Never use `:latest`. | [Images & Runtime](01-control-room-for-containers/03-images-and-container-runtime.md) |
| **Target type (ip / instance)** | Whether an AWS load balancer sends traffic straight to Pod IPs or through NodePorts | [Services](03-secure-and-expose-apps/01-services.md) |
| **tmpfs** | A RAM-backed filesystem. Mounted Secrets use it, so they never touch the node's disk. | [Secrets](02-deploy-apps-the-kubernetes-way/05-secrets.md) |
| **Topology spread constraint** | Scheduling rule to spread replicas across zones or nodes (`maxSkew`) | [StatefulSets on EKS](04-run-stateful-apps/03-statefulsets-on-eks.md) |
| **VerticalPodAutoscaler (VPA)** | Recommends (and optionally applies) right-sized requests from real usage | [VPA](05-scale-workloads-smartly/03-vertical-pod-autoscaler.md) |
| **VolumeSnapshot** | A point-in-time copy of a PVC (an EBS snapshot on EKS); restore with a PVC `dataSource` | [Volume Snapshots](04-run-stateful-apps/05-volume-snapshots.md) |
| **VPC CNI** | AWS's CNI plugin: gives EKS Pods real IP addresses from the VPC subnet | [Networking & IPs](01-control-room-for-containers/06-cluster-networking-and-ip-allocation.md) |
| **WaitForFirstConsumer** | StorageClass binding mode: create the disk only once a Pod is scheduled, in that Pod's zone | [PV, PVC & StorageClasses](04-run-stateful-apps/02-persistent-volumes-and-storageclasses.md) |
| **Worker node** | A node that runs application Pods | [Architecture](01-control-room-for-containers/02-kubernetes-architecture.md) |
| **Zone (availability zone)** | An isolated data centre group in a region; EBS volumes live in exactly one | [StatefulSets on EKS](04-run-stateful-apps/03-statefulsets-on-eks.md) |

---

| ◀ Previous | ▲ Up | Next ▶ |
|---|:--:|---:|
| ◀ **[Module 5 · 06 Scale Safely](05-scale-workloads-smartly/06-scale-safely.md)** | [🏠 Reference home](README.md) | **[Module 1 · 01 Fundamentals](01-control-room-for-containers/01-kubernetes-fundamentals.md)** ▶ |
