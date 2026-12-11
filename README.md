<div align="center">

# gitops-platform

**A production-style cloud platform on AWS, built end to end: Terraform, GitHub Actions with OIDC, Kubernetes on EKS, and GitOps delivery with Argo CD.**

[![CI](https://github.com/joue-zero/gitops-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/joue-zero/gitops-platform/actions/workflows/ci.yml)
[![Helm chart](https://github.com/joue-zero/gitops-platform/actions/workflows/helm-chart.yml/badge.svg)](https://github.com/joue-zero/gitops-platform/actions/workflows/helm-chart.yml)
[![Terraform](https://github.com/joue-zero/gitops-platform/actions/workflows/terraform.yml/badge.svg)](https://github.com/joue-zero/gitops-platform/actions/workflows/terraform.yml)

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/EKS-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

> **One push to `main` builds one immutable image and delivers it two ways:** Ansible deploys it to EC2 behind an ALB, and a Git commit tells Argo CD to roll it out on EKS. Everything, including the cluster, the load balancer controller and Argo CD itself, is created by Terraform from a clean AWS account.

![AWS architecture](docs/diagrams/1-aws-architecture.svg)

## What this project demonstrates

| Skill | Evidence in this repo |
|---|---|
| **Infrastructure as Code** | 10 Terraform modules, two states (`foundation` and `dev`), S3 remote state with native locking. See [`terraform/`](terraform). |
| **Secure CI/CD, no stored keys** | GitHub Actions assumes short-lived AWS roles through OIDC. Three roles with different trust: image push, read-only plan, gated apply. See [`foundation-iam`](terraform/modules/foundation-iam/main.tf). |
| **Kubernetes on EKS** | Cluster, managed node group, EKS access entries (no `aws-auth`), VPC CNI with NetworkPolicy enforcement, IRSA. See [`eks`](terraform/modules/eks/main.tf). |
| **GitOps** | Argo CD with an app-of-apps root, auto-sync, prune and self-heal. Release is a commit, rollback is `git revert`. See [`gitops-platform-config`](https://github.com/joue-zero/gitops-platform-config). |
| **Production-grade Helm chart** | Non-root, read-only filesystem, PDB, topology spread, HPA, NetworkPolicy, values schema, and a CI gate with `helm lint`, `kubeconform` and `kube-score`. See [`helm/app`](helm/app). |
| **Network and security design** | Three-tier VPC across two AZs, security groups chained ALB to app to DB, private subnets with no public IPs, bastion for SSH, encrypted RDS with a managed secret. |
| **Configuration management** | Ansible with a dynamic EC2 inventory, bastion jump, and four roles (`common`, `docker`, `nginx`, `app-deploy`). |
| **Cost awareness** | The dev environment is disposable: destroyed on demand or on a schedule, rebuilt from Git with no manual bootstrap. |

## How a change reaches production

![CI/CD and GitOps flow](docs/diagrams/2-cicd-gitops-flow.svg)

1. A push to `main` runs the app tests. A failure stops the pipeline.
2. The image is built with a cached Buildx and pushed to ECR, tagged only with the **full git SHA**. The repository is `IMMUTABLE`, so a tag can never be overwritten.
3. **Path A, EC2:** the `deploy` job runs an Ansible playbook over SSH through the bastion. The inventory is discovered from EC2 tags and the job fails if it finds zero hosts.
4. **Path B, EKS:** the `update-gitops` job commits the new SHA to [`gitops-platform-config`](https://github.com/joue-zero/gitops-platform-config). Argo CD sees the commit and rolls the Deployment out with zero downtime (`maxUnavailable: 0` plus a `preStop` pause).
5. Pull requests run tests and the build but never push or deploy.

## GitOps on Kubernetes

![GitOps with Argo CD](docs/diagrams/4-gitops-argocd.svg)

Terraform installs Argo CD and a single root Application right after the cluster. From then on, everything is declared in Git. Adding a workload is a pull request. A recreated cluster rebuilds itself from the config repository with no manual steps.

Verified on a real cluster: pods run under the `restricted` Pod Security profile, a release and a rollback through Git each take seconds, manual drift is reverted, the HPA reads metrics, NetworkPolicy blocks outbound traffic while allowing DNS, and the ALB serves `/health` from the internet.

## Infrastructure as Code and trust model

![Terraform and OIDC trust](docs/diagrams/3-terraform-and-trust.svg)

| Role | Who can assume it | What it can do |
|---|---|---|
| `github-role` | This repository | Push images to ECR, describe EC2 for the Ansible inventory |
| `tf-plan-role` | Pull requests and `main` | Read-only, plus the state lock file |
| `tf-apply-role` | `main` or the `dev` environment | Create and change infrastructure, only after a human approves |

A merge to `main` never silently changes infrastructure. The apply job applies the **exact plan file that was reviewed**, behind a GitHub Environment approval.

## Key design decisions

Short version below. The reasoning for each is in [docs/decisions.md](docs/decisions.md).

- **Two Terraform states.** CI's own permissions live in `foundation`, so destroying the ephemeral `dev` environment can never delete the roles needed to bring it back.
- **OIDC everywhere.** No cloud credentials are stored in GitHub, so there is nothing to rotate or leak.
- **Immutable SHA tags.** What ran in dev is exactly what a rollback restores.
- **Load balancer controller installed by Terraform, not Argo CD.** It is destroyed after the apps, so it can still delete the load balancers their Ingresses created.
- **EKS access entries instead of `aws-auth`.** Access is explicit, and the cluster creator is not an implicit admin.
- **S3 native state locking.** No DynamoDB table to run. See [notes](notes/s3-native-locking.md).
- **Unattended nightly destroy.** A safety net for forgotten environments only works if it does not wait for an approval.

## Project status

| Phase | Scope | Status |
|---|---|---|
| 1 | AWS foundation: VPC, three subnet tiers, security groups, RDS, remote state | Done |
| 2 | Docker, GitHub Actions with OIDC, ECR, Ansible deploy | Done |
| 2.5 | Ephemeral dev environment, foundation/dev state split, on-demand and scheduled destroy | Done |
| 3 | Kubernetes on EKS, hardened Helm chart, load balancer controller | Built and verified on a real cluster. The EC2 path stays until the new path is fully proven |
| 4 | GitOps delivery with Argo CD, release and rollback through Git | Built and verified on a real cluster |
| 5 | Observability: Prometheus, Grafana, Loki, alerts | Next |
| 6 | DevSecOps: Trivy image scanning, Checkov IaC analysis | Planned |
| 7 | Polish and cost optimization | Planned |

ECR already scans every image on push. Trivy and Checkov would add scanning in the pipeline itself.

## Repository layout

```text
.
├── .github/workflows/
│   ├── ci.yml                      # test, build, push, deploy (Ansible), update-gitops
│   ├── helm-chart.yml              # chart gate: lint, schema, kube-score
│   ├── terraform.yml               # plan on PR, gated apply on main
│   ├── terraform-manage.yml        # on-demand apply or destroy of dev
│   └── terraform-nightly-destroy.yml
├── app/                            # Node.js service, multi-stage non-root Dockerfile
├── ansible/                        # dynamic inventory, bastion jump, 4 roles
├── helm/app/                       # hardened chart, values schema, CI value sets
├── terraform/
│   ├── environments/foundation/    # OIDC, CI roles, ECR. Persistent, applied by hand
│   ├── environments/dev/           # VPC, compute, RDS, EKS, Argo CD. Ephemeral
│   └── modules/                    # networking, security-groups, compute, compute-iam,
│                                   # data, eks, lb-controller, argocd, foundation-iam, ecr
├── docs/                           # diagrams, design decisions, operations guide
└── notes/                          # engineering notes
```

## Quick start

Setup, required secrets and variables, and day-to-day operation are in [docs/operations.md](docs/operations.md). In short:

```bash
# 1. Foundation: once, by hand (CI cannot create its own permissions)
cd terraform/environments/foundation && terraform init && terraform apply

# 2. Dev: by hand, or from the Actions tab with "Terraform — Manual Up / Down"
cd terraform/environments/dev && terraform init && terraform apply
```

## Honest limitations

This is a learning platform built to production patterns, not a production system. Known trade-offs, all deliberate and all cheap to change:

- **HTTP only.** The ALBs listen on port 80. TLS with ACM is not configured yet.
- **Single NAT gateway and single-AZ RDS.** The app tier spans two AZs, but the database and NAT do not, to keep dev cost low.
- **No final database snapshot.** RDS uses `skip_final_snapshot = true`, so every teardown deletes the dev database. Fine for disposable data.
- **Dev tracks the chart on `main`.** Chart changes reach dev as soon as they merge. A production environment would pin a chart tag.
- **Two runtime paths.** The EC2 path is kept next to EKS until the new path is proven, then removed in a separate change.
- **Observability and scanning are not built yet.** See the status table.

## Related repositories

- [`gitops-platform-config`](https://github.com/joue-zero/gitops-platform-config): the desired state that Argo CD applies.
