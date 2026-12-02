<h1 align="center">ArgoCD Learning Notes</h1>

<p align="center">
  A personal collection of ArgoCD commands, concepts,<br>
  and notes gathered while learning GitOps and Continuous Delivery for Kubernetes.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Argo%20CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white" alt="ArgoCD">
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/GitOps-EF7B4D?style=for-the-badge&logo=argo&logoColor=white" alt="GitOps">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Sections-3-blue?style=flat-square" alt="Sections">
  <img src="https://img.shields.io/badge/Level-Beginner→Advanced-orange?style=flat-square" alt="Level">
  <img src="https://img.shields.io/badge/Status-Actively%20Updated-brightgreen?style=flat-square" alt="Status">
</p>

<p align="center">
  <a href="https://tahshinsharon.github.io/"><b>Visit My Portfolio</b></a>
  &nbsp;·&nbsp;
  <a href="../README.md"><b>Back to DevOps Prep</b></a>
  &nbsp;·&nbsp;
  <a href="../1. Git-Github/README.md"><b>Git &amp; GitHub Notes</b></a>
  &nbsp;·&nbsp;
  <a href="../2. Linux/README.md"><b>Linux Notes</b></a>
  &nbsp;·&nbsp;
  <a href="../3. Networking/README.md"><b>Networking Notes</b></a>
  &nbsp;·&nbsp;
  <a href="../4. Cloud-Engineering/README.md"><b>Cloud Engineering Notes</b></a>
  &nbsp;·&nbsp;
  <a href="../5. Docker/README.md"><b>Docker Notes</b></a>
  &nbsp;·&nbsp;
  <a href="../6. Kubernetes/README.md"><b>Kubernetes Notes</b></a>
  &nbsp;·&nbsp;
  <a href="../7. Terraform/README.md"><b>Terraform Notes</b></a>
  &nbsp;·&nbsp;
  <a href="../8. Ansible/README.md"><b>Ansible Notes</b></a>
</p>

---

## Table of Contents

