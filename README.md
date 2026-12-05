<h1 align="center">Ultimate DevOps Resources</h1>

<p align="center">
  A personal knowledge base of notes, commands, and concepts<br>
  compiled while preparing for DevOps interviews and day-to-day work.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform">
  <img src="https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white" alt="Ansible">
  <img src="https://img.shields.io/badge/Argo%20CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white" alt="ArgoCD">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Actively%20Updated-brightgreen?style=flat-square" alt="Status">
  <img src="https://img.shields.io/badge/Topics-9-blue?style=flat-square" alt="Topics">
  <img src="https://img.shields.io/badge/Made%20For-DevOps%20Prep-orange?style=flat-square" alt="Made For">
</p>

---

## Table of Contents

- [About](#about)
- [Roadmap](#roadmap)
- [Topic Details](#topic-details)
- [How to Use This Repo](#how-to-use-this-repo)
- [Repository Structure](#repository-structure)
- [Conventions](#conventions)
- [Contributing](#contributing)
- [References](#references)

---

## About

A **DevOps learning journal**: focused notes on the tools and concepts that show up most in real DevOps work and interviews. Each topic is one self-contained `README.md` with a short concept intro, a **One Shot Revision** table for fast recall, and deep dives with syntax, options, examples, and gotchas.

**Why this exists:**

- Force myself to **explain** what I learn, the best way to retain it.
- Keep one searchable reference instead of scattered scratch notes.
- Share the structure with anyone else preparing for DevOps roles.

---

## Roadmap

Topics are numbered in the recommended reading order.

| #   | Topic                                        | Focus                                                       |
| --- | -------------------------------------------- | ----------------------------------------------------------- |
| 1   | [Git & GitHub](./1.%20Git-Github/README.md)           | Version control, branching, PR workflow, `gh` CLI, Actions  |
| 2   | [Linux](./2.%20Linux/README.md)                       | Shell, text processing, users, permissions, packages        |
| 3   | [Networking](./3.%20Networking/README.md)             | OSI/TCP-IP, subnetting, routing, DNS, firewalls, tcpdump    |
| 4   | [Cloud Engineering](./4.%20Cloud-Engineering/README.md) | AWS core services: IAM, S3, EC2, Lambda, ELB, RDS, CloudWatch |
| 5   | [Docker](./5.%20Docker/README.md)                     | Containers, images, networking, Compose                     |
| 6   | [Kubernetes](./6.%20Kubernetes/README.md)             | Cluster architecture, workloads, Services, Ingress          |
| 7   | [Terraform](./7.%20Terraform/README.md)               | Infrastructure as Code: state, modules, workspaces          |
| 8   | [Ansible](./8.%20Ansible/README.md)                   | Configuration management: inventory, playbooks, roles, Vault |
| 9   | [ArgoCD](./9.%20ArgoCD/README.md)                     | GitOps delivery to Kubernetes                               |

---

## Topic Details

<details>
<summary><b>1. Git & GitHub</b></summary>

- **Git Basics:** `init`, `clone`, `config`, `status`
- **Working with Changes:** `add`, `commit`, `diff`, `log`, `.gitignore`
- **Branching & Merging:** `branch`, `switch`, `merge`, `rebase`, `cherry-pick`
- **Remote Repositories:** `remote`, `fetch`, `pull`, `push`, SSH vs HTTPS
- **Undoing Changes:** `restore`, `reset`, `revert`, `clean`, `reflog`
- **Stashing & Tagging:** `stash`, `tag`
- **Advanced Git:** `bisect`, `blame`, `submodule`, `worktree`, hooks
- **GitHub & Collaboration:** SSH keys, PR workflow, `gh` CLI, GitHub Actions, CI/CD concepts

</details>

<details>
<summary><b>2. Linux</b></summary>

- **Basic Commands:** `pwd`, `cd`, `ls`, `cp`, `mv`, `rm`, `find`, `man`
- **Text Formatting:** pipes, redirection, `cut`, `sort`, `uniq`, `grep`, `wc`
- **Advanced Text Formatting:** regular expressions, `vim`
- **User Management:** `/etc/passwd`, `/etc/shadow`, `useradd`, `usermod`, `sudo`
- **Permissions:** `rwx` bits, user/group/other, symbolic vs octal notation
- **Packages:** `.rpm`/`.deb`/Snap/Flatpak, `yum`/`apt`, `tar`/`gzip`, compiling from source, building NGINX from source

</details>

<details>
<summary><b>3. Networking</b></summary>

- **Network Sharing:** `rsync`, simple HTTP server, NFS, Samba
- **Fundamentals:** OSI/TCP-IP models, per-layer deep dives, IP addressing, DHCP, ports, ARP
- **Subnetting:** subnet math, CIDR, VLSM, NAT (SNAT/DNAT/PAT/CGNAT), IPv6
- **Routing:** longest-prefix match, static vs dynamic, RIP/OSPF/EIGRP/BGP, `ip route`, policy routing
- **Configuration:** `ip`, `ifconfig`, `hostname`, `/etc/hosts`, `nmcli`
- **Diagnostics:** `ping`, `traceroute`, `netstat`, `mtr`, `telnet`, `nc`
- **DNS:** resolvers, record types, recursive vs iterative resolution, `dig`, `nslookup`, `host`
- **Sockets & Ports:** `ss`, `lsof`
- **HTTP & Transfer:** `curl`, `wget`
- **Remote Access:** `ssh`, `scp`, `rsync`, SSH keys and config
- **Firewall & Security:** `iptables`, `nftables`, `ufw`, `firewalld`
- **Packet Analysis:** `tcpdump`, `wireshark`/`tshark`, `nmap`

</details>

<details>
<summary><b>4. Cloud Engineering</b></summary>

- **Foundations:** cloud service and deployment models, Shared Responsibility Model, AWS global infrastructure, Free Tier, pricing models
- **Access:** Console, AWS CLI v2, SDKs, CloudShell, REST APIs, IaC
- **Identity:** IAM users, groups, roles, policies, policy evaluation
- **Storage:** S3 buckets, storage classes, security, lifecycle policies
- **Compute:** EC2, AMIs, security groups, EBS, key pairs; Lambda functions, concurrency, versions, aliases
- **Scaling & Traffic:** ELB (ALB/NLB/GWLB), target groups, health checks, Auto Scaling Groups and policies
- **Databases:** RDS engines, backups, Multi-AZ, read replicas, Aurora
- **Observability:** CloudWatch logs, metrics, alarms, dashboards, Log Insights

</details>

<details>
<summary><b>5. Docker</b></summary>

- **Fundamentals:** containers vs VMs, client/daemon/registry architecture
- **Container Basics:** `run`, `ps`, `stop`, `exec`, `rm`, `ENTRYPOINT`
- **Image Basics:** Dockerfile, `build`, tag, push, pull, layers and caching
- **Containerizing a JavaScript App:** dev Dockerfile, bind mounts, multi-stage builds, `.dockerignore`
- **Networking:** `bridge`, `host`, `none`, `overlay`, container DNS
- **Multi-Container App:** PostgreSQL with named volumes, user-defined networks, migrations
- **Docker Compose:** `compose.yaml`, `up`, `down`, `logs`, full-stack dev setup

</details>

<details>
<summary><b>6. Kubernetes</b></summary>

- **Fundamentals:** K8s vs Docker, control plane (API Server, etcd, Scheduler, Controller Manager), worker components (kubelet, kube-proxy, runtime)
- **Basics:** clusters with kubeadm and kind, deploying with `kubectl`, inspecting pods and nodes, Services (ClusterIP, NodePort, LoadBalancer), Ingress

</details>

<details>
<summary><b>7. Terraform</b></summary>

- **Fundamentals:** Terraform vs CloudFormation/Ansible/Pulumi, workflow, HCL basics
- **Basics:** CLI workflow, providers, resources, variables, outputs, state and S3 backend
- **Intermediate:** data sources, locals, `count`/`for_each`/`lifecycle`, dynamic blocks, modules, workspaces, provisioners, CI/CD
- **Interview Questions:** 50 questions (10 Easy, 20 Medium, 20 Hard)

</details>

<details>
<summary><b>8. Ansible</b></summary>

- **Fundamentals:** Ansible vs Puppet/Chef/SaltStack, agentless architecture, YAML basics
- **Basics:** inventory, ad-hoc commands, playbooks, variables and facts, handlers, roles, `ansible-galaxy`, Vault

</details>

<details>
<summary><b>9. ArgoCD</b></summary>

- **Fundamentals:** GitOps principles, ArgoCD vs Flux/Jenkins/Spinnaker, architecture
- **Basics:** installation, UI and CLI, Applications, sync and health, repositories, clusters, AppProjects
- **Intermediate:** Helm/Kustomize, App of Apps, ApplicationSet, sync waves and hooks, Argo Rollouts, secrets, RBAC/SSO, notifications, multi-cluster, HA
- **Interview Questions:** 50 questions (10 Easy, 20 Medium, 20 Hard)

</details>

---

## How to Use This Repo

Each topic README supports two reading modes:

1. **Quick revision (5-10 min):** read the **One Shot Revision** table at the top of each subsection for a one-line summary of every command.
2. **Deep dive:** click any entry in that table to jump to its full write-up.

Each command entry follows the same layout:

| Block              | What it gives you                                      |
| ------------------ | ------------------------------------------------------ |
| **Description**    | What the command does and when to use it               |
| **Syntax**         | General form, including common flags                   |
| **Common Options** | The flags you actually use in practice                 |
| **Examples**       | Runnable snippets, each with a comment                 |
| **Notes**          | Edge cases, related commands, gotchas                  |

**Suggested flow:** skim a topic's Table of Contents, read its One Shot Revision, drill into what you don't know cold, then re-skim before an interview.

---

## Repository Structure

```
Ultimate-DevOps-Resources/
├── README.md
├── 1. Git-Github/README.md
├── 2. Linux/README.md
├── 3. Networking/README.md
├── 4. Cloud-Engineering/README.md
├── 5. Docker/README.md
├── 6. Kubernetes/README.md
├── 7. Terraform/README.md
├── 8. Ansible/README.md
└── 9. ArgoCD/README.md
```

One folder per topic, one self-contained `README.md` per folder. The numeric prefix is the reading order.

---

## Conventions

- **Markdown only:** plain text that diffs cleanly in Git.
- **GitHub-flavored Markdown:** tables, fenced code blocks, anchor links.
- **Bold** for emphasis, _italics_ for terms being defined, `inline code` for commands and paths.
- **Imperative, present tense:** "Print the working directory", not "This will print...".
- **Runnable examples:** every snippet is safe to copy into a terminal.
- **Gotchas in Notes:** anything destructive or easy to forget goes under **Notes**.
- **Commit messages:** `Type: Subject`, e.g. `Chore: Complete User Management section`.

---

## Contributing

Primarily a personal learning repo, but you are welcome to:

- Fork it and adapt the structure for your own prep.
- Open an issue for a factual mistake or broken link.
- Open a pull request for a new section, keeping the same structure (One Shot Revision plus per-command entries).

---

## References

- [BongoDev](https://www.bongodev.com/)
- [BongoDev on GitHub](https://github.com/bongodev)
- [Linux Journey on LabEx](https://labex.io/linuxjourney)
- [Pro Git book (free)](https://git-scm.com/book/en/v2)
- [GitHub Docs](https://docs.github.com/)
- [tldr pages](https://tldr.sh/)

---

<p align="center">
  <sub>Built and maintained by <b>Tahshin Sharon</b></sub><br>
  <a href="https://tahshinsharon.github.io/"><b>Portfolio</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/TahshinSharon"><b>GitHub</b></a>
</p>

<p align="center">
  <sub>If this helped you, consider giving the repo a star.</sub>
</p>
