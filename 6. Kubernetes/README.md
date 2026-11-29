<h1 align="center">Kubernetes Learning Notes</h1>

<p align="center">
  A personal collection of Kubernetes commands, concepts,<br>
  and notes gathered while learning.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/kubectl-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="kubectl">
  <img src="https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white" alt="Helm">
  <img src="https://img.shields.io/badge/DevOps-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="DevOps">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Sections-10-blue?style=flat-square" alt="Sections">
  <img src="https://img.shields.io/badge/Level-Beginner→Intermediate-orange?style=flat-square" alt="Level">
  <img src="https://img.shields.io/badge/Status-Actively%20Updated-brightgreen?style=flat-square" alt="Status">
</p>

<p align="center">
  <a href="https://tahshinsharon.github.io/"><b>Visit My Portfolio</b></a>
  &nbsp;·&nbsp;
  <a href="../README.md"><b>Back to DevOps Prep</b></a>
  &nbsp;·&nbsp;
  <a href="../Git-Github/README.md"><b>Git &amp; GitHub Notes</b></a>
  &nbsp;·&nbsp;
  <a href="../Linux/README.md"><b>Linux Notes</b></a>
  &nbsp;·&nbsp;
  <a href="../Networking/README.md"><b>Networking Notes</b></a>
  &nbsp;·&nbsp;
  <a href="../Cloud-Engineering/README.md"><b>Cloud Engineering Notes</b></a>
  &nbsp;·&nbsp;
  <a href="../Docker/README.md"><b>Docker Notes</b></a>
</p>

---

## Table of Contents

