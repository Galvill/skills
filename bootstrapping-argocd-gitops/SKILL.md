---
name: bootstrapping-argocd-gitops
description: Use when setting up a new project that needs a cluster-bootstrap (Terraform) repo and an Argo CD GitOps repo from scratch, regardless of application language, database, or cloud — provides the two-repo blueprint, parameter set, and file skeletons to replicate the pattern for any stack.
---

# Bootstrapping Argo CD GitOps + Infra Foundation for a New Project

## Overview

Creates a **two-repo split**:

1. **`<project>-infra-bootstrap/`** — Terraform that provisions cluster foundation (ESO, ingress, DB operator, Argo CD itself) and imports the initial Argo CD Projects + root Applications.
2. **`<project>-gitops/`** — Argo CD app-of-apps + Kustomize base/overlays per environment, image-digest pinning, ExternalSecret declarations, validation Makefile.

The application source repo stays separate and only publishes container images. The GitOps repo pins those images by digest per environment.

**Hard rule:** application code never lives in either of these two repos. If you find yourself adding a Dockerfile or business logic here, you are in the wrong repo.

## When to Use

- Spinning up a new product/service that needs dev → preprod → prod promotion on Kubernetes
- Migrating an existing app from ad-hoc `kubectl apply` to GitOps
- Adding a second project alongside an existing two-repo GitOps setup
- User says "set up gitops / argocd / bootstrap for this project"

**Do NOT use when:**
- A single-env hobby cluster — the two-repo split is overkill
- The project already has a GitOps repo — extend it instead
- The platform is not Kubernetes (ECS, Cloud Run, Nomad, etc.)

## The Two-Repo Blueprint

```
<project>-infra-bootstrap/          <project>-gitops/
├── terraform/                      ├── argocd/
│   ├── modules/                    │   ├── projects/           # AppProject per env
│   │   └── cluster-bootstrap/      │   │   ├── dev-project.yaml
│   │       ├── main.tf             │   │   ├── preprod-project.yaml
│   │       ├── variables.tf        │   │   └── prod-project.yaml
│   │       └── outputs.tf          │   └── root-apps/          # app-of-apps root
│   └── environments/               │       ├── dev-root.yaml
│       ├── dev-cluster/            │       ├── preprod-root.yaml
│       │   ├── main.tf             │       └── prod-root.yaml
│       │   └── backend.tf.example  ├── apps/<project>/
│       └── shared-cluster/         │   ├── base/               # mutable :latest defaults
│           └── ...                 │   │   ├── *-deployment.yaml
├── bootstrap/                      │   │   ├── *-externalsecret.yaml
│   ├── bootstrap-dev.sh            │   │   ├── *-ingress.yaml
│   └── bootstrap-shared.sh         │   │   ├── configmap.yaml
├── scripts/                        │   │   └── kustomization.yaml
│   ├── validate-structure.sh       │   └── overlays/
│   └── validate-runbooks.sh        │       ├── dev/
├── docs/runbooks/                  │       │   ├── kustomization.yaml
└── Makefile                        │       │   └── image-digest.yaml  # sha256 pins
                                    │       ├── preprod/
                                    │       └── prod/
                                    ├── platform/               # optional shared resources
                                    ├── scripts/
                                    │   ├── check-digest-format.sh
                                    │   ├── promote/update-image-digest.sh
                                    │   └── validate-routing-vars.sh
                                    └── Makefile
```

## Parameter Set (fill in before generating any file)

Collect these 12 inputs **before** touching a file. Treat missing values as a blocker — ask the user.

