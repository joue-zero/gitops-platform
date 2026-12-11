# Design decisions

The trade-offs behind the platform, in the order they matter. Each entry says what was chosen, why, and what it costs.

## 1. Two Terraform states: `foundation` and `dev`

**Chosen:** CI's OIDC provider and roles, and the ECR repository, live in `terraform/environments/foundation`. Everything disposable (VPC, compute, RDS, EKS, Argo CD) lives in `dev`.

**Why:** if the roles shared a state with the environment, destroying the environment would delete the very roles CI needs to recreate it. The ECR repository also stays put, so image history and the `ECR_REPOSITORY_URL` secret survive every teardown.

**Cost:** `foundation` cannot bootstrap itself through CI, so it is applied by hand once.

## 2. GitHub OIDC with three roles, no stored credentials

**Chosen:** workflows exchange their GitHub token for a short-lived AWS role. There are three roles with different trust conditions:

- `github-role`: this repository, ECR push only.
- `tf-plan-role`: pull requests and `main`, read-only.
- `tf-apply-role`: `main` or the `dev` environment, full infrastructure rights.

**Why:** nothing long-lived sits in GitHub secrets. A pull request can plan but can never change anything, so a plan is safe even from a fork.

**Cost:** the apply role is broad (VPC, EC2, ELB, RDS, IAM, S3, `eks:*`). It is protected by the approval gate and by its trust condition (`main` or the `dev` environment) rather than by narrow permissions.

## 3. Apply the reviewed plan, behind an approval

**Chosen:** a push to `main` re-runs a read-only plan and uploads it as an artifact. A second job, bound to the `dev` GitHub Environment, downloads that exact plan file and applies it after a human approves.

**Why:** what gets applied is byte-for-byte what was reviewed, and merging never silently changes infrastructure.

## 4. Immutable image tags, one tag per build

**Chosen:** the ECR repository is `IMMUTABLE` and every image is tagged only with the full git SHA. There is no `:latest`.

**Why:** a mutable tag can be re-pushed, so the image behind it is not reproducible. With SHA tags, the image that ran in dev is exactly what a rollback restores, and `imagePullPolicy: IfNotPresent` is safe.

## 5. GitOps with Argo CD, app-of-apps

**Chosen:** Terraform installs Argo CD and one root Application that points at `apps/` in [`gitops-platform-config`](https://github.com/joue-zero/gitops-platform-config). Every workload is an Application manifest in that repo. Auto-sync, prune and self-heal are on.

**Why:** the cluster's desired state is in Git, so a release is a commit, a rollback is `git revert`, manual changes are reverted, and a recreated cluster rebuilds itself with no manual bootstrap. Adding a workload is a pull request, not a Terraform change.

**Cost:** CI needs a scoped token to write to the config repository, and the dev Application tracks the chart on `main`, so chart changes reach dev as soon as they merge.

## 6. The load balancer controller is installed by Terraform, not Argo CD

**Chosen:** `terraform/modules/lb-controller` installs the AWS Load Balancer Controller with its IRSA role. Argo CD is applied last and destroyed first.

**Why:** when the environment is destroyed, Argo CD removes the apps first. The controller must still be running at that moment, or the ALB created from the Ingress is orphaned and blocks deleting the VPC.

## 7. EKS access entries, no `aws-auth` ConfigMap

**Chosen:** cluster authentication mode is `API`, with explicit access entries and `bootstrap_cluster_creator_admin_permissions = false`. The CI apply role is cluster-admin, the CI plan role is view-only, and extra admins come from `EKS_ADMIN_PRINCIPALS`.

**Why:** access is declared in Terraform and reviewed like any other change. The identity that created the cluster is not an invisible admin.

## 8. A hardened Helm chart with a real quality gate

**Chosen:** the chart runs as non-root with a read-only root filesystem, dropped capabilities and a `RuntimeDefault` seccomp profile. It ships a PodDisruptionBudget, topology spread, a NetworkPolicy, an optional HPA, probes and a values schema that rejects unknown keys. CI runs `helm lint --strict`, `kubeconform` and `kube-score` on two value sets.

**Why:** the defaults are secure without every consumer remembering to add them, and typos fail at render time. Four `kube-score` checks are disabled, each with a written reason in [`helm/app/README.md`](../helm/app/README.md), rather than loosening the gate globally.

## 9. A disposable dev environment

**Chosen:** dev can be applied or destroyed on demand, and a scheduled workflow destroys it every night without an approval.

**Why:** a VPC with a NAT gateway, an ALB, RDS and an EKS cluster costs money while idle. The nightly destroy is unattended on purpose, since a safety net for forgetting only works if it does not wait for you.

**Cost:** RDS is created with `skip_final_snapshot = true`, so every teardown deletes the database. That is acceptable for disposable data and not a pattern for anything real.

## 10. S3 native state locking

**Chosen:** `use_lockfile = true` in the S3 backend, with bucket versioning on.

**Why:** Terraform 1.10+ locks with S3 conditional writes, so there is no DynamoDB table to provision or pay for. Versioning stays on because locking prevents races but does not replace backups. Details in [`notes/s3-native-locking.md`](../notes/s3-native-locking.md).