- [Introduction](#introduction)
- [Kubernetes Commands](#kubernetes-commands)
- [Kubernetes Fundamentals](#kubernetes-fundamentals)
  - [One Shot Revision](#one-shot-revision)
  - [What is Kubernetes?](#what-is-kubernetes)
  - [Kubernetes vs Docker](#kubernetes-vs-docker)
  - [Kubernetes Architecture](#kubernetes-architecture)
  - [Control Plane Components](#control-plane-components)
  - [Worker Node Components](#worker-node-components)
- [Kubernetes Basics](#kubernetes-basics)
  - [One Shot Revision](#one-shot-revision-1)
  - [Create a Cluster](#create-a-cluster)
  - [Deploy an App Using Kubectl](#deploy-an-app-using-kubectl)
  - [Viewing Pods and Nodes](#viewing-pods-and-nodes)
  - [Expose Your App Publicly](#expose-your-app-publicly)
- [Pods](#pods)
  - [One Shot Revision](#one-shot-revision-2)
  - [Pod Anatomy](#pod-anatomy)
  - [Pod Lifecycle](#pod-lifecycle)
  - [Pod YAML](#pod-yaml)
  - [Multi-Container Pods](#multi-container-pods)
  - [Init Containers](#init-containers)
  - [Static Pods](#static-pods)
  - [Useful Pod Commands](#useful-pod-commands)
- [Deployments](#deployments)
  - [One Shot Revision](#one-shot-revision-3)
  - [What is a Deployment](#what-is-a-deployment)
  - [Deployment YAML](#deployment-yaml)
  - [Deployment Strategies](#deployment-strategies)
  - [Scaling](#scaling)
  - [Rolling Updates](#rolling-updates)
  - [Rollbacks](#rollbacks)
  - [Useful Deployment Commands](#useful-deployment-commands)
- [Services Deep Dive](#services-deep-dive)
  - [One Shot Revision](#one-shot-revision-4)
  - [Service YAML](#service-yaml)
  - [Endpoints](#endpoints)
  - [Headless Services](#headless-services)
  - [DNS for Services](#dns-for-services)
  - [ExternalName Services](#externalname-services)
- [Namespaces](#namespaces)
  - [One Shot Revision](#one-shot-revision-5)
  - [Default Namespaces](#default-namespaces)
  - [Creating and Using Namespaces](#creating-and-using-namespaces)
  - [Namespace YAML](#namespace-yaml)
  - [Switching Context Namespace](#switching-context-namespace)
  - [Resource Quotas](#resource-quotas)
  - [LimitRange](#limitrange)
  - [Useful Namespace Commands](#useful-namespace-commands)
- [ConfigMaps](#configmaps)
  - [One Shot Revision](#one-shot-revision-6)
  - [What is a ConfigMap](#what-is-a-configmap)
  - [Creating ConfigMaps](#creating-configmaps)
  - [Using ConfigMaps as Environment Variables](#using-configmaps-as-environment-variables)
  - [Using ConfigMaps as Volumes](#using-configmaps-as-volumes)
  - [Updating ConfigMaps](#updating-configmaps)
  - [Useful ConfigMap Commands](#useful-configmap-commands)
- [Secrets](#secrets)
  - [One Shot Revision](#one-shot-revision-7)
  - [What is a Secret](#what-is-a-secret)
  - [Secret Types](#secret-types)
  - [Creating Secrets](#creating-secrets)
  - [Using Secrets as Environment Variables](#using-secrets-as-environment-variables)
  - [Using Secrets as Volumes](#using-secrets-as-volumes)
  - [Best Practices](#best-practices)
  - [Useful Secret Commands](#useful-secret-commands)
- [Volumes](#volumes)
  - [One Shot Revision](#one-shot-revision-8)
  - [Why Volumes](#why-volumes)
  - [Volume Types Overview](#volume-types-overview)
  - [emptyDir](#emptydir)
  - [hostPath](#hostpath)
  - [PersistentVolumes](#persistentvolumes)
  - [PersistentVolumeClaims](#persistentvolumeclaims)
  - [StorageClass](#storageclass)
  - [Full PV PVC Pod Example](#full-pv-pvc-pod-example)
  - [Useful Volume Commands](#useful-volume-commands)
- [Helm](#helm)
  - [One Shot Revision](#one-shot-revision-9)
  - [What is Helm](#what-is-helm)
  - [Helm vs kubectl](#helm-vs-kubectl)
  - [Install Helm](#install-helm)
  - [Helm Architecture](#helm-architecture)
  - [Chart Structure](#chart-structure)
  - [Helm Repositories](#helm-repositories)
  - [Installing Charts](#installing-charts)
  - [Upgrading and Rollback](#upgrading-and-rollback)
  - [Uninstalling](#uninstalling)
  - [Templating Basics](#templating-basics)
  - [Creating Your Own Chart](#creating-your-own-chart)
  - [Useful Helm Commands](#useful-helm-commands)
- [Conclusion](#conclusion)
- [References](#references)

---

## Introduction

Brief notes about Kubernetes — the open-source container orchestration platform that automates deployment, scaling, and management of containerized applications.

- **Focus:** Deploying, scaling, and managing containerized workloads with Kubernetes.
- **Scope:** Pods → Deployments → Services → Namespaces → ConfigMaps → Secrets → Volumes → Helm.
- **Goal:** Build strong Kubernetes fundamentals for DevOps interview prep and day-to-day workflows.

**Learn from the official source:**

→ [Kubernetes Documentation](https://kubernetes.io/docs/home/)

---

## Kubernetes Commands

Kubernetes' primary CLI is `kubectl` — it lets you create, inspect, update, and delete Kubernetes resources. Every command follows the pattern `kubectl <verb> <resource> [options]`. Common verbs: `get`, `describe`, `apply`, `delete`, `logs`, `exec`, `scale`, `rollout`.

For the full list of commands and flags, see the **[kubectl Reference →](https://kubernetes.io/docs/reference/kubectl/)**

---

## Kubernetes Fundamentals

Before touching any command, it helps to build a clear mental picture of what Kubernetes is, why it exists, and how its pieces fit together. This section is the "story" behind every command in the rest of the notes.

### One Shot Revision

| Topic                                                             | Short Description                                                                 |
| ----------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| [What is Kubernetes?](#what-is-kubernetes)                        | Container orchestration platform that automates deployment, scaling, and healing  |
| [Kubernetes vs Docker](#kubernetes-vs-docker)                     | Docker runs containers; Kubernetes orchestrates many containers across many hosts |
| [Kubernetes Architecture](#kubernetes-architecture)               | Control plane manages state; worker nodes run workloads                           |
| [Control Plane Components](#control-plane-components)             | API Server, etcd, Scheduler, Controller Manager — the cluster brain               |
| [Worker Node Components](#worker-node-components)                 | kubelet, kube-proxy, container runtime — execute and expose workloads             |

### What is Kubernetes?

**In one sentence:** Kubernetes (K8s) is an open-source platform that automates deploying, scaling, and operating containerized applications across a cluster of machines.

Without an orchestrator, running containers in production means manual restarts on failure, no automatic scaling under load, and hand-stitched networking between services. Kubernetes solves this by declaring the **desired state** (e.g., "run 3 replicas of my API") and continuously reconciling the cluster to match it.

**Problem → Solution Flow:**

```
Without Kubernetes:
  App Crashes → Manual Restart Needed → Downtime
  Traffic Spike → Manual Scaling → Delay in Response
  Service Update → Manual Coordination → Risk of Failure

With Kubernetes:
  App Crashes → Auto-restart via controller
         ↓
  Traffic Spike → Auto-scale via HPA
         ↓
  Service Update → Declarative YAML → Rolling update (zero downtime)
         ↓
  Continuous Reconciliation: Desired State ↔ Actual State
```

**Why it matters for DevOps:**

- **Self-healing** — crashed containers restart automatically; unhealthy nodes are replaced.
- **Horizontal scaling** — scale workloads up or down with a single command or automatically via HPA.
- **Declarative configuration** — describe infrastructure in YAML; apply it anywhere.
- **Service discovery & load balancing** — built-in DNS and load balancing between pods.
- **Rolling updates & rollbacks** — zero-downtime deployments with one-command rollback.

**Name origin:** "Kubernetes" is Greek for *helmsman* — the person who steers the ship. The abbreviation **K8s** counts the 8 letters between "K" and "s".

---

### Kubernetes vs Docker

Docker and Kubernetes are complementary, not competing, tools.

**Architecture Comparison:**

```
Docker (Single Host):              Kubernetes (Multi-Host Cluster):
┌──────────────────────┐           ┌────────────────────────────────┐
│  Docker Host / VM    │           │   Control Plane                │
│                      │           │  ┌──────────────────────────┐  │
│  ┌────┐ ┌────┐       │           │  │ Orchestration, Scheduling│  │
│  │C-1 │ │C-2 │       │    vs.    │  │ State Management         │  │
│  └────┘ └────┘       │           │  └──────────────────────────┘  │
│  (Manual restart)    │           │                                 │
│  (Manual scale)      │           │  Worker Nodes (Many):           │
└──────────────────────┘           │  ┌──────────┐ ┌──────────┐     │
                                   │  │  Node 1  │ │  Node 2  │     │
                                   │  │┌──┐┌──┐ │ │┌──┐┌──┐  │     │
                                   │  │└──┘└──┘ │ │└──┘└──┘  │     │
                                   │  └──────────┘ └──────────┘     │
                                   │  (Auto restart, Auto scale)   │
                                   └────────────────────────────────┘
```

| Aspect              | Docker                                              | Kubernetes                                               |
| ------------------- | --------------------------------------------------- | -------------------------------------------------------- |
| **What it does**    | Builds and runs containers on a single host         | Orchestrates containers across a cluster of many hosts   |
| **Scope**           | One machine                                         | Many machines (nodes)                                    |
| **Scheduling**      | Manual — you choose which host                      | Automatic — scheduler picks the best node                |
| **Self-healing**    | No — you restart failed containers yourself         | Yes — controllers restart, reschedule, and replace pods  |
| **Scaling**         | Manual — run more `docker run` commands             | Automatic — `kubectl scale` or HPA adjusts replicas      |
| **Networking**      | Bridge/overlay per host                             | Flat pod network across all nodes; built-in DNS          |
| **Config mgmt**     | `--env`, `--env-file`, bind mounts                  | ConfigMaps, Secrets, mounted as env vars or volumes      |
| **Compose equiv.**  | `docker compose up`                                 | `kubectl apply -f` (YAML manifests)                      |

**Mental model:** Docker is the engine under the hood; Kubernetes is the autopilot that decides when and where to run each container, keeps the right number running, and routes traffic to healthy instances.

---

### Kubernetes Architecture

A Kubernetes **cluster** is made up of two logical layers:

1. **Control Plane** — the brain of the cluster. Stores cluster state, makes scheduling decisions, and reconciles desired vs actual state.
2. **Worker Nodes** — the muscles. Each node runs a container runtime (usually containerd), a `kubelet` agent, and a `kube-proxy`. This is where your application pods actually live.

```
┌─────────────────────────────────────────────────────────────┐
│                        Control Plane                        │
│  ┌──────────────┐  ┌──────┐  ┌────────────┐  ┌──────────┐  │
│  │  API Server  │  │ etcd │  │ Scheduler  │  │Controller│  │
│  │  (kube-      │  │      │  │ (kube-     │  │ Manager  │  │
│  │  apiserver)  │  │      │  │ scheduler) │  │          │  │
│  └──────┬───────┘  └──────┘  └────────────┘  └──────────┘  │
└─────────┼───────────────────────────────────────────────────┘
          │  (HTTPS / watch)
┌─────────┼──────────────────────────────────────────────────┐
│         │            Worker Node 1                          │
│  ┌──────▼───────┐  ┌─────────────┐  ┌──────────────────┐  │
│  │   kubelet    │  │  kube-proxy │  │ container runtime │  │
│  └──────────────┘  └─────────────┘  └──────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Pod  [container A]  [container B]  (shared network) │  │
│  └──────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────┘
          (same pattern repeats for Node 2, Node 3, …)
```

**Flow of a deployment:**

1. You run `kubectl apply -f deployment.yaml`.
2. `kubectl` sends the manifest to the **API Server** over HTTPS.
3. The API Server validates and persists it in **etcd**.
4. The **Scheduler** watches for unscheduled pods and assigns each to a node.
5. The **kubelet** on that node pulls the image and starts the container via the container runtime.
6. **Controllers** continuously compare desired state (etcd) with actual state and fix any drift.

---

### Control Plane Components

| Component              | Role                                                                                                    |
| ---------------------- | ------------------------------------------------------------------------------------------------------- |
| **kube-apiserver**     | The single front door for all cluster operations. Every `kubectl` call hits this REST API.              |
| **etcd**               | Distributed key-value store — the source of truth for all cluster state. Back it up.                   |
| **kube-scheduler**     | Watches for unscheduled pods and assigns them to nodes based on resource requests, affinity, taints.   |
| **kube-controller-manager** | Runs built-in controllers: Node, Replication, Endpoints, ServiceAccount controllers, and more.   |
| **cloud-controller-manager** | Optional; talks to cloud APIs to provision load balancers, persistent disks, and node objects.  |

**Request Flow through Control Plane:**

```
User / CI/CD
     │
     │ kubectl apply -f deployment.yaml
     ▼
┌──────────────────────────────────────────────────────────┐
│              API Server (Gatekeeper)                     │
│  ├─ Validates request                                    │
│  ├─ Stores in etcd (Source of Truth)                     │
│  └─ Notifies watchers                                    │
└─────────────┬──────────────────────────────────────────────┘
              │
        ┌─────▼─────┐
        │   etcd     │
        │ (Database) │
        └─────┬──────┘
              │
      ┌───────┴────────┐
      │                │
      ▼                ▼
 Scheduler      Controller Manager
 (Watches for   (Watches for state
  unscheduled   drift, fixes it)
  pods)
      │                │
      └────────┬───────┘
               │
        ┌──────▼──────┐
        │ kubelet on  │
        │ Nodes       │
        │ (Execute)   │
        └─────────────┘
```

**Key insight:** Every component (except etcd) communicates only through the API Server — nothing talks to etcd directly. This makes the API Server the single point of consistency for the entire cluster.

---

### Worker Node Components

**Pod Execution Flow on Worker Node:**

```
API Server sends PodSpec to kubelet
              │
              ▼
         kubelet (Agent)
         ├─ Receives spec
         ├─ Validates
         ├─ Requests container runtime
         │
         ▼
    Container Runtime
    (containerd / CRI-O)
    ├─ Pulls image
    ├─ Creates container
    └─ Starts container
         │
         ▼
      Pod (Container(s) + Network namespace)
         │
         ├─ Container A
         ├─ Container B
         └─ Shared networking
              │
              ▼
         kube-proxy
         (Routes traffic to pod
          via iptables/ipvs rules)
```

| Component             | Role                                                                                                      |
| --------------------- | --------------------------------------------------------------------------------------------------------- |
| **kubelet**           | Agent running on every node. Receives PodSpecs from the API Server and ensures the described containers are running and healthy. |
| **kube-proxy**        | Maintains network rules (iptables/ipvs) on each node to implement Kubernetes Services — routing traffic to the right pods. |
| **Container runtime** | The software that actually runs containers — usually **containerd** (or CRI-O). Docker Engine can also be used via a shim. |

---

## Kubernetes Basics

Hands-on foundation — from spinning up a cluster to running your first workload. Every concept from the Fundamentals section becomes concrete here.

### One Shot Revision

| Topic | Short Description |
| ----- | ----------------- |
| [Create a Cluster](#create-a-cluster) | Bootstrap a real cluster with kubeadm or a local dev cluster with kind |
| [Deploy an App Using Kubectl](#deploy-an-app-using-kubectl) | Run, expose, scale, and inspect a workload with kubectl imperatively |
| [Viewing Pods and Nodes](#viewing-pods-and-nodes) | Inspect cluster state — list, describe, and debug pods and nodes with kubectl |
| [Expose Your App Publicly](#expose-your-app-publicly) | Make your application accessible externally using Services, port-forward, and Ingress |

### Create a Cluster

Two tools dominate cluster creation depending on your context:

**Cluster Creation Workflows:**

```
┌─────────────────────────────────────┐
│  Choose Your Path                   │
├─────────────────────────────────────┤
│                                     │
├─ kind (Kubernetes IN Docker)       │
│  └─ Install kind                   │
│     └─ kind create cluster         │
│        └─ Cluster ready (secs)     │
│                                     │
├─ kubeadm (Production Setup)        │
│  ├─ Setup nodes (Ubuntu/CentOS)    │
│  ├─ Install containerd             │
│  ├─ Install kubeadm/kubelet/kubectl│
│  ├─ kubeadm init (control plane)   │
│  ├─ Install CNI (Calico)           │
│  ├─ kubeadm join (worker nodes)    │
│  └─ Cluster ready (mins)           │
│                                     │
└─────────────────────────────────────┘
```

| Tool | Best For | What It Creates |
| ---- | -------- | --------------- |
| **kind** | Local development / CI | Cluster running inside Docker containers |
| **kubeadm** | Production / bare-metal / VMs | Real multi-node cluster on Linux hosts |

---

#### Using kind

`kind` (**K**ubernetes **IN** **D**ocker) runs a full Kubernetes cluster inside Docker containers. Ideal for local development, CI pipelines, and quick experimentation — no VMs needed.

**Prerequisites:**
- Docker installed and running
- `kubectl` installed

**Install kind**

```bash
# macOS
brew install kind

# Linux
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.23.0/kind-linux-amd64
chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind
```

**Create a single-node cluster (quickstart)**

```bash
kind create cluster
```

kind automatically sets the current `kubectl` context to point at the new cluster.

```bash
kubectl cluster-info --context kind-kind
kubectl get nodes
```

**Create a named multi-node cluster**

Write a config file and pass it to `kind create`:

```yaml
# cluster-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

```bash
kind create cluster --name dev-cluster --config cluster-config.yaml
kubectl get nodes --context kind-dev-cluster
```

**Load a local Docker image into kind**

kind nodes don't share your local Docker registry — images must be loaded explicitly:

```bash
docker build -t my-app:latest .
kind load docker-image my-app:latest --name dev-cluster
```

**Delete a cluster**

```bash
kind delete cluster --name dev-cluster
```

**List all kind clusters**

```bash
kind get clusters
```

---

#### Using kubeadm

`kubeadm` is the official Kubernetes bootstrap tool. It sets up the control plane and joins worker nodes onto the cluster.

**Prerequisites (all nodes):**
- Ubuntu 22.04 / CentOS 9 (or equivalent Linux)
- 2 GB RAM, 2 CPUs minimum per node
- Unique hostname, MAC address, and `product_uuid` on every node
- Swap disabled
- `containerd` installed as the container runtime
- Required ports open per the [Kubernetes networking docs](https://kubernetes.io/docs/reference/networking/ports-and-protocols/)

**Step 1 — Disable swap (all nodes)**

```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab
```

**Step 2 — Install containerd (all nodes)**

```bash
sudo apt-get update
sudo apt-get install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo systemctl restart containerd && sudo systemctl enable containerd
```

**Step 3 — Install kubeadm, kubelet, kubectl (all nodes)**

```bash
sudo apt-get install -y apt-transport-https ca-certificates curl

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | \
  sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
  https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' | \
  sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

`apt-mark hold` prevents these packages from being auto-upgraded and breaking the cluster.

**Step 4 — Initialize the control plane (master node only)**

```bash
sudo kubeadm init --pod-network-cidr=192.168.0.0/16
```

After the command succeeds, copy the `kubeadm join` command printed at the bottom — you will need it in Step 7 to add worker nodes.

**Step 5 — Configure kubectl (master node)**

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

**Step 6 — Install a pod network (CNI) add-on (master node)**

Without a CNI plugin, pods on different nodes cannot communicate. Calico is a common choice:

```bash
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml
```

**Step 7 — Join worker nodes**

Run the `kubeadm join` command (from Step 4 output) on each worker node:

```bash
sudo kubeadm join <control-plane-ip>:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

**Verify the cluster**

```bash
kubectl get nodes        # all nodes should show Ready
kubectl get pods -A      # all system pods should be Running or Completed
```

---

> **Quick pick guide:**
> - Local dev / CI → use **kind** (fast, zero infrastructure cost)
> - Real VMs / bare-metal / on-prem production → use **kubeadm**
> - Managed cloud cluster → use your cloud provider's tool (EKS, GKE, AKS)

---

### Deploy an App Using Kubectl

Once the cluster is running, the fastest way to get a workload up is with `kubectl` imperative commands — no YAML required for a first run.

**Deployment Lifecycle Flow:**

```
Step 1: Create Deployment
        kubectl create deployment hello-app --image=nginx:latest
              │
              ▼
        Deployment Created (desired replicas: 1)
              │
              ▼
Step 2: Verify & Inspect
        kubectl get deployments / pods
              │
              ▼
        Pods are Running
              │
              ▼
Step 3: Expose as Service
        kubectl expose deployment hello-app --type=NodePort --port=80
              │
              ▼
        Service Created (assigned a NodePort: 30XXX)
              │
              ▼
Step 4: Scale (Optional)
        kubectl scale deployment hello-app --replicas=3
              │
              ▼
        3 Pods Running (auto-scheduled across nodes)
              │
              ▼
Step 5: Monitor & Debug
        kubectl logs <pod-name>
        kubectl describe pod <pod-name>
              │
              ▼
Step 6: Clean Up
        kubectl delete service hello-app
        kubectl delete deployment hello-app
              │
              ▼
        Application Removed
```

**1 — Create a Deployment**

A Deployment manages a set of identical Pods and keeps the desired replica count healthy.

```bash
kubectl create deployment hello-app --image=nginx:latest
```

**2 — Verify the Deployment and Pod**

```bash
kubectl get deployments          # shows desired / ready / up-to-date counts
kubectl get pods                 # shows the pod(s) spawned by the deployment
kubectl describe pod <pod-name>  # full event log — useful when a pod is pending/crashing
```

**3 — Expose the Deployment as a Service**

A Service gives the Deployment a stable network endpoint. `NodePort` makes it reachable on a port of each node's IP:

```bash
kubectl expose deployment hello-app --type=NodePort --port=80
kubectl get services             # note the NodePort assigned (30000–32767 range)
```

For a local kind cluster, forward the port directly to your machine:

```bash
kubectl port-forward deployment/hello-app 8080:80
# Now open http://localhost:8080 in your browser
```

**4 — Scale the Deployment**

```bash
kubectl scale deployment hello-app --replicas=3
kubectl get pods                 # three pods should now be Running
```

**5 — Check logs**

```bash
kubectl logs <pod-name>          # stdout/stderr of the container
kubectl logs -f <pod-name>       # follow (stream) logs live
```

**6 — Clean up**

```bash
kubectl delete service hello-app
kubectl delete deployment hello-app
```

---

### Viewing Pods and Nodes

Once applications are running, inspecting cluster state is critical for debugging, monitoring, and understanding what's happening. This section covers the kubectl commands used to view pods and nodes.

**Inspection Workflow Flow:**

```
Cluster Running with Pods/Nodes
         │
    ┌────┴────┐
    │          │
    ▼          ▼
Get Overview  Describe Details
    │          │
    ├─┐      ├─┐
    │ ├─ Nodes    │ ├─ Node details (capacity, taints, conditions)
    │ ├─ Pods     │ ├─ Pod details (image, IP, events)
    │ ├─ Services │ ├─ Service endpoints
    │ └─ All (-A) │ └─ Resource status & history
    │            │
    ▼            ▼
Quick Snapshot  Troubleshooting
(List command)  (Describe command)
    │            │
    └─────┬──────┘
          │
    Debug & Resolve
```

**1 — Get Nodes**

Display all nodes in the cluster with their status and resource info.

```bash
kubectl get nodes                           # list all nodes
kubectl get nodes -o wide                   # show additional columns (Internal/External IP, OS Image)
kubectl get nodes -o json                   # get raw JSON output
kubectl describe node <node-name>           # detailed node info (capacity, allocated, taints, conditions)
```

**Example output:**

```
NAME             STATUS   ROLES           AGE     VERSION
kind-control-plane   Ready    control-plane   5m2s    v1.30.0
kind-worker          Ready    <none>          4m58s   v1.30.0
kind-worker2         Ready    <none>          4m56s   v1.30.0
```

**2 — Get Pods**

Display pods in the current namespace (default).

```bash
kubectl get pods                            # list pods in default namespace
kubectl get pods -n <namespace>             # list pods in a specific namespace
kubectl get pods -A                         # list pods in all namespaces
kubectl get pods -o wide                    # show pod IPs, node assignments, and restart count
kubectl get pods --selector=<label-key>=<label-value>    # filter by label
kubectl get pods --field-selector=status.phase=Running   # filter by field
```

**Example output:**

```
NAME                        READY   STATUS    RESTARTS   AGE
hello-app-8f8f8f8f8-abc12   1/1     Running   0          2m15s
hello-app-8f8f8f8f8-def45   1/1     Running   0          2m12s
hello-app-8f8f8f8f8-ghi78   1/1     Running   1          1m50s
```

**3 — Describe Pods**

Get detailed information about a specific pod (useful for debugging).

```bash
kubectl describe pod <pod-name>             # detailed pod info (events, conditions, containers)
kubectl describe pod <pod-name> -n <namespace>  # describe pod in specific namespace
```

**Helpful information from describe:**

- **Status** — Current state (Pending, Running, Succeeded, Failed, Unknown)
- **Conditions** — Ready, Initialized, etc., with timestamps
- **Events** — Chronological log of what happened to the pod (pulls, starts, errors)
- **Containers** — Image, port, resources requested/limited, environment

**4 — Get Services**

Display services and their cluster endpoints.

```bash
kubectl get services                        # list services in default namespace
kubectl get services -A                     # list services in all namespaces
kubectl get services -o wide                # show endpoint IPs and port mapping
kubectl describe service <service-name>     # detailed service info (selector, endpoints, type)
```

**5 — Get All Resources**

Display all resource types at once.

```bash
kubectl get all                             # pods, services, deployments, replicasets, statefulsets
kubectl get all -A                          # all resources in all namespaces
kubectl get all --field-selector=status.phase=Failed  # find failed resources
```

**6 — Pod Logs and Events**

Stream logs and examine events for troubleshooting.

```bash
kubectl logs <pod-name>                     # show pod's stdout/stderr
kubectl logs <pod-name> -f                  # follow logs live (like tail -f)
kubectl logs <pod-name> -p                  # logs from previous container (useful if pod crashed)
kubectl logs <pod-name> -c <container-name>    # logs from specific container in multi-container pod
kubectl logs <deployment-name> -l app=<app-label>  # logs from all pods matching a label

kubectl events                              # show cluster events (pod failures, node status changes)
kubectl get events -A                       # events in all namespaces
```

**7 — Pod Status Phases**

Understanding pod status phases helps you diagnose issues:

| Phase      | Meaning |
| ---------- | ------- |
| **Pending** | Pod created but not yet scheduled; waiting for node resources or image pull |
| **Running** | Pod scheduled and containers are running |
| **Succeeded** | Pod completed successfully (usually batch/job pods) |
| **Failed** | Pod crashed or one or more containers exited with non-zero code |
| **Unknown** | Pod state cannot be determined (usually communication issue with kubelet) |

**8 — Quick Debugging Commands**

```bash
kubectl describe pod <pod-name>             # check Events section for errors
kubectl logs <pod-name> --tail=20           # last 20 lines of logs
kubectl logs <pod-name> --timestamps=true   # add timestamps to log lines
kubectl top nodes                           # show CPU/memory usage of nodes
kubectl top pods                            # show CPU/memory usage of pods
kubectl exec -it <pod-name> -- /bin/sh      # open shell in pod for interactive debugging
```

**Common Troubleshooting Scenarios:**

| Issue | Investigation |
| ----- | -------------- |
| Pod stuck in **Pending** | `kubectl describe pod` → check Events for scheduling errors, node resource constraints |
| Pod in **CrashLoopBackOff** | `kubectl logs <pod-name>` → check previous logs with `-p` flag |
| Pod not receiving traffic | `kubectl get services` → verify endpoints are assigned; `kubectl describe service` → check selector matches pods |
| Node **NotReady** | `kubectl describe node` → check conditions and events; SSH to node and check kubelet status |

---

### Expose Your App Publicly

Running an app inside Kubernetes is only half the battle — you need to expose it so users (or other services) can access it. Kubernetes offers multiple ways to expose applications depending on your network topology and use case.

**Exposure Methods Comparison:**

```
Your Application Running in Pods (ClusterIP default)
         │
    ┌────┴──────────────────────────────────────┐
    │                                            │
    ▼                                            ▼
Internal Only                        External Access Needed
(ClusterIP Service)                         │
    │                        ┌───────────────┼───────────────┐
    │                        │               │               │
    ▼                        ▼               ▼               ▼
Pod-to-Pod DNS          kubectl           NodePort        LoadBalancer
Within cluster only     port-forward      High-numbered   Cloud LB assigns
                        Local dev         port (30k-32k)  external IP
                        only              Any node works
                                          
                        ┌─────────────────────────────────────┐
                        │   HTTP/HTTPS Routing Needed?        │
                        │   (Domain names, paths, TLS)        │
                        └────────────┬────────────────────────┘
                                     │
                                     ▼
                                 Ingress
                         (requires ingress controller)
```

**1 — Understanding Service Types**

A Kubernetes Service is an abstraction that defines how to expose pods. The type determines accessibility:

| Service Type | Use Case | Accessible From |
| ------------ | -------- | --------------- |
| **ClusterIP** (default) | Internal communication only | Only within cluster |
| **NodePort** | Development, testing, small deployments | Any client that can reach any node's IP:port |
| **LoadBalancer** | Production external access on cloud | Anyone on the internet (cloud assigns external IP) |
| **ExternalName** | Route to external service | DNS CNAME alias for external services |

**2 — ClusterIP Service (Internal Only)**

Exposed internally within the cluster — pods can reach each other via DNS.

```bash
# Create ClusterIP Service (default if type not specified)
kubectl expose deployment hello-app --type=ClusterIP --port=80
kubectl get services
```

**Inside a pod, you can now reach the service:**

```bash
# From within any pod in the cluster:
curl hello-app                          # use short name (same namespace)
curl hello-app.default.svc.cluster.local   # use FQDN (any namespace)
```

**Key points:**

- No external IP assigned (shows `<none>`)
- Only accessible from within the cluster
- Perfect for internal microservice communication
- DNS name is `<service-name>.<namespace>.svc.cluster.local`

**3 — NodePort Service (Accessible on Node IPs)**

Exposes a high-numbered port (30000–32767) on every node. Traffic to that port is forwarded to the pods.

```bash
# Create NodePort Service
kubectl expose deployment hello-app --type=NodePort --port=80
kubectl get services
```

**Example output:**

```
NAME        TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
hello-app   NodePort   10.96.123.45    <none>        80:30123/TCP   2m
```

The port `30123` is the NodePort — traffic sent to `<node-ip>:30123` reaches the app.

**Access the app from outside the cluster:**

```bash
# Get any node's IP
kubectl get nodes -o wide

# Access on any node (e.g., 192.168.1.100:30123)
curl 192.168.1.100:30123
curl 192.168.1.101:30123   # works on any node
curl 192.168.1.102:30123   # works on any node too

# For kind clusters, use localhost with port-forward
kubectl port-forward service/hello-app 8080:80
# Now curl http://localhost:8080
```

**NodePort drawbacks:**

- High-numbered ports are not user-friendly (port 30123 instead of 80)
- Must expose a port on every node
- Not recommended for production HTTP(S) traffic

**4 — LoadBalancer Service (Cloud-Native External Access)**

Requests Kubernetes to provision an external load balancer (available on cloud providers like AWS, GCP, Azure). The cloud assigns an external IP.

```bash
# Create LoadBalancer Service
kubectl expose deployment hello-app --type=LoadBalancer --port=80 --target-port=80
kubectl get services
```

**Example output (on AWS/GCP/Azure):**

```
NAME        TYPE           CLUSTER-IP      EXTERNAL-IP           PORT(S)        AGE
hello-app   LoadBalancer   10.96.123.45    a1b2c3d4.example.com   80:30456/TCP   1m
```

The `EXTERNAL-IP` is now a real external address — users can access it directly.

**Access from anywhere:**

```bash
curl a1b2c3d4.example.com
```

**LoadBalancer considerations:**

- Cloud provider must support it (works on EKS, GKE, AKS; not on bare-metal/on-prem)
- Each LoadBalancer Service gets its own external IP (costs money)
- One service per load balancer — not efficient for many services
- Great for non-HTTP protocols (TCP/UDP)

**5 — Port-Forward for Local Development**

Don't expose publicly — instead, forward a local port to a pod for testing.

```bash
# Forward local port 8080 to pod port 80
kubectl port-forward pod/<pod-name> 8080:80

# Forward to a service instead
kubectl port-forward service/hello-app 8080:80

# Forward from a deployment
kubectl port-forward deployment/hello-app 8080:80

# Bind to all interfaces (allow remote connections)
kubectl port-forward service/hello-app 8080:80 --address 0.0.0.0
```

**Use cases:**

- Debug an app locally without exposing it publicly
- Quick testing of a single pod/service
- No firewall rules or DNS changes needed

**6 — Ingress (HTTP(S) Routing at Layer 7)**

For HTTP(S) traffic, Ingress is the standard way to route traffic based on hostnames, paths, and TLS. A single external IP can route to many services.

**Why Ingress over LoadBalancer:**

- One external IP routes to many services (save costs)
- Path-based routing (`/api`, `/web`)
- Hostname-based routing (`api.example.com`, `web.example.com`)
- Automatic HTTPS/TLS termination
- More flexible and cloud-agnostic

**Prerequisites:**

- An Ingress controller must be installed (e.g., NGINX Ingress Controller, Traefik)
- For kind, install it with: `kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml`

**Create an Ingress resource:**

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: hello-ingress
spec:
  ingressClassName: nginx
  rules:
  - host: hello.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: hello-app
            port:
              number: 80
```

**Apply and test:**

```bash
kubectl apply -f ingress.yaml
kubectl get ingress

# Add to your /etc/hosts file:
# 127.0.0.1 hello.local

# Now access via hostname:
curl http://hello.local
```

**Ingress with multiple services:**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: multi-service-ingress
spec:
  ingressClassName: nginx
  rules:
  - host: example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 8080
      - path: /web
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 80
  - host: admin.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: admin-service
            port:
              number: 3000
```

**7 — Choosing the Right Exposure Method**

| Scenario | Use This | Why |
| -------- | -------- | --- |
| Local development | **port-forward** | No setup, quick, only exposes to you |
| Testing on LAN | **NodePort** | Works anywhere, no cloud required |
| Production on cloud | **LoadBalancer** | Cloud manages external IP, simple |
| Multiple HTTP services on one IP | **Ingress** | Cost-efficient, better UX, path/hostname routing |
| Non-HTTP protocol (TCP/UDP) | **LoadBalancer** | Ingress only handles HTTP(S) |
| External service routing | **ExternalName** | DNS alias to outside service |

**8 — Verifying External Access**

```bash
# Verify service is created and has endpoints
kubectl describe service hello-app

# Check if endpoints are assigned (pods are selected)
kubectl get endpoints hello-app

# For LoadBalancer, check for external IP
kubectl get services -o wide

# For Ingress, check ingress status and endpoints
kubectl get ingress
kubectl describe ingress hello-ingress
```

**Common issues:**

| Issue | Fix |
| ----- | --- |
| Service has no endpoints | Selector doesn't match pods; check `kubectl get pods --show-labels` |
| LoadBalancer stuck in `<pending>` | Cloud provider doesn't support it or quota exceeded |
| Ingress has no IP | Ingress controller not installed; install the appropriate controller for your cluster |
| Firewall blocks external traffic | Open required ports in cloud security groups / on-prem firewall |

---

## Pods

Pods are the **smallest deployable unit** in Kubernetes. A pod wraps one or more containers that share a network namespace, storage volumes, and a lifecycle. Understanding pods is fundamental — every other Kubernetes workload resource (Deployment, StatefulSet, DaemonSet) ultimately creates and manages pods.

### One Shot Revision

| Topic | Short Description |
| ----- | ----------------- |
| [Pod Anatomy](#pod-anatomy) | What lives inside a pod — containers, volumes, shared network, metadata |
| [Pod Lifecycle](#pod-lifecycle) | Phases from Pending to Succeeded/Failed and container states |
| [Pod YAML](#pod-yaml) | Full annotated manifest with resources, probes, and labels |
| [Multi-Container Pods](#multi-container-pods) | Sidecar, ambassador, and adapter patterns with shared volumes |
| [Init Containers](#init-containers) | Run-to-completion containers that set up environment before app starts |
| [Static Pods](#static-pods) | Node-level pods managed by kubelet directly, not the API Server |
| [Useful Pod Commands](#useful-pod-commands) | get, describe, logs, exec, delete — the daily pod toolkit |

### Pod Anatomy

A **pod** is a logical host for one or more containers. Containers in the same pod:

- Share the same **network namespace** (same IP address, same `localhost`)
- Can communicate via `localhost` without any service
- Share **volumes** mounted to the pod spec
- Are scheduled together on the same node

```
┌─────────────────────────────────────────────────────┐
│                     Pod                             │
│  Pod IP: 10.244.1.5                                 │
│                                                     │
│  ┌────────────────────┐  ┌────────────────────────┐ │
│  │  Container A       │  │  Container B           │ │
│  │  (app)             │  │  (sidecar/log-agent)   │ │
│  │  port 8080         │  │  port 9090             │ │
│  └────────────────────┘  └────────────────────────┘ │
│                                                     │
│  Shared Volume (emptyDir): /shared-data             │
│  Shared Network Namespace (same localhost)          │
└─────────────────────────────────────────────────────┘
```

**Key pod spec fields:**

| Field | Purpose |
| ----- | ------- |
| `metadata.name` | Unique name within the namespace |
| `metadata.labels` | Key-value pairs for selectors and grouping |
| `spec.containers` | List of containers to run |
| `spec.volumes` | Volumes available for containers to mount |
| `spec.restartPolicy` | What to do when a container exits |
| `spec.nodeSelector` | Pin the pod to nodes with matching labels |
| `spec.imagePullSecrets` | Secret to pull images from private registries |

### Pod Lifecycle

**Pod Phases:**

```
Pending → Running → Succeeded
                 ↘ Failed
         (CrashLoopBackOff if restarting repeatedly)
```

| Phase | Meaning |
| ----- | ------- |
| **Pending** | Pod accepted by the cluster; containers not yet started (image pull, scheduling) |
| **Running** | At least one container is running or starting |
| **Succeeded** | All containers exited with code 0 and will not restart |
| **Failed** | All containers have terminated; at least one exited with non-zero code |
| **Unknown** | Pod state cannot be determined (node communication issue) |

**Container States:**

| State | Meaning |
| ----- | ------- |
| **Waiting** | Container is not yet running (pulling image, waiting for init containers) |
| **Running** | Container is executing normally |
| **Terminated** | Container has stopped (exited successfully or with error) |

**restartPolicy options:**

| Policy | Behaviour |
| ------ | --------- |
| `Always` | Always restart — default for Deployment pods |
| `OnFailure` | Restart only on non-zero exit code — good for Jobs |
| `Never` | Never restart — good for one-off batch tasks |

> **Note:** `CrashLoopBackOff` is not a phase — it is a container state that means Kubernetes keeps restarting a container that keeps crashing. The backoff interval grows exponentially (10s → 20s → 40s → … up to 5 min).

### Pod YAML

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app-pod
  namespace: default
  labels:
    app: my-app
    tier: frontend
spec:
  restartPolicy: Always
  containers:
    - name: my-app
      image: nginx:1.25
      ports:
        - containerPort: 80
      resources:
        requests:          # minimum guaranteed resources
          cpu: "100m"      # 100 millicores = 0.1 CPU core
          memory: "128Mi"
        limits:            # maximum allowed resources
          cpu: "500m"
          memory: "256Mi"
      env:
        - name: ENV_VAR
          value: "production"
      livenessProbe:       # restart container if this fails
        httpGet:
          path: /healthz
          port: 80
        initialDelaySeconds: 10
        periodSeconds: 5
      readinessProbe:      # remove from Service endpoints if this fails
        httpGet:
          path: /ready
          port: 80
        initialDelaySeconds: 5
        periodSeconds: 3
      volumeMounts:
        - name: config-vol
          mountPath: /etc/config
  volumes:
    - name: config-vol
      configMap:
        name: my-config
```

> **Note:** `livenessProbe` controls *restart*; `readinessProbe` controls *traffic*. A pod can be alive but not ready — it stays in the Service pool only when ready.

### Multi-Container Pods

Multiple containers in one pod are used when two processes are tightly coupled and need to share resources. Three common patterns:

**Sidecar Pattern** — extends or enhances the main container.

```
┌─────────────────────────────────────┐
│  Pod                                │
│  ┌────────────┐  ┌───────────────┐  │
│  │  App       │  │  Log Agent    │  │
│  │  Writes    │→ │  Reads logs   │  │
│  │  /logs     │  │  ships to ELK │  │
│  └────────────┘  └───────────────┘  │
│       shared volume: /logs          │
└─────────────────────────────────────┘
```

**Ambassador Pattern** — proxy for external services.

**Adapter Pattern** — transforms output of main container to a standard format.

**Example — Sidecar sharing a volume:**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-pod
spec:
  containers:
    - name: app
      image: busybox
      command: ["sh", "-c", "while true; do echo $(date) >> /logs/app.log; sleep 5; done"]
      volumeMounts:
        - name: shared-logs
          mountPath: /logs
    - name: log-agent
      image: busybox
      command: ["sh", "-c", "tail -f /logs/app.log"]
      volumeMounts:
        - name: shared-logs
          mountPath: /logs
  volumes:
    - name: shared-logs
      emptyDir: {}
```

### Init Containers

Init containers run **before** any app containers start. They run to completion sequentially. If an init container fails, Kubernetes restarts it until it succeeds (respecting restartPolicy).

**Use cases:**
- Wait for a database or service to be available before starting the app
- Clone a Git repo or fetch secrets before the app needs them
- Run database migrations

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-pod
spec:
  initContainers:
    - name: wait-for-db
      image: busybox
      command: ["sh", "-c", "until nc -z db-service 5432; do echo waiting; sleep 2; done"]
  containers:
    - name: app
      image: my-app:latest
```

```
Init Flow:
  wait-for-db (init) → succeeds → app (main) starts
  wait-for-db (init) → fails    → retry (backoff)
```

### Static Pods

Static pods are pods managed **directly by the kubelet on a specific node**, without the API Server creating them. They are typically used for control-plane components themselves (api-server, etcd, scheduler).

| Aspect | Static Pod | Regular Pod |
| ------ | ---------- | ----------- |
| Managed by | kubelet directly | API Server / controllers |
| Defined in | `/etc/kubernetes/manifests/` on the node | Kubernetes API (etcd) |
| Deleted by | Removing the manifest file | `kubectl delete pod` |
| Visible in `kubectl get pods`? | Yes (as mirror pods) | Yes |

```bash
# Default static pod manifest directory
ls /etc/kubernetes/manifests/

# etcd.yaml  kube-apiserver.yaml  kube-controller-manager.yaml  kube-scheduler.yaml
```

> **Note:** To modify a control-plane component in a kubeadm cluster, edit the YAML in `/etc/kubernetes/manifests/` on the control-plane node. kubelet will restart the pod automatically.

### Useful Pod Commands

```bash
# List all pods in current namespace
kubectl get pods

# List pods with more detail (IP, node, age)
kubectl get pods -o wide

# List pods in a specific namespace
kubectl get pods -n kube-system

# Watch pods in real time
kubectl get pods --watch

# Detailed info: events, conditions, volumes, probes
kubectl describe pod my-app-pod

# View logs of a pod (single container)
kubectl logs my-app-pod

# Follow live log stream
kubectl logs -f my-app-pod

# Logs of a specific container in a multi-container pod
kubectl logs my-app-pod -c log-agent

# Previous container logs (after crash)
kubectl logs my-app-pod --previous

# Run a command inside a running pod
kubectl exec -it my-app-pod -- /bin/sh

# Run command in specific container
kubectl exec -it my-app-pod -c app -- /bin/bash

# Delete a pod (Deployment will recreate it)
kubectl delete pod my-app-pod

# Force delete a stuck pod
kubectl delete pod my-app-pod --force --grace-period=0

# Create a quick test pod
kubectl run debug-pod --image=busybox --rm -it -- /bin/sh
```

---

## Deployments

A Deployment is the standard way to run stateless applications in Kubernetes. It manages a **ReplicaSet**, which in turn manages a set of identical **Pods**. You tell the Deployment what state you want; it figures out how to get there and keeps it there.

### One Shot Revision

| Topic | Short Description |
| ----- | ----------------- |
| [What is a Deployment](#what-is-a-deployment) | Manages ReplicaSets; reconciles desired vs actual replica count |
| [Deployment YAML](#deployment-yaml) | Full annotated manifest with selector, template, and strategy |
| [Deployment Strategies](#deployment-strategies) | RollingUpdate vs Recreate — how pods are replaced during updates |
| [Scaling](#scaling) | kubectl scale, manual vs Horizontal Pod Autoscaler |
| [Rolling Updates](#rolling-updates) | Update image, monitor rollout status, pause/resume |
| [Rollbacks](#rollbacks) | Inspect history, undo last update, rollback to specific revision |
| [Useful Deployment Commands](#useful-deployment-commands) | The full Deployment command toolkit |

### What is a Deployment

```
Deployment
  └── ReplicaSet (current)
        ├── Pod 1
        ├── Pod 2
        └── Pod 3
      ReplicaSet (old — scaled to 0 after update)
```

**What a Deployment does for you:**

- Keeps the specified number of identical pods running at all times
- Performs rolling updates when you change the pod spec (new image, env vars, etc.)
- Maintains a rollout history so you can undo changes instantly
- Self-heals — if a pod is deleted or crashes, the Deployment recreates it

> **Note:** You almost never create a Pod directly in production. You always create a Deployment (or StatefulSet, DaemonSet, etc.) that manages pods for you.

### Deployment YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  namespace: default
  labels:
    app: my-app
spec:
  replicas: 3                      # desired number of pods
  selector:
    matchLabels:
      app: my-app                  # must match template labels
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1                  # max pods above desired during update
      maxUnavailable: 0            # max pods below desired during update
  template:                        # pod template — same as a Pod spec
    metadata:
      labels:
        app: my-app                # must match selector.matchLabels
    spec:
      containers:
        - name: my-app
          image: nginx:1.25
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          livenessProbe:
            httpGet:
              path: /healthz
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 5
```

### Deployment Strategies

**RollingUpdate (default):** Gradually replaces old pods with new ones. Zero downtime.

```
RollingUpdate (replicas=3, maxSurge=1, maxUnavailable=0):

Step 1:  [old] [old] [old]           ← start: 3 old pods
Step 2:  [old] [old] [old] [NEW]     ← surge: add new pod (now 4)
Step 3:  [old] [old] [NEW]           ← remove one old pod (back to 3)
Step 4:  [old] [NEW] [NEW]           ← continue rolling
Step 5:  [NEW] [NEW] [NEW]           ← done: 3 new pods
```

**Recreate:** Kills all old pods first, then starts new ones. Has downtime.

```
Recreate:

Step 1:  [old] [old] [old]   ← kill all old pods
Step 2:  [ -- ] [ -- ] [ -- ]  ← brief downtime here
Step 3:  [NEW] [NEW] [NEW]   ← start all new pods
```

| Strategy | Downtime | Use Case |
| -------- | -------- | -------- |
| `RollingUpdate` | Zero | Default; stateless web apps |
| `Recreate` | Yes | Apps that cannot run two versions simultaneously |

| Field | Meaning |
| ----- | ------- |
| `maxSurge` | Extra pods allowed above desired count during update (number or %) |
| `maxUnavailable` | Pods allowed to be unavailable during update (number or %) |

### Scaling

```bash
# Scale to 5 replicas
kubectl scale deployment my-app --replicas=5

# Scale down
kubectl scale deployment my-app --replicas=2
```

**Horizontal Pod Autoscaler (HPA)** — automatically scales based on metrics:

```bash
# Auto-scale between 2 and 10 replicas when CPU > 50%
kubectl autoscale deployment my-app --min=2 --max=10 --cpu-percent=50

# View HPA
kubectl get hpa
```

> **Note:** HPA requires the **metrics-server** to be installed in the cluster. Without it, `kubectl top` and HPA will not work.

### Rolling Updates

```bash
# Update the container image (triggers a rolling update)
kubectl set image deployment/my-app my-app=nginx:1.26

# Monitor rollout status
kubectl rollout status deployment/my-app

# Pause a rollout (useful to canary test)
kubectl rollout pause deployment/my-app

# Resume a paused rollout
kubectl rollout resume deployment/my-app
```

```
Rollout flow:
  kubectl set image → new ReplicaSet created → pods rolled over → old RS scaled to 0
```

### Rollbacks

```bash
# View rollout history
kubectl rollout history deployment/my-app

# View details of a specific revision
kubectl rollout history deployment/my-app --revision=2

# Undo last update (roll back to previous revision)
kubectl rollout undo deployment/my-app

# Roll back to a specific revision
kubectl rollout undo deployment/my-app --to-revision=2
```

> **Note:** Each `kubectl rollout undo` creates a new revision. You can keep rolling back through the history. The number of revisions kept is controlled by `spec.revisionHistoryLimit` (default: 10).

### Useful Deployment Commands

```bash
# Create from YAML
kubectl apply -f deployment.yaml

# List deployments
kubectl get deployments
kubectl get deploy        # shorthand

# Detailed info: events, ReplicaSet, conditions
kubectl describe deployment my-app

# Edit live (opens in $EDITOR)
kubectl edit deployment my-app

# Delete
kubectl delete deployment my-app

# View all ReplicaSets (old and new)
kubectl get replicasets

# Get pods belonging to a deployment
kubectl get pods -l app=my-app

# Check rollout history
kubectl rollout history deployment/my-app
```

---

## Services Deep Dive

> **Note:** The Basics section covers how to expose an app with a Service. This section digs into Service internals, full YAML examples, and advanced patterns like headless services and ExternalName.

Services give pods a **stable network identity**. Pods come and go (new IPs each time); a Service provides a fixed DNS name and virtual IP (ClusterIP) that always routes to healthy pods selected by labels.

### One Shot Revision

| Topic | Short Description |
| ----- | ----------------- |
| [Service YAML](#service-yaml) | Full ClusterIP, NodePort, LoadBalancer YAML with selectors and ports |
| [Endpoints](#endpoints) | Auto-created objects that map a Service to actual pod IPs |
| [Headless Services](#headless-services) | clusterIP: None — returns pod IPs directly via DNS |
| [DNS for Services](#dns-for-services) | FQDN format and how pods resolve service names |
| [ExternalName Services](#externalname-services) | DNS alias for services outside the cluster |

### Service YAML

**ClusterIP** — internal access only (default):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-clusterip
spec:
  type: ClusterIP          # accessible only within the cluster
  selector:
    app: my-app            # routes to pods with this label
  ports:
    - port: 80             # Service port (what callers use)
      targetPort: 8080     # container port (where traffic lands)
      protocol: TCP
```

**NodePort** — exposes service on each node's IP at a static port:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-nodeport
spec:
  type: NodePort
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080      # range 30000-32767; omit to auto-assign
      protocol: TCP
```

**LoadBalancer** — provisions a cloud load balancer (GKE, EKS, AKS):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-lb
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 8080
      protocol: TCP
```

| Type | Accessible From | Use Case |
| ---- | --------------- | -------- |
| `ClusterIP` | Inside cluster only | Internal microservice communication |
| `NodePort` | Outside cluster via node IP:port | Dev/test; not for production |
| `LoadBalancer` | Outside cluster via cloud LB IP | Production external traffic on cloud |
| `ExternalName` | Inside cluster | DNS alias for external services |

### Endpoints

When you create a Service, Kubernetes automatically creates an **Endpoints** object with the same name. The Endpoints object lists the IP:port of every pod currently selected by the Service's label selector.

```bash
# View endpoints for a service
kubectl get endpoints my-app-clusterip

# Example output:
# NAME               ENDPOINTS                           AGE
# my-app-clusterip   10.244.1.5:8080,10.244.2.3:8080    5m
```

```
Service (ClusterIP: 10.96.1.100:80)
      │
      ▼  kube-proxy looks up Endpoints
Endpoints object
  ├── 10.244.1.5:8080  (Pod 1)
  ├── 10.244.2.3:8080  (Pod 2)
  └── 10.244.3.1:8080  (Pod 3)
```

> **Note:** If `kubectl get endpoints <service>` shows `<none>`, the selector isn't matching any pods. Check pod labels with `kubectl get pods --show-labels`.

### Headless Services

A headless service sets `clusterIP: None`. Kubernetes does not assign a virtual IP. Instead, DNS returns the **individual pod IPs** directly. Used by StatefulSets so each pod has a stable DNS name.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-headless-svc
spec:
  clusterIP: None          # <-- headless
  selector:
    app: my-stateful-app
  ports:
    - port: 5432
      targetPort: 5432
```

**DNS resolution:**

```
Regular Service:   my-svc.default.svc.cluster.local → 10.96.1.100 (virtual IP)
Headless Service:  my-svc.default.svc.cluster.local → 10.244.1.5, 10.244.2.3 (pod IPs)
StatefulSet pods:  pod-0.my-svc.default.svc.cluster.local → 10.244.1.5
                   pod-1.my-svc.default.svc.cluster.local → 10.244.2.3
```

### DNS for Services

Kubernetes runs **CoreDNS** in the `kube-system` namespace. Every pod automatically gets its DNS resolver configured to use CoreDNS.

**FQDN format:**

```
<service-name>.<namespace>.svc.<cluster-domain>

Example: my-app.default.svc.cluster.local
```

Within the **same namespace**, you can use just the service name:

```bash
# From inside a pod in the same namespace
curl http://my-app            # works
curl http://my-app.default    # also works
curl http://my-app.default.svc.cluster.local  # fully qualified
```

**Debugging DNS from inside a pod:**

```bash
kubectl run dns-test --image=busybox --rm -it -- nslookup my-app
```

### ExternalName Services

Maps a service name inside the cluster to an **external DNS name**. Useful when migrating a workload to in-cluster while other services still talk to the old DNS name.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-db
  namespace: default
spec:
  type: ExternalName
  externalName: my-database.rds.amazonaws.com
```

```
Pod calls: external-db.default.svc.cluster.local
              │
              ▼ (CoreDNS CNAME redirect)
           my-database.rds.amazonaws.com
```

---

## Namespaces

Namespaces provide a **virtual cluster** within a physical Kubernetes cluster. They partition resources so teams, projects, or environments (dev/staging/prod) can share a cluster without interfering with each other.

### One Shot Revision

| Topic | Short Description |
| ----- | ----------------- |
| [Default Namespaces](#default-namespaces) | The four namespaces that exist in every cluster out of the box |
| [Creating and Using Namespaces](#creating-and-using-namespaces) | kubectl create namespace and the -n flag |
| [Namespace YAML](#namespace-yaml) | Declarative namespace manifest |
| [Switching Context Namespace](#switching-context-namespace) | Set a default namespace so you skip the -n flag |
| [Resource Quotas](#resource-quotas) | Limit total CPU, memory, and object counts per namespace |
| [LimitRange](#limitrange) | Set default and max resource requests/limits per pod/container |
| [Useful Namespace Commands](#useful-namespace-commands) | Namespace command reference |

### Default Namespaces

| Namespace | Purpose |
| --------- | ------- |
| `default` | Where resources go when you don't specify a namespace |
| `kube-system` | Kubernetes system components (CoreDNS, kube-proxy, metrics-server) |
| `kube-public` | Readable by all unauthenticated users; holds cluster-info ConfigMap |
| `kube-node-lease` | Node heartbeat objects — kubelet writes here to signal liveness |

```bash
# See all namespaces
kubectl get namespaces
kubectl get ns          # shorthand
```

### Creating and Using Namespaces

```bash
# Create a namespace imperatively
kubectl create namespace dev
kubectl create namespace staging

# Run a command in a specific namespace
kubectl get pods -n dev
kubectl apply -f deployment.yaml -n dev

# List resources across ALL namespaces
kubectl get pods --all-namespaces
kubectl get pods -A        # shorthand

# Delete a namespace (deletes all resources inside it)
kubectl delete namespace dev
```

> **Note:** Namespaces do **not** provide network isolation by default. Pods in different namespaces can still communicate. Use **NetworkPolicies** to restrict cross-namespace traffic.

### Namespace YAML

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
  labels:
    env: development
    team: backend
```

### Switching Context Namespace

Instead of typing `-n dev` on every command, set the default namespace for your current context:

```bash
# Set default namespace for current context
kubectl config set-context --current --namespace=dev

# Verify
kubectl config view --minify | grep namespace

# Using kubens (from kubectx package — faster)
kubens dev        # switch to dev namespace
kubens            # list all namespaces; current is highlighted
```

### Resource Quotas

A `ResourceQuota` object limits the **total** amount of resources that can be consumed in a namespace.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: dev
spec:
  hard:
    pods: "20"                   # max 20 pods
    requests.cpu: "4"            # total CPU requests across all pods
    requests.memory: "8Gi"       # total memory requests
    limits.cpu: "8"
    limits.memory: "16Gi"
    persistentvolumeclaims: "10"
    services: "5"
```

```bash
kubectl apply -f resourcequota.yaml
kubectl get resourcequota -n dev
kubectl describe resourcequota dev-quota -n dev
```

### LimitRange

A `LimitRange` sets **default and maximum** resource limits for individual pods and containers in a namespace. Without it, containers can run with no resource limits (dangerous in shared clusters).

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: dev-limits
  namespace: dev
spec:
  limits:
    - type: Container
      default:              # applied when container doesn't specify limits
        cpu: "500m"
        memory: "256Mi"
      defaultRequest:       # applied when container doesn't specify requests
        cpu: "100m"
        memory: "128Mi"
      max:                  # hard ceiling per container
        cpu: "2"
        memory: "1Gi"
      min:                  # hard floor per container
        cpu: "50m"
        memory: "64Mi"
```

```bash
kubectl apply -f limitrange.yaml
kubectl describe limitrange dev-limits -n dev
```

### Useful Namespace Commands

```bash
# List all namespaces
kubectl get namespaces

# Create namespace
kubectl create namespace <name>

# Delete namespace and all its resources
kubectl delete namespace <name>

# Apply to a specific namespace
kubectl apply -f manifest.yaml -n <name>

# Get any resource in all namespaces
kubectl get <resource> -A

# Set default namespace for context
kubectl config set-context --current --namespace=<name>

# View ResourceQuotas
kubectl get resourcequota -n <name>

# View LimitRanges
kubectl get limitrange -n <name>
```

---

## ConfigMaps

ConfigMaps decouple **non-sensitive** configuration from your container images. Instead of baking environment-specific config into an image, you store it in a ConfigMap and inject it at runtime.

### One Shot Revision

| Topic | Short Description |
| ----- | ----------------- |
| [What is a ConfigMap](#what-is-a-configmap) | Key-value store for non-sensitive config data |
| [Creating ConfigMaps](#creating-configmaps) | From literal, from file, from YAML manifest |
| [Using ConfigMaps as Environment Variables](#using-configmaps-as-environment-variables) | envFrom (all keys) or env[].valueFrom (specific key) |
| [Using ConfigMaps as Volumes](#using-configmaps-as-volumes) | Each key becomes a file in the mounted directory |
| [Updating ConfigMaps](#updating-configmaps) | Volume mounts update automatically; env vars do not |
| [Useful ConfigMap Commands](#useful-configmap-commands) | ConfigMap command reference |

### What is a ConfigMap

A ConfigMap stores **key-value pairs** that can be consumed by pods as environment variables, command-line arguments, or as files in a volume.

```
Image (immutable)   +   ConfigMap (mutable)   =   Running Container with config
nginx:1.25               APP_ENV=production
                         LOG_LEVEL=debug
                         config.yaml: |
                           ...
```

> **Note:** ConfigMaps are **not encrypted**. Do not store passwords, tokens, or certificates in a ConfigMap — use Secrets for those.

### Creating ConfigMaps

**From literal values:**

```bash
kubectl create configmap app-config \
  --from-literal=APP_ENV=production \
  --from-literal=LOG_LEVEL=debug \
  --from-literal=MAX_CONNECTIONS=100
```

**From a file:**

```bash
# File contents become the value; filename becomes the key
kubectl create configmap app-config --from-file=config.yaml
kubectl create configmap app-config --from-file=mykey=config.yaml  # custom key
```

**From a directory (all files in dir):**

```bash
kubectl create configmap app-config --from-file=./config-dir/
```

**From YAML manifest:**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: default
data:
  APP_ENV: "production"
  LOG_LEVEL: "debug"
  MAX_CONNECTIONS: "100"
  config.yaml: |
    server:
      port: 8080
      timeout: 30s
    database:
      host: db-service
      port: 5432
```

### Using ConfigMaps as Environment Variables

**All keys as env vars (`envFrom`):**

```yaml
spec:
  containers:
    - name: my-app
      image: my-app:latest
      envFrom:
        - configMapRef:
            name: app-config     # inject ALL keys as env vars
```

**Specific key (`env[].valueFrom`):**

```yaml
spec:
  containers:
    - name: my-app
      image: my-app:latest
      env:
        - name: ENVIRONMENT      # env var name in the container
          valueFrom:
            configMapKeyRef:
              name: app-config   # ConfigMap name
              key: APP_ENV       # key within the ConfigMap
```

### Using ConfigMaps as Volumes

Each key in the ConfigMap becomes a **file** in the mounted directory.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cm-volume-pod
spec:
  containers:
    - name: my-app
      image: nginx:1.25
      volumeMounts:
        - name: config-volume
          mountPath: /etc/config   # keys become files here
  volumes:
    - name: config-volume
      configMap:
        name: app-config           # source ConfigMap
```

```
Inside the container at /etc/config/:
  APP_ENV         ← contains "production"
  LOG_LEVEL       ← contains "debug"
  config.yaml     ← contains the YAML block
```

### Updating ConfigMaps

```bash
# Edit live
kubectl edit configmap app-config

# Apply updated YAML
kubectl apply -f configmap.yaml
```

| Mount Method | Updates automatically? |
| ------------ | ---------------------- |
| Volume mount | Yes — kubelet syncs within ~1 minute |
| Environment variable | No — pod must be restarted |

> **Note:** When a ConfigMap is updated, volume-mounted files are refreshed automatically, but the app still needs to watch for file changes (or be restarted) to pick them up.

### Useful ConfigMap Commands

```bash
# Create
kubectl create configmap <name> --from-literal=key=value
kubectl apply -f configmap.yaml

# List
kubectl get configmaps
kubectl get cm          # shorthand

# Inspect
kubectl describe configmap <name>
kubectl get configmap <name> -o yaml

# Edit
kubectl edit configmap <name>

# Delete
kubectl delete configmap <name>
```

---

## Secrets

Secrets store **sensitive data** (passwords, tokens, TLS certificates) separately from application code and config. They are similar to ConfigMaps but are base64-encoded and have additional access controls.

### One Shot Revision

| Topic | Short Description |
| ----- | ----------------- |
| [What is a Secret](#what-is-a-secret) | Sensitive data storage; base64-encoded, not encrypted by default |
| [Secret Types](#secret-types) | Opaque, TLS, dockerconfigjson, service-account-token |
| [Creating Secrets](#creating-secrets) | From literal, from file, from YAML, TLS secret |
| [Using Secrets as Environment Variables](#using-secrets-as-environment-variables) | envFrom or env[].valueFrom.secretKeyRef |
| [Using Secrets as Volumes](#using-secrets-as-volumes) | Mounted as files; file permissions restricted to 0400 |
| [Best Practices](#best-practices) | External managers, encryption at rest, RBAC |
| [Useful Secret Commands](#useful-secret-commands) | Secret command reference with decode tips |

### What is a Secret

```
ConfigMap   →  non-sensitive config  →  stored as plain text
Secret      →  sensitive config      →  stored as base64 (not encrypted by default!)
```

> **Note:** Base64 is **encoding, not encryption**. Anyone with access to the Secret object can decode the value with `echo "dmFsdWU=" | base64 -d`. Enable **Encryption at Rest** in the API Server config to actually encrypt Secret data in etcd.

### Secret Types

| Type | Description |
| ---- | ----------- |
| `Opaque` | Default; arbitrary key-value data |
| `kubernetes.io/service-account-token` | Auto-created token for ServiceAccounts |
| `kubernetes.io/dockerconfigjson` | Docker registry credentials for image pulls |
| `kubernetes.io/tls` | TLS certificate and private key pair |
| `kubernetes.io/basic-auth` | Username and password |
| `kubernetes.io/ssh-auth` | SSH private key |

### Creating Secrets

**From literal:**

```bash
kubectl create secret generic db-secret \
  --from-literal=DB_USER=admin \
  --from-literal=DB_PASSWORD=s3cr3t!
```

**From file:**

```bash
kubectl create secret generic tls-certs \
  --from-file=tls.crt=./server.crt \
  --from-file=tls.key=./server.key
```

**TLS Secret (shorthand):**

```bash
kubectl create secret tls my-tls-secret \
  --cert=server.crt \
  --key=server.key
```

**From YAML manifest (values must be base64-encoded):**

```bash
# Encode values first
echo -n "admin" | base64       # YWRtaW4=
echo -n "s3cr3t!" | base64    # czNjcjN0IQ==
```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
  namespace: default
type: Opaque
data:
  DB_USER: YWRtaW4=        # base64("admin")
  DB_PASSWORD: czNjcjN0IQ==  # base64("s3cr3t!")
```

### Using Secrets as Environment Variables

**All keys as env vars:**

```yaml
spec:
  containers:
    - name: my-app
      image: my-app:latest
      envFrom:
        - secretRef:
            name: db-secret
```

**Specific key:**

```yaml
spec:
  containers:
    - name: my-app
      image: my-app:latest
      env:
        - name: DATABASE_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: DB_PASSWORD
```

### Using Secrets as Volumes

Secrets mounted as volumes appear as files. Kubernetes sets file permissions to `0400` by default.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-volume-pod
spec:
  containers:
    - name: my-app
      image: my-app:latest
      volumeMounts:
        - name: secret-vol
          mountPath: /etc/secrets
          readOnly: true
  volumes:
    - name: secret-vol
      secret:
        secretName: db-secret
```

```
Inside container at /etc/secrets/:
  DB_USER         ← decoded value: "admin"
  DB_PASSWORD     ← decoded value: "s3cr3t!"
```

> **Note:** Unlike ConfigMaps, Secret volume mounts are stored in `tmpfs` (RAM) on the node — they never touch disk.

### Best Practices

| Practice | Why |
| -------- | --- |
| Use external secret managers (HashiCorp Vault, AWS Secrets Manager, GCP Secret Manager) | Secrets are stored and rotated outside Kubernetes; much stronger security model |
| Enable **Encryption at Rest** in the API Server | Encrypts Secret data in etcd so raw etcd access doesn't expose values |
| Restrict with **RBAC** | Grant `get`/`list` on Secrets only to ServiceAccounts that need them |
| Avoid putting Secrets in `env` vars where possible | Environment variables can leak via `/proc`, crash dumps, and logs |
| Never commit Secret YAML with real values to Git | Use sealed-secrets, SOPS, or external secret operators |

### Useful Secret Commands

```bash
# Create
kubectl create secret generic <name> --from-literal=key=value
kubectl apply -f secret.yaml

# List (values are hidden)
kubectl get secrets
kubectl get secret <name> -o yaml     # shows base64-encoded values

# Decode a secret value
kubectl get secret db-secret -o jsonpath='{.data.DB_PASSWORD}' | base64 -d

# Describe (shows keys but NOT values)
kubectl describe secret <name>

# Delete
kubectl delete secret <name>
```

---

## Volumes

Containers are **ephemeral** — when a container restarts, its filesystem is wiped. Volumes solve this by providing storage that outlives a container. The type of volume determines how long the data persists and where it is stored.

### One Shot Revision

| Topic | Short Description |
| ----- | ----------------- |
| [Why Volumes](#why-volumes) | Container filesystem is ephemeral; volumes survive container restarts |
| [Volume Types Overview](#volume-types-overview) | emptyDir, hostPath, configMap/secret, PVC |
| [emptyDir](#emptydir) | Temporary pod-lifetime storage; great for sharing data between containers |
| [hostPath](#hostpath) | Mounts a path from the host node's filesystem |
| [PersistentVolumes](#persistentvolumes) | Cluster-level storage resource independent of pod lifecycle |
| [PersistentVolumeClaims](#persistentvolumeclaims) | Pod's request for a PersistentVolume |
| [StorageClass](#storageclass) | Dynamic PV provisioning via cloud/storage provider |
| [Full PV PVC Pod Example](#full-pv-pvc-pod-example) | End-to-end example of all three resources |
| [Useful Volume Commands](#useful-volume-commands) | kubectl commands for PV, PVC, StorageClass |

### Why Volumes

```
Without volumes:
  Container restarts → filesystem reset → data lost

With emptyDir:
  Container restarts → data survives restart (but lost when pod is deleted)

With PersistentVolume:
  Pod deleted → data survives (backed by external storage)
```

### Volume Types Overview

| Type | Lifetime | Use Case |
| ---- | -------- | -------- |
| `emptyDir` | Pod lifetime | Shared scratch space between containers in a pod |
| `hostPath` | Node lifetime | Node-level logs, testing (not portable) |
| `configMap` / `secret` | Pod lifetime | Inject config/secrets as files |
| `persistentVolumeClaim` | Independent | Databases, stateful apps needing durable storage |
| `nfs` | Independent | Shared filesystem across multiple pods |

### emptyDir

An `emptyDir` volume is created when a pod starts and deleted when the pod is deleted. It survives **container restarts** within the pod.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: emptydir-pod
spec:
  containers:
    - name: writer
      image: busybox
      command: ["sh", "-c", "echo hello > /data/hello.txt; sleep 3600"]
      volumeMounts:
        - name: shared-data
          mountPath: /data
    - name: reader
      image: busybox
      command: ["sh", "-c", "cat /data/hello.txt; sleep 3600"]
      volumeMounts:
        - name: shared-data
          mountPath: /data
  volumes:
    - name: shared-data
      emptyDir: {}        # empty at start; backed by node disk by default
```

> **Note:** Use `emptyDir: { medium: Memory }` to back the volume with RAM (`tmpfs`). Useful for caches and secrets — but counts against container memory limits.

### hostPath

Mounts a file or directory from the **host node's filesystem** into the pod. Primarily used for node-level monitoring or when a pod needs to access node resources.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hostpath-pod
spec:
  containers:
    - name: logger
      image: busybox
      command: ["sh", "-c", "tail -f /host-logs/syslog"]
      volumeMounts:
        - name: host-log
          mountPath: /host-logs
  volumes:
    - name: host-log
      hostPath:
        path: /var/log      # path on the host node
        type: Directory     # Directory, File, DirectoryOrCreate, FileOrCreate
```

> **Note:** `hostPath` is **not portable** — if the pod moves to a different node, it accesses that node's filesystem instead. Avoid for user workloads; prefer PVC for durable storage.

### PersistentVolumes

A **PersistentVolume (PV)** is a cluster-level storage resource provisioned by an admin (or dynamically by a StorageClass). Its lifecycle is independent of any pod.

**Access Modes:**

| Mode | Abbreviation | Description |
| ---- | ------------ | ----------- |
| `ReadWriteOnce` | RWO | Mounted read-write by a single node |
| `ReadOnlyMany` | ROX | Mounted read-only by many nodes |
| `ReadWriteMany` | RWX | Mounted read-write by many nodes |
| `ReadWriteOncePod` | RWOP | Mounted read-write by a single pod (K8s 1.22+) |

**Reclaim Policies:**

| Policy | Behaviour when PVC is deleted |
| ------ | ----------------------------- |
| `Retain` | PV is not deleted; must be manually reclaimed |
| `Delete` | PV and underlying storage are deleted automatically |
| `Recycle` | Data is wiped (`rm -rf`); PV is made available again (deprecated) |

**PV YAML:**

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:                     # for local testing only; use cloud volumes in prod
    path: /mnt/data
```

### PersistentVolumeClaims

A **PersistentVolumeClaim (PVC)** is a **request for storage** by a user/pod. Kubernetes binds the PVC to a PV that satisfies the request (matching storage class, access mode, and size).

```
PVC (request: 5Gi, RWO) → Kubernetes binds → PV (capacity: 10Gi, RWO)
```

**PVC YAML:**

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
  namespace: default
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
  storageClassName: manual      # must match the PV's storageClassName
```

**Using PVC in a Pod:**

```yaml
spec:
  containers:
    - name: db
      image: postgres:15
      volumeMounts:
        - name: db-storage
          mountPath: /var/lib/postgresql/data
  volumes:
    - name: db-storage
      persistentVolumeClaim:
        claimName: my-pvc       # reference the PVC by name
```

### StorageClass

A **StorageClass** enables **dynamic provisioning** — PVs are created on-demand when a PVC is submitted. Cloud providers supply their own provisioners.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"   # mark as default
provisioner: kubernetes.io/aws-ebs   # or pd.csi.storage.gke.io for GKE
parameters:
  type: gp3
  fsType: ext4
reclaimPolicy: Delete
allowVolumeExpansion: true
```

**PVC using StorageClass (dynamic provisioning):**

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 20Gi
  storageClassName: fast-ssd    # triggers dynamic PV creation
```

> **Note:** If `storageClassName` is omitted, the default StorageClass is used. Check with `kubectl get storageclass`.

### Full PV PVC Pod Example

```yaml
# 1 — PersistentVolume (admin provisions)
apiVersion: v1
kind: PersistentVolume
metadata:
  name: postgres-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /mnt/postgres-data
---
# 2 — PersistentVolumeClaim (user requests)
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
  storageClassName: manual
---
# 3 — Pod using the PVC
apiVersion: v1
kind: Pod
metadata:
  name: postgres-pod
spec:
  containers:
    - name: postgres
      image: postgres:15
      env:
        - name: POSTGRES_PASSWORD
          value: "example"
      volumeMounts:
        - name: postgres-storage
          mountPath: /var/lib/postgresql/data
  volumes:
    - name: postgres-storage
      persistentVolumeClaim:
        claimName: postgres-pvc
```

```
Flow:
  Admin creates PV (postgres-pv, 10Gi, hostPath)
       │
       ▼
  User creates PVC (postgres-pvc, 5Gi) → Kubernetes binds to postgres-pv
       │
       ▼
  Pod mounts PVC → data written to /mnt/postgres-data on node
       │
       Pod deleted → PV status: Released → data retained (Reclaim: Retain)
```

### Useful Volume Commands

```bash
# List PersistentVolumes (cluster-scoped)
kubectl get pv

# List PersistentVolumeClaims (namespace-scoped)
kubectl get pvc
kubectl get pvc -n <namespace>

# Describe PV or PVC (see binding status)
kubectl describe pv my-pv
kubectl describe pvc my-pvc

# List StorageClasses
kubectl get storageclass
kubectl get sc          # shorthand

# Check which PVC is bound to which PV
kubectl get pv -o wide
```

---

## Helm

Helm is the **package manager for Kubernetes**. Instead of maintaining dozens of raw YAML files for every application, Helm bundles them into a **chart** — a reusable, versioned, parameterized package. A deployed chart is called a **release**.

### One Shot Revision

| Topic | Short Description |
| ----- | ----------------- |
| [What is Helm](#what-is-helm) | Package manager; charts bundle K8s manifests; releases = installed charts |
| [Helm vs kubectl](#helm-vs-kubectl) | Helm adds templating, versioning, and lifecycle management on top of kubectl |
| [Install Helm](#install-helm) | brew install helm or official script |
| [Helm Architecture](#helm-architecture) | Helm 3: client-only (no Tiller); chart → release → revision |
| [Chart Structure](#chart-structure) | Directory layout of a Helm chart |
| [Helm Repositories](#helm-repositories) | Add, update, search repos; popular: Bitnami, Artifact Hub |
| [Installing Charts](#installing-charts) | helm install with --set and -f values.yaml |
| [Upgrading and Rollback](#upgrading-and-rollback) | helm upgrade, helm history, helm rollback |
| [Uninstalling](#uninstalling) | helm uninstall; --keep-history to preserve records |
| [Templating Basics](#templating-basics) | Go templates: .Values, .Release, if/else, range |
| [Creating Your Own Chart](#creating-your-own-chart) | helm create, lint, template, package |
| [Useful Helm Commands](#useful-helm-commands) | Full command reference table |

### What is Helm

```
Without Helm:            With Helm:
  deployment.yaml   →     chart/
  service.yaml      →       Chart.yaml
  configmap.yaml    →       values.yaml
  ingress.yaml      →       templates/
  secret.yaml       →         deployment.yaml
  pvc.yaml          →         service.yaml
  ...               →         ...
  kubectl apply -f ./  →  helm install my-release bitnami/nginx
```

**Core concepts:**

| Term | Definition |
| ---- | ---------- |
| **Chart** | A packaged collection of Kubernetes resource templates |
| **Repository** | A place where charts are stored and shared |
| **Release** | A specific deployed instance of a chart |
| **Revision** | A versioned snapshot of a release (each upgrade/rollback creates one) |
| **Values** | User-supplied parameters that override chart defaults (`values.yaml`) |

### Helm vs kubectl

| Feature | kubectl | Helm |
| ------- | ------- | ---- |
| Deployment | `kubectl apply -f` (all files separately) | `helm install` (one command for all resources) |
| Parameterization | None — edit YAML directly | `values.yaml` + `--set` overrides |
| Versioning | No built-in revision history | Tracks every install/upgrade as a revision |
| Rollback | `kubectl rollout undo` (Deployment only) | `helm rollback` (entire application) |
| Packaging | Zip up YAML files manually | `helm package` creates a `.tgz` chart archive |
| Sharing | Git repo or raw YAML | Helm repository (`helm repo add`) |
| Templating | None | Go template engine with conditionals and loops |

### Install Helm

```bash
# macOS (Homebrew)
brew install helm

# Linux (official script)
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Verify installation
helm version
```

### Helm Architecture

Helm 3 is **client-only** — no server-side Tiller (removed in Helm 3 for security). Helm talks directly to the Kubernetes API Server using your kubeconfig credentials.

```
Developer
   │
   │ helm install my-app ./my-chart --values prod.yaml
   ▼
Helm CLI (client only)
   ├── Renders templates (Go template engine)
   ├── Merges values.yaml + --set overrides
   └── Sends rendered YAML to Kubernetes API Server
           │
           ▼
   Kubernetes API Server
   (creates Deployment, Service, ConfigMap, etc.)
           │
           ▼
   Release stored as Secret in cluster
   (helm history reads from here)
```

**Release lifecycle:**

```
helm install   → Revision 1
helm upgrade   → Revision 2
helm upgrade   → Revision 3
helm rollback  → Revision 4 (copy of Revision 2)
helm uninstall → Release deleted (all revisions if no --keep-history)
```

### Chart Structure

```
my-chart/
├── Chart.yaml          # chart metadata (name, version, appVersion, description)
├── values.yaml         # default configuration values
├── values.schema.json  # (optional) JSON Schema for values validation
├── charts/             # (optional) chart dependencies
├── templates/
│   ├── deployment.yaml # Go-templated Kubernetes manifests
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── configmap.yaml
│   ├── _helpers.tpl    # reusable template helpers (not rendered directly)
│   └── NOTES.txt       # post-install usage notes shown to user
└── .helmignore         # files to exclude from packaging (like .gitignore)
```

**Chart.yaml example:**

```yaml
apiVersion: v2
name: my-app
description: A Helm chart for my application
type: application
version: 1.2.0        # chart version (semver)
appVersion: "2.0.0"   # version of the app the chart deploys
```

### Helm Repositories

```bash
# Add a repository
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add stable https://charts.helm.sh/stable

# Update all repos (fetch latest chart index)
helm repo update

# List added repos
helm repo list

# Search for a chart
helm search repo nginx
helm search repo bitnami/postgresql

# Search Artifact Hub (public chart registry)
helm search hub wordpress
```

> **Note:** [Artifact Hub](https://artifacthub.io/) is the official public registry for Helm charts — browse it at `artifacthub.io`.

### Installing Charts

```bash
# Install from a repo
helm install my-release bitnami/nginx

# Install with custom values inline
helm install my-release bitnami/nginx --set service.type=NodePort

# Install with a custom values file
helm install my-release bitnami/nginx -f custom-values.yaml

# Install into a specific namespace (create if not exists)
helm install my-release bitnami/nginx \
  --namespace production \
  --create-namespace

# Dry run (render templates without installing)
helm install my-release bitnami/nginx --dry-run --debug

# Install from a local chart directory
helm install my-release ./my-chart/
```

```bash
# List all releases
helm list
helm list -A              # all namespaces

# Check release status
helm status my-release
```

### Upgrading and Rollback

```bash
# Upgrade a release (new chart version or updated values)
helm upgrade my-release bitnami/nginx

# Upgrade with new values
helm upgrade my-release bitnami/nginx --set replicaCount=3

# Upgrade or install if not exists (idempotent)
helm upgrade --install my-release bitnami/nginx -f values.yaml

# View revision history
helm history my-release

# Rollback to previous revision
helm rollback my-release

# Rollback to a specific revision
helm rollback my-release 2
```

```
helm history my-release:
REVISION  STATUS      CHART         DESCRIPTION
1         superseded  nginx-15.0.0  Install complete
2         superseded  nginx-15.0.0  Upgrade complete
3         deployed    nginx-15.1.0  Upgrade complete
```

### Uninstalling

```bash
# Uninstall a release (deletes all K8s resources it created)
helm uninstall my-release

# Uninstall but keep revision history (useful for auditing)
helm uninstall my-release --keep-history

# After --keep-history, you can still see history
helm history my-release
```

### Templating Basics

Helm uses **Go's `text/template`** package with Sprig helper functions. Templates live in `templates/`.

**Common template actions:**

```yaml
# Access a value from values.yaml
image: {{ .Values.image.repository }}:{{ .Values.image.tag }}

# Access release metadata
name: {{ .Release.Name }}-app
namespace: {{ .Release.Namespace }}

# Conditional block
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
...
{{- end }}

# Loop over a list
env:
{{- range .Values.env }}
  - name: {{ .name }}
    value: {{ .value | quote }}
{{- end }}

# Default value
replicas: {{ .Values.replicaCount | default 1 }}

# Include a named template from _helpers.tpl
labels:
  {{- include "my-app.labels" . | nindent 4 }}
```

**Example `values.yaml`:**

```yaml
replicaCount: 2

image:
  repository: nginx
  tag: "1.25"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: false
  host: my-app.example.com

resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
```

**Example `templates/deployment.yaml`:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-{{ .Chart.Name }}
  labels:
    app: {{ .Chart.Name }}
    release: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Chart.Name }}
  template:
    metadata:
      labels:
        app: {{ .Chart.Name }}
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - containerPort: {{ .Values.service.port }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```

### Creating Your Own Chart

```bash
# Scaffold a new chart
helm create my-app

# Edit values.yaml and templates/ to match your app

# Lint the chart for errors
helm lint ./my-app

# Render templates locally (dry-run, no cluster needed)
helm template my-release ./my-app -f custom-values.yaml

# Install the local chart
helm install my-release ./my-app

# Package into a distributable .tgz archive
helm package ./my-app
# → my-app-0.1.0.tgz

# Host on your own chart repository (e.g., via GitHub Pages or ChartMuseum)
```

### Useful Helm Commands

| Command | Description |
| ------- | ----------- |
| `helm install <release> <chart>` | Install a chart as a named release |
| `helm upgrade <release> <chart>` | Upgrade an existing release |
| `helm upgrade --install <release> <chart>` | Install or upgrade (idempotent) |
| `helm uninstall <release>` | Delete a release and its resources |
| `helm list` | List all deployed releases |
| `helm list -A` | List releases across all namespaces |
| `helm status <release>` | Show release status and notes |
| `helm history <release>` | Show revision history of a release |
| `helm rollback <release> [revision]` | Roll back to a previous revision |
| `helm repo add <name> <url>` | Add a chart repository |
| `helm repo update` | Fetch latest chart index from repos |
| `helm search repo <keyword>` | Search added repos for charts |
| `helm show values <chart>` | Display default values of a chart |
| `helm template <release> <chart>` | Render templates locally (no install) |
| `helm lint <chart>` | Check chart for issues |
| `helm package <chart-dir>` | Package chart into a `.tgz` archive |
| `helm get manifest <release>` | Show all rendered manifests for a release |
| `helm get values <release>` | Show user-supplied values for a release |

---

## Conclusion

Kubernetes is the industry-standard platform for running containerized workloads at scale. This section covers the mental model needed before writing a single YAML manifest.

**The Complete Kubernetes Story:**

```
┌──────────────────────────────────────────────────────────────┐
│  Developer / DevOps Engineer                                 │
│  kubectl apply -f deployment.yaml                            │
└─────────────────┬──────────────────────────────────────────────┘
                  │
                  ▼
        ┌─────────────────────┐
        │  Kubernetes Cluster │
        ├─────────────────────┤
        │                     │
        │  Control Plane:     │
        │  ├─ API Server      │
        │  ├─ Scheduler       │
        │  ├─ Controller Mgr  │
        │  └─ etcd (store)    │
        │                     │
        │  Worker Nodes:      │
        │  ├─ Node 1          │
        │  │  ├─ Pods         │
        │  │  ├─ kubelet      │
        │  │  └─ kube-proxy   │
        │  ├─ Node 2          │
        │  └─ Node 3          │
        │                     │
        │  Continuously:      │
        │  Desired State ↔    │
        │  Actual State       │
        │  (Self-healing,     │
        │   Auto-scaling,     │
        │   Load-balancing)   │
        │                     │
        └─────────────────────┘
                  │
                  ▼
        Application Running & Healthy
```

**Key takeaways:**

- Kubernetes declares **desired state** and continuously reconciles the cluster to match it.
- The **control plane** stores state and makes decisions; **worker nodes** run workloads.
- The **API Server** is the single entry point — all components speak through it.
- Docker builds and runs containers; Kubernetes **orchestrates** them at scale.
- Use **kind** for local development and **kubeadm** for production cluster bootstrapping.
- **Pods** are the smallest deployable unit — one or more containers sharing a network namespace.
- **Deployments** manage ReplicaSets to maintain desired replica count with rolling updates and rollbacks.
- **Services** provide stable DNS names and load-balanced access to pods regardless of their IP.
- **Namespaces** isolate resources within a cluster; ResourceQuotas and LimitRanges enforce limits per namespace.
- **ConfigMaps** decouple non-sensitive configuration from container images.
- **Secrets** store sensitive data (base64 encoded); protect them with RBAC and encryption at rest.
- **Volumes** solve container ephemerality — PVs/PVCs provide durable, cluster-managed storage.
- **Helm** is the Kubernetes package manager — charts bundle all manifests for repeatable installs and upgrades.

---

## References

- [Kubernetes Documentation](https://kubernetes.io/docs/home/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [The Kubernetes Book — Nigel Poulton](https://nigelpoulton.com/books/)
- [BongoDev](https://www.bongodev.com/)
- [BongoDev on GitHub](https://github.com/bongodev)
- [k8sStarter](https://github.com/TahshinSharon/k8sStarter)

---

<p align="center">
  <sub>Part of the <a href="../README.md"><b>DevOps Preparation</b></a> repository — maintained by <b>Tahshin Sharon</b></sub>
</p>

<p align="center">
  <a href="https://tahshinsharon.github.io/"><b>Visit My Portfolio</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/TahshinSharon"><b>GitHub</b></a>
</p>