| # | Parameter | Example | Used in |
|---|-----------|---------|---------|
| 1 | `PROJECT` | `myapp` | namespaces, repo names, labels |
| 2 | `GITHUB_ORG` / repo URLs | `git@github.com:acme/myapp-gitops.git` | Argo CD `repoURL`, AppProject `sourceRepos` |
| 3 | `CLOUD` + `REGION` | `aws` / `eu-central-1` | Terraform provider, secret store |
| 4 | `SECRETS_BACKEND` | AWS SM / GCP SM / Vault | `ClusterSecretStore` kind |
| 5 | `SECRETS_NAME` | `myapp-secrets` | ExternalSecret `remoteRef.key` |
| 6 | `IMAGE_REGISTRY` | `ghcr.io/acme` | base deployments, promotion script |
| 7 | `COMPONENTS[]` | `api`, `worker`, `web`, `migrator` | one Deployment/Job + one digest pin each |
| 8 | `ENVIRONMENTS[]` | `dev`, `preprod`, `prod` | one overlay + one AppProject + one root app each |
| 9 | `CLUSTER_TOPOLOGY` | `dev-cluster` + `shared-cluster` (preprod+prod) | Terraform env dirs, bootstrap scripts |
| 10 | `INGRESS_DOMAIN` | `*.{env}.myapp.example.com` | ingress hosts, Kustomize replacements |
| 11 | `DB_STACK` | CNPG postgres / RDS / Cloud SQL / none | cluster-bootstrap toggles, ExternalSecret keys |
| 12 | `INGRESS_STACK` | Traefik / NGINX / Istio | cluster-bootstrap Helm release |

Languages and DB engines are irrelevant to the two repos: they only care about **image refs** and **env-var secrets**. A Go+Postgres app and a Python+Mongo app produce the same GitOps layout — only `COMPONENTS`, `DB_STACK`, and `ExternalSecret` key mappings differ.

## Generation Workflow

1. **Gather parameters** — stop and ask for any missing value in the table above. Do not guess namespaces or domains.
2. **Create `<project>-infra-bootstrap/`:**
   - `terraform/modules/cluster-bootstrap/` with feature-flag variables: `install_argocd`, `install_external_secrets`, `install_<ingress>`, `install_<db_operator>`, `<secrets_backend>_enabled`, `project_namespaces` (list).
   - One `terraform/environments/<cluster>/` dir per entry in `CLUSTER_TOPOLOGY`, each wiring the module with env-specific toggles + `backend.tf.example`.
   - `bootstrap/bootstrap-<cluster>.sh` following the **fixed order of operations** below.
   - `Makefile` with `bootstrap-<cluster>`, `validate-terraform`, `validate-structure`, `help`.
3. **Create `<project>-gitops/`:**
   - `argocd/projects/<env>-project.yaml` — whitelist both repo URLs in `sourceRepos`, destination namespace `<project>-<env>`.
   - `argocd/root-apps/<env>-root.yaml` — points at `apps/<project>/overlays/<env>`, `syncPolicy.automated: {prune: true, selfHeal: true}`.
   - `apps/<project>/base/` — one Deployment per component (image `<REGISTRY>/<component>:latest`), one ExternalSecret per secret group referencing `ClusterSecretStore` named after `SECRETS_BACKEND`, ingress with placeholder host, `kustomization.yaml` listing all resources.
   - `apps/<project>/overlays/<env>/` — `kustomization.yaml` with `namespace: <project>-<env>`, `configMapGenerator` for routing vars, `replacements` to inject ingress host, `replicas`, strategic-merge patches; plus `image-digest.yaml` with **one sha256 patch per component** (placeholder `sha256:0000…` initially).
   - `scripts/check-digest-format.sh` — enforces `len(COMPONENTS)` digests × `len(ENVIRONMENTS)` overlays, sha256:64-hex.
   - `scripts/promote/update-image-digest.sh` — tag→digest resolver (registry API) + in-place rewrite of `image-digest.yaml`.
   - `Makefile`: `validate-gitops` → `render-checks` (kustomize build of every overlay + projects + root-apps) → `kubeconform-checks` → `check-digest-format` → `validate-routing-vars`.
