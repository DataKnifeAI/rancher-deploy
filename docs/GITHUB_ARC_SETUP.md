# GitHub Actions Runner Controller (ARC) on nprd-apps

## Status (live 2026-12-12)

ARC is **back on nprd-apps** as a Helm canary (not Terraform, not Fleet yet).

| Item | Live |
|------|------|
| Controller | `gha-runner-scale-set-controller` **0.15.1** in `arc-systems` |
| Scale set | `dkai-nprd` in `arc-runners` (`minRunners: 1`, `maxRunners: 5`) |
| Runner group | **NRPD Auto Scale** (pre-existing org group) |
| Auth | GitHub App `arc-runner-controller-dkai`, secret `arc-runners/arc-github-app` |
| `runs-on` | `dkai-nprd` |
| GitHub | runner `dkai-nprd-runner-*` reported **online**, idle |
| CI still on GitLab | `managed-cicd` GitLab runner chart `0.93.3` |

Jobs pick this scale set with:

```yaml
runs-on: dkai-nprd
```

Most org workflows still use `ubuntu-latest`. Leave untrusted / public-fork jobs on GitHub-hosted runners.

The old Terraform `deploy_arc_*` path stays gone. Durable deploy lives in **gitops-tools** `github-runner/overlays/nprd-apps` once that overlay is on `main` and Fleet monitors the path.

