<h1 align="center">Ansible Learning Notes</h1>

<p align="center">
  A personal collection of Ansible commands, concepts,<br>
  and notes gathered while learning Configuration Management and Automation.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white" alt="Ansible">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/DevOps-EE0000?style=for-the-badge&logo=ansible&logoColor=white" alt="DevOps">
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
  <a href="../9. ArgoCD/README.md"><b>ArgoCD Notes</b></a>
</p>

---

## Table of Contents

- [Introduction](#introduction)
- [Ansible Commands](#ansible-commands)
- [Ansible Fundamentals](#ansible-fundamentals)
  - [One Shot Revision](#one-shot-revision)
  - [What is Ansible?](#what-is-ansible)
  - [Ansible vs Other Config Management Tools](#ansible-vs-other-config-management-tools)
  - [How Ansible Works](#how-ansible-works)
  - [YAML Basics](#yaml-basics)
- [Ansible Basics](#ansible-basics)
  - [One Shot Revision](#one-shot-revision-1)
  - [Install Ansible](#install-ansible)
  - [Inventory](#inventory)
  - [Ad-hoc Commands](#ad-hoc-commands)
  - [Playbooks](#playbooks)
  - [Variables and Facts](#variables-and-facts)
  - [Handlers](#handlers)
  - [Roles](#roles)
  - [Ansible Vault](#ansible-vault)
- [Ansible Intermediate](#ansible-intermediate)
  - [One Shot Revision](#one-shot-revision-2)
  - [Templates and Jinja2](#templates-and-jinja2)
  - [Loops, Conditionals and Filters](#loops-conditionals-and-filters)
  - [Error Handling and Blocks](#error-handling-and-blocks)
  - [Variable Precedence](#variable-precedence)
  - [Collections](#collections)
  - [Dynamic Inventory](#dynamic-inventory)
  - [Execution Strategy and Performance](#execution-strategy-and-performance)
  - [Testing with ansible-lint and Molecule](#testing-with-ansible-lint-and-molecule)
  - [Ansible in CI/CD](#ansible-in-cicd)
  - [Ansible Tower and AWX](#ansible-tower-and-awx)
  - [Best Practices](#best-practices)
- [Conclusion](#conclusion)
- [Common Interview Questions](#common-interview-questions)
- [References](#references)

---

## Introduction

Brief notes about Ansible — the open-source automation tool by Red Hat that lets you configure systems, deploy applications, and orchestrate multi-step workflows without installing agents on managed nodes.

- **Focus:** Writing inventories, ad-hoc commands, and playbooks to automate infrastructure tasks.
- **Scope:** Inventory → Playbooks → Variables → Handlers → Roles → Vault → Templates → Dynamic Inventory → Molecule → CI/CD → AWX.
- **Goal:** Build strong Ansible fundamentals for DevOps interview prep and day-to-day configuration management workflows.

**Learn from the official source:**

→ [Ansible Documentation](https://docs.ansible.com/)

---

## Ansible Commands

Ansible ships several CLI tools — each serves a specific purpose in the automation workflow.

| Command | Purpose |
| ------- | ------- |
| `ansible` | Run ad-hoc commands against managed hosts |
| `ansible-playbook` | Execute a playbook |
| `ansible-inventory` | Display or graph the inventory |
| `ansible-vault` | Encrypt and decrypt sensitive data |
| `ansible-galaxy` | Download and install roles/collections from Galaxy |
| `ansible-doc` | Show module documentation in the terminal |
| `ansible-config` | View and validate Ansible configuration |
| `ansible-lint` | Lint playbooks for best-practice violations |

For the full list of commands and options, see the **[Ansible CLI Reference →](https://docs.ansible.com/ansible/latest/command_guide/index.html)**

---

## Ansible Fundamentals

Before writing a single playbook, it helps to build a clear mental picture of what Ansible is, why it exists, and how its agentless architecture differs from every other config-management tool. This section is the "story" behind every command in the rest of the notes.

### One Shot Revision

| Topic | Short Description |
| ----- | ----------------- |
| [What is Ansible?](#what-is-ansible) | Open-source automation tool for config mgmt, app deployment, and orchestration |
| [Ansible vs Other Tools](#ansible-vs-other-config-management-tools) | Ansible is agentless and push-based; Puppet/Chef require agents |
| [How Ansible Works](#how-ansible-works) | Control node → SSH → managed nodes; no daemon, no agent |
| [YAML Basics](#yaml-basics) | Playbooks are YAML — key-value pairs, lists, dicts, and indentation rules |

### What is Ansible?

**In one sentence:** Ansible is an open-source IT automation tool that uses SSH and YAML playbooks to configure systems, deploy applications, and orchestrate complex workflows — without installing any agent on the managed machines.

Without a config management tool, managing dozens (or hundreds) of servers means logging into each one individually, running commands by hand, and hoping nothing drifts over time. Ansible solves this by describing the **desired state** of your systems in human-readable YAML playbooks and pushing those changes over SSH.

**Problem → Solution Flow:**

```
Without Ansible:
  50 servers → SSH to each one → run commands manually → configuration drift
  New server → repeat all setup steps → easy to miss steps → inconsistent state
  Secret rotation → update each server by hand → forgotten servers → security risk

With Ansible:
  50 servers → one playbook → ansible-playbook site.yml → identical state everywhere
         ↓
  New server → add to inventory → run playbook → fully configured in minutes
         ↓
  Secret rotation → update vault → run playbook → all servers updated atomically
         ↓
  Audit trail → playbook in Git → every change reviewed, versioned, repeatable
```

**Why it matters for DevOps:**

- **Agentless** — managed nodes only need Python and SSH. No daemons, no ports to open, no agent upgrades to manage.
- **Declarative & procedural** — playbooks read top-to-bottom but modules are idempotent: running a playbook twice leaves the system in the same state.
- **Human-readable** — YAML playbooks serve as living documentation of your infrastructure state.
- **Push-based** — the control node initiates all connections; managed nodes never call home.
- **Huge module library** — 3,000+ built-in modules covering packages, files, services, cloud APIs, databases, network devices, and more.
- **Low barrier to entry** — no DSL to learn; if you know YAML and basic Linux, you can write playbooks on day one.

**Name origin:** "Ansible" is a science-fiction device that allows faster-than-light communication — fitting for a tool that lets one machine instantly configure thousands of others.

---

### Ansible vs Other Config Management Tools

Ansible is not the only config management tool. Understanding where it fits helps you pick the right tool and answer interview questions confidently.

**Tool Comparison:**

```
┌──────────────────────────────────────────────────────────────────────┐
│               Config Management Tool Landscape                       │
├──────────────┬──────────────┬──────────────┬────────────────────────┤
│   Ansible    │    Puppet    │     Chef     │      SaltStack         │
│  (Red Hat)   │  (Perforce)  │  (Progress)  │     (VMware)           │
├──────────────┼──────────────┼──────────────┼────────────────────────┤
│ Agentless    │ Agent-based  │ Agent-based  │ Agent-based (or SSH)   │
│ Push-based   │ Pull-based   │ Pull-based   │ Push & Pull            │
│ YAML         │ Puppet DSL   │ Ruby (DSL)   │ YAML / Python          │
│ SSH transport│ HTTPS/PuppetDB│ HTTPS/Chef  │ ZeroMQ / SSH           │
│ Procedural   │ Declarative  │ Declarative  │ Declarative            │
│ No master    │ Puppet master│ Chef server  │ Salt master (optional) │
└──────────────┴──────────────┴──────────────┴────────────────────────┘
```

| Aspect | Ansible | Puppet | Chef | SaltStack |
| ------ | ------- | ------ | ---- | --------- |
| **Agent** | None (agentless) | Required on all nodes | Required on all nodes | Optional (SSH mode) |
| **Communication** | Push over SSH | Pull from Puppet master | Pull from Chef server | Push/Pull via ZeroMQ |
| **Language** | YAML playbooks | Puppet DSL | Ruby cookbooks | YAML states / Python |
| **Learning curve** | Low | High | High | Medium |
| **Idempotency** | Module-level | Built-in | Built-in | Built-in |
| **Best for** | App deployment, orchestration, ad-hoc tasks | Large-scale continuous config enforcement | Large-scale continuous config enforcement | Large-scale, event-driven automation |

**Mental model:**

```
Use Terraform   → to provision the cloud resources (VPC, EC2, RDS)
Use Ansible     → to configure the software on those resources (install Nginx, deploy app)
Use Kubernetes  → to orchestrate containerized workloads on top

They are complementary, not competing.
```

---

### How Ansible Works

Ansible's architecture is intentionally simple: one control node, SSH, Python, and no persistent state on managed nodes.

**Ansible Architecture:**

```
┌──────────────────────────────────────────────────────────────────┐
│                        Ansible Architecture                      │
│                                                                  │
│   Control Node (your laptop, CI server, AWX)                     │
│   ┌─────────────────────────────────────────┐                   │
│   │  ansible-playbook site.yml              │                   │
│   │  ├─ Reads inventory (hosts & groups)    │                   │
│   │  ├─ Reads playbook (tasks to run)       │                   │
│   │  └─ Resolves variables and templates    │                   │
│   └────────────────┬────────────────────────┘                   │
│                    │  SSH (port 22)                              │
│          ┌─────────┼─────────┐                                  │
│          ▼         ▼         ▼                                  │
│   ┌──────────┐ ┌──────────┐ ┌──────────┐                        │
│   │ web-01   │ │ web-02   │ │ db-01    │  ← Managed Nodes       │
│   │ (Python) │ │ (Python) │ │ (Python) │    (only need SSH      │
│   └──────────┘ └──────────┘ └──────────┘     + Python)          │
│                                                                  │
│   No agents. No daemons. No open inbound ports.                  │
└──────────────────────────────────────────────────────────────────┘
```

**What happens when you run a playbook:**

```
ansible-playbook site.yml
        │
        ├─ 1. Parse inventory → build list of target hosts
        │
        ├─ 2. Parse playbook → build ordered list of tasks
        │
        ├─ 3. For each host (in parallel, up to `forks` limit):
        │      ├─ Open SSH connection
        │      ├─ Copy module code to /tmp on managed node
        │      ├─ Execute module with task arguments
        │      ├─ Collect JSON result (changed / ok / failed)
        │      └─ Clean up /tmp
        │
        ├─ 4. Evaluate results:
        │      ├─ ok      → task ran, no change needed (idempotent)
        │      ├─ changed → task ran and made a change
        │      ├─ failed  → task errored, playbook stops (by default)
        │      └─ skipped → when condition was false
        │
        └─ 5. Print PLAY RECAP with counts per host
```

**Key Ansible concepts:**

| Concept | What it is |
| ------- | ---------- |
| **Control node** | The machine running Ansible (your laptop, CI server) |
| **Managed node** | The target machine being configured (server, VM, container) |
| **Inventory** | List of managed nodes, organized into groups |
| **Module** | A unit of work Ansible executes on a managed node (e.g., `apt`, `copy`, `service`) |
| **Task** | One call to a module with specific arguments |
| **Play** | A mapping of hosts to a list of tasks |
| **Playbook** | A YAML file containing one or more plays |
| **Role** | A reusable, structured collection of tasks, variables, templates, and handlers |
| **Handler** | A task triggered only when notified by another task (e.g., restart Nginx after config change) |
| **Fact** | Auto-discovered information about a managed node (OS, IP, CPU, memory, etc.) |

---

### YAML Basics

Ansible playbooks are written in YAML (**Y**et **A**nother **M**arkup **L**anguage). YAML uses indentation and simple syntax to represent structured data.

**The Golden Rules of YAML:**

```
1. Indentation uses SPACES, never tabs.
2. Indentation level defines structure.
3. Strings don't need quotes unless they contain special characters.
4. Comments start with #.
5. A YAML file (or document) starts with --- (optional but conventional).
```

**YAML data types used in Ansible:**

```yaml
---
# Key-value pair (string)
name: web-server
environment: production

# Number
port: 8080
timeout: 30

# Boolean
enabled: true
debug: false

# List (sequence)
packages:
  - nginx
  - git
  - python3

# Inline list
packages: [nginx, git, python3]

# Dictionary (mapping)
database:
  host: db.example.com
  port: 5432
  name: myapp

# Inline dictionary
database: {host: db.example.com, port: 5432}

# List of dictionaries (the most common pattern in playbooks)
users:
  - name: alice
    shell: /bin/bash
  - name: bob
    shell: /bin/zsh

# Multi-line string (literal block — preserves newlines)
script: |
  #!/bin/bash
  echo "hello"
  exit 0

# Multi-line string (folded block — folds newlines into spaces)
description: >
  This is a long description
  that wraps across multiple lines.
```

**Minimal playbook anatomy:**

```yaml
---
- name: Configure web servers        # play name (human-readable)
  hosts: webservers                  # which inventory group to target
  become: true                       # run tasks as root (sudo)

  tasks:
    - name: Install nginx            # task name
      ansible.builtin.apt:           # module (fully-qualified)
        name: nginx
        state: present               # ensure nginx is installed

    - name: Start and enable nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

```
Playbook
└── Play (hosts: webservers)
    ├── Task 1: Install nginx
    └── Task 2: Start nginx

Each task calls one module with specific arguments.
```

---

## Ansible Basics

Hands-on foundation — from installing Ansible to writing your first role. Every concept from the Fundamentals section becomes concrete here.

### One Shot Revision

| Topic | Short Description |
| ----- | ----------------- |
| [Install Ansible](#install-ansible) | Install the Ansible CLI on the control node |
| [Inventory](#inventory) | Define which hosts Ansible manages and how to group them |
| [Ad-hoc Commands](#ad-hoc-commands) | Run one-off tasks without a playbook: `ansible all -m ping` |
| [Playbooks](#playbooks) | YAML files that define ordered plays and tasks to execute |
| [Variables and Facts](#variables-and-facts) | Pass data into plays; use auto-gathered facts about each host |
| [Handlers](#handlers) | Tasks that only fire when notified — perfect for service restarts |
| [Roles](#roles) | Reusable, structured collections of tasks, vars, templates, and handlers |
| [Ansible Vault](#ansible-vault) | Encrypt secrets in files or strings so they are safe to commit |

### Install Ansible

Ansible only needs to be installed on the **control node**. Managed nodes need only SSH access and Python 3.

**Install Ansible CLI:**

```
┌─────────────────────────────────────┐
│  Choose Your Platform               │
├─────────────────────────────────────┤
│                                     │
├─ macOS (Homebrew)                   │
│  └─ brew install ansible            │
│                                     │
├─ Ubuntu / Debian (apt)              │
│  └─ apt-get install ansible         │
│                                     │
├─ RHEL / CentOS / Fedora (dnf)       │
│  └─ dnf install ansible             │
│                                     │
├─ Any OS (pip — recommended)         │
│  └─ pip install ansible             │
│                                     │
└─────────────────────────────────────┘
```

**macOS:**

```bash
brew install ansible
```

**Ubuntu/Debian:**

```bash
sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install ansible
```

**Any OS via pip (recommended — always gets the latest version):**

```bash
pip install ansible
```

**Verify installation:**

```bash
ansible --version
# ansible [core 2.x.x]
#   config file = /etc/ansible/ansible.cfg
#   python version = 3.x.x
```

**Ansible configuration file (`ansible.cfg`):**

Ansible looks for configuration in this order (first match wins):

```
1. ANSIBLE_CONFIG environment variable
2. ./ansible.cfg (current directory)
3. ~/.ansible.cfg (home directory)
4. /etc/ansible/ansible.cfg (global default)
```

Minimal `ansible.cfg` for a project:

```ini
[defaults]
inventory      = ./inventory         # path to your inventory file
remote_user    = ubuntu              # SSH user on managed nodes
private_key_file = ~/.ssh/id_rsa     # SSH key
host_key_checking = False            # disable strict host key checking (dev only)
forks          = 10                  # run tasks on 10 hosts in parallel
```

---

### Inventory

The inventory tells Ansible **which hosts exist** and how to group them. It is the starting point for every command and playbook.

**Static inventory (INI format — simplest):**

```ini
# inventory/hosts

# Ungrouped hosts
192.168.1.10
192.168.1.11

# Group: webservers
[webservers]
web-01.example.com
web-02.example.com
192.168.1.20

# Group: databases
[databases]
db-01.example.com ansible_port=2222 ansible_user=admin

# Group of groups
[production:children]
webservers
databases

# Group variables
[webservers:vars]
http_port=80
max_clients=200
```

**Static inventory (YAML format — preferred for complex setups):**

```yaml
# inventory/hosts.yml

all:
  children:
    webservers:
      hosts:
        web-01.example.com:
          ansible_user: ubuntu
        web-02.example.com:
          ansible_user: ubuntu
    databases:
      hosts:
        db-01.example.com:
          ansible_user: admin
          ansible_port: 2222
    production:
      children:
        webservers:
        databases:
```

**Host variables (per-host connection settings):**

| Variable | Purpose |
| -------- | ------- |
| `ansible_host` | IP or hostname to connect to (overrides the inventory name) |
| `ansible_port` | SSH port (default: 22) |
| `ansible_user` | SSH user on the managed node |
| `ansible_ssh_private_key_file` | Path to the SSH private key |
| `ansible_become` | Whether to use privilege escalation |
| `ansible_become_method` | Escalation method: `sudo`, `su`, `doas` |
| `ansible_python_interpreter` | Python path on managed node (e.g., `/usr/bin/python3`) |

**Inspect your inventory:**

```bash
ansible-inventory -i inventory/hosts.yml --list       # JSON dump of all hosts and vars
ansible-inventory -i inventory/hosts.yml --graph      # tree view of groups
ansible-inventory -i inventory/hosts.yml --host web-01.example.com  # vars for one host
```

**Test connectivity:**

```bash
ansible all -i inventory/hosts -m ping                # ping all hosts
ansible webservers -i inventory/hosts -m ping         # ping only the webservers group
```

**Directory layout for inventory variables:**

```
inventory/
├── hosts.yml          ← host/group definitions
├── group_vars/
│   ├── all.yml        ← variables applied to every host
│   ├── webservers.yml ← variables applied to the webservers group
│   └── databases.yml  ← variables applied to the databases group
└── host_vars/
    ├── web-01.example.com.yml   ← variables for this specific host only
    └── db-01.example.com.yml
```

---

### Ad-hoc Commands

Ad-hoc commands run a single module against hosts without a playbook — perfect for quick checks, one-off tasks, and exploring modules.

**Syntax:**

```bash
ansible <host-pattern> -i <inventory> -m <module> -a "<arguments>" [options]
```

**Common options:**

| Option | Short | Purpose |
| ------ | ----- | ------- |
| `--inventory` | `-i` | Path to inventory file |
| `--module-name` | `-m` | Module to use (default: `command`) |
| `--args` | `-a` | Module arguments |
| `--become` | `-b` | Run with sudo |
| `--become-user` | | User to become (default: root) |
| `--user` | `-u` | SSH user |
| `--forks` | `-f` | Parallel tasks (default: 5) |
| `--limit` | `-l` | Limit to specific hosts or groups |
| `--check` | | Dry run — show what would change |
| `--verbose` | `-v` | Verbose output (`-vvv` for max verbosity) |

**Examples:**

```bash
# Ping all hosts (test connectivity)
ansible all -m ping

# Run a shell command on all webservers
ansible webservers -m shell -a "df -h"

# Gather facts about a host
ansible web-01.example.com -m setup

# Gather only specific facts
ansible all -m setup -a "filter=ansible_os_family"

# Install a package (with sudo)
ansible webservers -b -m apt -a "name=nginx state=present"

# Remove a package
ansible webservers -b -m apt -a "name=nginx state=absent"

# Copy a file to all hosts
ansible all -m copy -a "src=/local/file.conf dest=/etc/file.conf"

# Create a directory
ansible all -b -m file -a "path=/opt/myapp state=directory mode=0755"

# Restart a service
ansible webservers -b -m service -a "name=nginx state=restarted"

# Run a raw command (no Python needed on managed node — useful for bootstrapping)
ansible all -m raw -a "apt-get install -y python3"

# Check mode (dry run — does not make changes)
ansible webservers -b -m apt -a "name=nginx state=present" --check
```

**Module output statuses:**

```
SUCCESS: ok=1   → module ran, system already in desired state (no change)
SUCCESS: changed=1 → module ran and made a change
FAILED:  failed=1  → module encountered an error
```

---

### Playbooks

Playbooks are the heart of Ansible — ordered YAML files that define what to do and where to do it.

**Playbook structure:**

```yaml
---
# A playbook can contain multiple plays
- name: Configure web servers        # PLAY 1
  hosts: webservers
  become: true
  vars:
    http_port: 80

  tasks:
    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Deploy nginx config
      ansible.builtin.template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/nginx.conf
      notify: Restart nginx           # triggers handler

    - name: Ensure nginx is running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

  handlers:
    - name: Restart nginx
      ansible.builtin.service:
        name: nginx
        state: restarted

- name: Configure database servers   # PLAY 2
  hosts: databases
  become: true

  tasks:
    - name: Install PostgreSQL
      ansible.builtin.apt:
        name: postgresql
        state: present
```

**Running a playbook:**

```bash
ansible-playbook site.yml                            # run against default inventory
ansible-playbook -i inventory/hosts site.yml         # specify inventory
ansible-playbook site.yml --limit webservers         # only run against webservers group
ansible-playbook site.yml --tags install             # only run tasks with tag "install"
ansible-playbook site.yml --skip-tags deploy         # skip tasks tagged "deploy"
ansible-playbook site.yml --check                    # dry run
ansible-playbook site.yml --diff                     # show file diffs when templates change
ansible-playbook site.yml -v                         # verbose output
ansible-playbook site.yml -vvv                       # max verbosity (connection debugging)
```

**Task control:**

```yaml
tasks:
  # Run only on RHEL/CentOS
  - name: Install EPEL (RHEL/CentOS only)
    ansible.builtin.dnf:
      name: epel-release
      state: present
    when: ansible_os_family == "RedHat"

  # Loop over a list
  - name: Install required packages
    ansible.builtin.apt:
      name: "{{ item }}"
      state: present
    loop:
      - nginx
      - git
      - curl

  # Ignore errors and continue
  - name: Check if service exists
    ansible.builtin.command: systemctl status myapp
    ignore_errors: true
    register: service_status            # capture output

  # Use the registered variable
  - name: Show service status
    ansible.builtin.debug:
      msg: "Service status: {{ service_status.rc }}"

  # Tags for selective execution
  - name: Deploy application
    ansible.builtin.copy:
      src: app/
      dest: /opt/myapp/
    tags:
      - deploy
      - app
```

**Essential modules:**

| Module | Purpose | Example |
| ------ | ------- | ------- |
| `ansible.builtin.apt` | Manage apt packages (Debian/Ubuntu) | `name: nginx state: present` |
| `ansible.builtin.dnf` | Manage dnf packages (RHEL/Fedora) | `name: nginx state: present` |
| `ansible.builtin.yum` | Manage yum packages (older RHEL) | `name: nginx state: present` |
| `ansible.builtin.service` | Manage system services | `name: nginx state: started` |
| `ansible.builtin.copy` | Copy files to managed nodes | `src: file.conf dest: /etc/` |
| `ansible.builtin.template` | Render Jinja2 templates and copy | `src: nginx.conf.j2 dest: /etc/nginx/nginx.conf` |
| `ansible.builtin.file` | Manage files, dirs, symlinks, permissions | `path: /opt/app state: directory` |
| `ansible.builtin.command` | Run a command (no shell features) | `cmd: /usr/bin/myapp --init` |
| `ansible.builtin.shell` | Run a shell command (pipes, redirects) | `cmd: cat /etc/hosts \| grep db` |
| `ansible.builtin.user` | Manage OS users | `name: deploy shell: /bin/bash` |
| `ansible.builtin.group` | Manage OS groups | `name: www-data state: present` |
| `ansible.builtin.git` | Clone/update a Git repository | `repo: https://... dest: /opt/app` |
| `ansible.builtin.lineinfile` | Ensure a line is (or is not) in a file | `path: /etc/ssh/sshd_config line: PermitRootLogin no` |
| `ansible.builtin.debug` | Print a message or variable | `msg: "IP is {{ ansible_default_ipv4.address }}"` |
| `ansible.builtin.ping` | Test connectivity | _(no args)_ |
| `ansible.builtin.setup` | Gather facts from managed nodes | _(no args)_ |
| `ansible.builtin.stat` | Get file/path status | `path: /etc/nginx/nginx.conf` |
| `ansible.builtin.uri` | Interact with HTTP/HTTPS endpoints | `url: http://localhost method: GET` |
| `ansible.builtin.cron` | Manage cron jobs | `name: backup minute: "0" hour: "2" job: /usr/bin/backup.sh` |

---

### Variables and Facts

Variables let you parameterize playbooks; facts are auto-discovered variables about each managed node.

**Defining variables — precedence (lowest to highest):**

```
role defaults          (roles/myrole/defaults/main.yml)
inventory group_vars   (inventory/group_vars/all.yml)
inventory host_vars    (inventory/host_vars/web-01.yml)
playbook vars          (vars: section in playbook)
vars_files             (vars_files: section in playbook)
vars_prompt            (interactive prompt)
set_fact / registered  (tasks during play)
extra_vars             (ansible-playbook -e "key=value")  ← highest
```

**Defining variables in a playbook:**

```yaml
---
- name: Deploy application
  hosts: webservers
  vars:
    app_port: 8080
    app_user: deploy
    app_dir: /opt/myapp

  vars_files:
    - vars/common.yml
    - vars/production.yml

  tasks:
    - name: Create app directory
      ansible.builtin.file:
        path: "{{ app_dir }}"
        state: directory
        owner: "{{ app_user }}"
        mode: "0755"
```

**Group and host variable files:**

```yaml
# inventory/group_vars/webservers.yml
http_port: 80
max_clients: 200
nginx_worker_processes: auto

# inventory/host_vars/web-01.example.com.yml
nginx_worker_connections: 1024
```

**Passing variables at the command line:**

```bash
ansible-playbook site.yml -e "app_port=9090"
ansible-playbook site.yml -e "@vars/override.yml"   # load from a YAML file
```

**Registering task output:**

```yaml
- name: Check disk space
  ansible.builtin.command: df -h /
  register: disk_output

- name: Print disk usage
  ansible.builtin.debug:
    msg: "{{ disk_output.stdout }}"

- name: Fail if disk is almost full
  ansible.builtin.fail:
    msg: "Low disk space!"
  when: disk_output.rc != 0
```

**Facts — auto-gathered information:**

When Ansible connects to a managed node, it runs the `setup` module and collects **facts** — system information available as variables in your playbook.

```bash
# See all facts for a host
ansible web-01.example.com -m setup

# Filter facts
ansible web-01.example.com -m setup -a "filter=ansible_distribution*"
```

**Commonly used facts:**

| Fact | Example Value | What it contains |
| ---- | ------------- | ---------------- |
| `ansible_hostname` | `web-01` | Short hostname |
| `ansible_fqdn` | `web-01.example.com` | Fully qualified domain name |
| `ansible_os_family` | `Debian`, `RedHat` | OS family (for conditional tasks) |
| `ansible_distribution` | `Ubuntu`, `CentOS` | Exact OS name |
| `ansible_distribution_version` | `22.04` | OS version |
| `ansible_architecture` | `x86_64` | CPU architecture |
| `ansible_default_ipv4.address` | `192.168.1.10` | Primary IPv4 address |
| `ansible_memtotal_mb` | `8192` | Total RAM in MB |
| `ansible_processor_vcpus` | `4` | Number of vCPUs |

**Using facts in tasks:**

```yaml
- name: Install correct package for OS family
  ansible.builtin.apt:
    name: nginx
    state: present
  when: ansible_os_family == "Debian"

- name: Print hostname and IP
  ansible.builtin.debug:
    msg: "Host {{ ansible_hostname }} has IP {{ ansible_default_ipv4.address }}"
```

**Custom facts (disable fact gathering for speed):**

```yaml
---
- name: Fast play (no facts needed)
  hosts: webservers
  gather_facts: false            # skip the setup module — faster execution

  tasks:
    - name: Ping
      ansible.builtin.ping:
```

---

### Handlers

Handlers are special tasks that run **only when notified** by another task. They run once at the end of a play (regardless of how many tasks notify them) — perfect for service restarts after config changes.

**How handlers work:**

```
Task: Deploy nginx config  →  notify: "Restart nginx"
                                      │
                           (config changed?)
                                      │
                               YES → Handler runs at end of play
                                NO  → Handler does NOT run
```

**Defining and using handlers:**

```yaml
---
- name: Configure nginx
  hosts: webservers
  become: true

  tasks:
    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present

    - name: Deploy nginx.conf
      ansible.builtin.template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        mode: "0644"
      notify:
        - Validate nginx config
        - Restart nginx

    - name: Deploy SSL certificate
      ansible.builtin.copy:
        src: files/server.crt
        dest: /etc/ssl/certs/server.crt
      notify: Reload nginx

  handlers:
    - name: Validate nginx config
      ansible.builtin.command: nginx -t
      changed_when: false

    - name: Restart nginx
      ansible.builtin.service:
        name: nginx
        state: restarted

    - name: Reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

**Key handler rules:**

- Handlers run **once** at the end of the play, even if notified by multiple tasks.
- Handlers run **in the order they are defined**, not the order they are notified.
- If a task fails mid-play, handlers that were notified earlier in the play will **not run** (unless you use `--force-handlers`).
- Use `listen` to have multiple handlers respond to one notification:

```yaml
handlers:
  - name: Restart web stack
    listen: "restart services"
    ansible.builtin.service:
      name: nginx
      state: restarted

  - name: Restart app
    listen: "restart services"
    ansible.builtin.service:
      name: myapp
      state: restarted

tasks:
  - name: Update config
    ansible.builtin.template:
      src: config.j2
      dest: /etc/myapp/config.yml
    notify: "restart services"      # fires both handlers
```

---

### Roles

Roles are Ansible's way of organizing reusable automation. A role bundles tasks, variables, templates, files, and handlers into a standard directory layout that can be shared and re-used across playbooks.

**Role directory structure:**

```
roles/
└── nginx/                          ← role name
    ├── tasks/
    │   └── main.yml                ← entry point for tasks
    ├── handlers/
    │   └── main.yml                ← handlers for this role
    ├── templates/
    │   └── nginx.conf.j2           ← Jinja2 templates
    ├── files/
    │   └── index.html              ← static files to copy
    ├── vars/
    │   └── main.yml                ← variables (high precedence)
    ├── defaults/
    │   └── main.yml                ← default variables (low precedence — override-able)
    ├── meta/
    │   └── main.yml                ← role metadata and dependencies
    └── README.md                   ← role documentation
```

**Create a role scaffold:**

```bash
ansible-galaxy role init nginx      # creates the standard directory structure
```

**Example role: `roles/nginx/tasks/main.yml`**

```yaml
---
- name: Install nginx
  ansible.builtin.apt:
    name: nginx
    state: present
    update_cache: true

- name: Deploy nginx configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    mode: "0644"
  notify: Restart nginx

- name: Ensure nginx is started and enabled
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true
```

**Example role defaults: `roles/nginx/defaults/main.yml`**

```yaml
---
nginx_port: 80
nginx_user: www-data
nginx_worker_processes: auto
nginx_worker_connections: 1024
```

**Using a role in a playbook:**

```yaml
---
- name: Configure web servers
  hosts: webservers
  become: true

  roles:
    - nginx                         # simple reference

  # Or with role-specific variables:
  roles:
    - role: nginx
      vars:
        nginx_port: 443
```

**Ansible Galaxy — community roles:**

```bash
# Install a role from Ansible Galaxy
ansible-galaxy install geerlingguy.nginx

# Install from a requirements file
ansible-galaxy install -r requirements.yml

# List installed roles
ansible-galaxy list
```

**`requirements.yml`:**

```yaml
---
roles:
  - name: geerlingguy.nginx
    version: "3.2.0"
  - name: geerlingguy.postgresql
    version: "3.5.0"

collections:
  - name: community.general
    version: "7.0.0"
  - name: amazon.aws
    version: "6.0.0"
```

---

### Ansible Vault

Ansible Vault encrypts sensitive data (passwords, API keys, certificates) so they can be safely committed to version control. Vault uses AES-256 encryption.

**Vault workflow:**

```
Developer                  Git Repo                  CI/CD
    │                          │                        │
    ├─ ansible-vault encrypt →  ├─ encrypted file ──────►├─ ansible-playbook
    │   vars/secrets.yml        │   (safe to commit)     │   --vault-password-file
    │                          │                        │   /run/secrets/vault_pass
    └─ ansible-vault decrypt ← ─┘                        └─ runs decrypted in memory
```

**Encrypting and decrypting files:**

```bash
# Encrypt a file (prompts for password)
ansible-vault encrypt vars/secrets.yml

# Decrypt a file (restores plain text)
ansible-vault decrypt vars/secrets.yml

# View an encrypted file without decrypting it to disk
ansible-vault view vars/secrets.yml

# Edit an encrypted file in-place
ansible-vault edit vars/secrets.yml

# Encrypt a single string (embed in a YAML file)
ansible-vault encrypt_string 'mysecretpassword' --name 'db_password'
# Output:
# db_password: !vault |
#   $ANSIBLE_VAULT;1.1;AES256
#   ...

# Re-key (change the vault password)
ansible-vault rekey vars/secrets.yml
```

**Using vault-encrypted variables in a playbook:**

```yaml
# vars/secrets.yml (encrypted)
---
db_password: !vault |
  $ANSIBLE_VAULT;1.1;AES256
  6238633962326664343031313731353831...

# playbook.yml
---
- name: Configure database
  hosts: databases
  become: true

  vars_files:
    - vars/secrets.yml              # Ansible decrypts at runtime

  tasks:
    - name: Set database password
      ansible.builtin.command:
        cmd: "psql -c \"ALTER USER app WITH PASSWORD '{{ db_password }}';\""
```

**Running a playbook with vault:**

```bash
# Prompt for password
ansible-playbook site.yml --ask-vault-pass

# Use a password file (for CI/CD)
ansible-playbook site.yml --vault-password-file ~/.vault_pass

# Use an environment variable (for CI/CD)
export ANSIBLE_VAULT_PASSWORD_FILE=~/.vault_pass
ansible-playbook site.yml
```

**Multiple vault passwords (Vault IDs):**

```bash
# Encrypt with a specific vault ID
ansible-vault encrypt --vault-id prod@prompt vars/prod_secrets.yml
ansible-vault encrypt --vault-id dev@~/.dev_vault_pass vars/dev_secrets.yml

# Run playbook with multiple vault IDs
ansible-playbook site.yml \
  --vault-id prod@prompt \
  --vault-id dev@~/.dev_vault_pass
```

**Best practices for Vault:**

- **Never commit plain-text secrets** — always encrypt before committing.
- **Use a vault password file in CI/CD** — inject the password via a secret manager (AWS Secrets Manager, HashiCorp Vault, GitHub Actions secrets).
- **Separate vault files by environment** — `vars/dev_secrets.yml`, `vars/prod_secrets.yml`.
- **Use `.gitignore` for the vault password file** — add `*.vault_pass` to `.gitignore`.
- **Rotate vault passwords periodically** — use `ansible-vault rekey`.

---

## Ansible Intermediate

Real projects need more than a flat playbook. This section covers what makes automation dynamic, safe, and scalable: Jinja2 templates, loops and conditionals, error handling, variable precedence, collections, dynamic inventory, performance tuning, testing, CI/CD, and AWX.

### One Shot Revision

| Topic | Short Description |
| ----- | ----------------- |
| [Templates and Jinja2](#templates-and-jinja2) | Render config files from variables, facts, and logic |
| [Loops, Conditionals and Filters](#loops-conditionals-and-filters) | `loop`, `when`, `register`, and Jinja2 filters for data shaping |
| [Error Handling and Blocks](#error-handling-and-blocks) | `block/rescue/always`, `failed_when`, `changed_when`, `retries` |
| [Variable Precedence](#variable-precedence) | Which of the 20+ variable sources wins |
| [Collections](#collections) | Distribution format for modules, roles, and plugins (FQCN) |
| [Dynamic Inventory](#dynamic-inventory) | Inventory generated from AWS, Azure, GCP, or Kubernetes |
| [Execution Strategy and Performance](#execution-strategy-and-performance) | `forks`, `serial`, pipelining, fact caching, `async` |
| [Testing with ansible-lint and Molecule](#testing-with-ansible-lint-and-molecule) | Lint, converge, idempotence, and verify in containers |
| [Ansible in CI/CD](#ansible-in-cicd) | Pipelines, check mode, secrets, and execution environments |
| [Ansible Tower and AWX](#ansible-tower-and-awx) | Web UI, RBAC, scheduling, and an API on top of Ansible |
| [Best Practices](#best-practices) | Layout, naming, idempotency, and security habits that scale |

---

### Templates and Jinja2

The `template` module renders a **Jinja2** file on the control node and copies the result to the managed node. Use it for any config file that differs per host or environment.

```jinja
{# templates/nginx.conf.j2 #}
worker_processes {{ ansible_processor_vcpus }};

http {
{% for site in nginx_sites %}
  server {
    listen {{ site.port | default(80) }};
    server_name {{ site.domain }};
{% if site.ssl | default(false) %}
    ssl_certificate /etc/ssl/{{ site.domain }}.crt;
{% endif %}
  }
{% endfor %}
}
```

```yaml
- name: Render nginx config
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    owner: root
    mode: "0644"
    validate: nginx -t -c %s        # refuse to install a broken file
  notify: Reload nginx
```

| Syntax | Meaning |
| ------ | ------- |
| `{{ var }}` | Print an expression |
| `{% ... %}` | Statement (`if`, `for`, `set`) |
| `{# ... #}` | Comment (not rendered) |
| `{{ var \| default('x') }}` | Filter applied with a pipe |

**Template vs copy:** `copy` ships a file as is; `template` runs it through Jinja2 first. Only use `template` when there is something to substitute.

**DevOps angle:** `validate:` is the cheap safety net that stops a bad `nginx.conf` or `sshd_config` from ever reaching a server. Combine it with `--diff --check` in CI to see exactly what a change would do before it runs.

---

### Loops, Conditionals and Filters

**Loops**

```yaml
- name: Create users with groups
  ansible.builtin.user:
    name: "{{ item.name }}"
    groups: "{{ item.groups }}"
  loop:
    - { name: alice, groups: dev }
    - { name: bob,   groups: ops }
  loop_control:
    label: "{{ item.name }}"        # shorter, cleaner output
```

`loop` replaced the old `with_items`/`with_dict` family. Use `loop: "{{ dict | dict2items }}"` for dictionaries and `until`/`retries` for polling.

**Conditionals**

```yaml
- name: Install package on Debian family
  ansible.builtin.apt:
    name: nginx
  when: ansible_os_family == "Debian"

- name: Only when prod AND not a canary
  ansible.builtin.debug:
    msg: "full rollout"
  when:
    - env == "prod"
    - "'canary' not in group_names"
```

**Common filters**

| Filter | Example | Result |
| ------ | ------- | ------ |
| `default` | `{{ port \| default(8080) }}` | Fallback when undefined |
| `mandatory` | `{{ db_host \| mandatory }}` | Fail if undefined |
| `join` / `split` | `{{ list \| join(',') }}` | String conversion |
| `map` / `select` | `{{ users \| map(attribute='name') \| list }}` | Extract and filter lists |
| `to_nice_json` / `to_nice_yaml` | `{{ cfg \| to_nice_yaml }}` | Pretty output |
| `regex_replace` | `{{ v \| regex_replace('^v', '') }}` | Strip a prefix |
| `b64decode`, `hash`, `password_hash` | `{{ p \| password_hash('sha512') }}` | Encoding and hashing |
| `ipaddr` (needs `netaddr`) | `{{ ip \| ansible.utils.ipaddr('network') }}` | Network math |

**Gotcha:** A `when:` expression is already a Jinja2 expression, so do not wrap it in `{{ }}`. Also, `when` is evaluated per host and per loop item.

---

### Error Handling and Blocks

By default a failed task stops the play for that host. You control that behavior explicitly.

```yaml
- name: Deploy with rollback
  block:
    - name: Deploy new release
      ansible.builtin.command: /opt/app/deploy.sh {{ release }}

    - name: Health check
      ansible.builtin.uri:
        url: http://localhost:8080/health
      register: health
      retries: 5
      delay: 3
      until: health.status == 200
  rescue:
    - name: Roll back to previous release
      ansible.builtin.command: /opt/app/rollback.sh
  always:
    - name: Notify chat
      ansible.builtin.debug:
        msg: "Deploy finished on {{ inventory_hostname }}"
```

| Keyword | Purpose |
| ------- | ------- |
| `ignore_errors: true` | Continue even if the task fails (the failure is still reported) |
| `failed_when:` | Define your own failure condition (e.g. `'ERROR' in result.stdout`) |
| `changed_when:` | Define when a task counts as changed (essential for `command`/`shell`) |
| `any_errors_fatal: true` | One host failing aborts the whole play |
| `max_fail_percentage` | Abort a rolling batch if too many hosts fail |
| `block / rescue / always` | try / catch / finally |

**DevOps angle:** `command` and `shell` always report `changed`, which breaks idempotency and noisy reports. Add `changed_when: false` for read-only checks, or use `creates:` / `removes:` so the task is skipped when already done.

---

### Variable Precedence

The same variable can be defined in many places. Ansible has 22 levels; remember the shape rather than the full list (lowest to highest):

```
role defaults
   -> inventory group_vars  (all, then specific group)
   -> inventory host_vars
   -> playbook group_vars / host_vars
   -> play vars, vars_files
   -> role vars
   -> block / task vars
   -> include_vars, set_fact, register
   -> extra vars (-e)               <-- always wins
```

**Practical rules:**

- Put **overridable defaults** in `roles/<role>/defaults/main.yml` (lowest precedence).
- Put **environment values** in `group_vars/<env>.yml`.
- Avoid `roles/<role>/vars/main.yml` unless you truly want to prevent overrides.
- Use `-e` for one-off CLI overrides, never as permanent configuration.

```bash
ansible-inventory -i inventory --host web-01     # see merged vars for one host
ansible-playbook site.yml -e "release=1.4.2"     # highest precedence
```

---

### Collections

A **collection** is the modern distribution unit for Ansible content: modules, plugins, roles, and playbooks bundled and versioned together. `ansible-core` ships a minimal set; everything else (AWS, Kubernetes, Docker, Azure) comes from collections.

```bash
ansible-galaxy collection install amazon.aws kubernetes.core community.docker
ansible-galaxy collection list
```

```yaml
# requirements.yml  (pin versions for reproducible builds)
collections:
  - name: amazon.aws
    version: ">=8.0.0,<9.0.0"
  - name: kubernetes.core
    version: 5.0.0
roles:
  - name: geerlingguy.docker
    version: 7.4.1
```

```bash
ansible-galaxy install -r requirements.yml
```

**Use the FQCN** (fully qualified collection name) such as `ansible.builtin.copy` or `amazon.aws.ec2_instance` so there is no ambiguity about which module runs.

**Ansible with containers and Kubernetes:**

```yaml
- name: Run a container
  community.docker.docker_container:
    name: web
    image: nginx:1.27
    ports: ["8080:80"]
    state: started

- name: Apply a manifest to a cluster
  kubernetes.core.k8s:
    state: present
    src: manifests/deployment.yml
    kubeconfig: ~/.kube/config
```

**DevOps angle:** Ansible and Terraform complement each other: Terraform creates the VMs, networks, and clusters; Ansible configures what runs inside. For Kubernetes workloads, most teams prefer GitOps over Ansible, but `kubernetes.core.helm` is handy for bootstrapping.

---

### Dynamic Inventory

Static inventory files do not work when servers are created and destroyed constantly. A **dynamic inventory** queries a source of truth (cloud API) every run.

```yaml
# inventory/aws_ec2.yml   (the file name must end in aws_ec2.yml)
plugin: amazon.aws.aws_ec2
regions:
  - us-east-1
filters:
  tag:Environment: prod
  instance-state-name: running
keyed_groups:
  - key: tags.Role             # creates groups like role_web, role_db
    prefix: role
hostnames:
  - private-ip-address
compose:
  ansible_host: private_ip_address
```

```bash
pip install boto3 botocore
ansible-inventory -i inventory/aws_ec2.yml --graph       # verify grouping
ansible -i inventory/aws_ec2.yml role_web -m ping
ansible-playbook -i inventory/aws_ec2.yml site.yml --limit role_web
```

| Source | Plugin |
| ------ | ------ |
| AWS EC2 | `amazon.aws.aws_ec2` |
| Azure | `azure.azcollection.azure_rm` |
| GCP | `google.cloud.gcp_compute` |
| Kubernetes | `kubernetes.core.k8s` |
| Anything custom | An executable script that prints JSON for `--list` |

**DevOps angle:** Tags are the contract. A consistent tagging standard (`Environment`, `Role`, `Owner`) lets `keyed_groups` build groups automatically, so adding a server needs no inventory edit at all. In interviews, mention reaching private instances via SSM Session Manager or a bastion (`ansible_ssh_common_args` with ProxyJump).

---

### Execution Strategy and Performance

| Setting | What it does | Default |
| ------- | ------------ | ------- |
| `forks` | Hosts handled in parallel | 5 |
| `strategy: free` | Each host runs ahead without waiting for others | `linear` |
| `serial` | Run the play in batches (rolling update) | all at once |
| `pipelining = True` | Fewer SSH operations per task | off |
| `gathering: smart` + `fact_caching` | Skip re-gathering facts | gather every play |
| `gather_facts: false` | Skip facts when not needed | true |
| `async` + `poll` | Run long tasks in the background | synchronous |
| SSH `ControlPersist` | Reuse SSH connections | 60s in most configs |

```ini
# ansible.cfg
[defaults]
forks = 30
gathering = smart
fact_caching = jsonfile
fact_caching_connection = /tmp/ansible_facts
fact_caching_timeout = 3600
callbacks_enabled = ansible.posix.profile_tasks

[ssh_connection]
pipelining = True
ssh_args = -o ControlMaster=auto -o ControlPersist=60s
```

**Rolling update pattern:**

```yaml
- name: Rolling deploy
  hosts: webservers
  serial: "25%"                  # or 2, or [1, 5, "100%"] for canary then wider
  max_fail_percentage: 10
  tasks:
    - name: Remove from load balancer
      ansible.builtin.debug: msg="drain {{ inventory_hostname }}"
    - name: Deploy
      ansible.builtin.debug: msg="deploy"
    - name: Add back to load balancer
      ansible.builtin.debug: msg="enable"
```

**Async for long tasks:**

```yaml
- name: Run a 20 minute job without holding the SSH session
  ansible.builtin.command: /opt/app/reindex.sh
  async: 1800
  poll: 0                        # fire and forget; check later with async_status
```

---

### Testing with ansible-lint and Molecule

**ansible-lint** catches bad practices statically (missing FQCN, `command` instead of a module, no `name:`, risky file permissions).

```bash
pip install ansible-lint
ansible-lint site.yml roles/
```

**Molecule** tests roles end to end in disposable containers or VMs.

```bash
pip install molecule molecule-plugins[docker]
cd roles/nginx
molecule init scenario default --driver-name docker
molecule test
```

`molecule test` runs this lifecycle:

```
dependency -> lint -> create -> prepare -> converge -> idempotence -> verify -> destroy
```

```yaml
# molecule/default/molecule.yml
driver:
  name: docker
platforms:
  - name: ubuntu
    image: geerlingguy/docker-ubuntu2204-ansible
    pre_build_image: true
provisioner:
  name: ansible
verifier:
  name: ansible
```

```yaml
# molecule/default/verify.yml
- name: Verify
  hosts: all
  tasks:
    - name: nginx answers on port 80
      ansible.builtin.uri:
        url: http://localhost
        status_code: 200
```

**The idempotence step is the most valuable one:** it runs the role a second time and fails if anything reports `changed`. That is the automated proof that your role is idempotent.

---

### Ansible in CI/CD

```yaml
# .github/workflows/ansible.yml  (GitHub Actions)
name: ansible
on:
  pull_request:
  push:
    branches: [main]

jobs:
  lint-and-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install ansible ansible-lint
      - run: ansible-galaxy install -r requirements.yml
      - run: ansible-lint
      - run: ansible-playbook site.yml --syntax-check
      - run: ansible-playbook site.yml --check --diff -i inventory/staging
        env:
          ANSIBLE_VAULT_PASSWORD_FILE: .vault_pass   # written from a CI secret

  deploy:
    if: github.ref == 'refs/heads/main'
    needs: lint-and-check
    environment: production        # manual approval gate
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: ansible-playbook site.yml -i inventory/prod
```

**Pipeline stages:** lint, syntax check, Molecule on changed roles, `--check --diff` against staging, deploy to staging, approval, deploy to prod.

**Good habits:**

- Pin Ansible, collection, and role versions (or build an **Execution Environment**, a container image with ansible-core, collections, and Python deps) so CI and laptops behave the same.
- Inject secrets (vault password, SSH keys, cloud creds) from the CI secret store, never from the repo.
- Use short-lived credentials (OIDC to AWS) rather than long-lived keys.
- Use `--limit` and `serial` so a bad change cannot hit the whole fleet at once.

---

### Ansible Tower and AWX

**AWX** is the open-source upstream of **Red Hat Ansible Automation Platform** (formerly Ansible Tower). It adds a control plane around the CLI.

| Feature | What it gives you |
| ------- | ----------------- |
| Web UI + REST API | Launch jobs without shell access to the control node |
| RBAC | Developers can run a deploy job without seeing SSH keys or vault passwords |
| Credentials | Centrally stored and encrypted; injected at run time |
| Job templates | Playbook + inventory + credentials + extra vars as a reusable unit |
| Workflows | Chain job templates with success/failure branching and approval nodes |
| Scheduling | Cron-style runs for compliance and drift correction |
| Inventory sync | Pull dynamic inventory from clouds on a schedule |
| Auditing and logging | Who ran what, when, with which parameters |
| Execution Environments | Container images that run the jobs |

**When to adopt it:** multiple teams, audit requirements, or non-engineers needing self-service runs. A solo engineer with a CI pipeline often does not need it. AWX runs on Kubernetes through the AWX Operator.

---

### Best Practices

**Project layout**

```
.
├── ansible.cfg
├── requirements.yml
├── inventory/
│   ├── prod/
│   │   ├── hosts.yml
│   │   └── group_vars/
│   └── staging/
├── playbooks/
│   └── site.yml
└── roles/
    └── nginx/
```

**Writing tasks**

- Always give a task a descriptive `name:`; use FQCN module names.
- Prefer a purpose-built module over `command`/`shell`. If you must use them, set `changed_when`, `creates`, or `removes`.
- Keep every task **idempotent**: a second run should report `changed=0`.
- Use `state: present/absent` style declarations; avoid `state: latest` in production (unplanned upgrades). Pin versions.
- Use handlers for restarts; use `meta: flush_handlers` when order matters.
- Use tags sparingly and consistently.

**Variables and secrets**

- Defaults in `defaults/`, environment data in `group_vars/`, secrets in Vault (or an external secret manager lookup).
- Prefix role variables with the role name (`nginx_port`) to avoid collisions.
- Set `no_log: true` on tasks that handle passwords or tokens.

```yaml
- name: Set database password
  ansible.builtin.command: /opt/app/set-password
  environment:
    DB_PASSWORD: "{{ vault_db_password }}"
  no_log: true
```

**Operating safely**

- Always run `--check --diff` first on production.
- Use `serial` for rolling changes and `max_fail_percentage` as a circuit breaker.
- Use `become` only where privilege is needed; avoid running everything as root.
- Lock down SSH: key auth, no root login, host key checking left on.
- Run `ansible-lint` and Molecule in CI.

---

## Conclusion

Ansible is the go-to tool for configuration management, application deployment, and multi-tier orchestration in a DevOps workflow. Its agentless, SSH-based architecture means you can start automating existing infrastructure in minutes with no changes to managed nodes.

**The Complete Ansible Story:**

```
┌──────────────────────────────────────────────────────────────────┐
│  DevOps Engineer                                                 │
│  ansible-playbook site.yml                                       │
└─────────────────┬────────────────────────────────────────────────┘
                  │
                  ▼
        ┌─────────────────────┐
        │  Ansible Control    │
        │  Node               │
        ├─────────────────────┤
        │  Reads inventory    │
        │  Parses playbook    │
        │  Resolves variables │
        │  Renders templates  │
        └──────────┬──────────┘
                   │  SSH (parallel, up to forks limit)
        ┌──────────┼──────────────────┐
        │          │                  │
        ▼          ▼                  ▼
┌──────────┐ ┌──────────┐     ┌──────────┐
│ web-01   │ │ web-02   │ ... │ db-01    │
│ Tasks    │ │ Tasks    │     │ Tasks    │
│ executed │ │ executed │     │ executed │
│ in order │ │ in order │     │ in order │
└──────────┘ └──────────┘     └──────────┘
        │          │                  │
        └──────────┴──────────────────┘
                   │
                   ▼
          PLAY RECAP
          ok=5  changed=2  failed=0
```

**Key takeaways so far:**

- Ansible is **agentless** — only SSH and Python required on managed nodes.
- The **inventory** is the source of truth for which machines Ansible manages.
- **Ad-hoc commands** are for quick, one-off tasks; **playbooks** are for repeatable automation.
- **Variables and facts** make playbooks reusable across environments and hosts.
- **Handlers** fire once at the end of a play — the right pattern for service restarts.
- **Roles** bundle tasks, variables, and templates into shareable, testable units.
- **Ansible Vault** keeps secrets encrypted in version control — never commit plain-text passwords.
- **Templates** (Jinja2) render per-host config; always use `validate:` on critical files.
- **`block/rescue/always`**, `failed_when`, and `changed_when` give you real error handling and honest reports.
- **Collections and FQCNs** are how modules are distributed; pin versions in `requirements.yml`.
- **Dynamic inventory** keyed on cloud tags removes manual host lists.
- **`serial`, `forks`, pipelining, and fact caching** control both speed and blast radius.
- **ansible-lint and Molecule** (with its idempotence check) prove roles are safe to re-run.
- **CI/CD** runs lint, `--check --diff`, and approval-gated deploys; **AWX** adds RBAC, credentials, and auditing.

---

## Common Interview Questions

**50 commonly asked Ansible interview questions**, every answer written from a **DevOps / Cloud Engineer interview perspective**: production scenarios, the follow-ups interviewers drill into, and the mistakes candidates make. Grouped as **10 Easy** (junior), **20 Medium** (mid-level), **20 Hard** (senior/SRE).

### Easy (1-10)

**1. What is Ansible and what problem does it solve?**
An open-source automation tool for configuration management, application deployment, and orchestration. You describe desired state in YAML and Ansible makes the servers match it over SSH.
**DevOps angle:** Say what changes in practice: no hand-configured servers, repeatable environments, config reviewed in Git. Follow-up: *"How is it different from a bash script?"* Modules are idempotent and declarative; scripts are imperative and blindly re-run.

**2. Why is Ansible called agentless?**
Nothing is installed on managed nodes. The control node connects over SSH (WinRM for Windows), copies a small Python module, runs it, and removes it.
**Gotcha:** Managed nodes still need Python (except for the `raw` module) and SSH access.

**3. What is idempotency and why does it matter?**
Running the same playbook many times gives the same end state, and a second run changes nothing.
**Example:** `apt: name=nginx state=present` installs once and reports `ok` afterward. `shell: apt install nginx` reports `changed` every time. Idempotency is what makes it safe to re-run for drift correction.

**4. What is an inventory?**
The list of hosts (and groups) Ansible manages, as INI/YAML files or a dynamic source.
**Follow-up:** *"How do you handle hundreds of cloud instances?"* Dynamic inventory plugins keyed on tags.

**5. What is the difference between an ad-hoc command and a playbook?**
Ad-hoc is a one-line command for a quick one-off task (`ansible all -m ping`). A playbook is a versioned, repeatable YAML file with multiple tasks.
**Use ad-hoc for:** connectivity checks, restarting one service, grabbing facts during an incident.

**6. What is a play, a task, and a module?**
A play maps a group of hosts to a list of tasks; a task calls one module with arguments; a module is the unit of work (apt, copy, service).
**Mnemonic:** playbook contains plays, plays contain tasks, tasks call modules.

**7. What are facts?**
System information (OS, IPs, memory, CPUs) gathered by the `setup` module at the start of each play and exposed as `ansible_*` variables.
**Tip:** `gather_facts: false` saves time when you do not use them.

**8. What are handlers?**
Tasks that only run when notified by a changed task, once at the end of the play.
**Example:** Change `nginx.conf`, notify "Reload nginx". If ten tasks notify it, it still runs once. If nothing changed, it does not run at all.

**9. What is a role?**
A standard directory layout (`tasks/`, `handlers/`, `templates/`, `defaults/`, `vars/`, `meta/`) that packages reusable automation.
**Follow-up:** *"Where do you put overridable values?"* `defaults/main.yml`, since it has the lowest precedence.

**10. What is Ansible Vault?**
Built-in AES256 encryption for secrets in files or single variables, so they can live safely in Git.
**Red flag:** Committing the vault password file. Inject it from the CI secret store instead.

### Medium (11-30)

**11. Explain how Ansible connects to and runs tasks on a managed node.**
Parses the playbook and inventory, opens an SSH connection, creates a temp dir, copies the generated module (plus args), executes it with Python, collects JSON output, deletes the temp files.
**Follow-up:** *"How do you speed this up?"* Pipelining, ControlPersist, more forks, fewer facts, Mitogen-like strategies.

**12. `command` vs `shell` vs `raw`?**
`command` runs a binary directly (no pipes, no variables, safer). `shell` goes through `/bin/sh` (pipes, redirects, globs). `raw` sends the string over SSH with no Python needed (bootstrapping).
**Best practice:** Prefer a real module; if not possible use `command`, and set `changed_when`/`creates`.

**13. How do you make a `command` task idempotent?**
Use `creates:`/`removes:` to skip when the result exists, plus `changed_when:` and `failed_when:` to reflect reality.
```yaml
- ansible.builtin.command: /opt/app/init.sh
  args:
    creates: /opt/app/.initialized
```

**14. What is the variable precedence order?**
From low to high: role defaults, inventory group_vars, host_vars, play vars, role vars, task/block vars, `set_fact`/`register`, and extra vars `-e` at the top.
**Interview tip:** Say you rarely rely on exotic levels; you keep defaults in the role, environment values in `group_vars`, and use `-e` only for overrides.

**15. What is the difference between `vars`, `vars_files`, `group_vars`, and `host_vars`?**
`vars` are inline in the play, `vars_files` loads external files, `group_vars/<group>` applies to every host in a group, `host_vars/<host>` applies to one host. Group and host vars are auto-loaded next to the inventory or playbook.

**16. `include_tasks` vs `import_tasks`? (and `include_role` vs `import_role`)**
`import_*` is static: processed at parse time, tags and `when` are inherited, errors surface early. `include_*` is dynamic: evaluated at run time, so it can loop and use runtime variables, but `--list-tasks` and tags work less predictably.
**Rule of thumb:** import by default, include when you need a loop or a runtime-computed filename.

**17. How do `when`, `loop`, and `register` work together?**
`register` captures a task result, `when` conditions on it, and `loop` repeats a task over a list.
```yaml
- ansible.builtin.stat: { path: /etc/app.conf }
  register: conf
- ansible.builtin.copy: { src: app.conf, dest: /etc/app.conf }
  when: not conf.stat.exists
```
**Gotcha:** Registered variables from a looped task contain a `results` list.

**18. How does the `template` module work and what is `validate`?**
Renders a Jinja2 file on the control node using variables and facts, then copies it. `validate: "nginx -t -c %s"` runs a check on the rendered temp file before replacing the real one, preventing broken configs from being installed.

**19. What are `block`, `rescue`, and `always`?**
Task-level try/catch/finally. `rescue` runs on failure of anything in the block, `always` runs regardless. Ideal for deploy then rollback patterns.

**20. How do you control when a task is "changed" or "failed"?**
`changed_when` and `failed_when` evaluate registered output. Example: `failed_when: "'ERROR' in out.stdout"` or `changed_when: false` for read-only commands.

**21. How do you do a rolling update with zero downtime?**
`serial` batches the play, with drain from the load balancer, deploy, health check, and re-enable inside each batch, plus `max_fail_percentage` as a circuit breaker.
**Example:** `serial: [1, "25%", "100%"]` does a canary host, then a quarter, then everyone.

**22. What are tags and how do you use them?**
Labels on tasks, roles, or plays allowing selective runs (`--tags deploy`, `--skip-tags slow`). Special tags `always` and `never` control default behavior.
**Pitfall:** Overusing tags leads to partially applied states nobody tested.

**23. What are collections and what is an FQCN?**
Collections package modules, roles, and plugins with versions (`amazon.aws`, `kubernetes.core`). FQCN is `namespace.collection.module` such as `ansible.builtin.copy`, avoiding name clashes and making dependencies explicit.
**Practice:** Pin them in `requirements.yml`.

**24. Static vs dynamic inventory? Give a real example.**
Static is a hand-maintained file. Dynamic queries an API at run time. For AWS use `amazon.aws.aws_ec2` with `keyed_groups` on tags so new instances appear in groups automatically.
**Check with:** `ansible-inventory -i aws_ec2.yml --graph`.

**25. How do you manage secrets in Ansible?**
Vault for secrets in the repo (with `vault-id` per environment), or lookups to an external manager (`community.hashi_vault`, AWS Secrets Manager via `amazon.aws.secretsmanager_secret`). Always `no_log: true` on sensitive tasks.
**Follow-up:** *"What if a secret shows up in the log?"* Rotate it, fix `no_log`, and audit CI log retention.

**26. How does `become` work?**
Privilege escalation (sudo by default) at play, block, or task level. `become_user` selects the target user and `become_method` selects sudo/su/doas.
**Security note:** Use it only where required rather than `become: true` globally.

**27. What is `ansible.cfg` and how is it located?**
Settings file (forks, inventory path, roles path, SSH args). Search order: `ANSIBLE_CONFIG` env var, `./ansible.cfg`, `~/.ansible.cfg`, `/etc/ansible/ansible.cfg`. Check with `ansible-config dump --only-changed`.
**Gotcha:** A world-writable directory makes Ansible ignore the local `ansible.cfg`.

**28. How do you debug a failing playbook?**
`-v` to `-vvvv`, the `debug` module, `--check --diff`, `--step`, `--start-at-task`, `ANSIBLE_KEEP_REMOTE_FILES=1`, and `ansible-inventory --host` to see merged variables.
**Common root causes:** wrong variable precedence, missing Python on the target, indentation errors, unquoted `{{ }}` at the start of a value.

**29. How do you use Ansible with Terraform?**
Terraform provisions infrastructure; Ansible configures it. Handoff options: Terraform outputs to an inventory file, dynamic inventory keyed on tags, `cloud-init` calling `ansible-pull`, or Packer using the Ansible provisioner to bake images.
**Opinion often expected:** Prefer immutable images (Packer) for fleets; use Ansible for config that must change in place.

**30. How do you test Ansible roles?**
`ansible-lint` for static checks, `--syntax-check`, `--check --diff`, and Molecule for converge, idempotence, and verify in Docker or VMs.
**Key point:** The Molecule idempotence step proves the second run reports zero changes.

### Hard (31-50)

**31. Explain the Ansible execution strategies.**
`linear` (default) completes each task on all hosts before moving on. `free` lets each host run independently. `host_pinned` keeps a worker pinned to a host. `debug` drops into a debugger on failure.
**When to use `free`:** Independent hosts with uneven speeds; not when tasks depend on cross-host ordering.

**32. A playbook takes 40 minutes across 500 hosts. How do you speed it up?**
Measure with `profile_tasks`. Increase `forks`, enable pipelining and ControlPersist, cache or disable fact gathering, use `strategy: free`, cut unnecessary tasks with tags, replace `shell` loops with batch modules (`apt: name: [a,b,c]`), use `async` for long tasks, and consider `ansible-pull` or pre-baked images.
**Follow-up:** The control node's CPU and SSH setup become the bottleneck; scale out with AWX execution nodes.

**33. What is `ansible-pull` and when would you use it?**
Inverts the model: each node runs from cron, clones a Git repo, and applies the playbook locally. Useful for autoscaling groups, large fleets, and nodes behind NAT with no inbound SSH.
**Trade-off:** Less central visibility; you need your own reporting.

**34. How would you design idempotent handling for a service that must restart only on config change but also validate first?**
Template with `validate`, `notify` a handler, and use `meta: flush_handlers` before the health check so the restart happens before verification, not at the end of the play.
**Gotcha:** If a play fails before handlers run, the notification is lost unless `--force-handlers` or `force_handlers: true` is set.

**35. Explain `set_fact` vs `register` vs `vars`, and scope/caching issues.**
`vars` are declared, `register` stores task output per host, `set_fact` creates a host variable at run time that lasts for the play (or cached across plays with fact caching and `cacheable: true`).
**Pitfall:** `set_fact` has very high precedence and can silently override inventory values.

**36. How do you handle idempotent database or stateful migrations?**
Use dedicated modules (`community.postgresql`, `community.mysql`) or guard a script with a marker, `creates`, or a query check. Run migrations with `run_once: true` and `delegate_to` one host.
**Safety:** Backup first, `serial: 1`, and a `rescue` block. Never run destructive steps on all nodes in parallel.

**37. What do `delegate_to`, `run_once`, and `local_action` do?**
`delegate_to` runs a task on a different host while keeping the variable context of the current one (e.g. call the load balancer API from localhost). `run_once` executes once per play, and `local_action` is shorthand for `delegate_to: localhost`.
**Gotcha:** With `delegate_to`, `become` and connection variables follow the delegated host; facts get recorded against the original host.

**38. How do you build a multi-environment setup (dev, staging, prod) safely?**
Separate inventories per environment (`inventory/prod`, `inventory/staging`) each with its own `group_vars` and vault, the same roles and playbooks everywhere, differences only in data. Prod needs approvals, `--check` first, and tighter RBAC.
**Anti-pattern:** One inventory with environment `if` statements scattered in roles.

**39. How do you use Jinja2 filters and lookups for complex data?**
`map`, `selectattr`, `json_query`, `combine`, `dict2items`, `zip`, `flatten`, plus lookups (`file`, `env`, `pipe`, `vault`, `aws_ssm`).
**Gotcha:** Lookups run on the control node, not the managed node, and Jinja2 is evaluated lazily so undefined variables show up late.

**40. What is an Execution Environment?**
A container image with `ansible-core`, collections, Python libraries, and system packages, built with `ansible-builder` and run via `ansible-navigator` or AWX. It removes "works on my laptop" drift.
**Follow-up:** Pair with pinned collection versions and a CI job that rebuilds the image.

**41. How do you run Ansible in CI/CD safely?**
Lint, syntax check, Molecule, `--check --diff` against staging, approval gate for prod, secrets from CI store, short-lived cloud creds (OIDC), pinned versions, and `--limit`/`serial` to bound the blast radius.
**Follow-ups:** concurrency control (one run per environment), audit trail, break-glass process.

**42. How does AWX / Ansible Automation Platform differ from the CLI?**
Adds a web UI, REST API, RBAC, central credential storage, job templates, workflows with approval nodes, scheduling, inventory sync, and auditing.
**Interview angle:** The key value is separating who can run a job from who can see the credentials.

**43. How would you harden a fleet of servers with Ansible and keep them compliant?**
Use maintained roles (e.g. DevSec hardening or CIS roles), enforce SSH, sysctl, auditd, and package policy, scheduled runs in AWX/cron in `--check` mode to report drift, then enforce.
**Be honest:** Ansible provides point-in-time enforcement; for continuous detection add OpenSCAP, AWS Config/Inspector, or osquery.

**44. A task works with `-vvv` but fails normally (or the reverse). What do you look at?**
Environment differences: `become` and PATH, locale, TTY requirements (`requiretty`), SSH multiplexing state, a different Python interpreter, or a race condition.
**Debug:** Compare `ansible_python_interpreter`, set `environment:` explicitly, use `ANSIBLE_KEEP_REMOTE_FILES=1` and run the module by hand.

**45. How do you handle hosts that are unreachable mid-run?**
`UNREACHABLE` is distinct from `FAILED`. Hosts are dropped from the play and listed in the recap; use `ansible-playbook --limit @site.retry` style re-runs, `wait_for_connection` after reboots, and `any_errors_fatal` or `max_fail_percentage` to abort when too many go away.
```yaml
- ansible.builtin.reboot:
    reboot_timeout: 600
```

**46. How do you patch 200 servers behind a load balancer with no downtime?**
`serial: 10%`, drain each host from the LB (`delegate_to` the LB or cloud API), update packages, `reboot` module, health check with `until/retries`, re-add to LB, and `max_fail_percentage: 0` or small so a bad patch stops after the first batch.
**Follow-up:** Handle kernel livepatch, maintenance windows, and a rollback plan (snapshots or the previous AMI).

**47. Explain how to write a custom module, plugin, or filter.**
Modules are Python scripts (using `AnsibleModule`) that take JSON args and return JSON with `changed`, `failed`, and `msg`, placed in `library/` or a collection. Filters live in `filter_plugins/`. Support `check_mode` and keep them idempotent.
**Opinion:** Search for an existing module or collection first; a custom module is a maintenance cost.

**48. How do you manage Windows hosts with Ansible?**
Connect with WinRM (or SSH) using `ansible_connection: winrm`, modules from `ansible.windows` and `community.windows` (`win_feature`, `win_service`, `win_copy`), and PowerShell-based modules.
**Gotchas:** Kerberos or NTLM setup, certificate validation, and double-hop credential delegation.

**49. Compare Ansible with Terraform, Puppet, and Chef. When would you pick each?**
Terraform provisions infrastructure with state; Ansible configures systems and orchestrates procedures without agents or state; Puppet and Chef are agent-based, pull-model, continuous-enforcement tools with a DSL.
**Pick:** Terraform for cloud resources, Ansible for config and deployment steps, Puppet/Chef for large fleets that need continuous convergence. In containers/Kubernetes, config moves into images and manifests.

**50. Your production playbook just misconfigured many servers. How do you respond and prevent it?**
Stop the run, limit the blast radius (identify affected hosts from the recap), restore with the previous known-good version of the playbook or an image/snapshot, and run `--check --diff` before re-applying. Do a blameless post-mortem.
**Prevent:** `serial` with a canary batch, `max_fail_percentage`, `validate:` on config templates, staging runs, approval gates, `--check` in CI, version-pinned roles, and idempotency tests with Molecule.

---

## References

- [Ansible Documentation](https://docs.ansible.com/)
- [Ansible Module Index](https://docs.ansible.com/ansible/latest/collections/index_module.html)
- [Ansible Galaxy](https://galaxy.ansible.com/)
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
