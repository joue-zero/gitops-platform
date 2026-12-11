# Operations guide

Everything needed to stand the platform up, run it, and tear it down.

## Prerequisites

- An AWS account and credentials for the first manual steps (CI uses OIDC afterwards).
- Terraform `>= 1.15.3`, the AWS CLI, `kubectl`, and Helm if you want to render the chart locally.
- A GitHub repository with Actions enabled.

For local runs, neither Terraform configuration hardcodes an AWS profile. Set one yourself:

```bash
export AWS_PROFILE=<your-profile>
```

## 1. Remote state bucket

Created once by [`scripts/bootstrapS3`](../scripts/bootstrapS3): a versioned, encrypted, non-public S3 bucket named `gitops-platform-tfstate-<account-id>`. State locking uses S3's native lock file, so no DynamoDB table is needed ([notes](../notes/s3-native-locking.md)).

## 2. Foundation (once, by hand)

```bash
cd terraform/environments/foundation
terraform init
terraform plan -out=tfplan
terraform apply tfplan
```

This creates the GitHub OIDC provider, the three CI roles and the ECR repository. It is applied by hand because CI's permission to run Terraform comes from the roles this step creates. Re-apply it only when its code changes.

## 3. Repository configuration

| Kind | Name | Used for |
|---|---|---|
| Variable | `AWS_REGION` | Region for all jobs |
| Variable | `AWS_ACCOUNT_ID` | Building the role ARNs CI assumes |
| Variable | `SSH_PUBLIC_KEY` | Public half of the key pair registered by `compute-iam`. A public key, so a variable and not a secret |
| Variable | `EKS_ADMIN_PRINCIPALS` | Optional. Comma-separated IAM ARNs granted cluster-admin so you can use `kubectl` |
| Secret | `ECR_REPOSITORY_URL` | Where the image is pushed and pulled from |
| Secret | `BASTION_SSH_PRIVATE_KEY` | Private half of the key pair, used by Ansible through the bastion |
| Secret | `ADMIN_IP` | Your IP as `x.x.x.x/32` for the bastion's SSH rule |
| Secret | `GITOPS_CONFIG_TOKEN` | Fine-grained token with *Contents: read and write* on `gitops-platform-config` only. Without it the `update-gitops` job fails with a clear message |

Create a GitHub Environment named `dev` with required reviewers. It gates every `terraform apply` and `destroy` that runs in CI.

`SSH_PUBLIC_KEY` and `ADMIN_IP` exist because Terraform runs on a GitHub-hosted runner, not a laptop. The key can no longer be read from a local file path, and a live IP lookup would return the runner's random address and lock the bastion to the wrong place.

## 4. The dev environment

The `dev` environment (network, compute, database, EKS, Argo CD) is disposable. Three ways to bring it up or down:

| How | When |
|---|---|
| **On demand** | Run [`terraform-manage.yml`](../.github/workflows/terraform-manage.yml) from the Actions tab and choose `apply` or `destroy`. Gated by the `dev` approval |
| **On merge** | [`terraform.yml`](../.github/workflows/terraform.yml) applies on every push to `main` that touches Terraform, after approval |
| **Every night** | [`terraform-nightly-destroy.yml`](../.github/workflows/terraform-nightly-destroy.yml) destroys it at 21:00 Cairo time, unattended |

The nightly destroy skips the approval gate on purpose, since a safety net for forgetting only works if it does not wait for you. It is harmless if the environment is already down.

RDS is created with `skip_final_snapshot = true`, so every teardown deletes the database with no backup.

## 5. How the pipelines are triggered

| Workflow | Trigger | Role it assumes |
|---|---|---|
| [`ci.yml`](../.github/workflows/ci.yml) | Push or PR touching `app/**`, or manual | `github-role` |
| [`helm-chart.yml`](../.github/workflows/helm-chart.yml) | Push or PR touching `helm/**` | none (no AWS access) |
| [`terraform.yml`](../.github/workflows/terraform.yml) plan | PR touching Terraform | `tf-plan-role` (read-only) |
| [`terraform.yml`](../.github/workflows/terraform.yml) apply | Push to `main`, after approval | `tf-apply-role` |
| [`terraform-manage.yml`](../.github/workflows/terraform-manage.yml) | Manual | `tf-apply-role`, after approval |
| [`terraform-nightly-destroy.yml`](../.github/workflows/terraform-nightly-destroy.yml) | Schedule | `tf-apply-role` |

## 6. Using the cluster and Argo CD

Your IAM identity needs an EKS access entry first: put its ARN in the `EKS_ADMIN_PRINCIPALS` variable (for CI-created clusters) or in `eks_admin_principals` in `terraform.tfvars` (for local applies).

```bash
aws eks update-kubeconfig --name gitops-platform-eks --region eu-central-1
kubectl -n argocd port-forward svc/argocd-server 8080:443   # https://localhost:8080, user: admin
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
```

The Argo CD API server is not exposed publicly.

## 7. Releasing and rolling back

- **Release:** push to `main`. CI builds `:<git-sha>`, then commits that SHA to `envs/dev/values.yaml` in the config repository. Argo CD rolls it out.
- **Rollback:** `git revert` that commit in `gitops-platform-config`. Argo CD rolls the old SHA back.

## 8. Validating the Helm chart locally

```bash
helm/scripts/validate-chart.sh
```

Runs the same gate as CI (`helm lint --strict`, `kubeconform`, `kube-score`, plus guard rails that prove the values schema rejects unknown keys). Requires `helm`, `kubeconform` and `kube-score` on `PATH`.

## Branching strategy

Trunk-based: one long-lived `main`, short-lived feature branches merged by pull request. Environments are promotion targets gated by required reviewers on a GitHub Environment, not separate long-lived branches.