Smoke job [rancher-deploy#49037476092](https://github.com/DataKnifeAI/rancher-deploy/actions/runs/49037476092) succeeded on `dkai-nprd`. Dispatch `.github/workflows/arc-smoke.yml` after that workflow is on `main`.

Orphan `managed-cicd/github-app-secret` is the same App material copied into `arc-github-app`. Delete the orphan after soak.

---

## Goal (reinstall, done as canary)

Stand up **ephemeral** GitHub Actions runners on **nprd-apps** via the current
[Actions Runner Controller](https://docs.github.com/en/actions/how-tos/manage-runners/use-actions-runner-controller/about-arc)
(**gha-runner-scale-set** mode only — legacy summerwind CRDs are unsupported).

| Item | Choice |
|------|--------|
| Cluster | **nprd-apps** (same place as GitLab runners; keep prd free of untrusted CI code) |
| Chart pin | **`0.15.1`** (controller + scale set must match) |
| Namespaces | `arc-systems` (controller + listener), `arc-runners` (ephemeral runner pods) |
| Auth | **GitHub App** at org scope (`DataKnifeAI`) |
| Scale set name / `runs-on` | `dkai-nprd` |
| Min / max | `minRunners: 1` (keep one idle runner online), `maxRunners: 5` |
| Gitops home | New overlay under **gitops-tools** (do **not** revive Terraform `deploy_arc_*`) |

---

## Prerequisites

1. Org GitHub App with **Organization → Self-hosted runners: Read and write** and **Metadata: Read**.
   Repo-level **Administration: Read and write** is only required for repo-scoped registration.
2. Decide **which workflows** move off `ubuntu-latest`.
3. Runner group membership controls which repos can use the scale set. **NRPD Auto Scale** currently has `visibility: all`.
4. Network: runners need egress to `github.com` / `*.actions.githubusercontent.com`.

---

## Phase 0 — GitHub App secret

The existing org App `arc-runner-controller-dkai` still authenticates. Recreate the in-cluster secret from that App (do not commit):

```bash
kubectl --context=nprd-apps create namespace arc-systems
kubectl --context=nprd-apps create namespace arc-runners

kubectl --context=nprd-apps -n arc-runners create secret generic arc-github-app \
  --from-literal=github_app_id='<APP_ID>' \
  --from-literal=github_app_installation_id='<INSTALLATION_ID>' \
  --from-file=github_app_private_key=./dkai-arc-nprd.pem
```

---

## Phase 1 — Controller

```bash
helm upgrade --install arc \
  --kube-context nprd-apps \
  --namespace arc-systems \
  --create-namespace \
  --version 0.15.1 \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller

kubectl --context=nprd-apps -n arc-systems get pods
# controller: arc-gha-rs-controller-…
# listener:   dkai-nprd-<hash>-listener
```

---

## Phase 2 — Scale set

```bash
helm upgrade --install dkai-nprd \
  --kube-context nprd-apps \
  --namespace arc-runners \
  --create-namespace \
  --version 0.15.1 \
  -f helm-values/arc-dkai-nprd.yaml \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set
```

Helm `--set minRunners=1` can type-conflict with chart ints; use the values file.

Do **not** set `listenerTemplate.spec` without a `containers` list — the CRD requires it.

Smoke:

```yaml
jobs:
  arc-smoke:
    runs-on: dkai-nprd
    steps:
      - run: echo ok && uname -a
```

Confirm GitHub org → Actions → Runners shows the scale-set runner **online**, and an ephemeral pod appears in `arc-runners` then is replaced after the job.

---

## Phase 3 — Harden

- **Container mode:** default is a single runner container (no Docker daemon). Jobs that need Docker need DinD / kubernetes container mode later.
- **Resources:** runner pods request `100m` / `256Mi`, limit `2` CPU / `4Gi`.
- **Node placement:** runner pods avoid control-plane nodes (`node-role.kubernetes.io/control-plane DoesNotExist`).
- **RBAC:** runners should not mount cluster-admin kubeconfigs.
- Runner image is pinned to `ghcr.io/actions/actions-runner:2.339.0`.

---

## Phase 4 — GitOps (gitops-tools)

1. Overlay: **gitops-tools** `github-runner/overlays/nprd-apps` (controller + scale set HelmCharts).
2. Target **nprd-apps only**. Add that path to Fleet GitRepo `gitops-tools-nprd-apps` after the overlay is on gitops-tools `main`.
3. Secret bootstrap stays manual (`arc-runners/arc-github-app`); Fleet cannot create the GitHub App PEM.
4. Do **not** reintroduce ARC into **rancher-deploy** Terraform. Scale-set values also live in `helm-values/arc-dkai-nprd.yaml` for the Helm canary.

Upgrade rule from upstream: Helm does not upgrade ARC CRDs in place. For chart bumps, uninstall scale sets → uninstall controller → apply new CRDs/charts at one version.

---

## Phase 5 — Workflow cutover

1. Add `runs-on: dkai-nprd` to selected workflows that need private network or larger disks.
2. Leave public / untrusted workflows on `ubuntu-latest`.
3. Keep GitLab runners for GitLab-mirrored pipelines.

---

## Rollback

```bash
helm --kube-context nprd-apps uninstall dkai-nprd -n arc-runners
# wait until ephemeral runners and listener are gone
helm --kube-context nprd-apps uninstall arc -n arc-systems
kubectl --context=nprd-apps delete crd \
  autoscalingrunnersets.actions.github.com \
  ephemeralrunnersets.actions.github.com \
  ephemeralrunners.actions.github.com \
  autoscalinglisteners.actions.github.com 2>/dev/null || true
```

GitHub-hosted and GitLab runners are unaffected.

---

## Why nprd (not prd)

GitHub’s guidance is to isolate runners from production workloads: Actions jobs run arbitrary
code from workflows. nprd already hosts Harbor and GitLab runners; prd hosts Authentik, Coder,
and game/data planes.

---

## References

- [Deploying runner scale sets](https://docs.github.com/en/actions/how-tos/manage-runners/use-actions-runner-controller/deploy-runner-scale-sets)
- [Authenticating ARC to the GitHub API](https://docs.github.com/en/actions/how-tos/manage-runners/use-actions-runner-controller/authenticate-to-the-api)
- Chart releases: `actions/actions-runner-controller` (`gha-runner-scale-set` / `-controller`)
- Prior removal notes: [UPGRADE_PLAN.md](UPGRADE_PLAN.md) item #12; [OPS_NOTES.md](OPS_NOTES.md)
