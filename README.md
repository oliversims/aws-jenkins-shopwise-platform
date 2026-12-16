<h1 align="center">Jenkins CI/CD on AWS for Shopwise</h1>

<p align="center">
  <img src="docs/evidence/aws-main-logo-2025-orange-arrow-icon-1.png" alt="AWS" width="180">
  <br><br>
  <a href="https://aws.amazon.com/"><img src="https://img.shields.io/badge/AWS-us--east--1-232F3E?logo=amazonwebservices&logoColor=white" alt="AWS" height="32"></a>
  <a href="https://www.terraform.io/"><img src="https://img.shields.io/badge/Terraform-1.x-7B42BC?logo=terraform&logoColor=white" alt="Terraform" height="32"></a>
  <a href="https://www.jenkins.io/"><img src="https://img.shields.io/badge/Jenkins-Pipeline-D24939?logo=jenkins&logoColor=white" alt="Jenkins" height="32"></a>
  <a href="https://aws.amazon.com/ecr/"><img src="https://img.shields.io/badge/Docker-ECR-2496ED?logo=docker&logoColor=white" alt="Docker" height="32"></a>
  <a href="https://www.packer.io/"><img src="https://img.shields.io/badge/Packer-AMI-02A8EF?logo=packer&logoColor=white" alt="Packer" height="32"></a>
  <a href="https://www.ansible.com/"><img src="https://img.shields.io/badge/Ansible-AMI%20provision-EE0000?logo=ansible&logoColor=white" alt="Ansible" height="32"></a>
</p>

Private Jenkins on AWS builds and promotes a Shopwise Docker image. HTTPS terminates on an Application Load Balancer. A private Auto Scaling Group runs the app against RDS MySQL. The database and the app hosts have no public path to the internet.

AWS compute was destroyed after the working run so idle NAT, EC2, and RDS cost does not keep accruing. Hostnames below do not resolve today. Proof is the architecture diagrams and screenshots in this README.

> This repository presents the project. The source code is private and available on request.

| | |
| --- | --- |
| **Region** | `us-east-1` |
| **Network** | VPC `10.0.0.0/16` · three Availability Zones · one NAT Gateway |
| **Control plane** | Jenkins controller (public) · Jenkins agent (private) · EFS for `JENKINS_HOME` |
| **Delivery** | Two Pipeline-from-SCM jobs on the agent · unique ECR tags · no `latest` |
| **Runtime** | ALB (ACM) · Shopwise ASG · RDS MySQL 8.0 (private) |
| **Secrets** | SSM Parameter Store · IAM instance profiles · no access keys in Jenkins |
| **IaC** | Twelve Terraform stacks · S3 remote state · Packer + Ansible AMIs |
| **Status** | Torn down after the demo · recreate and destroy runbooks in `docs/` |

---

## Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Design choices](#design-choices)
4. [Source layout (private repository)](#source-layout-private-repository)
5. [CI/CD](#cicd)
6. [Hosts](#hosts)
7. [Application (working run)](#application-working-run)
8. [Security snapshot](#security-snapshot)
9. [Operations](#operations)

---

## Overview

Shopwise is a Laravel e-commerce application. This repository is the platform around it: isolated network, immutable Jenkins AMIs, a gated two-job pipeline, and a runtime that never exposes MySQL or the app instances to the internet.

Infrastructure is twelve Terraform stacks with encrypted remote state in S3. Each stack has one job. Later stacks read IDs from earlier state instead of copying them by hand.

What this project is meant to show a hiring manager:

| Goal | How it is met |
| --- | --- |
| Repeatable infrastructure | Ordered Terraform stacks, remote state, apply/destroy scripts |
| Immutable builders | Packer AMIs provisioned with Ansible (Jenkins, Java, Docker, AWS CLI) |
| Gated delivery | PHPUnit, Hadolint, smoke, and Trivy run on the agent before ECR push |
| Least privilege | Private subnets, security-group pairing, two IAM roles, SSM path-scoped secrets |
| Operable teardown | Destroy is the reverse of apply; the hosted zone and ACM cert stay |

---

## Architecture

<table>
  <tr>
    <td align="center">
      <p align="center"><b>Platform architecture</b></p>
      <img src="docs/architecture/shopwise-platform-architecture.png" alt="Shopwise platform on AWS — VPC, Jenkins, ALB, ASG, RDS, ECR, SSM, and S3" width="100%">
      <br><sub><b>Figure 1.</b> Region us-east-1 · VPC 10.0.0.0/16 · three Availability Zones.</sub>
    </td>
  </tr>
</table>

| Plane | What runs | Network |
| --- | --- | --- |
| Control | Jenkins controller (`t2.small`) | Public subnet `us-east-1a`, UI `:8080` and SSH `:22` from an admin CIDR |
| Build | Jenkins agent (`t2.medium`) | Private subnet `us-east-1a`, SSH only from the controller security group |
| Edge | Application Load Balancer | All public subnets · HTTPS `:443` (ACM) · HTTP `:80` redirects to 443 |
| App | Shopwise ASG (`t3.small`) | All private subnets · Docker on `:80` · HTTP only from the ALB |
| Data | RDS MySQL 8.0 (`db.t3.micro`) | Private DB subnet group · `:3306` from the app SG and the agent SG only |

Private subnets reach the internet through a single NAT Gateway in public `us-east-1a`. Jenkins home lives on EFS (`/data/jenkins`) so replacing the controller does not wipe jobs or plugins.

### Runtime path

```
User  →  Route 53 (shopwise.simsoliver.com)
      →  ALB :443  (TLS terminates here)
      →  Shopwise ASG :80  (Docker)
      →  RDS MySQL :3306
```

### Pipeline path

```
GitHub  →  Jenkins controller  →  SSH / Java remoting  →  agent
        →  shopwise-build      (test, lint, smoke, scan, unique tag → ECR)
        →  shopwise-db-import  (SSM params + database.sql → RDS)
```

The agent is never on the public internet. The controller reaches it on SSH `:22` from the controller security group only. Jobs use `{ label "agent" }`.

### Application services

Shopwise is one Laravel process. The boxes are the theme and `plugin.json` names, not separate gRPC services.

<table>
  <tr>
    <td align="center">
      <p align="center"><b>Service diagram</b></p>
      <img src="docs/architecture/shopwise-app-service-diagram.png" alt="Shopwise theme and plugins: Ecommerce, Payment gateways, Shippo, content plugins, MySQL" width="92%">
      <br><sub><b>Figure 2.</b> Internet → Shopwise → Ecommerce → Payment / Shippo / Location · one MySQL database.</sub>
    </td>
  </tr>
</table>

---

## Design choices

**Layered Terraform.** Stacks apply `bootstrap` → `app`. Destroy is the reverse. Remote state in S3 is the contract between stacks (VPC IDs, security groups, ACM ARN, ECR URL).

**Packer AMIs, not user-data installs.** The controller AMI already has Jenkins and the EFS mount. The agent AMI already has Java, Docker, AWS CLI, Terraform, and the Jenkins SSH public key from Parameter Store. Terraform only launches those images.

**Secrets stay out of Jenkins.** Database credentials, `APP_KEY`, and `APP_URL` are written by the RDS stack to `shopwise-*`. The agent reads them at import time; app instances read them at boot. The pipeline never prints passwords.

**Least privilege on MySQL.** RDS has no public address and no VPC-wide `:3306` rule. Ingress is two security-group rules created with the app stack: Shopwise instances for Laravel, and the Jenkins agent for `shopwise-db-import`.

**Two IAM identities.** `jenkins-role` is for the controller and agent (SSM, Session Manager, ECR push/pull). App hosts use `shopwise-ec2-role` (SSM read + ECR pull only).

**Disk hygiene on the agent.** Both pipelines prune Docker before and after the job so leftover layers cannot fill the root volume and mark the node offline.

**Immutable image tags.** ECR is IMMUTABLE. Each successful build pushes `<build>-<git-sha>` and writes that value to `shopwise-image-tag`. There is no moving `latest` tag.

---

## Source layout (private repository)

```
.
├── docs/
│   ├── architecture/        # platform and Shopwise plugin diagrams
│   ├── evidence/            # screenshots from the working run
│   ├── PROJECT-FLOW.txt
│   ├── RECREATE-DEPLOY.txt
│   ├── DESTROY-GUIDE.txt
│   └── JENKINS-IMAGE-GATES.txt
├── pipelines/
│   ├── Jenkinsfile.build    # shopwise-build — gates, unique tag, SSM, ASG refresh
│   └── Jenkinsfile.db       # shopwise-db-import — SSM + mysql:8.0 client → RDS
├── packer/
│   ├── jenkins-controller.pkr.hcl
│   └── jenkins-agent.pkr.hcl
├── ansible/                 # AMI provisioners (Jenkins, EFS, Docker, tools)
├── scripts/
│   ├── apply.sh             # bootstrap→ecr, Packer pause, controller→app
│   └── destroy.sh           # app→bootstrap
├── terraform/
│   ├── modules/             # vpc, iam, ssm, efs, ecr, controller, agent, alb, rds, app
│   └── live/
│       ├── backend.hcl      # shared S3 backend (bucket, region, lock)
│       ├── common.tfvars    # aws_region
│       ├── remote-state.tfvars
│       ├── bootstrap/
│       ├── network/
│       ├── jenkins/iam ssm efs controller agent
│       └── shopwise/ecr acm alb rds app
└── shopwise/                # application source and Dockerfile
```

| Stack | Creates |
| --- | --- |
| `bootstrap` | Encrypted, versioned S3 bucket for Terraform state (local state for this stack only) |
| `network` | VPC, public/private subnets, IGW, NAT |
| `iam` | `jenkins-role` and instance profile |
| `ssm` | Jenkins SSH key pair in Parameter Store (`tls_private_key`) |
| `efs` | `jenkins-efs` + mount targets in every private AZ |
| `ecr` | `shopwise` repository + push/pull policy on `jenkins-role` |
| Packer | Controller and agent AMIs (not a Terraform stack) |
| `controller` | Public Jenkins EC2 |
| `agent` | Private Jenkins EC2 |
| `acm` | Certificate for `simsoliver.com` and `*.simsoliver.com` (existing hosted zone) |
| `alb` | `shopwise-alb` + Route 53 alias |
| `rds` | `shopwise-db` + Parameter Store values |
| `app` | App ASG, app IAM, MySQL security-group rules |

The `simsoliver.com` hosted zone is not created here. This project adds ACM validation records and the `shopwise` alias only.

<table>
  <tr>
    <td align="center">
      <p align="center"><b>Terraform state</b></p>
      <img src="docs/evidence/s3-tfstate.png" alt="S3 Terraform state bucket with one prefix per stack" width="82%">
      <br><sub><b>Figure 3.</b> Remote state in <code>tfstate-dev-us-east-1-y7unis</code> · one prefix per stack.</sub>
    </td>
  </tr>
</table>

---

## CI/CD

Jobs are **Pipeline script from SCM**. Jenkins clones this repository, then runs on the node labeled `agent`.

<table>
  <tr>
    <td align="center" width="50%">
      <p align="center"><b>Jenkins login</b></p>
      <img src="docs/evidence/login_result_page.jpeg" alt="Jenkins login page" width="100%">
      <br><sub><b>Figure 4.</b> Sign in to Jenkins.</sub>
    </td>
    <td align="center" width="50%">
      <p align="center"><b>Jenkins dashboard</b></p>
      <img src="docs/evidence/jenkins-dashboard.png" alt="Jenkins dashboard with shopwise-build and shopwise-db-import" width="100%">
      <br><sub><b>Figure 5.</b> Controller UI — both jobs green, executor on <code>jenkins-agent-1</code>.</sub>
    </td>
  </tr>
</table>

### `shopwise-build`

`pipelines/Jenkinsfile.build`

ECR login uses the agent instance profile. There are no AWS access keys in Jenkins.

1. Prune Docker and check disk
2. PHPUnit unit tests
3. Hadolint on `shopwise/Dockerfile`
4. ECR login
5. `docker build` tagged `<build>-<git-sha>`
6. Smoke: boot the image on the agent and wait for HTTP
7. Trivy scan (HIGH/CRITICAL, unfixed skipped; `.trivyignore` only for the Laravel 10 issue with no patch)
8. Push to ECR and write `shopwise-image-tag`
9. Start an ASG instance refresh so app hosts pull the new tag (`SkipMatching=false`)

<table>
  <tr>
    <td align="center" colspan="2">
      <p align="center"><b>shopwise-image-tag</b></p>
      <img src="docs/evidence/ssm-image-tag.png" alt="SSM parameter shopwise-image-tag written by jenkins-role" width="56%">
      <br><sub><b>Figure 6.</b> <code>shopwise-image-tag</code> written by <code>jenkins-role</code> after a successful push.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <p align="center"><b>ECR</b></p>
      <img src="docs/evidence/ecr-shopwise.png" alt="Amazon ECR shopwise repository with immutable unique tags" width="100%">
      <br><sub><b>Figure 7.</b> Private ECR <code>shopwise</code> · immutable tags <code>&lt;build&gt;-&lt;git-sha&gt;</code> (no <code>latest</code>).</sub>
    </td>
    <td align="center" width="50%">
      <p align="center"><b>Parameter Store</b></p>
      <img src="docs/evidence/ssm-parameters.png" alt="SSM Parameter Store names for Jenkins keys and Shopwise runtime" width="100%">
      <br><sub><b>Figure 8.</b> Plain names: Jenkins SSH keys plus Shopwise DB, APP_KEY, APP_URL, and image tag.</sub>
    </td>
  </tr>
</table>

### `shopwise-db-import`

`pipelines/Jenkinsfile.db`

1. Confirm `shopwise/database.sql` is in the workspace
2. Read host, port, name, user, and password from `shopwise-*`
3. Run `mysql:8.0` with `--network host` so the container uses the agent’s VPC path to RDS
4. Prune Docker on the way out

The dump drops and recreates tables. It loads or resets demo catalog data. It is not a production migration.

---

## Hosts

<table>
  <tr>
    <td align="center">
      <p align="center"><b>EC2 instances</b></p>
      <img src="docs/evidence/ec2-instances.png" alt="EC2 running instances: jenkins-controller, jenkins-agent-1, and two shopwise-app hosts" width="82%">
      <br><sub><b>Figure 9.</b> Working run: public controller · private agent · Shopwise ASG across private AZs.</sub>
    </td>
  </tr>
</table>

App instances boot Amazon Linux 2023, install Docker, pull the ECR tag stored in `shopwise-image-tag`, write `/opt/shopwise.env` from Parameter Store, and start the container on `:80`. User data runs once on a new instance. When only the SSM tag changes, the ASG uses a rolling instance refresh (`SkipMatching=false`).

---

## Application (working run)

The storefront was served at `https://shopwise.simsoliver.com` with TLS on the load balancer and HTTP on the instances. That environment is no longer running. A recruiter opening the hostname should expect DNS or TLS failure, not a broken project.

<table>
  <tr>
    <td align="center" colspan="3">
      <p align="center"><b>Homepage</b></p>
      <img src="docs/evidence/shopwise-home.png" alt="Shopwise homepage at shopwise.simsoliver.com" width="100%">
      <br><sub><b>Figure 10.</b> <code>https://shopwise.simsoliver.com</code>.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <p align="center"><b>Products</b></p>
      <img src="docs/evidence/shopwise-products.png" alt="Shopwise homepage trending products after catalog import" width="100%">
      <br><sub><b>Figure 11.</b> Trending products after <code>shopwise-db-import</code>.</sub>
    </td>
    <td align="center" width="33%">
      <p align="center"><b>Login</b></p>
      <img src="docs/evidence/shopwise-login.png" alt="Shopwise customer login" width="100%">
      <br><sub><b>Figure 12.</b> Customer login.</sub>
    </td>
    <td align="center" width="33%">
      <p align="center"><b>Cart</b></p>
      <img src="docs/evidence/shopwise-cart.png" alt="Shopwise shopping cart" width="100%">
      <br><sub><b>Figure 13.</b> Shopping cart.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <p align="center"><b>Checkout</b></p>
      <img src="docs/evidence/shopwise-checkout.png" alt="Shopwise checkout with shipping and payment" width="100%">
      <br><sub><b>Figure 14.</b> Checkout — shipping and payment.</sub>
    </td>
    <td align="center" width="33%">
      <p align="center"><b>Order placed</b></p>
      <img src="docs/evidence/shopwise-order-placed.png" alt="Shopwise order placed confirmation" width="100%">
      <br><sub><b>Figure 15.</b> Order placed.</sub>
    </td>
    <td align="center" width="33%">
      <p align="center"><b>Orders</b></p>
      <img src="docs/evidence/shopwise-orders.png" alt="Shopwise customer orders list" width="100%">
      <br><sub><b>Figure 16.</b> Customer orders.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="3">
      <p align="center"><b>Order detail</b></p>
      <img src="docs/evidence/shopwise-order-detail.png" alt="Shopwise order detail" width="100%">
      <br><sub><b>Figure 17.</b> Order detail.</sub>
    </td>
  </tr>
</table>

---

## Security snapshot

| Control | Implementation |
| --- | --- |
| Jenkins UI | `:8080` from an admin CIDR only |
| Agent SSH | `:22` from the controller security group only |
| App HTTP | `:80` from the ALB security group only |
| MySQL | `:3306` from app SG + agent SG |
| EFS | NFS `:2049` from the VPC CIDR (Packer bake + controller) |
| RDS | `publicly_accessible = false` |
| TLS | ACM on the ALB · HTTP 301 to HTTPS |
| Secrets | SSM Parameter Store · IAM scoped to name prefixes |
| Images | Unique tags · Trivy before push · ECR private |
| State | S3 encryption, versioning, public access blocked |

---

## Operations

```
bootstrap → network → iam → ssm → efs → ecr
      → Packer / Ansible AMIs
      → controller → agent → acm → alb → rds → app
```

The private repository includes these runbooks:

| Document | Use |
| --- | --- |
| `RECREATE-DEPLOY` | Ordered bring-up (`scripts/apply.sh`) |
| `DESTROY-GUIDE` | Ordered teardown (`scripts/destroy.sh`) |
| `JENKINS-IMAGE-GATES` | What must pass before an image is pushed |
| `PROJECT-FLOW` | End-to-end path from GitHub to RDS |

`scripts/apply.sh` pauses for values that cannot be inferred (AMI IDs, EFS DNS, and similar). `scripts/destroy.sh` does not delete the `simsoliver.com` hosted zone or Packer AMIs.

The `app` stack reads `shopwise-image-tag` at boot. Run `shopwise-build` before the first app instances, or refresh the ASG after the image exists.

---

Olivier Fotso