4. **Run the validation suite** in the gitops repo before committing. `make validate-gitops` must pass with zero errors.

## Fixed Bootstrap Order of Operations

Never deviate. Each step depends on the previous.

1. `terraform init`
2. `terraform apply -target=<external_secrets_helm>` — CRDs must exist before any `ExternalSecret` resource is applied
3. `terraform plan` (review) → confirm
4. `terraform apply` (full) — installs ingress, DB operator, Argo CD, ClusterSecretStore, namespaces
5. `kubectl apply -f argocd/projects/<env>-project.yaml` (from gitops repo)
6. `kubectl apply -f argocd/root-apps/<env>-root.yaml`
7. (optional) `argocd app sync <env>-root && argocd app wait <env>-root`

Violations to reject:
- Applying root-apps before the AppProject exists → Argo rejects with "project not found"
- Full `terraform apply` before ESO CRDs → `no matches for kind ExternalSecret`
- Editing `image-digest.yaml` by hand with mutable tags → promotion script exists for a reason

## Secrets Pattern (stack-agnostic)

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: <component>-env
spec:
  refreshInterval: 1h
  secretStoreRef:
    kind: ClusterSecretStore
    name: <SECRETS_BACKEND>          # e.g. aws-secretsmanager
  target:
    name: <component>-env
  data:
    - secretKey: DATABASE_URL         # key the app expects
      remoteRef:
        key: <SECRETS_NAME>           # e.g. myapp-secrets
        property: <component>_database_url
```

Swap `ClusterSecretStore` kind/provider for GCP SM, Vault, Azure KV without touching the rest of the layout.

## Image Promotion Pattern

- **Source of truth:** `apps/<project>/overlays/<env>/image-digest.yaml` — strategic-merge patches that override each Deployment's `image:` with `<REGISTRY>/<component>@sha256:…`.
- **Promotion flow:** `dev` pins updated by CI after push → human (or script) reruns `update-image-digest.sh --env preprod --tag <same-tag>` → same for `prod`.
- **Never** promote by copying YAML between overlays; always resolve tag → digest fresh so you cannot accidentally ship a mutable tag.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Putting application code or Dockerfiles in gitops repo | App code stays in the source repo; only manifests here |
| Using `:latest` or mutable tags in overlays | Overlays must use `@sha256:` pins; `:latest` only in `base/` |
| One mega AppProject for all envs | One AppProject **per env**, with namespace-scoped destinations |
| Hardcoding secrets as literal values in ConfigMap | All secrets via `ExternalSecret` → `ClusterSecretStore` |
| Running full `terraform apply` before ESO CRDs exist | Always `-target` the ESO Helm release first |
| Skipping `kustomize build` validation before commit | `make validate-gitops` is non-negotiable; CI will reject anyway |
| Coupling TF env count to Argo env count | They can differ: 2 clusters × 3 envs is normal (`dev-cluster` + `shared-cluster` hosting preprod+prod) |
| Embedding project name in shared module | Module stays generic; project name lives in `environments/*/main.tf` only |

## Red Flags — STOP

- About to write app business logic → wrong repo
- About to commit a plaintext secret → use ExternalSecret
- About to apply root-app before AppProject → reorder
- About to skip `make validate-gitops` because "it's a tiny change" → run it
- About to hand-edit a digest → use the promotion script
- About to create a single `prod` environment without `dev` and `preprod` → confirm with user; the promotion pipeline assumes ≥2 envs

## Quick Reference — File Count Sanity Check

For `N` components and `E` environments you should end up with:

- `E` AppProjects + `E` root Applications
- `N` Deployments (or Deployment+Job) in `base/`
- `E` overlay dirs, each with 1 `kustomization.yaml` + 1 `image-digest.yaml` containing `N` patches
- At least `N` ExternalSecrets (often fewer if grouped)
- 1 ClusterSecretStore (provisioned by Terraform, not gitops)

If the counts don't match, something was skipped.
