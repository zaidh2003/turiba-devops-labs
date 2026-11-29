# Capstone · `zaidh2003/turiba-devops-labs`

The course todo app, from a commit to a running cluster: Compose on my laptop, CI on every pull request, a release from a tag, and Helm on a kind cluster that OpenTofu builds.

## Run it from zero

Tested on 29 Nov 2026 in a new folder cloned from GitHub, with no kind cluster and nothing on port 8080, on Windows 11 with WSL (Ubuntu) and Docker Desktop. The cluster part (steps 3–5) took about 5 minutes, of which `tofu apply` was 2m54s.

**You need:** Docker, kind, kubectl, Helm and OpenTofu (the course setup).

```bash
# 1 · Get the code
git clone https://github.com/zaidh2003/turiba-devops-labs.git
cd turiba-devops-labs

# 2 · The whole app on this laptop, with Compose
cp .env.example .env                 # then put your own password in .env: DB_PASSWORD=...
docker compose down -v               # only if you ran this app before: an old database volume keeps the old password
docker compose up -d --build --wait
docker compose ps                    # db, api and web are running
curl -s -X POST -H 'Content-Type: application/json' -d '{"title":"hello"}' localhost:8080/api/todos
# or open http://localhost:8080 in the browser
docker compose down                  # stop it before step 3

# 3 · The cluster, from code: the kind cluster, the Namespace, the Secret and my chart
cd infra
tofu init
tofu apply                           # type yes; about 2 minutes
kubectl -n course get deploy api -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
kubectl -n course get pods           # 3 api + 1 db, all 1/1 Running

# 4 · Use the app on the cluster (second terminal for the port-forward)
kubectl -n course port-forward service/api 8081:80
curl -s -X POST -H 'Content-Type: application/json' -d '{"title":"survive a restart"}' localhost:8081/api/todos
kubectl -n course delete pod -l app=db
kubectl -n course rollout status deployment/db
# start the port-forward again, then:
curl -s localhost:8081/api/todos     # the todo is still there

# 5 · Upgrade and roll back with Helm
helm upgrade course-app ../charts/course-app -n course --set api.replicas=2
helm rollback course-app 1 -n course
helm history course-app -n course

# 6 · Clean up
tofu destroy                         # in infra/; type yes
```

OpenTofu makes the database password itself (`random_password`) and the Secret `db-secret`, so there is no Secret command in this path. To install the chart by hand on a cluster that you made with `kind create cluster` instead:

```bash
kubectl create namespace course
kubectl -n course create secret generic db-secret --from-literal=password='<choose a password>'
helm install course-app charts/course-app -n course
```

## Architecture

```mermaid
flowchart LR
  L["Laptop<br/>docker compose up"] --> PR["Pull request"]
  PR --> CI["CI: lint, unit, integration,<br/>gitleaks, image + Trivy + smoke test"]
  CI --> M["main"]
  M --> T["tag v1.0.0"]
  T --> R["release.yml<br/>api:1.0.0 on GHCR<br/>+ GitHub Release"]
  R --> H["helm_release in OpenTofu<br/>charts/course-app"]
  H --> K["kind cluster<br/>API + PostgreSQL on a PVC"]
```

Every change reaches `main` through a pull request in this fork, and `main` is protected by a ruleset that requires the CI checks. A tag `v*` starts `release.yml`, which builds the image for amd64 and arm64, pushes it to GHCR and creates the GitHub Release. The Helm chart in `charts/course-app/` describes the API and PostgreSQL (with a PVC, a ConfigMap, probes and resource limits). OpenTofu in `infra/` creates the kind cluster, the Namespace and the Secret with a random password, and installs the chart, so one `tofu apply` rebuilds everything.

## What is where

| Path | What it is |
|------|------------|
| `api/` | The course API, with my multi-stage, non-root `api/Dockerfile` (base image digest pinned, `perl-base` patched after a Trivy finding) |
| `web/` | The front end (nginx) with my `web/nginx.conf`, run in Compose only |
| `compose.yaml`, `.env.example` | The whole app on a laptop: `db`, `api` and `web`, two networks, a named volume |
| `.github/workflows/ci.yml` | `lint`, `unit`, `integration`, `gitleaks`, and `image` (smoke test, Trivy scan, then push from `main`) |
| `.github/workflows/release.yml` | A tag `v*` builds and pushes the image and creates the GitHub Release |
| `.github/dependabot.yml` | Weekly updates for npm (`/api`), GitHub Actions and Docker (`/api`) |
| `charts/course-app/` | The Helm chart: Deployment and Service for `api` and `db`, ConfigMap, PVC. The image and the replica count come from `values.yaml` |
| `infra/` | OpenTofu: `kind_cluster`, Namespace, `random_password`, Secret and `helm_release`. The lock file is committed; the state is not |
| `lab2/` … `lab9/` | My write-ups for the labs and missions |
| `lab01-…/` … `lab10-…/`, `capstone-brief/` | Course folders, not edited |

The break-fix parts of Missions 8 and 9 start from a commit made by the course's `break.sh`. The fallback files from the course were not used.

## Level and evidence

I claim **Minimum plus T1 and T2** (Target, without T3).