- [Introduction](#introduction)
- [ArgoCD Commands](#argocd-commands)
- [ArgoCD Fundamentals](#argocd-fundamentals)
  - [One Shot Revision](#one-shot-revision)
  - [What is ArgoCD?](#what-is-argocd)
  - [GitOps Principles](#gitops-principles)
  - [ArgoCD vs Other CD Tools](#argocd-vs-other-cd-tools)
  - [ArgoCD Architecture](#argocd-architecture)
- [ArgoCD Basics](#argocd-basics)
  - [One Shot Revision](#one-shot-revision-1)
  - [Install ArgoCD](#install-argocd)
  - [Access the UI and CLI](#access-the-ui-and-cli)
  - [Applications](#applications)
  - [Sync, Health and Status](#sync-health-and-status)
  - [Repositories and Clusters](#repositories-and-clusters)
  - [Projects](#projects)
- [ArgoCD Intermediate](#argocd-intermediate)
  - [One Shot Revision](#one-shot-revision-2)
  - [Helm and Kustomize](#helm-and-kustomize)
  - [App of Apps Pattern](#app-of-apps-pattern)
  - [ApplicationSet](#applicationset)
  - [Sync Waves and Hooks](#sync-waves-and-hooks)
  - [Rollback and Progressive Delivery](#rollback-and-progressive-delivery)
  - [Secrets Management](#secrets-management)
  - [RBAC and SSO](#rbac-and-sso)
  - [Notifications and Image Updater](#notifications-and-image-updater)
  - [Multi-Cluster and High Availability](#multi-cluster-and-high-availability)
  - [Repository Layout and CI/CD Integration](#repository-layout-and-cicd-integration)
  - [Best Practices](#best-practices)
- [Conclusion](#conclusion)
- [Common Interview Questions](#common-interview-questions)
- [References](#references)

---

## Introduction

Brief notes about ArgoCD, the declarative GitOps continuous delivery tool for Kubernetes. It watches a Git repository and keeps the live cluster state in sync with what is committed.

- **Focus:** Deploying and managing Kubernetes applications from Git using Applications, Projects, and sync policies.
- **Scope:** GitOps → Architecture → Install → Applications → Sync → Projects → Helm/Kustomize → App of Apps → ApplicationSet → Hooks → Secrets → RBAC → Multi-cluster.
- **Goal:** Build strong ArgoCD fundamentals for DevOps interview prep and day-to-day Kubernetes delivery workflows.

**Learn from the official source:**

→ [Argo CD Documentation](https://argo-cd.readthedocs.io/)

---

## ArgoCD Commands

The `argocd` CLI talks to the ArgoCD API server. Most day-to-day work also uses `kubectl` for the CRDs.

| Command | Purpose |
| ------- | ------- |
| `argocd login` | Authenticate to an ArgoCD server |
| `argocd app create` | Create an Application |
| `argocd app list` | List Applications and their sync/health status |
| `argocd app get` | Show details of one Application |
| `argocd app sync` | Sync an Application to the desired Git state |
| `argocd app diff` | Show the diff between Git and the live cluster |
| `argocd app history` | Show deployment history |
| `argocd app rollback` | Roll back to a previous deployment |
| `argocd app delete` | Delete an Application |
| `argocd repo add` | Register a Git or Helm repository |
| `argocd cluster add` | Register an external cluster |
| `argocd proj create` | Create an AppProject |
| `argocd account` | Manage accounts and tokens |

For the full list of commands and options, see the **[ArgoCD CLI Reference →](https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd/)**

---

## ArgoCD Fundamentals

Before creating a single Application, it helps to understand what GitOps is, why the pull model beats a push-based pipeline, and how ArgoCD's components fit together. This section is the "story" behind every command in the rest of the notes.

### One Shot Revision

| Topic | Short Description |
| ----- | ----------------- |
| [What is ArgoCD?](#what-is-argocd) | Declarative GitOps CD controller that runs inside Kubernetes |
| [GitOps Principles](#gitops-principles) | Git is the single source of truth; agents pull and reconcile |
| [ArgoCD vs Other CD Tools](#argocd-vs-other-cd-tools) | Pull-based and cluster-aware vs push-based pipelines (Jenkins, GitHub Actions) and Flux |
| [ArgoCD Architecture](#argocd-architecture) | API server, repo server, application controller, Redis, Dex |

### What is ArgoCD?

**In one sentence:** ArgoCD is a Kubernetes-native continuous delivery tool that continuously compares the manifests in a Git repository with the live state of the cluster and reconciles any drift.

Without a GitOps controller, deployment usually means a CI pipeline running `kubectl apply` or `helm upgrade` with cluster credentials stored in the CI system. Nobody can tell whether the cluster still matches what was deployed.

**Problem → Solution Flow:**

```
Without ArgoCD:
  CI pipeline → kubectl apply → cluster
  Cluster credentials stored in CI → large attack surface
  Someone runs kubectl edit in prod → drift nobody notices
  "What is running in prod?" → check the pipeline logs and hope

With ArgoCD:
  Developer → pull request → merge to Git
  ArgoCD (inside the cluster) → pulls from Git → applies → monitors
  Drift detected → shown as OutOfSync → optionally self-healed
  "What is running in prod?" → read the Git repo
```

**Key features:**

- **Declarative:** applications, projects, and settings are themselves Kubernetes resources (CRDs).
- **Automated sync and self-heal:** apply changes on commit and revert manual changes.
- **Visual:** a web UI shows the resource tree, health, and diffs.
- **Multi-cluster:** one ArgoCD can deploy to many clusters.
- **Rollback:** every sync maps to a Git commit.
- **Config tool support:** plain YAML, Helm, Kustomize, Jsonnet, and custom plugins.

**DevOps angle:** ArgoCD handles the **CD** half only. CI (build, test, push image) stays in Jenkins, GitHub Actions, or GitLab CI. The handoff is a Git commit that changes an image tag.

---

### GitOps Principles

GitOps applies Git workflows to operations. The OpenGitOps principles:

| Principle | Meaning |
| --------- | ------- |
| Declarative | The desired system state is described declaratively (YAML) |
| Versioned and immutable | Desired state is stored in Git, giving history, review, and audit |
| Pulled automatically | An agent in the cluster pulls the desired state, instead of CI pushing |
| Continuously reconciled | The agent keeps comparing and correcting actual state to desired state |

**Push vs pull:**

```
PUSH (traditional CI/CD)             PULL (GitOps)
  CI ──kubectl apply──▶ Cluster        Git ◀──poll/webhook── ArgoCD (in cluster)
  CI holds cluster creds                    └──apply──▶ Cluster
  No drift detection                   Cluster creds never leave the cluster
                                       Continuous drift detection
```

**Benefits:** audit trail through Git history, rollback by `git revert`, easier disaster recovery (re-point a new cluster at the same repo), and no cluster credentials in CI.

---

### ArgoCD vs Other CD Tools

| Aspect | ArgoCD | Flux | Jenkins / GitHub Actions (push) | Spinnaker |
| ------ | ------ | ---- | ------------------------------- | --------- |
| Model | Pull (GitOps) | Pull (GitOps) | Push | Push |
| UI | Rich built-in web UI | Minimal (add-ons) | Pipeline UI only | Rich UI |
| Drift detection | Yes, continuous | Yes, continuous | No | Limited |
| Multi-cluster | Built in | Built in | Manual | Built in |
| Config formats | Helm, Kustomize, YAML, Jsonnet, plugins | Helm, Kustomize, YAML | Anything | Anything |
| Cluster credentials | Stay in cluster | Stay in cluster | Stored in CI | Stored in Spinnaker |
| Footprint | Moderate | Light | N/A | Heavy |

**When to choose what:** ArgoCD when you want a UI, RBAC, and multi-cluster visibility for many teams. Flux when you prefer a lightweight, controller-only toolkit. Push pipelines are fine for non-Kubernetes targets, but they do not detect drift.

---

### ArgoCD Architecture

ArgoCD runs as a set of components in the `argocd` namespace.

```
                ┌─────────────────────────────────────────────────┐
  User / CLI ──▶│  argocd-server (API + UI, auth, RBAC)           │
                └───────┬─────────────────────────┬───────────────┘
                        │                         │
                        ▼                         ▼
        ┌──────────────────────────┐   ┌─────────────────────────┐
        │ application-controller   │   │ repo-server             │
        │ compares live vs desired │◀──│ clones Git, renders     │
        │ runs sync, health checks │   │ Helm/Kustomize/YAML     │
        └──────┬───────────────────┘   └───────────┬─────────────┘
               │                                   │
               ▼                                   ▼
        Kubernetes API (target clusters)       Git / Helm repos

  Also: Redis (cache), Dex (SSO), ApplicationSet controller, Notifications controller
```

| Component | Role |
| --------- | ---- |
| `argocd-server` | API server and web UI; handles authentication and RBAC |
| `argocd-repo-server` | Clones repos and renders manifests (Helm, Kustomize, plain YAML) |
| `argocd-application-controller` | Watches Applications, compares desired vs live state, performs sync |
| `argocd-redis` | Cache for rendered manifests and app state |
| `argocd-dex-server` | Optional SSO and identity broker (OIDC, LDAP, SAML, GitHub) |
| `argocd-applicationset-controller` | Generates Applications from templates |
| `argocd-notifications-controller` | Sends alerts to Slack, email, webhooks |

**The reconciliation loop:** every ~3 minutes (or on a webhook), the repo server renders manifests from Git, the controller diffs them against the live cluster, and marks the Application `Synced` or `OutOfSync`. With auto-sync enabled, it then applies the changes.

**Gotcha:** the repo server is CPU and memory heavy on large monorepos or big Helm charts. It is the first component to scale.

---

## ArgoCD Basics

This section covers installing ArgoCD, logging in, creating your first Application, and understanding sync and health.

### One Shot Revision

| Topic | Short Description |
| ----- | ----------------- |
| [Install ArgoCD](#install-argocd) | `kubectl apply` the install manifest or use the Helm chart |
| [Access the UI and CLI](#access-the-ui-and-cli) | Port-forward or Ingress, initial admin password, `argocd login` |
| [Applications](#applications) | The core CRD: source (Git) + destination (cluster/namespace) |
| [Sync, Health and Status](#sync-health-and-status) | Synced/OutOfSync, Healthy/Degraded, auto-sync, prune, self-heal |
| [Repositories and Clusters](#repositories-and-clusters) | Registering private repos and external clusters |
| [Projects](#projects) | AppProject: guardrails on repos, destinations, and resources |

### Install ArgoCD

**Prerequisite:** a running Kubernetes cluster and `kubectl` (a local `kind` or `minikube` cluster is enough).

```bash
# Create the namespace and install the stable manifests
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Wait for pods
kubectl get pods -n argocd -w
```

**Install with Helm (preferred for production, easier to version and customise):**

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm install argocd argo/argo-cd -n argocd --create-namespace
```

**Install the CLI (macOS):**

```bash
brew install argocd
argocd version --client
```

| Manifest | Use |
| -------- | --- |
| `install.yaml` | Full install, cluster-wide (manages apps in any namespace/cluster) |
| `namespace-install.yaml` | Namespace-scoped install, no cluster-level permissions |
| `ha/install.yaml` | High-availability install (multiple replicas, Redis HA) |

**Gotcha:** pin the version (`v2.x.y`) instead of `stable` in production, so upgrades are deliberate.

---

### Access the UI and CLI

```bash
# Option 1: port-forward (quick, local)
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Initial admin password (generated at install)
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo

# Login with the CLI
argocd login localhost:8080 --username admin --insecure

# Change the password, then delete the initial secret
argocd account update-password
kubectl -n argocd delete secret argocd-initial-admin-secret
```

Open `https://localhost:8080` for the UI.

**Option 2: Ingress / LoadBalancer.** Expose `argocd-server` with an Ingress and TLS. Since the server speaks gRPC and HTTPS, either terminate TLS at the Ingress and run the server with `--insecure`, or use SSL passthrough.

**DevOps angle:** disable the `admin` user once SSO is set up (`admin.enabled: "false"` in `argocd-cm`) and use SSO plus RBAC for everyone.

---

### Applications

An **Application** is the core ArgoCD resource: it links a **source** (Git path) to a **destination** (cluster + namespace).

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: guestbook
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/argoproj/argocd-example-apps.git
    targetRevision: HEAD
    path: guestbook
  destination:
    server: https://kubernetes.default.svc   # the cluster ArgoCD runs in
    namespace: guestbook
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

```bash
kubectl apply -f application.yaml

# Or with the CLI
argocd app create guestbook \
  --repo https://github.com/argoproj/argocd-example-apps.git \
  --path guestbook \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace guestbook

argocd app list
argocd app get guestbook
argocd app sync guestbook
argocd app delete guestbook
```

| Field | Meaning |
| ----- | ------- |
| `spec.project` | The AppProject the app belongs to |
| `spec.source.repoURL` | Git or Helm repository |
| `spec.source.targetRevision` | Branch, tag, or commit SHA (`HEAD`, `main`, `v1.2.0`) |
| `spec.source.path` | Directory in the repo that holds the manifests |
| `spec.destination` | Target cluster (`server` or `name`) and namespace |
| `spec.syncPolicy` | Manual or automated sync, prune, self-heal, options |

**Gotcha:** deleting an Application with the `resources-finalizer.argocd.argoproj.io` finalizer also deletes all the resources it deployed. Without the finalizer, the resources are left behind.

---

### Sync, Health and Status

Every Application has two independent statuses.

| Status | Values | Meaning |
| ------ | ------ | ------- |
| **Sync status** | `Synced`, `OutOfSync`, `Unknown` | Does live state match Git? |
| **Health status** | `Healthy`, `Progressing`, `Degraded`, `Suspended`, `Missing` | Are the resources actually working? |

An app can be `Synced` but `Degraded` (manifests applied, but pods crash looping). Sync tells you about **configuration**, health tells you about **runtime**.

**Sync policies:**

| Option | Effect |
| ------ | ------ |
| Manual (default) | A human or pipeline runs `argocd app sync` |
| `automated` | ArgoCD syncs whenever Git changes |
| `prune: true` | Delete cluster resources that were removed from Git |
| `selfHeal: true` | Revert manual changes made directly in the cluster |
| `allowEmpty` | Allow syncing when the source renders zero resources (off by default, a safety net) |

**Useful sync options:**

```yaml
syncPolicy:
  syncOptions:
    - CreateNamespace=true       # create the destination namespace
    - PruneLast=true             # prune after everything else is healthy
    - ApplyOutOfSyncOnly=true    # only touch changed resources (large apps)
    - ServerSideApply=true       # use server-side apply (large CRDs, field ownership)
  retry:
    limit: 5
    backoff: { duration: 5s, factor: 2, maxDuration: 3m }
```

**Ignoring expected differences** (for example, an HPA changing `replicas`):

```yaml
spec:
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas
```

**DevOps angle:** automated sync with `prune` and `selfHeal` is great for dev and staging. In production many teams keep sync manual (or gated by a PR approval) for the first rollout and enable automation once they trust the process.

---

### Repositories and Clusters

**Private Git repositories:**

```bash
# HTTPS with a token
argocd repo add https://github.com/my-org/my-config.git \
  --username git --password <token>

# SSH
argocd repo add git@github.com:my-org/my-config.git \
  --ssh-private-key-path ~/.ssh/argocd_deploy_key

argocd repo list
```

Use a **read-only deploy key or token** scoped to the single repo. For many repos, define a **credential template** (`repo-creds`) that matches a URL prefix.

**Declarative form (a labelled Secret):**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-config-repo
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: repository
stringData:
  type: git
  url: https://github.com/my-org/my-config.git
  username: git
  password: <token>
```

**External clusters:**

```bash
# Uses the current kubeconfig context; creates a ServiceAccount + token in the target cluster
argocd cluster add my-prod-context
argocd cluster list
```

`https://kubernetes.default.svc` always means the cluster ArgoCD itself runs in (the "in-cluster" destination).

---

### Projects

An **AppProject** groups Applications and enforces guardrails: which repos they may pull from, which clusters and namespaces they may deploy to, and which resource kinds they may create.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: payments
  namespace: argocd
spec:
  description: Payments team
  sourceRepos:
    - https://github.com/my-org/payments-config.git
  destinations:
    - server: https://kubernetes.default.svc
      namespace: payments-*
  clusterResourceWhitelist: []            # no cluster-scoped resources
  namespaceResourceBlacklist:
    - group: ""
      kind: ResourceQuota
  roles:
    - name: deployer
      policies:
        - p, proj:payments:deployer, applications, sync, payments/*, allow
      groups:
        - payments-team
```

**Why it matters:** the `default` project allows everything. In a multi-team cluster, give each team its own project so one team cannot deploy into another team's namespace or create ClusterRoles.

---

## ArgoCD Intermediate

Real platforms need more than a single Application. This section covers config tooling (Helm, Kustomize), scaling patterns (App of Apps, ApplicationSet), ordered rollouts (waves and hooks), secrets, access control, notifications, multi-cluster, and production practices.

### One Shot Revision

| Topic | Short Description |
| ----- | ----------------- |
| [Helm and Kustomize](#helm-and-kustomize) | Render charts or overlays per environment |
| [App of Apps Pattern](#app-of-apps-pattern) | A parent Application that creates child Applications |
| [ApplicationSet](#applicationset) | Generate many Applications from a template and generators |
| [Sync Waves and Hooks](#sync-waves-and-hooks) | Order resources; run jobs before/after sync |
| [Rollback and Progressive Delivery](#rollback-and-progressive-delivery) | `git revert`, `app rollback`, Argo Rollouts |
| [Secrets Management](#secrets-management) | Sealed Secrets, External Secrets, SOPS, Vault |
| [RBAC and SSO](#rbac-and-sso) | Policy CSV, roles, Dex/OIDC integration |
| [Notifications and Image Updater](#notifications-and-image-updater) | Alerts and automatic image tag updates |
| [Multi-Cluster and High Availability](#multi-cluster-and-high-availability) | Hub-and-spoke, HA install, sharding |
| [Repository Layout and CI/CD Integration](#repository-layout-and-cicd-integration) | Separate config repo; CI updates the image tag |
| [Best Practices](#best-practices) | Habits that keep ArgoCD safe and scalable |

---

### Helm and Kustomize

ArgoCD detects the tool from the repo contents (`Chart.yaml` means Helm, `kustomization.yaml` means Kustomize).

**Helm:**

```yaml
spec:
  source:
    repoURL: https://github.com/my-org/config.git
    path: charts/web
    targetRevision: main
    helm:
      releaseName: web
      valueFiles:
        - values.yaml
        - values-prod.yaml
      parameters:
        - name: image.tag
          value: "1.4.2"
```

ArgoCD uses `helm template` and applies the rendered output itself, so `helm list` will **not** show these releases. Helm hooks are mapped to ArgoCD hooks.

**Kustomize (base + overlays):**

```
apps/web/
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
└── overlays/
    ├── dev/kustomization.yaml
    └── prod/kustomization.yaml
```

```yaml
spec:
  source:
    repoURL: https://github.com/my-org/config.git
    path: apps/web/overlays/prod
    targetRevision: main
    kustomize:
      images:
        - my-org/web:1.4.2
```

| Tool | Best for |
| ---- | -------- |
| Plain YAML | Small, simple apps |
| Kustomize | Environment overlays without templating |
| Helm | Third-party charts, heavily parameterised apps |

**Multiple sources** (Helm chart from one repo, values from another):

```yaml
spec:
  sources:
    - repoURL: https://charts.example.com
      chart: web
      targetRevision: 2.3.0
      helm:
        valueFiles:
          - $values/envs/prod/web-values.yaml
    - repoURL: https://github.com/my-org/config.git
      targetRevision: main
      ref: values
```

---

### App of Apps Pattern

A **root Application** points to a directory of Application manifests. Syncing the root creates every child Application, so one `kubectl apply` bootstraps a whole cluster.

```
bootstrap/
├── root-app.yaml              ← the only thing applied by hand
└── apps/
    ├── ingress-nginx.yaml     ← each file is an Application
    ├── cert-manager.yaml
    ├── monitoring.yaml
    └── web.yaml
```

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/my-org/config.git
    path: bootstrap/apps
    targetRevision: main
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated: { prune: true, selfHeal: true }
```

**Use it for:** cluster bootstrap (ingress, cert-manager, monitoring, then team apps) and disaster recovery. A new cluster becomes "install ArgoCD, apply root-app".

**Limitation:** a static list of files. To generate apps per cluster or per directory, use an ApplicationSet.

---

### ApplicationSet

An **ApplicationSet** is a template plus **generators** that produce many Applications automatically.

| Generator | Produces an Application for each... |
| --------- | ----------------------------------- |
| `list` | Item in a hard-coded list |
| `cluster` | Cluster registered in ArgoCD |
| `git` (directories) | Directory in a Git repo |
| `git` (files) | JSON/YAML config file in a repo |
| `matrix` / `merge` | Combination of two generators |
| `pullRequest` | Open PR (preview environments) |
| `scmProvider` | Repo in a GitHub/GitLab organisation |

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: web
  namespace: argocd
spec:
  generators:
    - list:
        elements:
          - cluster: dev
            url: https://dev.example.com
          - cluster: prod
            url: https://prod.example.com
  template:
    metadata:
      name: "web-{{cluster}}"
    spec:
      project: default
      source:
        repoURL: https://github.com/my-org/config.git
        path: "apps/web/overlays/{{cluster}}"
        targetRevision: main
      destination:
        server: "{{url}}"
        namespace: web
      syncPolicy:
        automated: { prune: true, selfHeal: true }
```

**DevOps angle:** "add a cluster, get all the platform apps automatically" (cluster generator) and "open a PR, get a preview environment" (pull request generator) are the two killer use cases.

**Gotcha:** an ApplicationSet owns its generated Applications. Edit the template, not the children. Set `preserveResourcesOnDeletion` carefully, because deleting the set deletes the apps.

---

### Sync Waves and Hooks

By default ArgoCD applies resources in a sensible kind-based order (Namespaces, CRDs, then other resources). For finer control use **sync waves** and **hooks**.

**Sync waves** (lower numbers first; ArgoCD waits for each wave to be healthy):

```yaml
metadata:
  annotations:
    argocd.argoproj.io/sync-wave: "-1"   # applied before wave 0
```

Typical order: namespace/CRDs (-2) → config and secrets (-1) → database (0) → application (1) → ingress (2).

**Hooks** run a resource (usually a Job) at a specific phase:

| Hook | Runs |
| ---- | ---- |
| `PreSync` | Before manifests are applied (DB migrations) |
| `Sync` | Together with the manifests |
| `PostSync` | After all resources are healthy (smoke tests, notifications) |
| `SyncFail` | When the sync fails (cleanup, alert) |
| `PostDelete` | After the app is deleted |

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  generateName: db-migrate-
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/hook-delete-policy: HookSucceeded
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: my-org/web:1.4.2
          command: ["./migrate", "up"]
```

**Gotcha:** use `generateName` (not `name`) and a delete policy, or the second sync fails because the Job already exists.

---

### Rollback and Progressive Delivery

**Rollback options:**

```bash
# 1. Preferred: revert in Git (keeps Git as the source of truth)
git revert <bad-commit> && git push

# 2. Emergency: roll back to a previous deployed revision
argocd app history web
argocd app rollback web <ID>
```

`argocd app rollback` only works when **auto-sync is disabled** (otherwise ArgoCD immediately syncs back to Git), and it leaves the app `OutOfSync` until Git is fixed.

**Progressive delivery with Argo Rollouts:** ArgoCD applies manifests, but a plain Deployment only does rolling updates. **Argo Rollouts** adds a `Rollout` resource with **canary** and **blue-green** strategies, traffic shifting (NGINX, Istio, ALB), and automated analysis against Prometheus metrics. ArgoCD understands Rollout health out of the box.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
spec:
  strategy:
    canary:
      steps:
        - setWeight: 10
        - pause: { duration: 5m }
        - setWeight: 50
        - pause: {}
```

---

### Secrets Management

**Never commit plain Kubernetes Secrets to Git.** Base64 is not encryption. Common patterns:

| Approach | How it works | Trade-off |
| -------- | ------------ | --------- |
| **Sealed Secrets** | Encrypt with a cluster public key; the controller decrypts into a Secret | Simple; secret tied to one cluster key |
| **External Secrets Operator** | `ExternalSecret` CRD pulls from AWS Secrets Manager, Vault, GCP SM | Secret values never in Git; needs the operator |
| **SOPS (+ KSOPS/helm-secrets)** | Encrypt files in Git with KMS/age; decrypt at render time | Needs a plugin in the repo server |
| **Vault + Agent/CSI** | Inject secrets at pod runtime | Strongest, but more moving parts |

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: db-creds
spec:
  refreshInterval: 1h
  secretStoreRef: { name: aws-sm, kind: ClusterSecretStore }
  target: { name: db-creds }
  data:
    - secretKey: password
      remoteRef: { key: prod/web/db, property: password }
```

**DevOps angle:** the interview-safe answer is External Secrets Operator (or Sealed Secrets for small setups). Avoid ArgoCD-side decryption plugins unless you have to, because they add secrets access to the repo server.

---

### RBAC and SSO

**SSO** is configured in `argocd-cm` (built-in Dex or direct OIDC):

```yaml
# argocd-cm
data:
  url: https://argocd.example.com
  oidc.config: |
    name: Okta
    issuer: https://example.okta.com
    clientID: <client-id>
    clientSecret: $oidc.okta.clientSecret
    requestedScopes: ["openid", "profile", "email", "groups"]
```

**RBAC** is a Casbin policy in `argocd-rbac-cm`:

```yaml
data:
  policy.default: role:readonly
  policy.csv: |
    p, role:deployer, applications, sync, */*, allow
    p, role:deployer, applications, get,  */*, allow
    g, my-org:platform-team, role:admin
    g, my-org:developers, role:deployer
  scopes: "[groups]"
```

Policy format: `p, <subject>, <resource>, <action>, <project>/<object>, allow|deny`. Resources include `applications`, `projects`, `clusters`, `repositories`, `logs`, and `exec`.

**Good habits:** map IdP groups to roles, set `policy.default` to read-only or empty, disable the local `admin` user, and restrict `exec` (shell into pods through the UI).

---

### Notifications and Image Updater

**Notifications** send alerts on events (sync succeeded or failed, health degraded) using triggers and templates.

```yaml
# Annotation on an Application
metadata:
  annotations:
    notifications.argoproj.io/subscribe.on-sync-failed.slack: deployments
    notifications.argoproj.io/subscribe.on-deployed.slack: deployments
```

Services include Slack, Microsoft Teams, email, webhooks, and GitHub commit statuses.

**Argo CD Image Updater** watches a container registry and updates the image tag for you, either by writing back to Git (recommended, keeps Git as the source of truth) or by annotating the Application.

```yaml
metadata:
  annotations:
    argocd-image-updater.argoproj.io/image-list: web=my-org/web
    argocd-image-updater.argoproj.io/web.update-strategy: semver
    argocd-image-updater.argoproj.io/write-back-method: git
```

**Alternative:** have CI commit the new tag to the config repo (see the next sections). It is more explicit and easier to audit than an updater controller.

---

### Multi-Cluster and High Availability

**Hub-and-spoke:** one central ArgoCD manages many clusters.

```
          ┌─────────────────┐
          │  ArgoCD (hub)   │
          └────┬───────┬────┘
               │       │
     ┌─────────▼─┐   ┌─▼─────────┐
     │ dev       │   │ prod      │   ... more clusters
     └───────────┘   └───────────┘
```

| Model | Pros | Cons |
| ----- | ---- | ---- |
| **Central hub** | One UI, one RBAC, simple | Single point of failure and a high-value target (holds credentials for all clusters) |
| **ArgoCD per cluster** | Blast radius contained, no cross-cluster creds | More installs to upgrade; no single pane of glass |
| **Hub per environment** | Balance of both (one for non-prod, one for prod) | Needs a clear promotion process |

**High availability:**

- Install the `ha/install.yaml` manifest or the Helm chart with HA values: multiple `argocd-server` and `repo-server` replicas, Redis HA (Sentinel).
- The application controller is sharded across clusters (`ARGOCD_CONTROLLER_REPLICAS`) to scale beyond a few thousand applications.
- Tune `timeout.reconciliation`, add Git **webhooks** for instant sync, and raise repo-server resources for big monorepos.

**Gotcha:** if the hub dies, running workloads keep running (ArgoCD is not in the data path), but you lose syncing and visibility until it returns.

---

### Repository Layout and CI/CD Integration

**Keep application source code and deployment config in separate repos.**

```
app-repo (source code)                 config-repo (manifests, GitOps repo)
  src/                                   apps/web/base/
  Dockerfile                             apps/web/overlays/dev/
  .github/workflows/ci.yaml              apps/web/overlays/prod/
```

**Why separate:** config changes (scaling, flags) should not trigger image builds, and image-tag commits should not pollute app history or cause CI loops. Access control is also simpler.

**The pipeline:**

```
1. Developer merges code to app-repo
2. CI: test → build image → push my-org/web:<git-sha>
3. CI: commit the new tag to config-repo   (kustomize edit set image / yq)
4. ArgoCD detects the commit → syncs the cluster
5. (optional) ArgoCD notification → Slack; PostSync smoke test
```

```yaml
# CI step (GitHub Actions): bump the image tag in the config repo
- run: |
    git clone https://x-access-token:${{ secrets.CONFIG_REPO_TOKEN }}@github.com/my-org/config.git
    cd config/apps/web/overlays/dev
    kustomize edit set image my-org/web=my-org/web:${{ github.sha }}
    git commit -am "web: deploy ${{ github.sha }}" && git push
```

**Environment promotion:** dev updates automatically; staging and prod change through a pull request (or a promotion job) that copies the tested tag. Avoid one branch per environment, because merges become messy. Use directories (`overlays/dev`, `overlays/prod`) instead.

---

### Best Practices

| Area | Practice |
| ---- | -------- |
| Git | Separate config repo; protect `main`; require PR review; use directories, not branches, for environments |
| Versions | Pin ArgoCD, chart, and image versions; never deploy `latest` or track `HEAD` in prod |
| Sync | Auto-sync with `prune` and `selfHeal` for non-prod; gated or manual sync for prod until trusted |
| Projects | One AppProject per team; restrict repos, destinations, and cluster-scoped resources |
| Access | SSO plus RBAC; disable the `admin` user; read-only default policy |
| Secrets | Never in Git in plain text; External Secrets, Sealed Secrets, or SOPS |
| Self-management | Manage ArgoCD itself with ArgoCD (App of Apps); keep its config (`argocd-cm`, RBAC) in Git |
| Scale | Webhooks for fast sync; `ApplyOutOfSyncOnly`; shard the controller; split huge monorepos |
| Safety | Add `ignoreDifferences` for controller-managed fields (HPA replicas); use sync windows for change freezes |
| Observability | Scrape ArgoCD Prometheus metrics; alert on `OutOfSync` and `Degraded` for too long; enable notifications |
| Recovery | Back up the `argocd` namespace config; with everything in Git, a new cluster can be rebuilt from the root app |

---

## Conclusion

ArgoCD turns Git into the control plane for Kubernetes. Instead of pipelines pushing changes into a cluster, an in-cluster controller continuously pulls the desired state, detects drift, and reconciles it, giving you audit trails, easy rollbacks, and a clear answer to "what is running in production?".

**The Complete ArgoCD Story:**

```
┌──────────────────────────────────────────────────────────────────┐
│  Developer                                                       │
│  git push → PR → merge                                           │
└─────────────────┬────────────────────────────────────────────────┘
                  │
                  ▼
        ┌─────────────────────┐        ┌──────────────────────┐
        │  CI Pipeline        │        │  Config Repo (Git)   │
        │  test, build, push  │──tag──▶│  manifests / Helm /  │
        │  image              │        │  Kustomize overlays  │
        └─────────────────────┘        └──────────┬───────────┘
                                                  │ poll / webhook
                                                  ▼
                                    ┌──────────────────────────┐
                                    │  ArgoCD (in cluster)     │
                                    ├──────────────────────────┤
                                    │  repo-server renders     │
                                    │  controller diffs        │
                                    │  sync, waves, hooks      │
                                    └────────────┬─────────────┘
                                                 │ apply
                       ┌─────────────────────────┼────────────────┐
                       ▼                         ▼                ▼
                  ┌─────────┐              ┌─────────┐      ┌─────────┐
                  │ dev     │              │ staging │      │ prod    │
                  └─────────┘              └─────────┘      └─────────┘
                       │                         │                │
                       └──── Synced / Healthy, drift self-healed ─┘
```

**Key takeaways so far:**

- GitOps means **Git is the source of truth** and an agent **pulls and reconciles**; cluster credentials never leave the cluster.
- ArgoCD is **CD only**. CI builds the image and commits the new tag to the config repo.
- The **Application** CRD links a Git path (source) to a cluster and namespace (destination).
- **Sync status** (Git vs live) and **health status** (is it working) are independent.
- **Auto-sync, prune, and selfHeal** give hands-off delivery; keep prod gated until it is trusted.
- **AppProjects** are the guardrails: allowed repos, destinations, and resource kinds per team.
- **Helm and Kustomize** are rendered by the repo server; ArgoCD applies the output, not `helm install`.
- **App of Apps** bootstraps clusters; **ApplicationSet** generates apps per cluster, directory, or pull request.
- **Sync waves and hooks** order deployments and run migrations (`PreSync`) and smoke tests (`PostSync`).
- **Roll back with `git revert`**; use **Argo Rollouts** for canary and blue-green.
- **Never commit plain Secrets**; use External Secrets, Sealed Secrets, or SOPS.
- **SSO + RBAC + disabled admin** is the production access baseline.
- **Separate app and config repos**, pin versions, and use directories (not branches) per environment.

---

## Common Interview Questions

**50 commonly asked ArgoCD interview questions**, every answer written from a **DevOps / Cloud Engineer interview perspective**: production scenarios, the follow-ups interviewers drill into, and the mistakes candidates make. Grouped as **10 Easy** (junior), **20 Medium** (mid-level), **20 Hard** (senior/SRE).

### Easy (1-10)

**1. What is ArgoCD and what problem does it solve?**
A declarative GitOps continuous delivery tool for Kubernetes. It compares the manifests in Git with the live cluster and syncs them, so deployments are repeatable, auditable, and drift is visible.
**DevOps angle:** Say what changes in practice: no `kubectl apply` from laptops or CI, every change reviewed in Git. Follow-up: *"How is it different from Jenkins?"* Jenkins pushes and forgets; ArgoCD pulls and keeps reconciling.

**2. What is GitOps?**
An operating model where Git holds the desired state of the system, and an automated agent makes the real system match it. Four principles: declarative, versioned, pulled automatically, continuously reconciled.
**Follow-up:** *"What do you gain?"* Audit trail, rollback by `git revert`, easy disaster recovery, no cluster credentials in CI.

**3. What is the difference between push-based and pull-based deployment?**
Push: the CI system runs `kubectl apply` or `helm upgrade` using cluster credentials. Pull: an agent inside the cluster fetches desired state from Git and applies it.
**Gotcha:** pull is not automatically "more secure" in every respect (the agent still has broad cluster rights), but credentials do not live in an external CI system.

**4. What are the main components of ArgoCD?**
`argocd-server` (API/UI), `repo-server` (renders manifests), `application-controller` (diff and sync), Redis (cache), Dex (SSO), plus the ApplicationSet and Notifications controllers.
**Follow-up:** *"Which one scales first?"* The repo server on large repos or heavy Helm charts.

**5. What is an Application in ArgoCD?**
A custom resource (`kind: Application`) that maps a source (repo, revision, path) to a destination (cluster, namespace) and defines the sync policy.
**Mistake:** forgetting that the Application lives in the `argocd` namespace, while the workloads it deploys live in the destination namespace.

**6. What do Synced, OutOfSync, Healthy, and Degraded mean?**
Sync status compares live vs Git. Health status reports whether resources work. An app can be `Synced` yet `Degraded` (crash-looping pods).
**DevOps angle:** alert on both. `Synced` alone does not mean "working".

**7. How do you install ArgoCD?**
Apply the official `install.yaml` into an `argocd` namespace, or use the `argo/argo-cd` Helm chart. Get the initial password from the `argocd-initial-admin-secret` and log in via the UI or `argocd login`.
**Best practice:** pin the version and use the HA manifest in production.

**8. What is a sync, and what does automated sync do?**
A sync applies the Git state to the cluster. Automated sync does it automatically whenever Git changes; otherwise a human or pipeline triggers it.
**Follow-up:** *"What are `prune` and `selfHeal`?"* Prune deletes resources removed from Git; selfHeal reverts manual cluster changes.

**9. Which config formats does ArgoCD support?**
Plain YAML/JSON manifests, Helm, Kustomize, Jsonnet, and custom config management plugins.
**Gotcha:** for Helm, ArgoCD runs `helm template` and applies the result, so `helm ls` shows nothing.

**10. How do you roll back a bad deployment?**
Best: `git revert` the commit and let ArgoCD sync. Emergency: `argocd app rollback <app> <id>`, which requires auto-sync to be off.
**Mistake:** rolling back in the UI while auto-sync is on. ArgoCD just syncs forward to Git again.

### Medium (11-30)

**11. Explain the ArgoCD reconciliation loop.**
The repo server renders the desired manifests from Git. The application controller diffs them against the live state (read from the Kubernetes API), sets the sync status, and if auto-sync is on, applies the changes. It repeats about every 3 minutes, or immediately on a webhook.
**Follow-up:** *"How do you make it faster?"* Configure Git webhooks and tune `timeout.reconciliation`.

**12. What is an AppProject and why use it?**
A logical grouping with guardrails: allowed source repos, destination clusters and namespaces, permitted resource kinds, and project-scoped roles.
**DevOps angle:** one project per team stops a team deploying to another team's namespace or creating a ClusterRole.

**13. What is the App of Apps pattern?**
A root Application whose source directory contains other Application manifests. Syncing the root creates all child apps.
**Use case:** bootstrap a new cluster (ingress, cert-manager, monitoring) with a single `kubectl apply`.
**Limitation:** static list. Use ApplicationSet when apps must be generated.

**14. What is an ApplicationSet and which generators do you know?**
A controller that templates many Applications from generators: `list`, `cluster`, `git` (directories/files), `matrix`, `merge`, `pullRequest`, `scmProvider`.
**Example:** cluster generator deploys the monitoring stack to every registered cluster automatically.

**15. App of Apps vs ApplicationSet. When do you pick each?**
App of Apps: a hand-curated, explicit list, simple to reason about. ApplicationSet: dynamic, driven by clusters, directories, or PRs.
**Opinion:** ApplicationSet for "same app on many targets", App of Apps for a heterogeneous platform bootstrap. Many teams combine both.

**16. How do sync waves work?**
Resources carry an `argocd.argoproj.io/sync-wave` annotation (default 0). ArgoCD applies waves in ascending order and waits for each wave to be healthy before starting the next.
**Example:** wave -1 for ConfigMaps/Secrets, 0 for the database, 1 for the app.

**17. What are resource hooks?**
Jobs (or other resources) annotated with `argocd.argoproj.io/hook` that run at `PreSync`, `Sync`, `PostSync`, `SyncFail`, or `PostDelete`.
**Gotcha:** use `generateName` and a `hook-delete-policy`, or the next sync fails because the Job already exists.

**18. How do you run database migrations with ArgoCD?**
A `PreSync` hook Job that runs the migration before the new Deployment rolls out.
**Follow-up:** *"What about backward compatibility?"* Migrations must be compatible with the old version too, because old pods still serve traffic during the rollout.

**19. How do you handle secrets in a GitOps workflow?**
Never commit plain Secrets. Use Sealed Secrets (encrypted in Git), External Secrets Operator (pulls from AWS SM/Vault), or SOPS. ArgoCD syncs the encrypted or reference object, and the in-cluster controller produces the real Secret.
**Opinion:** External Secrets Operator keeps values out of Git entirely and supports rotation.

**20. How does ArgoCD work with Helm?**
It renders the chart with `helm template` using the given values, then applies the output. It tracks resources itself, not as a Helm release. You can pass `valueFiles`, `parameters`, and `releaseName`.
**Gotcha:** `helm rollback` and `helm ls` do not apply. Chart version drift is controlled by `targetRevision`.

**21. How do you structure repositories for GitOps?**
A separate config repo from application code; directories per environment (`overlays/dev`, `overlays/prod`) rather than branches; shared `base` for common config.
**Why:** config changes do not trigger builds, and image-tag commits do not pollute app history.

**22. How does the CI pipeline hand off to ArgoCD?**
CI builds and pushes the image, then commits the new tag to the config repo (`kustomize edit set image` or `yq`). ArgoCD sees the commit and deploys.
**Alternative:** Argo CD Image Updater with Git write-back. Explicit CI commits are easier to audit.

**23. What does `ignoreDifferences` do and when do you need it?**
It tells ArgoCD to ignore specific fields when diffing, such as `/spec/replicas` managed by an HPA, or fields injected by webhooks or controllers.
**Mistake:** leaving it out, and the app flaps `OutOfSync` or selfHeal fights the HPA.

**24. What are `prune` and `selfHeal`, and what are the risks?**
Prune deletes cluster resources no longer in Git. SelfHeal reverts manual drift.
**Risk:** an accidental file deletion in Git deletes production resources, and selfHeal blocks emergency `kubectl` hotfixes. Protect critical resources with `argocd.argoproj.io/sync-options: Prune=false`.

**25. How do you configure SSO and RBAC?**
SSO in `argocd-cm` through Dex or direct OIDC; RBAC in `argocd-rbac-cm` using Casbin policies (`p, subject, resource, action, project/object, allow`) and group mappings (`g, group, role:xxx`).
**Best practice:** map IdP groups to roles, `policy.default: role:readonly`, disable the `admin` user.

**26. How do you add an external cluster?**
`argocd cluster add <context>` creates a ServiceAccount and ClusterRoleBinding in the target and stores its token in a Secret in `argocd`. Declaratively, create a Secret labelled `argocd.argoproj.io/secret-type: cluster`.
**Security note:** the hub now holds credentials for every cluster, so lock it down. Prefer scoped roles over cluster-admin where possible.

**27. How do you deal with an app stuck `OutOfSync` that keeps coming back?**
Run `argocd app diff` to see the field. Usual causes: a controller or webhook mutating the resource (HPA, injected sidecars, defaulted fields), or CRD defaulting. Fix with `ignoreDifferences`, `ServerSideApply=true`, or by putting the defaulted values in Git.
**Follow-up:** *"How do you debug it?"* `argocd app diff`, then the UI "Diff" tab, then `kubectl get -o yaml` on the resource.

**28. How do you set up notifications?**
Install the notifications controller, configure services (Slack, email, webhook) and triggers/templates in `argocd-notifications-cm`, then subscribe Applications through annotations such as `notifications.argoproj.io/subscribe.on-sync-failed.slack`.
**DevOps angle:** alert on sync failures and prolonged `Degraded`, not on every sync.

**29. What are sync windows?**
Time-based rules on a project that allow or deny syncs (for example, deny prod syncs on Friday evenings or during a change freeze).
**Gotcha:** they block automated and manual syncs (manual can be overridden if allowed), so make sure on-call knows how to bypass them in an incident.

**30. How do you monitor ArgoCD itself?**
Each component exposes Prometheus metrics (`argocd_app_info`, sync status, reconciliation duration, Git request counts). Alert on apps `OutOfSync` or `Degraded` too long, controller queue depth, and repo-server errors, and dashboard them in Grafana.
**Follow-up:** *"What if ArgoCD is down?"* Workloads keep running; you only lose syncing and visibility.

### Hard (31-50)

**31. How would you design ArgoCD for 50 clusters across multiple regions?**
Options: one central hub, a hub per environment or region, or an ArgoCD per cluster. For many clusters, use a few regional hubs, ApplicationSet cluster generators for the platform stack, a sharded application controller, and strong RBAC.
**Trade-offs:** central hub is simple but a single point of failure and a credential honeypot; per-cluster is the most isolated but heavy to operate.
**Follow-up:** *"What about network reachability?"* Private clusters need a hub that can reach their API servers, or a pull agent model.

**32. How do you scale the application controller?**
Shard it: set `ARGOCD_CONTROLLER_REPLICAS` and distribute clusters across replicas. Raise `--status-processors` and `--operation-processors`, enable `ApplyOutOfSyncOnly`, and reduce reconciliation frequency with webhooks.
**Gotcha:** sharding is per cluster, so one enormous cluster still lands on a single shard.

**33. The repo server is slow or OOM-killed on a monorepo. What do you do?**
Scale and resource the repo-server, enable manifest-generate paths annotations (`argocd.argoproj.io/manifest-generate-paths`) so only apps whose paths changed re-render, use shallow clones, cache Helm dependencies, and split very large repos.
**Opinion:** a giant monorepo of config is usually a layout problem before it is a scaling problem.

**34. How do you promote a release from dev to staging to prod with GitOps?**
Dev auto-updates from CI. Promotion is a Git change: a PR (or promotion bot) copies the tested image tag or chart version into the next environment's overlay, gated by review and automated checks. ArgoCD syncs on merge.
**Mistake:** one branch per environment, which creates painful merges and drift. Use directories.
**Follow-up:** *"How do you verify before promoting?"* PostSync smoke tests and Argo Rollouts analysis.

**35. How do you implement canary or blue-green releases?**
ArgoCD does not do progressive delivery itself. Use Argo Rollouts: a `Rollout` resource with canary or blue-green strategy, traffic routing (NGINX, Istio, ALB), and `AnalysisTemplate` metrics checks that auto-abort and roll back. ArgoCD manages the Rollout manifests and displays their health.
**Follow-up:** *"What happens on abort?"* The Rollout reverts to stable but Git still holds the new version, so the app shows `Degraded`/`OutOfSync` until Git is fixed.

**36. What are the options for managing secrets and which would you choose?**
Sealed Secrets, External Secrets Operator, SOPS, Vault injector/CSI. Choose External Secrets Operator with a cloud secret manager for most teams (no secret values in Git, rotation, audit), Sealed Secrets for small setups, and avoid decryption plugins inside the repo server if possible.
**Gotcha:** with Sealed Secrets, losing the controller key means losing every secret. Back it up. With ESO, ArgoCD must ignore the generated Secret's data diff.

**37. How do you manage ArgoCD itself with GitOps?**
Bootstrap with a one-time install, then create an Application that points at the ArgoCD manifests or Helm chart in Git (usually part of the root App of Apps). Config (`argocd-cm`, RBAC, repos, projects) lives in Git too.
**Risk:** a bad self-update can break the tool that would fix it. Pin versions, test upgrades in a non-prod instance first, and keep a manual recovery path.

**38. Walk me through upgrading ArgoCD safely.**
Read release notes for breaking changes (CRDs, config keys, deprecated APIs), back up the `argocd` namespace config, upgrade a non-prod instance first, apply CRDs (large ones need server-side apply), upgrade one minor version at a time, and verify Applications reconcile without surprise diffs.
**Gotcha:** Applications can suddenly show `OutOfSync` after an upgrade because default diffing or normalisation changed.

**39. Explain server-side apply in ArgoCD and why you would use it.**
`ServerSideApply=true` lets the API server merge fields and track ownership instead of using a client-side last-applied annotation. It fixes the "annotation too long" error on big CRDs, and it avoids conflicts with other controllers that own fields.
**Follow-up:** *"What is the 262144-byte error?"* The `last-applied-configuration` annotation exceeds the limit, so use `Replace=true` or server-side apply.

**40. How do you control which fields ArgoCD diffs, and what about `managedFieldsManagers`?**
Use `ignoreDifferences` (jsonPointers, jqPathExpressions, managedFieldsManagers) at the app or system level (`resource.customizations.ignoreDifferences` in `argocd-cm`) and add `RespectIgnoreDifferences=true` in sync options so the ignored fields are also preserved during sync.
**Mistake:** ignoring fields in diff but not in sync, and a later sync overwrites the live value anyway.

**41. A sync fails with a CRD or ordering error ("no matches for kind"). How do you fix it?**
The custom resource was applied before its CRD existed. Use sync waves (CRD in an earlier wave), `SkipDryRunOnMissingResource=true` on the CR, or split CRDs into their own Application deployed first.
**Gotcha:** it is common with operators (cert-manager, Prometheus operator). The dry-run validation fails before the CRD is created.

**42. How do you handle an emergency hotfix directly on the cluster?**
Prefer committing the fix to Git. If you must `kubectl edit`, pause auto-sync (or disable `selfHeal`) for that app, apply the change, then backport it to Git and re-enable sync.
**Opinion:** in a mature GitOps setup the fast path is a fast PR with a small review. Document a break-glass procedure for real outages.

**43. How do you prevent one team from affecting another in a shared ArgoCD?**
AppProjects restricting repos, destinations, and resource kinds; RBAC with group mapping; namespaced `resourceQuota`; no cluster-scoped resources for tenants; and `AppProject` sourceNamespaces to control where Applications may live.
**Follow-up:** *"What about the `default` project?"* Lock it down or remove permissions, because it allows any repo and any destination.

**44. How do you detect and handle drift that is not in Git (orphaned resources)?**
Enable `orphanedResources` monitoring on the AppProject (with `warn: true`) to surface resources in the namespace that no Application owns. Combine with `prune` and RBAC restrictions so people cannot create resources outside Git.
**Gotcha:** orphan detection works per namespace, so shared namespaces produce noise; use ignore rules.

**45. How do you deploy to a private cluster with no inbound access?**
Run ArgoCD (or an agent) inside or adjacent to the private network: an ArgoCD per cluster, or a hub with private connectivity (VPC peering, VPN, PrivateLink). The agent-based model (such as Argo CD Agent, or Flux-style per-cluster controllers) has the cluster pull from the hub.
**Security angle:** avoid exposing the Kubernetes API publicly just to make the hub work.

**46. Your Git provider is down. What is the impact and how do you prepare?**
Running workloads continue unaffected. ArgoCD serves from its cache but cannot fetch new commits, so no new deploys or reconciliation with fresh state. Prepare with a mirror or secondary remote, repo-server cache, and a documented break-glass path.
**Follow-up:** *"Autoscaling during the outage?"* HPA still works, since it is not driven by ArgoCD, but make sure `ignoreDifferences` covers replicas so selfHeal does not fight it later.

**47. How do you test changes to the config repo before they hit production?**
Lint and validate in CI: `kustomize build`, `helm template`, `kubeconform` or `kubeval` against CRD schemas, `argocd app diff --local` or `argocd app manifests`, policy checks with OPA/Conftest or Kyverno CLI, and a PR preview environment through the `pullRequest` ApplicationSet generator.
**Best practice:** staging syncs first, then promote to prod only after smoke tests pass.

**48. How do you enforce policy and compliance in a GitOps pipeline?**
Shift left in CI (Conftest, Kyverno CLI) and enforce at admission in the cluster (Kyverno, OPA Gatekeeper). ArgoCD reports sync failures when the admission controller rejects a resource.
**Gotcha:** admission webhooks that are down can block all syncs. Set `failurePolicy` thoughtfully and exclude the `argocd` namespace.

**49. Compare ArgoCD with Flux. When would you pick each?**
Both are CNCF GitOps tools with a pull model. ArgoCD has a rich UI, strong multi-tenant RBAC and projects, and ApplicationSets. Flux is a set of lightweight controllers (GitRepository, Kustomization, HelmRelease), more composable and Kubernetes-native, with image automation built in, but with less UI.
**Pick:** ArgoCD for UI-centric, multi-team platforms; Flux for lean, controller-only, platform-engineer-driven setups. Both are fine, so be ready to justify with your team's needs.

**50. A production sync just broke a service. Walk me through your response and prevention.**
Stop the bleeding: pause auto-sync, `git revert` the commit (or `argocd app rollback` if truly urgent), verify health in the UI and with `kubectl`. Then find the cause using `argocd app history`, the diff, and pod logs. Run a blameless post-mortem.
**Prevent:** PR review and CI validation of manifests, staged promotion with dev/staging first, PreSync/PostSync checks, Argo Rollouts canary with automated analysis, sync windows for freezes, `Prune=false` on critical resources, and alerts on `Degraded` after sync.

---

## References

- [Argo CD Tutorial for Beginners (YouTube)](https://www.youtube.com/watch?v=MeU5_k9ssrs)
- [Argo CD Documentation](https://argo-cd.readthedocs.io/)
- [Argo CD GitHub Repository](https://github.com/argoproj/argo-cd)
- [Argo CD Example Apps](https://github.com/argoproj/argocd-example-apps)
- [Argo Rollouts Documentation](https://argo-rollouts.readthedocs.io/)
- [OpenGitOps Principles](https://opengitops.dev/)
- [BongoDev](https://www.bongodev.com/)
- [BongoDev on GitHub](https://github.com/bongodev)

---

<p align="center">
  <sub>Part of the <a href="../README.md"><b>DevOps Preparation</b></a> repository — maintained by <b>Tahshin Sharon</b></sub>
</p>

<p align="center">
  <a href="https://tahshinsharon.github.io/"><b>Visit My Portfolio</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/TahshinSharon"><b>GitHub</b></a>
</p>
