<h1 align="center">Terraform Learning Notes</h1>

<p align="center">
  A personal collection of Terraform commands, concepts,<br>
  and notes gathered while learning Infrastructure as Code.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform">
  <img src="https://img.shields.io/badge/HCL-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" alt="HCL">
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/badge/DevOps-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" alt="DevOps">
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
  <a href="../6. Kubernetes/README.md"><b>Kubernetes Notes</b></a>
  &nbsp;·&nbsp;
  <a href="../8. Ansible/README.md"><b>Ansible Notes</b></a>
  &nbsp;·&nbsp;
  <a href="../9. ArgoCD/README.md"><b>ArgoCD Notes</b></a>
</p>

---

> **[Common Interview Questions](#common-interview-questions)** | 50 Terraform interview questions (10 Easy, 20 Medium, 20 Hard) for DevOps / Cloud Engineer roles.

## Table of Contents

- [Introduction](#introduction)
- [Terraform Commands](#terraform-commands)
- [Terraform Fundamentals](#terraform-fundamentals)
  - [One Shot Revision](#one-shot-revision)
  - [What is Terraform?](#what-is-terraform)
  - [Terraform vs Other IaC Tools](#terraform-vs-other-iac-tools)
  - [How Terraform Works](#how-terraform-works)
  - [HCL Basics](#hcl-basics)
- [Terraform Basics](#terraform-basics)
  - [One Shot Revision](#one-shot-revision-1)
  - [Install Terraform](#install-terraform)
  - [Terraform Workflow](#terraform-workflow)
  - [Providers](#providers)
  - [Resources](#resources)
  - [Variables and Outputs](#variables-and-outputs)
  - [Terraform State](#terraform-state)
- [Terraform Intermediate](#terraform-intermediate)
  - [One Shot Revision](#one-shot-revision-2)
  - [Data Sources](#data-sources)
  - [Locals](#locals)
  - [Meta-Arguments](#meta-arguments)
  - [Expressions and Functions](#expressions-and-functions)
  - [Dynamic Blocks](#dynamic-blocks)
  - [Modules](#modules)
  - [Workspaces](#workspaces)
  - [Provisioners](#provisioners)
  - [Terraform in CI/CD](#terraform-in-cicd)
  - [Best Practices](#best-practices)
- [Conclusion](#conclusion)
- [Common Interview Questions](#common-interview-questions)
- [References](#references)

---

## Introduction

Brief notes about Terraform — the open-source Infrastructure as Code tool by HashiCorp that lets you define and provision infrastructure using a declarative configuration language.

- **Focus:** Writing, planning, and applying infrastructure configurations with Terraform.
- **Scope:** Providers → Resources → Variables → Outputs → State → Modules → Workspaces.
- **Goal:** Build strong Terraform fundamentals for DevOps interview prep and day-to-day IaC workflows.

**Learn from the official source:**

→ [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)

---

## Terraform Commands

Terraform's primary CLI is `terraform` — it lets you initialize, plan, apply, and destroy infrastructure. Every command follows the pattern `terraform <subcommand> [options]`. Common subcommands: `init`, `plan`, `apply`, `destroy`, `validate`, `fmt`, `show`, `state`.

For the full list of commands and flags, see the **[Terraform CLI Reference →](https://developer.hashicorp.com/terraform/cli/commands)**

---

## Terraform Fundamentals

Before writing any `.tf` file, it helps to build a clear mental picture of what Terraform is, why it exists, and how its core pieces fit together. This section is the "story" behind every command in the rest of the notes.

### One Shot Revision

| Topic | Short Description |
| ----- | ----------------- |
| [What is Terraform?](#what-is-terraform) | Open-source IaC tool that provisions infrastructure declaratively |
| [Terraform vs Other IaC Tools](#terraform-vs-other-iac-tools) | Terraform is cloud-agnostic; CloudFormation is AWS-only; Ansible is config mgmt |
| [How Terraform Works](#how-terraform-works) | Write HCL → Plan changes → Apply changes → State tracks reality |
| [HCL Basics](#hcl-basics) | HashiCorp Configuration Language — blocks, arguments, expressions, and types |

### What is Terraform?

**In one sentence:** Terraform is an open-source Infrastructure as Code tool that lets you define cloud and on-prem resources in human-readable configuration files and manage their full lifecycle.

Without an IaC tool, provisioning infrastructure means clicking through cloud consoles, running ad-hoc CLI commands, or writing fragile shell scripts — all of which are hard to version, review, and repeat. Terraform solves this by declaring the **desired state** of your infrastructure in `.tf` files and reconciling the current state to match.

**Problem → Solution Flow:**

```
Without Terraform:
  New Environment → Manual console clicks → Error-prone, slow
  Config Drift → Unknown differences between envs → Debugging pain
  Team Collaboration → No audit trail → "Who changed what?"

With Terraform:
  New Environment → terraform apply → Infrastructure in minutes
         ↓
  Config Drift → terraform plan → Shows exact diff before any change
         ↓
  Team Collaboration → Git history + state file → Full audit trail
         ↓
  Destroy When Done → terraform destroy → Zero leftover costs
```

**Why it matters for DevOps:**

- **Declarative** — describe what you want, not how to build it. Terraform figures out the order and method.
- **Cloud-agnostic** — one tool for AWS, Azure, GCP, Kubernetes, Datadog, GitHub, and hundreds more via providers.
- **State management** — Terraform tracks what it has built in a state file, enabling safe incremental changes.
- **Plan before apply** — `terraform plan` shows a diff of changes before anything is touched in production.
- **Idempotent** — running `apply` twice with the same config produces the same result; no duplicate resources.

**Name origin:** "Terraform" is a science-fiction term meaning to reshape a planet's environment — fitting for reshaping cloud infrastructure.

---

### Terraform vs Other IaC Tools

Terraform is not the only IaC tool. Understanding where it fits helps you pick the right tool for the job.

**Tool Comparison:**

```
┌─────────────────────────────────────────────────────────────────┐
│                     IaC Tool Landscape                          │
├─────────────────┬───────────────┬───────────────┬──────────────┤
│   Terraform     │ CloudFormation│    Ansible    │    Pulumi    │
│  (HashiCorp)    │    (AWS)      │  (Red Hat)    │   (Pulumi)   │
├─────────────────┼───────────────┼───────────────┼──────────────┤
│ Cloud-agnostic  │ AWS-only      │ Cloud-agnostic│ Cloud-agnostic│
│ Declarative     │ Declarative   │ Procedural    │ Imperative   │
│ HCL language    │ JSON/YAML     │ YAML playbooks│ Python/TS/Go │
│ State file      │ Stack drift   │ No state file │ State file   │
│ Infrastructure  │ Infrastructure│ Config mgmt + │ Infrastructure│
│ provisioning    │ provisioning  │ orchestration │ provisioning  │
└─────────────────┴───────────────┴───────────────┴──────────────┘
```

| Aspect | Terraform | CloudFormation | Ansible |
| ------ | --------- | -------------- | ------- |
| **Scope** | Multi-cloud infrastructure | AWS infrastructure only | Configuration management + infrastructure |
| **Language** | HCL (HashiCorp Config Language) | JSON or YAML | YAML playbooks |
| **Style** | Declarative | Declarative | Procedural |
| **State** | State file (local or remote) | AWS manages stack state | Stateless (checks live system) |
| **Best for** | Provisioning cloud resources across any provider | AWS-native teams who want deep AWS integration | Configuring software on existing servers |
| **Learning curve** | Moderate | Moderate | Low |

**Mental model:** Use Terraform to spin up the cloud resources (VPCs, EC2, RDS); use Ansible to configure the software on top (install Nginx, deploy app). They complement each other.

---

### How Terraform Works

Terraform's core loop is: **Write → Plan → Apply → (repeat) → Destroy**.

**The Terraform Workflow:**

```
┌──────────────────────────────────────────────────────────────┐
│                    Terraform Workflow                        │
│                                                              │
│   1. WRITE                                                   │
│      .tf files define desired state                          │
│      (providers, resources, variables, outputs)              │
│             │                                                │
│             ▼                                                │
│   2. INIT  (terraform init)                                  │
│      Downloads provider plugins                              │
│      Sets up backend for state storage                       │
│             │                                                │
│             ▼                                                │
│   3. PLAN  (terraform plan)                                  │
│      Reads current state file                                │
│      Calls provider APIs to check real infrastructure        │
│      Shows diff: what will be created / changed / destroyed  │
│             │                                                │
│             ▼                                                │
│   4. APPLY (terraform apply)                                 │
│      Executes the plan                                       │
│      Calls cloud APIs to make changes                        │
│      Updates state file to reflect new reality               │
│             │                                                │
│             ▼                                                │
│   5. DESTROY (terraform destroy)  ← when done               │
│      Removes all managed resources                           │
│      Clears state file                                       │
└──────────────────────────────────────────────────────────────┘
```

**Three-Way Reconciliation:**

Terraform always compares three things before making a change:

```
┌──────────────┐     ┌──────────────┐     ┌──────────────────┐
│  .tf config  │     │  State file  │     │  Real cloud infra │
│ (desired)    │ vs  │ (last known) │ vs  │  (actual)         │
└──────────────┘     └──────────────┘     └──────────────────┘
        │                   │                      │
        └───────────────────┴──────────────────────┘
                            │
                     terraform plan
                     (shows the diff)
                            │
                     terraform apply
                     (closes the gap)
```

---

### HCL Basics

HCL (**H**ashiCorp **C**onfiguration **L**anguage) is the language Terraform configuration is written in. It is designed to be both human-readable and machine-parseable.

**File structure:**

```
project/
├── main.tf           ← resource definitions
├── variables.tf      ← input variable declarations
├── outputs.tf        ← output value declarations
├── provider.tf       ← provider configuration
├── terraform.tfvars  ← variable values (not committed)
└── .terraform/       ← downloaded plugins (git-ignored)
```

**Block syntax:**

Every HCL construct is a **block**:

```hcl
<block_type> "<type_label>" "<name_label>" {
  argument = value
}
```

**The four most important block types:**

```hcl
# 1. terraform block — backend and version constraints
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

# 2. provider block — configure a cloud provider
provider "aws" {
  region = "us-east-1"
}

# 3. resource block — declare an infrastructure object
resource "aws_instance" "web_server" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
}

# 4. output block — expose values after apply
output "instance_ip" {
  value = aws_instance.web_server.public_ip
}
```

**HCL data types:**

| Type | Example |
| ---- | ------- |
| `string` | `"us-east-1"` |
| `number` | `3`, `1.5` |
| `bool` | `true`, `false` |
| `list` | `["a", "b", "c"]` |
| `map` | `{ key = "value" }` |
| `object` | `{ name = string, age = number }` |

**References and expressions:**

```hcl
# Reference another resource's attribute
subnet_id = aws_subnet.main.id

# Use a variable
instance_type = var.instance_type

# String interpolation
name = "server-${var.environment}"

# Conditional expression
instance_type = var.environment == "prod" ? "t3.large" : "t3.micro"
```

---

## Terraform Basics

Hands-on foundation — from installing Terraform to managing your first resource. Every concept from the Fundamentals section becomes concrete here.

### One Shot Revision

| Topic | Short Description |
| ----- | ----------------- |
| [Install Terraform](#install-terraform) | Install the Terraform CLI on macOS, Linux, or Windows |
| [Terraform Workflow](#terraform-workflow) | `init` → `plan` → `apply` → `destroy` — the core four commands |
| [Providers](#providers) | Plugins that talk to cloud APIs; must be declared and initialized |
| [Resources](#resources) | The building blocks of infrastructure — EC2, S3, VPC, and more |
| [Variables and Outputs](#variables-and-outputs) | Pass values in with variables; expose values out with outputs |
| [Terraform State](#terraform-state) | How Terraform tracks what it has built — local vs remote state |

### Install Terraform

**Install Terraform CLI:**

```
┌─────────────────────────────────────┐
│  Choose Your Platform               │
├─────────────────────────────────────┤
│                                     │
├─ macOS (Homebrew)                   │
│  └─ brew tap hashicorp/tap          │
│     └─ brew install hashicorp/tap/terraform │
│                                     │
├─ Linux (apt)                        │
│  └─ Add HashiCorp GPG key & repo    │
│     └─ apt-get install terraform    │
│                                     │
├─ Any OS (binary download)           │
│  └─ Download zip from releases page │
│     └─ Unzip and move to PATH       │
│                                     │
└─────────────────────────────────────┘
```

**macOS:**

```bash
brew tap hashicorp/tap
brew install hashicorp/tap/terraform
```

**Linux (Ubuntu/Debian):**

```bash
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] \
  https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
  sudo tee /etc/apt/sources.list.d/hashicorp.list

sudo apt update && sudo apt install terraform
```

**Verify installation:**

```bash
terraform version
# Terraform v1.x.x
# on linux_amd64
```

---

### Terraform Workflow

The four core commands make up every Terraform operation.

**Core Workflow Flow:**

```
Write .tf files
      │
      ▼
terraform init
  ├─ Downloads provider plugins into .terraform/
  ├─ Sets up backend (where state is stored)
  └─ Run once per project, or when providers change
      │
      ▼
terraform plan
  ├─ Reads .tf files + state file
  ├─ Calls provider APIs to check current reality
  ├─ Prints what will be (+) created, (~) changed, (-) destroyed
  └─ Safe to run anytime — makes NO changes
      │
      ▼
terraform apply
  ├─ Shows plan output, asks for confirmation
  ├─ Creates/updates/destroys resources via provider APIs
  └─ Updates state file to reflect new reality
      │
      ▼
terraform destroy   ← when you want to tear everything down
  ├─ Shows destruction plan, asks for confirmation
  └─ Deletes all resources managed by this config
```

**`terraform init`**

Prepares the working directory. Must be the first command you run.

```bash
terraform init
```

**`terraform validate`**

Checks your `.tf` files for syntax errors without contacting any APIs.

```bash
terraform validate
# Success! The configuration is valid.
```

**`terraform fmt`**

Formats `.tf` files to the canonical style. Run before committing.

```bash
terraform fmt           # format files in the current directory
terraform fmt -recursive  # format all subdirectories too
```

**`terraform plan`**

Shows a preview of changes. Use the `-out` flag to save the plan for a later apply.

```bash
terraform plan
terraform plan -out=tfplan        # save plan to a file
terraform plan -var="env=prod"    # override a variable
```

**Reading plan output:**

```
+ resource "aws_instance" "web_server"    ← will be CREATED
~ resource "aws_security_group" "main"    ← will be UPDATED in-place
- resource "aws_s3_bucket" "old"          ← will be DESTROYED
-/+ resource "aws_instance" "db"          ← will be DESTROYED then re-created
```

**`terraform apply`**

Executes the plan. Use `-auto-approve` only in CI/CD pipelines.

```bash
terraform apply                   # interactive — shows plan, asks for yes/no
terraform apply tfplan             # apply a saved plan (no confirmation needed)
terraform apply -auto-approve      # skip confirmation (use with care)
terraform apply -var="env=prod"    # pass a variable
```

**`terraform destroy`**

Destroys all infrastructure managed by the current configuration.

```bash
terraform destroy                  # interactive — shows destruction plan, asks for yes/no
terraform destroy -auto-approve    # skip confirmation
terraform destroy -target=aws_instance.web_server   # destroy a specific resource only
```

---

### Providers

Providers are plugins that give Terraform the ability to interact with specific APIs — AWS, Azure, GCP, GitHub, Kubernetes, and hundreds more.

**Provider Architecture:**

```
Your .tf config
      │
      ▼
Terraform Core
      │
      │  provider "aws" { ... }
      ▼
┌─────────────────┐
│  AWS Provider   │  ← downloaded during terraform init
│  (plugin)       │
└────────┬────────┘
         │  API calls (AWS SDK)
         ▼
   AWS Cloud APIs
   (EC2, S3, RDS, VPC, ...)
```

**Declaring a provider:**

```hcl
# provider.tf

terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"   # registry.terraform.io/hashicorp/aws
      version = "~> 5.0"          # any 5.x version
    }
  }
}

provider "aws" {
  region = "us-east-1"
}
```

**Provider authentication (AWS):**

Terraform uses the same credential chain as the AWS CLI:

```bash
# Option 1: environment variables (recommended for CI/CD)
export AWS_ACCESS_KEY_ID="AKIAIOSFODNN7EXAMPLE"
export AWS_SECRET_ACCESS_KEY="wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"

# Option 2: AWS CLI config (~/.aws/credentials) — works automatically
aws configure

# Option 3: IAM role (best for EC2/ECS/Lambda — no keys needed)
# Terraform picks up the instance/task role automatically
```

**Multiple providers (e.g., multi-region):**

```hcl
provider "aws" {
  region = "us-east-1"
  alias  = "us_east"
}

provider "aws" {
  region = "eu-west-1"
  alias  = "eu_west"
}

resource "aws_instance" "us_server" {
  provider      = aws.us_east
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
}
```

---

### Resources

Resources are the most important building block in Terraform. Each resource block describes one infrastructure object.

**Resource Block Anatomy:**

```hcl
resource "<provider>_<type>" "<local_name>" {
  # arguments configure the resource
  argument = value
}
```

```
resource "aws_instance" "web_server" {
    │           │             │
    │           │             └── local name — used to reference this resource
    │           └────────────── resource type — aws_instance from the AWS provider
    └────────────────────────── "resource" keyword
```

**Common AWS resources:**

```hcl
# EC2 instance
resource "aws_instance" "web_server" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"

  tags = {
    Name        = "web-server"
    Environment = "dev"
  }
}

# S3 bucket
resource "aws_s3_bucket" "assets" {
  bucket = "my-assets-bucket-2024"

  tags = {
    Environment = "dev"
  }
}

# VPC
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true

  tags = {
    Name = "main-vpc"
  }
}

# Security group
resource "aws_security_group" "web" {
  name   = "web-sg"
  vpc_id = aws_vpc.main.id    # reference to another resource

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

**Resource references (implicit dependencies):**

When one resource references another, Terraform automatically creates a dependency and applies them in the correct order:

```hcl
resource "aws_subnet" "main" {
  vpc_id     = aws_vpc.main.id       # depends on aws_vpc.main
  cidr_block = "10.0.1.0/24"
}

resource "aws_instance" "web" {
  subnet_id = aws_subnet.main.id     # depends on aws_subnet.main
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
}

# Terraform builds: vpc → subnet → instance (correct order)
```

**Explicit dependency (`depends_on`):**

Use when the dependency isn't expressed through attribute references:

```hcl
resource "aws_instance" "app" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"

  depends_on = [aws_iam_role_policy.app_policy]
}
```

---

### Variables and Outputs

Variables parameterize your configuration; outputs expose values after apply.

**Variables:**

```hcl
# variables.tf

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t2.micro"
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  # no default — must be provided
}

variable "allowed_cidrs" {
  description = "List of CIDRs allowed to access the instance"
  type        = list(string)
  default     = ["10.0.0.0/8"]
}
```

**Providing variable values:**

```bash
# 1. terraform.tfvars file (auto-loaded)
environment   = "dev"
instance_type = "t3.micro"

# 2. Command-line flag
terraform apply -var="environment=prod"

# 3. Environment variable (TF_VAR_ prefix)
export TF_VAR_environment=prod
terraform apply

# 4. Interactive prompt — if no value is provided, Terraform asks
```

**Using variables in config:**

```hcl
# main.tf

resource "aws_instance" "app" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = var.instance_type     # reference with var.<name>

  tags = {
    Environment = var.environment
  }
}
```

**Outputs:**

Outputs expose values after `apply` — useful for consuming values in scripts or passing them between Terraform modules.

```hcl
# outputs.tf

output "instance_public_ip" {
  description = "Public IP of the web server"
  value       = aws_instance.app.public_ip
}

output "instance_id" {
  description = "EC2 instance ID"
  value       = aws_instance.app.id
}

output "s3_bucket_name" {
  description = "Name of the S3 bucket"
  value       = aws_s3_bucket.assets.id
  sensitive   = false
}

# Mark sensitive outputs — Terraform won't print them in plain text
output "db_password" {
  value     = random_password.db.result
  sensitive = true
}
```

**Viewing outputs:**

```bash
terraform output                        # show all outputs
terraform output instance_public_ip     # show a specific output
terraform output -json                  # output in JSON (useful for scripting)
```

---

### Terraform State

The state file (`terraform.tfstate`) is Terraform's record of what infrastructure it has built. It maps your `.tf` configuration to the real resources in the cloud.

**Why state matters:**

```
.tf config            State file            Real Cloud
(desired)        ←→  (last known)  ←→      (actual)

terraform plan reads all three and shows the diff.
terraform apply closes the gap and updates the state.
```

**State file basics:**

```bash
terraform show                    # human-readable view of current state
terraform state list              # list all resources in state
terraform state show aws_instance.web_server   # show state for one resource
```

**State file location:**

By default, the state file is stored locally as `terraform.tfstate`. This works for solo projects but is dangerous for teams (no locking, no sharing).

**Remote state (recommended for teams):**

Store state in S3 + DynamoDB for locking:

```hcl
# backend.tf

terraform {
  backend "s3" {
    bucket         = "my-terraform-state-bucket"
    key            = "project/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"     # for state locking
    encrypt        = true
  }
}
```

**State operations:**

```bash
# Move a resource to a new address (after renaming in config)
terraform state mv aws_instance.old_name aws_instance.new_name

# Remove a resource from state without destroying it
# (use when you want Terraform to stop managing something)
terraform state rm aws_instance.web_server

# Import existing infrastructure into state
# (use when you have resources that were created outside Terraform)
terraform import aws_instance.web_server i-1234567890abcdef0
```

**Important notes:**

- **Never edit the state file manually** — use `terraform state` commands.
- **Always use remote state** when working in a team — prevents concurrent apply conflicts.
- **State contains secrets** — store it encrypted and restrict access (IAM policies on S3).
- **Back up state** — enable versioning on the S3 bucket used for state storage.

---

## Terraform Intermediate

Real projects are never a single `main.tf`. This section covers the features you use to make configurations dynamic, reusable, and safe for teams: data sources, locals, meta-arguments, expressions, dynamic blocks, modules, workspaces, provisioners, and CI/CD.

### One Shot Revision

| Topic | Short Description |
| ----- | ----------------- |
| [Data Sources](#data-sources) | Read-only lookups of existing infrastructure (AMIs, VPCs, remote state) |
| [Locals](#locals) | Named expressions computed once and reused inside a module |
| [Meta-Arguments](#meta-arguments) | `count`, `for_each`, `depends_on`, `provider`, `lifecycle` - work on any resource |
| [Expressions and Functions](#expressions-and-functions) | Conditionals, `for` expressions, splat, and built-in functions |
| [Dynamic Blocks](#dynamic-blocks) | Generate repeated nested blocks from a collection |
| [Modules](#modules) | Reusable packages of resources with inputs and outputs |
| [Workspaces](#workspaces) | Multiple state files from one configuration |
| [Provisioners](#provisioners) | Run scripts on a resource after creation - a last resort |
| [Terraform in CI/CD](#terraform-in-cicd) | Automated plan/apply pipelines, drift detection, policy checks |
| [Best Practices](#best-practices) | Layout, naming, versioning, security habits that scale |

---

### Data Sources

A **resource** creates and manages infrastructure. A **data source** only *reads* information about something that already exists - it never creates, changes, or destroys anything.

```hcl
# Look up the latest Amazon Linux 2023 AMI instead of hard-coding an ID
data "aws_ami" "al2023" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-*-x86_64"]
  }
}

# Look up an existing VPC by tag
data "aws_vpc" "main" {
  tags = { Name = "prod-vpc" }
}

resource "aws_instance" "web" {
  ami       = data.aws_ami.al2023.id          # data.<type>.<name>.<attribute>
  subnet_id = data.aws_subnet.private.id
}
```

**Common data sources:**

| Data source | Use |
| ----------- | --- |
| `aws_ami` | Latest AMI matching a filter |
| `aws_availability_zones` | List AZs in the current Region |
| `aws_caller_identity` | Current account ID and ARN |
| `aws_iam_policy_document` | Build IAM policy JSON in HCL (no raw JSON strings) |
| `aws_secretsmanager_secret_version` | Read a secret at plan time |
| `terraform_remote_state` | Read outputs from another configuration's state |

**Reading another stack's outputs:**

```hcl
data "terraform_remote_state" "network" {
  backend = "s3"
  config = {
    bucket = "my-terraform-state-bucket"
    key    = "network/terraform.tfstate"
    region = "us-east-1"
  }
}

# Use the VPC ID exported by the network stack
vpc_id = data.terraform_remote_state.network.outputs.vpc_id
```

**DevOps angle:** Data sources are how you split infrastructure into layers (network, data, app) with separate state files and separate blast radius. Hard-coding IDs (`ami-0abc...`, `vpc-123...`) breaks across Regions and accounts; data sources keep configs portable. Be aware that `terraform_remote_state` exposes the entire remote state to the reader, so many teams prefer SSM Parameter Store or explicit outputs published via a data source.

---

### Locals

**Local values** are named expressions evaluated once. Think of them as variables internal to a module: they cannot be set from outside, only computed.

```hcl
locals {
  env        = terraform.workspace == "prod" ? "prod" : "dev"
  name_prefix = "${var.project}-${local.env}"

  common_tags = {
    Project     = var.project
    Environment = local.env
    ManagedBy   = "terraform"
  }
}

resource "aws_s3_bucket" "logs" {
  bucket = "${local.name_prefix}-logs"
  tags   = local.common_tags
}
```

| | `variable` | `local` |
| - | ---------- | ------- |
| Set by | Caller (tfvars, CLI, env) | Expression inside the module |
| Purpose | Module input | Avoid repeating an expression |
| Can reference other values | No (only defaults) | Yes - other locals, variables, resources |

**Rule of thumb:** use a `local` when the same expression appears more than twice; avoid over-using them, since excessive indirection makes configs harder to read.

---

### Meta-Arguments

Meta-arguments are special arguments available on **every** resource (and most on modules), regardless of provider.

#### `count`

Creates N copies of a resource, indexed by number.

```hcl
resource "aws_instance" "web" {
  count         = 3
  ami           = data.aws_ami.al2023.id
  instance_type = "t3.micro"
  tags          = { Name = "web-${count.index}" }
}

# Reference: aws_instance.web[0].id   or   aws_instance.web[*].id
```

Conditional creation is the most common good use of `count`:

```hcl
resource "aws_eip" "this" {
  count = var.create_eip ? 1 : 0
}
```

#### `for_each`

Creates one instance per element of a **map** or **set**, indexed by key.

```hcl
variable "buckets" {
  default = {
    logs    = "private"
    backups = "private"
    assets  = "public-read"
  }
}

resource "aws_s3_bucket" "this" {
  for_each = var.buckets
  bucket   = "myorg-${each.key}"
  tags     = { Access = each.value }
}

# Reference: aws_s3_bucket.this["logs"].arn
```

#### `count` vs `for_each` - the classic interview topic

| | `count` | `for_each` |
| - | ------- | ---------- |
| Index | Integer (`[0]`, `[1]`) | Key (`["logs"]`) |
| Removing a middle item | **Shifts indexes** - Terraform destroys and recreates everything after it | Only the removed key is destroyed |
| Input type | Number | Map or set of strings |
| Best for | On/off toggles (`0` or `1`), identical copies | Distinct named resources |

```
count = ["a","b","c"]  ->  [0]=a [1]=b [2]=c
remove "a"             ->  [0]=b [1]=c   (b and c are DESTROYED and recreated)

for_each = {a,b,c}     ->  ["a"] ["b"] ["c"]
remove "a"             ->  only ["a"] is destroyed
```

**Gotcha:** `for_each` keys must be known at plan time. You cannot feed it a value that is only known after apply (such as another resource's generated ID); use a static key and reference the ID in the value instead.

#### `depends_on`

Forces an explicit dependency when Terraform cannot detect it from references (for example, an IAM policy that must exist before an app starts, but is never referenced).

```hcl
resource "aws_instance" "app" {
  # ...
  depends_on = [aws_iam_role_policy.app_access]
}
```

Use sparingly - it makes the graph more conservative and can cause unnecessary replacements.

#### `provider`

Selects a non-default provider configuration (alias), which is how you manage multiple Regions or accounts.

```hcl
provider "aws" {
  region = "us-east-1"
}

provider "aws" {
  alias  = "singapore"
  region = "ap-southeast-1"
}

resource "aws_s3_bucket" "dr" {
  provider = aws.singapore
  bucket   = "myorg-dr-backups"
}
```

#### `lifecycle`

Controls how Terraform creates, updates, and destroys a resource.

```hcl
resource "aws_instance" "db" {
  ami           = data.aws_ami.al2023.id
  instance_type = "m5.large"

  lifecycle {
    create_before_destroy = true      # build the replacement first (zero downtime)
    prevent_destroy       = true      # error on any plan that would destroy it
    ignore_changes        = [tags, user_data]   # ignore drift on these attributes
    replace_triggered_by  = [aws_launch_template.app.latest_version]
  }
}
```

| Setting | Use it for |
| ------- | ---------- |
| `create_before_destroy` | Zero-downtime replacement (ASG launch templates, certificates) |
| `prevent_destroy` | Guard databases, state buckets, KMS keys against accidents |
| `ignore_changes` | Attributes changed by something else (autoscaler's `desired_capacity`, console tags) |
| `replace_triggered_by` | Force replacement when another resource changes |
| `precondition` / `postcondition` | Validate assumptions (for example, the AMI is the expected architecture) |

**Interview angle:** `prevent_destroy` does not protect you from `terraform state rm` or deleting the block from config (Terraform then has nothing to guard). Combine it with S3 versioning, deletion protection on the resource itself (`deletion_protection = true` on RDS), and restricted IAM.

---

### Expressions and Functions

#### Conditionals and `for` expressions

```hcl
# Conditional (ternary)
instance_type = var.env == "prod" ? "m5.large" : "t3.micro"

# for expression -> list
upper_names = [for n in var.names : upper(n)]

# for expression -> map, with a filter
public_buckets = { for k, v in var.buckets : k => v if v == "public-read" }

# Splat - collect one attribute from every instance
instance_ids = aws_instance.web[*].id
```

#### Frequently used functions

| Category | Functions |
| -------- | --------- |
| String | `format`, `join`, `split`, `replace`, `lower`, `upper`, `trimspace` |
| Collection | `length`, `merge`, `concat`, `flatten`, `lookup`, `keys`, `values`, `toset`, `zipmap` |
| Numeric | `min`, `max`, `ceil` |
| Encoding | `jsonencode`, `jsondecode`, `base64encode`, `yamlencode` |
| Filesystem | `file`, `templatefile`, `fileexists` |
| Network | `cidrsubnet`, `cidrhost` |
| Type | `try`, `can`, `coalesce`, `tostring`, `tolist` |

```hcl
# Carve /24 subnets out of a /16 automatically
subnet_cidrs = [for i in range(3) : cidrsubnet("10.0.0.0/16", 8, i)]
# ["10.0.0.0/24", "10.0.1.0/24", "10.0.2.0/24"]

# Render a user-data script from a template
user_data = templatefile("${path.module}/init.sh.tftpl", { app_port = 8080 })
```

Try any function interactively with `terraform console`:

```bash
terraform console
> cidrsubnet("10.0.0.0/16", 8, 2)
"10.0.2.0/24"
```

#### Variable validation

```hcl
variable "env" {
  type        = string
  description = "Deployment environment"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.env)
    error_message = "env must be dev, staging, or prod."
  }
}
```

---

### Dynamic Blocks

Some resources contain repeatable nested blocks (security group `ingress`, IAM policy statements, ASG tags). A **dynamic block** generates them from a collection instead of copy-pasting.

```hcl
variable "ingress_ports" {
  default = [80, 443, 8080]
}

resource "aws_security_group" "web" {
  name   = "web-sg"
  vpc_id = data.aws_vpc.main.id

  dynamic "ingress" {
    for_each = var.ingress_ports
    content {
      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }
}
```

Inside `content`, the iterator is named after the block label (`ingress.key`, `ingress.value`).

**When not to use it:** dynamic blocks hurt readability. Use them when the number of blocks is genuinely variable; for two fixed rules, write two blocks. Prefer the standalone `aws_vpc_security_group_ingress_rule` resources with `for_each` for security groups, which avoids inline-rule conflicts.

---

### Modules

A **module** is a directory of `.tf` files that can be called from other configurations. Every Terraform configuration is already a module (the **root module**); modules it calls are **child modules**.

**Why modules:** reuse, consistency (one reviewed VPC pattern for every team), encapsulation, and smaller blast radius per change.

**Standard layout:**

```
project/
├── main.tf              # root module - calls child modules
├── variables.tf
├── outputs.tf
├── providers.tf
└── modules/
    └── vpc/
        ├── main.tf      # resources
        ├── variables.tf # inputs
        ├── outputs.tf   # outputs
        └── README.md
```

**Defining inputs and outputs (`modules/vpc`):**

```hcl
# modules/vpc/variables.tf
variable "cidr_block" { type = string }
variable "name"       { type = string }

# modules/vpc/main.tf
resource "aws_vpc" "this" {
  cidr_block = var.cidr_block
  tags       = { Name = var.name }
}

# modules/vpc/outputs.tf
output "vpc_id" { value = aws_vpc.this.id }
```

**Calling the module (root):**

```hcl
module "vpc" {
  source     = "./modules/vpc"
  cidr_block = "10.0.0.0/16"
  name       = "prod"
}

resource "aws_subnet" "app" {
  vpc_id     = module.vpc.vpc_id        # module.<name>.<output>
  cidr_block = "10.0.1.0/24"
}
```

**Module sources:**

```hcl
source = "./modules/vpc"                                   # local path
source = "terraform-aws-modules/vpc/aws"                   # public registry
source = "git::https://github.com/org/modules.git//vpc?ref=v1.4.0"   # git, pinned
source = "s3::https://s3.amazonaws.com/bucket/vpc.zip"     # S3
```

**Always pin versions:**

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"        # allow 5.x, block 6.0
}
```

Run `terraform init` (or `terraform get`) after adding or changing a module source.

**Module design rules:**

- Keep modules **small and focused** (a VPC, an RDS instance) - not "the whole company in one module".
- Expose only what callers need; sensible defaults for everything else.
- Do not configure providers inside child modules; pass them in (`providers = { aws = aws.singapore }`).
- Use `for_each` / `count` on `module` blocks to stamp out many copies.
- Version and publish internal modules via a private registry or tagged Git repos.

**DevOps angle:** In production the question is rarely "how do I write a module" and more "how do I roll out a module change safely". Answer: semantic versioning, pin consumers to a tag, upgrade environments one at a time (dev, staging, prod), and read the plan carefully, since a module upgrade can silently rename resources and trigger replacement (use `moved` blocks to prevent that).

**Refactoring without destroying: `moved` blocks**

```hcl
moved {
  from = aws_instance.web
  to   = module.compute.aws_instance.web
}
```

This records the rename in code so every teammate and pipeline applies it identically, unlike a manual `terraform state mv`.

---

### Workspaces

A **workspace** is a separate state file under the same backend and the same configuration. Every configuration starts in the `default` workspace.

```bash
terraform workspace list              # show workspaces (* marks current)
terraform workspace new staging       # create and switch
terraform workspace select prod       # switch
terraform workspace show              # print current
terraform workspace delete staging    # delete (must be empty)
```

```hcl
# Use the workspace name in config
resource "aws_instance" "web" {
  instance_type = terraform.workspace == "prod" ? "m5.large" : "t3.micro"
  tags          = { Environment = terraform.workspace }
}
```

With an S3 backend, state for non-default workspaces is stored at `env:/<workspace>/<key>`.

**Workspaces vs separate directories / backends:**

| | Workspaces | Separate directories (or repos) per env |
| - | ---------- | --------------------------------------- |
| Code | One copy | Shared via modules, thin per-env roots |
| State isolation | Same backend and credentials | Different backends, accounts, IAM |
| Risk | Easy to `apply` in the wrong workspace | Explicit, harder to mix up |
| Fits | Short-lived copies (feature branches, test envs) | Long-lived dev / staging / prod |

**Interview angle:** Workspaces are **not** a security boundary. A prod workspace shares the backend and credentials with dev. The common production answer is one root directory per environment (or per account) calling shared modules, with a `terraform.tfvars` each, and often separate AWS accounts. Terraform Cloud "workspaces" are a different thing: each is a full, isolated workspace with its own variables, state, and access control.

---

### Provisioners

Provisioners run scripts on a resource (or locally) after it is created or before it is destroyed.

```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.al2023.id
  instance_type = "t3.micro"

  provisioner "remote-exec" {
    inline = ["sudo dnf install -y nginx", "sudo systemctl enable --now nginx"]
    connection {
      type        = "ssh"
      user        = "ec2-user"
      private_key = file("~/.ssh/id_rsa")
      host        = self.public_ip
    }
  }

  provisioner "local-exec" {
    command = "echo ${self.public_ip} >> inventory.txt"
  }
}
```

| Type | Runs | Typical use |
| ---- | ---- | ----------- |
| `local-exec` | On the machine running Terraform | Trigger a script, write an inventory file |
| `remote-exec` | On the remote resource over SSH/WinRM | Install packages (discouraged) |
| `file` | Copies files to the resource | Upload config |

**Provisioners are a last resort** (HashiCorp's own guidance):

- They are not part of the plan, so Terraform cannot show or predict what they do.
- A failed provisioner marks the resource **tainted**, and it is destroyed and recreated on the next apply.
- They only run on create/destroy, not on config drift.

**Better alternatives:** `user_data` / cloud-init for bootstrap, pre-baked AMIs (Packer), Ansible for configuration management, SSM Run Command, or `terraform_data` with `triggers_replace` for glue logic.

```bash
terraform taint aws_instance.web     # (older) mark for recreation
terraform apply -replace="aws_instance.web"   # modern, preferred
```

---

### Terraform in CI/CD

In a team, nobody runs `terraform apply` from a laptop. A pipeline does.

**Typical pipeline:**

```
Pull request                          Merge to main
  │                                     │
  ├─ terraform fmt -check               ├─ terraform init
  ├─ terraform init -backend=true       ├─ terraform plan -out=tfplan
  ├─ terraform validate                 ├─ manual approval (prod)
  ├─ tflint / checkov / tfsec           └─ terraform apply tfplan
  └─ terraform plan  -> comment on PR
```

```bash
terraform plan -out=tfplan -input=false     # save the exact plan
terraform apply -input=false tfplan         # apply only what was reviewed
terraform plan -detailed-exitcode           # exit 0 = no change, 2 = changes, 1 = error
```

**Key practices:**

- **Plan on PR, apply on merge**; apply the saved plan file so what was reviewed is what is applied.
- **Remote state with locking** (S3 with `use_lockfile`, or DynamoDB) so two pipelines cannot apply simultaneously.
- **OIDC federation** from the CI system to AWS (short-lived credentials) instead of long-lived access keys in CI variables.
- **Policy as code:** OPA / Conftest, Checkov, tfsec, or Sentinel to block public buckets, open security groups, unencrypted volumes.
- **Drift detection:** scheduled `terraform plan -detailed-exitcode`; alert on exit code 2.
- **Tools:** Terraform Cloud / HCP Terraform, Atlantis, GitLab/GitHub Actions, Spacelift, env0, Terragrunt for DRY multi-env configs. OpenTofu is the open-source fork under the Linux Foundation and is a drop-in for most workflows.

**State locking and recovery:**

```bash
terraform force-unlock <LOCK_ID>     # only after confirming no apply is actually running
```

---

### Best Practices

**Project layout**

- One root module per environment/component; shared logic lives in versioned modules.
- Standard files: `main.tf`, `variables.tf`, `outputs.tf`, `providers.tf`, `versions.tf`, `locals.tf`.
- Keep state small: split by lifecycle and ownership (network, data, compute, app). A single state for everything means slow plans and a huge blast radius.

**Versioning**

```hcl
terraform {
  required_version = "~> 1.9"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
}
```

Commit `.terraform.lock.hcl` so every machine and pipeline uses identical provider builds. Never commit `.terraform/`, `*.tfstate`, or `*.tfvars` with secrets.

**Security**

- Remote state in an encrypted, versioned S3 bucket with tight IAM; state contains secrets in plain text.
- Mark variables and outputs `sensitive = true` (this only hides CLI output; it is still in state).
- Pull secrets from Secrets Manager / SSM / Vault at runtime; never put them in `.tf` or `.tfvars` in Git.
- Least-privilege IAM for the pipeline role; separate plan (read-only) and apply roles.
- Use `prevent_destroy` and resource-level deletion protection on stateful resources.

**Day-to-day habits**

- Run `terraform fmt` and `terraform validate` before every commit (pre-commit hooks).
- Tag everything (`default_tags` on the provider) for cost allocation and ownership.
- Read the plan; treat any `-/+` (replace) on a stateful resource as a stop sign.
- Import existing resources with `import` blocks (Terraform 1.5+) so the import is reviewed like any other change:

```hcl
import {
  to = aws_s3_bucket.legacy
  id = "my-legacy-bucket"
}
```

```bash
terraform plan -generate-config-out=generated.tf    # draft HCL from the real resource
```

---

## Conclusion

Terraform is the industry-standard tool for provisioning infrastructure across any cloud provider using a declarative, version-controlled workflow. From the mental model through modules, workspaces, and CI/CD, these notes cover what you need for day-to-day IaC work and DevOps interviews.

**The Complete Terraform Story:**

```
┌──────────────────────────────────────────────────────────────┐
│  Developer / DevOps Engineer                                 │
│  terraform apply                                             │
└─────────────────┬────────────────────────────────────────────┘
                  │
                  ▼
        ┌─────────────────────┐
        │  Terraform Core     │
        ├─────────────────────┤
        │  Reads .tf files    │
        │  Compares state     │
        │  Builds dep graph   │
        │  Calls providers    │
        └──────────┬──────────┘
                   │
        ┌──────────┴───────────────────┐
        │                              │
        ▼                              ▼
┌───────────────┐              ┌───────────────┐
│  AWS Provider │              │  Azure/GCP/   │
│  ├─ EC2       │              │  Other        │
│  ├─ S3        │              │  Providers    │
│  ├─ VPC       │              └───────────────┘
│  ├─ RDS       │
│  └─ IAM       │
└───────┬───────┘
        │  API calls
        ▼
  Real Cloud Resources
  (Created / Updated / Destroyed)
        │
        ▼
  State File Updated
  (terraform.tfstate)
```

**Key takeaways:**

- Terraform declares **desired state** in `.tf` files and continuously reconciles the cloud to match it.
- The `init → plan → apply` workflow ensures changes are **reviewed before they happen**.
- **Providers** are the bridge between Terraform and cloud APIs — each provider covers one platform.
- **Resources** are the building blocks; **variables** parameterize them; **outputs** expose their values.
- **State** is Terraform's memory — keep it safe, remote, and encrypted.

- **Data sources, locals, and meta-arguments** make configs dynamic; prefer `for_each` over `count` for named resources.
- **Modules** give reuse and consistency; pin versions and refactor with `moved` blocks.
- **Workspaces** are not a security boundary; use separate directories/accounts for real environment isolation.
- **Provisioners** are a last resort; prefer `user_data`, Packer, or Ansible.
- **CI/CD** applies a saved plan, with remote locking, OIDC credentials, policy checks, and drift detection.

---

## Common Interview Questions

**50 commonly asked Terraform interview questions**, every answer written from a **DevOps / Cloud Engineer interview perspective**: production scenarios, AWS context, the follow-ups interviewers drill into, and the mistakes candidates make. Grouped as **10 Easy** (junior), **20 Medium** (mid-level), **20 Hard** (senior/SRE).

### Easy (1-10)

**1. What is Terraform and what problem does it solve?**
An open-source Infrastructure as Code tool that provisions infrastructure from declarative `.tf` files and tracks it in a state file.
**DevOps angle:** Say what changes in practice: reviewable infra via pull requests, repeatable environments, `plan` before `apply`, and a Git audit trail. Follow-up: *"How is it different from a shell script with the AWS CLI?"* Declarative and idempotent, with dependency ordering and state; scripts are imperative and have no diff.

**2. Explain the Terraform workflow.**
`write -> init -> plan -> apply -> destroy`. `init` downloads providers/modules and configures the backend; `plan` diffs config vs state vs reality; `apply` executes; `destroy` tears down.
**Gotcha:** `plan` output is not a guarantee unless you save it (`-out=tfplan`) and apply that file.

**3. What is a provider?**
A plugin that translates resources into API calls for a platform (AWS, Azure, Kubernetes, Datadog, GitHub). Declared in `required_providers`, downloaded by `init`.
**Follow-up:** *"How do you manage two AWS Regions?"* Provider aliases plus `provider = aws.alias` on resources.

**4. What is the difference between a resource and a data source?**
A resource creates and manages something; a data source reads something that already exists and never modifies it.
**Example:** `data "aws_ami"` to find the latest AMI, `data "aws_caller_identity"` for the account ID.

**5. What are variables, locals, and outputs?**
Variables are module inputs, locals are internal computed values, outputs expose values to the CLI or to a parent module.
**Red flag:** Using `local` when you want callers to override the value, or putting secrets in outputs without `sensitive = true`.

**6. What is the Terraform state file and why does it matter?**
It maps config to real resources and stores their attributes; Terraform uses it to compute diffs. Without it, Terraform would try to create everything again.
**DevOps angle:** State holds secrets in plain text, so it must be remote, encrypted, versioned, and access-controlled. Never edit it by hand.

**7. Local state vs remote state?**
Local lives in `terraform.tfstate` on your disk: no sharing, no locking, easy to lose. Remote (S3, GCS, Azure Blob, Terraform Cloud) enables team use, locking, and encryption.
**Production pattern:** S3 bucket with versioning + encryption + Block Public Access, with locking via DynamoDB (or S3 native lockfile in newer versions).

**8. What do `terraform fmt` and `terraform validate` do?**
`fmt` rewrites files to canonical style; `validate` checks syntax and internal consistency without touching the cloud or state.
**CI usage:** `fmt -check` and `validate` are the cheap first gates on every PR.

**9. What is `terraform destroy` and when is it dangerous?**
Destroys everything in the state (or with `-target`, selected resources). Dangerous when run in the wrong directory, workspace, or account.
**Safety nets:** `prevent_destroy`, resource-level deletion protection, separate accounts, restricted IAM on the pipeline, and reading the plan (`terraform plan -destroy`).

**10. What does `.terraform.lock.hcl` do?**
Records the exact provider versions and hashes selected by `init`. Commit it so every developer and CI run uses identical providers.
**Follow-up:** *"A teammate on Apple Silicon gets a hash error."* Run `terraform providers lock -platform=linux_amd64 -platform=darwin_arm64`.

---

### Medium (11-30)

**11. How does Terraform decide the order in which to create resources?**
It builds a dependency graph from references (`aws_subnet.a.vpc_id = aws_vpc.main.id`) and walks it in parallel (default 10 concurrent operations). `depends_on` adds edges Terraform cannot see.
**Inspect:** `terraform graph | dot -Tpng > graph.png`. Tune concurrency with `-parallelism=N` when hitting API throttling.

**12. `count` vs `for_each`?**
`count` indexes by number, `for_each` by key. Removing an item from the middle of a `count` list shifts indexes and causes destroy/recreate of later items; `for_each` only affects the removed key.
**Interview scenario:** *"Three IAM users were created with `count`; you delete the first from the list. What happens?"* Users 2 and 3 are replaced. The fix is `for_each` over a set of names, plus `moved` blocks to migrate.

**13. What is a module and how do you structure one?**
A directory with `variables.tf`, `main.tf`, `outputs.tf` called by `module "x" { source = ... }`. Keep modules small and single-purpose, expose few inputs, pin versions.
**Follow-up:** *"How do you version internal modules?"* Git tags (`?ref=v1.2.0`) or a private registry, with semver, and upgrade environments in order.

**14. What are workspaces and when would you not use them?**
Multiple state files under one backend for one configuration. Not appropriate for strong environment isolation, since credentials and backend are shared and it is easy to apply in the wrong workspace.
**Better:** One directory (or pipeline) per environment, separate state keys or buckets, ideally separate AWS accounts.

**15. What does `terraform plan` actually compare?**
Config (desired) vs state (last known) after a **refresh** of real resources (default behavior of plan). The diff is what apply will do.
**Gotcha:** `-refresh=false` is faster on huge states but will not detect drift. `terraform apply -refresh-only` updates state to match reality without changing infrastructure.

**16. How do you handle secrets in Terraform?**
Never in Git. Read from Secrets Manager/SSM/Vault via data sources, or inject via `TF_VAR_*` from the CI secret store. Mark `sensitive = true`.
**The catch interviewers want:** `sensitive` only masks CLI output; the value is still in state. So protect the state, or avoid having Terraform handle the secret value at all (create the secret container, let the app populate it; use `manage_master_user_password` for RDS).

**17. What are `lifecycle` rules?**
`create_before_destroy`, `prevent_destroy`, `ignore_changes`, `replace_triggered_by`, plus `precondition`/`postcondition`.
**Scenario:** An ASG's `desired_capacity` is changed by autoscaling; every plan wants to reset it. Use `ignore_changes = [desired_capacity]`.

**18. How do you import an existing resource?**
Classic: `terraform import aws_s3_bucket.b my-bucket`. Modern (1.5+): an `import` block, reviewed in the plan, optionally with `-generate-config-out` to draft HCL.
**Gotcha:** Import only writes state, not config. If your HCL differs from reality, the next plan shows changes. Import then iterate on the plan until it shows no diff.

**19. What is `terraform taint` / `-replace`?**
Forces a resource to be destroyed and recreated on next apply. `taint` is deprecated in favor of `terraform apply -replace="aws_instance.web"`.
**Use case:** A corrupted instance, or rotating something Terraform cannot detect as changed.

**20. What are `terraform state mv` and `state rm` used for?**
`mv` renames or relocates a resource in state (after refactoring or moving into a module); `rm` makes Terraform forget a resource without destroying it.
**Preferred today:** `moved` blocks (in code, reviewable, works for every teammate) over manual `state mv`.

**21. How do you prevent two engineers from applying at the same time?**
State locking. S3 backend uses a DynamoDB table (or `use_lockfile` in recent versions). Terraform Cloud locks automatically.
**Stuck lock:** Confirm no run is in progress, then `terraform force-unlock <ID>`. Never force-unlock while a pipeline is still applying.

**22. What is `terraform_remote_state` and what are its downsides?**
A data source that reads outputs from another configuration's state, used to share VPC/subnet IDs between stacks.
**Downside:** Needs read access to the whole state (which may contain secrets) and creates tight coupling. Alternatives: publish values to SSM Parameter Store and read with a data source, or use Terragrunt dependencies.

**23. What are provisioners and why avoid them?**
`local-exec`, `remote-exec`, `file` run scripts at create/destroy. Not modeled in the plan, a failure taints the resource, no drift handling.
**Alternatives:** `user_data`/cloud-init, Packer-baked AMIs, Ansible, SSM. If glue is unavoidable, `terraform_data` with `triggers_replace`.

**24. How do you write dynamic nested blocks?**
`dynamic "ingress" { for_each = var.ports; content { from_port = ingress.value ... } }`.
**Judgment:** Use only for truly variable counts; overuse hurts readability.

**25. What are the variable precedence rules?**
Lowest to highest: variable `default`, `TF_VAR_*` environment variables, `terraform.tfvars`, `terraform.tfvars.json`, `*.auto.tfvars` (alphabetical), then `-var` and `-var-file` on the command line (last one given wins).
**Interview tip:** CLI flags always win. Mention that in CI you should set values through one mechanism to keep runs reproducible.

**26. How do you manage multiple environments (dev/staging/prod)?**
Shared modules, one root configuration (directory) per environment with its own backend key/bucket and `tfvars`, ideally separate AWS accounts and pipeline roles. Terragrunt reduces repetition.
**Red flag:** "I use `if prod` conditionals everywhere" in one giant config.

**27. How do you pin Terraform and provider versions?**
`required_version = "~> 1.9"` and `required_providers { aws = { version = "~> 5.0" } }`, plus the committed lock file.
**Why:** A provider major upgrade can change resource behavior. Upgrade deliberately with `terraform init -upgrade` on a branch and read the plan.

**28. What does `terraform plan -detailed-exitcode` return?**
`0` no changes, `1` error, `2` changes present. Used for drift detection and CI gating.
**Pattern:** Scheduled pipeline runs it nightly per stack and alerts Slack on exit code 2.

**29. How do you test Terraform code?**
Layers: `fmt` + `validate`; linters (`tflint`); security scanners (`checkov`, `tfsec`/`trivy`); native `terraform test` (1.6+) with `.tftest.hcl` files; integration tests with Terratest against a sandbox account; policy checks with OPA/Sentinel on the plan JSON.
**Command:** `terraform show -json tfplan | conftest test -`.

**30. What is Terraform Cloud / HCP Terraform?**
HashiCorp's hosted platform: remote runs, state storage and locking, variable sets, RBAC, private module registry, policy as code (Sentinel/OPA), cost estimation, drift detection, VCS-driven runs.
**Alternatives:** Atlantis (self-hosted PR automation), Spacelift, env0, GitLab/GitHub Actions with S3 backend. OpenTofu is the open-source fork.

---

### Hard (31-50)

**31. A teammate applied from their laptop and now your pipeline plan shows unexpected changes. How do you investigate?**
Compare state versions (S3 versioning shows the previous state), run `terraform plan` and read diffs resource by resource, check CloudTrail for who changed what, then `apply -refresh-only` if reality is correct and config is stale, or fix config if reality is wrong.
**Prevent:** Remove human write access to state and prod credentials; only the pipeline role can apply.

**32. `terraform plan` wants to destroy and recreate your production RDS instance. What do you do?**
Stop. Read which attribute forces replacement (`# forces replacement` in the plan). Common causes: renamed identifier, changed `engine`/`availability_zone`/`storage_encrypted`, module upgrade renamed the resource address.
**Fixes:** Revert the change; use `moved` for renames; `ignore_changes` for attributes you cannot change; for real replacement, take a snapshot, use `prevent_destroy`, and plan a controlled migration (read replica promotion or DMS). Always have `deletion_protection = true` and `skip_final_snapshot = false`.

**33. State is corrupted or accidentally deleted. How do you recover?**
Restore the previous version from S3 versioning (that is why versioning is mandatory). If none: re-create state with `import` blocks for each resource (painful but possible), and `terraform plan` until clean. Last resort, never hand-edit JSON unless you have no other option and have a backup.
**Lesson to mention:** State bucket gets versioning, MFA delete or object lock, replication, and a separate account.

**34. How would you design a Terraform repo for 50 microservices across 3 AWS accounts?**
Layered stacks: `bootstrap` (state bucket, OIDC roles) -> `network` -> `platform` (EKS, shared RDS) -> per-service stacks. Versioned shared modules in a module repo. One state per stack/env/account. Terragrunt or a pipeline matrix to run stacks in dependency order. Per-service stacks owned by service teams under CODEOWNERS.
**Trade-offs to voice:** Many small states = small blast radius, fast plans, but cross-stack dependency management; one monorepo state = simple but slow and risky.

**35. How do you safely refactor a large module without downtime?**
Add `moved` blocks for every renamed address; run `plan` and require zero destroys; use `-target` only for staged migration, not as habit; test in a sandbox account with a copy of state; roll out dev -> staging -> prod with pinned module versions.
**Follow-up:** *"Why not `terraform state mv`?"* It is manual, not reviewable, and each environment needs the same manual steps.

**36. What are the risks of `-target`?**
It plans/applies only a subset, bypasses dependency completeness, and can leave state and config inconsistent. Terraform itself warns it is for exceptional use (recovering from errors).
**Red flag:** Candidates who use `-target` as their normal workflow.

**37. How do you do zero-downtime replacement of an EC2 fleet or launch template change?**
Launch template + ASG with `create_before_destroy`, `instance_refresh` in the ASG block (rolling with `min_healthy_percentage`), and ALB health checks. Name the ASG with a name derived from the launch template version only when you intentionally want a blue/green swap.
**Gotcha:** `create_before_destroy` propagates to dependencies, and resources with unique names (security groups, IAM roles) need `name_prefix` to avoid name collisions.

**38. How do you handle provider and credential configuration across many AWS accounts?**
Provider aliases with `assume_role`, one pipeline role per account assumed via OIDC from CI, `for_each` over accounts in a module using `providers = { aws = aws.target }` (note: provider `for_each` is not supported in config; aliases must be static, or use a stack per account).
**Production angle:** AWS Organizations + Control Tower/Account Factory for Terraform (AFT) for account vending.

**39. What is Terragrunt and when would you use it?**
A thin wrapper that keeps backend config and provider config DRY across many environments/stacks, handles `dependency` blocks and `run-all`.
**Counterpoint:** Adds a tool and learning curve; for small setups plain Terraform with modules is enough. Terraform Stacks and Terraform Cloud also address orchestration.

**40. Explain the Terraform graph walk and why a plan can be slow.**
Plan refreshes every resource (one or more API calls each) in parallel up to `-parallelism`. Large states with thousands of resources or throttled APIs are slow.
**Fixes:** Split states, `-refresh=false` in trusted contexts, `-target` for emergencies, raise parallelism cautiously, use provider-level retries, avoid data sources that do expensive lookups on every plan.

**41. How do you detect and handle configuration drift?**
Scheduled `terraform plan -detailed-exitcode` (or HCP Terraform drift detection), alerts on exit 2. Resolve by either re-applying (reality is wrong) or updating code (the change was legitimate), then lock down the cause: SCPs/IAM that deny console writes in prod, AWS Config rules.
**Mindset:** Drift is a process problem first, a tooling problem second.

**42. What happens if `apply` fails halfway?**
Terraform saves state for resources already created; the failed ones are not recorded (or are marked tainted if a provisioner failed). Re-run `apply`; it resumes from the diff. Check for partially created resources outside state (rare, e.g. timeouts after the API created the object) and `import` them.
**Gotcha:** Network loss mid-apply with state in remote backend: confirm state lock is released and the state serial matches.

**43. How do you enforce policy and compliance on infrastructure code?**
Shift-left: `checkov`/`tfsec`/`trivy` in PR, OPA/Conftest or Sentinel evaluating `terraform show -json` output, SCPs and AWS Config as the runtime backstop, required modules (only approved modules may create S3/RDS).
**Example rules:** no public S3, encryption on EBS/RDS, no `0.0.0.0/0` on 22, mandatory tags.

**44. Secrets keep appearing in plan output and state. How do you fix this properly?**
Use ephemeral resources and write-only arguments (Terraform 1.10/1.11+) so values never reach state; otherwise rely on provider features that generate and rotate secrets outside Terraform (Secrets Manager rotation, RDS-managed master password), `sensitive = true`, and encrypted state with tight IAM and bucket policies.
**Be honest in interviews:** Historically, anything Terraform reads or creates lands in state in plain text.

**45. How would you migrate from CloudFormation (or manual infra) to Terraform?**
Inventory with AWS Config/Resource Explorer; write HCL (or generate with `-generate-config-out` / tools like Terraformer); import with `import` blocks; iterate until `plan` is empty; apply in small slices by service; retire the CFN stack with `DeletionPolicy: Retain` first so deleting it does not delete resources.
**Gotcha:** Never delete the old CloudFormation stack before resources are safely owned by Terraform.

**46. Explain `for_each` limitations with unknown values and how you work around them.**
Keys must be known at plan time; passing a set of IDs from resources created in the same apply errors with "Invalid for_each argument". Use static keys (names) and look up IDs in the value, or split into two applies/stacks.
**Related:** `count` with `length(some_resource_list)` has the same limitation.

**47. How do you manage Kubernetes and Helm with Terraform, and what are the pitfalls?**
`aws_eks_cluster` for the cluster; `kubernetes` and `helm` providers for add-ons. Pitfall: the provider needs cluster credentials that do not exist until the cluster is created, creating a circular dependency in one state. Split into two stacks (cluster, then add-ons) or use `exec` auth with `aws eks get-token`.
**Opinion often expected:** Use Terraform for cluster and cloud resources, GitOps (Argo CD/Flux) for workloads.

**48. What are the differences between Terraform and OpenTofu, and how does licensing affect you?**
In 2023 HashiCorp moved Terraform from MPL to BSL; the community forked OpenTofu (Linux Foundation, MPL). Syntax and providers are largely compatible; OpenTofu adds features such as state encryption and early variable evaluation.
**Practical:** Check legal terms for building products that compete with HashiCorp; for internal infra use both are fine. State format compatibility depends on version, so test before migrating.

**49. Design a CI/CD pipeline for Terraform that is safe for production.**
PR: `fmt -check`, `validate`, `tflint`, `checkov`, `plan` (read-only role), plan posted to PR, CODEOWNERS review. Merge: `plan -out`, manual approval for prod, `apply tfplan` with an apply role assumed via OIDC, remote state with locking, notifications, and a nightly drift job.
**Follow-ups:** concurrency control (one run per stack at a time), plan expiry (re-plan if main changed), break-glass procedure, audit via CloudTrail.

**50. Your `apply` in prod hit an API rate limit and an AWS service quota error. How do you respond?**
Rate limit: lower `-parallelism`, configure provider `max_retries`, retry apply (idempotent). Quota: request an increase via Service Quotas (some take hours), apply the rest meanwhile if independent, and add quota checks before big rollouts.
**Prevent:** Track quotas with AWS Trusted Advisor/Service Quotas alarms, stagger large modules, and keep a documented quota-increase runbook.

---

## References

- [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
- [Terraform CLI Commands](https://developer.hashicorp.com/terraform/cli/commands)
- [Terraform Registry](https://registry.terraform.io/)
- [AWS Provider Docs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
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