| Item | Evidence |
|------|----------|
| **M1** Containers and local dev | [`api/Dockerfile`](https://github.com/zaidh2003/turiba-devops-labs/blob/main/api/Dockerfile), [`compose.yaml`](https://github.com/zaidh2003/turiba-devops-labs/blob/main/compose.yaml), [PR #16](https://github.com/zaidh2003/turiba-devops-labs/pull/16) |
| **M2** Version control | Ruleset [`protect-main`](https://github.com/zaidh2003/turiba-devops-labs/rules/25423886); every change is a merged PR, for example [#18](https://github.com/zaidh2003/turiba-devops-labs/pull/18), [#35](https://github.com/zaidh2003/turiba-devops-labs/pull/35), [#42](https://github.com/zaidh2003/turiba-devops-labs/pull/42); Conventional Commits |
| **M3** CI | [`ci.yml`](https://github.com/zaidh2003/turiba-devops-labs/blob/main/.github/workflows/ci.yml); a green run on `main`: [run 46238158800](https://github.com/zaidh2003/turiba-devops-labs/actions/runs/46238158800); smoke test: [PR #22](https://github.com/zaidh2003/turiba-devops-labs/pull/22) |
| **M4** Release 1.0.0 | [Release v1.0.0](https://github.com/zaidh2003/turiba-devops-labs/releases/tag/v1.0.0) by `github-actions[bot]`; [release run 46238194192](https://github.com/zaidh2003/turiba-devops-labs/actions/runs/46238194192); image `ghcr.io/zaidh2003/turiba-devops-labs/api:1.0.0` |
| **M5** Kubernetes with Helm | [`charts/course-app/`](https://github.com/zaidh2003/turiba-devops-labs/tree/main/charts/course-app) ([PR #35](https://github.com/zaidh2003/turiba-devops-labs/pull/35), [#36](https://github.com/zaidh2003/turiba-devops-labs/pull/36), [#40](https://github.com/zaidh2003/turiba-devops-labs/pull/40)): image tag `1.0.0` in `values.yaml`, probes and resources in the templates, ConfigMap, the Secret made outside Git, a PVC; upgrade and rollback in [`lab9/README.md`](https://github.com/zaidh2003/turiba-devops-labs/blob/main/lab9/README.md) |
| **M6** No secrets in Git | The `gitleaks` job on every PR; the Secret is made by a command or by OpenTofu; `.env`, state files and kubeconfigs are ignored ([`infra/.gitignore`](https://github.com/zaidh2003/turiba-devops-labs/blob/main/infra/.gitignore)) |
| **M7** This file | `capstone/README.md` |
| **T1** Infrastructure as code | [`infra/`](https://github.com/zaidh2003/turiba-devops-labs/tree/main/infra) ([PR #39](https://github.com/zaidh2003/turiba-devops-labs/pull/39), [#41](https://github.com/zaidh2003/turiba-devops-labs/pull/41)): `tofu apply` made the cluster and installed the chart in 1m41s, and `tofu plan` right after said "No changes" |
| **T2** Security gates | The ruleset [`protect-main`](https://github.com/zaidh2003/turiba-devops-labs/rules/25423886) now requires `gitleaks` next to the four other checks. [PR #42](https://github.com/zaidh2003/turiba-devops-labs/pull/42): a `gitleaks` job, a Trivy scan in `image` before the push (it found three CRITICAL `perl-base` CVEs with a fix, which I patched in `api/Dockerfile`), every action pinned to a full commit SHA with its version in a comment, and [`dependabot.yml`](https://github.com/zaidh2003/turiba-devops-labs/blob/main/.github/dependabot.yml). Dependabot opened five PRs, [#45](https://github.com/zaidh2003/turiba-devops-labs/pull/45) to [#49](https://github.com/zaidh2003/turiba-devops-labs/pull/49), each closed with a comment that gives the reason |

## When it breaks

These are the three faults I met on the cluster (Missions 8 and 9), and the command that shows each one:

1. **A Pod stuck in `CreateContainerConfigError`**: a Secret or a key name that doesn't exist. `kubectl -n course describe pod <pod>` ends its Events with `couldn't find key … in Secret course/db-secret`.
2. **A Pod `0/1 Running` that never becomes ready**: the readiness probe asks the wrong port or path. `kubectl -n course describe pod <pod>` shows `Readiness probe failed: … connection refused`. The same command with a failing liveness probe shows `Liveness probe failed` and `RESTARTS` growing.
3. **A new API Pod stuck in `Init:0/1`**: the init container waits for a database host that doesn't exist (a wrong `DB_HOST`). `kubectl -n course logs <pod> -c wait-for-db` repeats `waiting for …:5432` and `no response`.

Two more I saw: `helm upgrade` with an image tag that doesn't exist says "deployed" but the new Pod shows `ErrImagePull` (`kubectl -n course get pods`); and `helm template` renders an empty `replicas:` when a value is misspelled in `values.yaml`.

## Known issues

- **T3 (the Grafana dashboard) is not done.** I did not install kube-prometheus-stack.
- **No extension** (Excellent).
- **`k8s/` is gone.** The Lab 9 brief says to move the manifests into the chart and delete `k8s/`; the capstone brief says not to delete `k8s/`. I followed the Lab 9 brief, so the Mission 7 and 8 checks that read `k8s/` can no longer find it. The same files are in `charts/course-app/templates/`.
- **Mission 10 is partly done.** `infra/` works and is in `main`, but my change/drift/rebuild and break-fix parts and `lab10/README.md` are not finished.
- I did not merge any of the five first Dependabot PRs (Node 26, `trivy-action`, `eslint`, `globals` and `express`), because each one changes what is shipped or a security action, and would need a new release. I closed them with a comment that says why. They are listed under T2.
- Compose keeps its database volume between runs. After I changed the password in `.env`, the API answered `internal error` until I ran `docker compose down -v`.
- Some write-ups contain predictions that I wrote after the run, and they say so ("written after the run").

## AI use

I used Claude (Claude Code) for most of this work. It wrote most of the manifests, workflow files, the chart and the OpenTofu code, and it opened and merged the pull requests in my fork. I ran the commands that need my laptop (Docker, kind, Helm, OpenTofu), pushed the tags and pasted the real output back. The output blocks and the faults I describe come from my own cluster, but I did not write most of the code myself. I am still learning to explain every line of it before the exam.
