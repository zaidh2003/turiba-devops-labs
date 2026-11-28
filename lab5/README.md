# Lab 5 · Your first CI pipeline

GitHub user: zaidh2003 · Reference files used (Lab 2 fallback): no

![ci](https://github.com/zaidh2003/turiba-devops-labs/actions/workflows/ci.yml/badge.svg?branch=main)

<!-- Keep every heading as it is: the grader finds the sections by name. Replace every blank (four underscores), and your user name placeholder in the first line and in the badge URL: write your GitHub user name exactly as GitHub shows it. -->

## 1 · Graph predictions

Part 1, step 1.2: fill in this section **before** you run `lab05 graph`. A wrong prediction that you explain earns full marks.

My drawing of the `lab05 graph` jobs, before the first run (boxes and arrows in text are fine):

```text
graph-build ──► graph-test ──┐
                             ├──► graph-package ──► graph-report (if: always)
graph-lint ──────────────────┘
(graph-report also needs graph-build, graph-lint and graph-test)
```

(Written after the first run: I did not write my guesses down before clicking. The drawing is read from the `needs:` lines of `lab05-graph.yml`.)

| # | Question | I predicted, and why | What the run showed |
|---|----------|----------------------|---------------------|
| P1 | Which jobs start together? | `graph-build` and `graph-lint`: neither has `needs:` (written after the run) | Both started at 20:50:05. `graph-test` waited for `graph-build` and started at 20:50:11 |
| P2 | Will `graph-package` find `build.txt`? | No (written after the run): each job runs on a fresh machine, and `graph-test` has a download step that `graph-package` lacks | `graph-package` printed `build.txt: not here: jobs don't share files`; `graph-test` had downloaded the artifact |
| P3 | With `break = build`: which jobs run, which fail, which are skipped? | `graph-build` fails, `graph-lint` runs, `graph-test` and `graph-package` are skipped, `graph-report` still runs because of `if: always()` (written after the run) | `graph-lint: success`, `graph-build: failure`, `graph-test: skipped`, `graph-package: skipped`, `graph-report: success` |

## 2 · Pipeline

- B5, before I filled it in: `localhost` or `db`? I predicted `localhost` because the integration steps run on the runner VM itself, and the service publishes port 5432 to it (written after I filled it in)
- My first red run in Part 2 (the job, the first red step, the error line copied from the log): none, all four checks were green at once on the first run
- What I changed to make it green: nothing
- My lint findings, and how I fixed them (fixed, not silenced): none, `npm run lint` printed no problems
- Part 2 pull request (URL): https://github.com/zaidh2003/turiba-devops-labs/pull/18
- Part 3: will the PR run push an image? I predicted no, a PR only builds (written after the run). What happened: the `image` job on the PR ran with `push` false and skipped the GHCR login, so nothing was pushed
- My image on GHCR, from the `main` run: `ghcr.io/zaidh2003/turiba-devops-labs/api:81a17ba0beaea205c33c1ee0c5137cfd9cb5231a`

## 3 · Red PR

- Red PR (URL): https://github.com/zaidh2003/turiba-devops-labs/pull/19
- The test that failed, with Expected and Received (copied): `✕ DELETE with an id that is not a number answers 404 (4 ms)`, `Expected: 404`, `Received: 500`
- The cause line from "On failure: the API log" (copied): `DELETE /api/todos/abc failed: invalid input syntax for type integer: "abc"`
- The merge box while it was red (the text, copied): `Repository rule violations found. Required status check "integration" is failing.` (the merge was refused; `mergeable_state` was `blocked`; `image` was skipped)
- Which commit did the red check test: your branch alone, or your branch merged with `main`? How do you know? The `pull_request` run tests GitHub's temporary merge of my branch into `main` (`refs/pull/19/merge`), not my branch alone, so a conflict or a change on `main` would show up in the check

## 4 · Answers

**A1.** With `break: build` the jobs were: `graph-lint: success`, `graph-build: failure`, `graph-test: skipped`, `graph-package: skipped`, `graph-report: success`. `graph-test` needs `graph-build`, and `graph-package` needs `graph-test`, so the failure was passed down the graph and both were skipped. `graph-lint` has no `needs`, so it ran anyway. `graph-report` still ran because it has `if: always()`, which replaces the default rule "run only if everything before succeeded".

**A2.** Every job runs on a fresh machine, so files are not shared between jobs. `graph-test` has a step that downloads the artifact `build.txt` that `graph-build` uploaded, and `graph-package` has no such step, so it printed `build.txt: not here`. A `actions/download-artifact` step in `graph-package` would make it find the file.

**A3.** In the integration job the steps run directly on the runner VM, and the PostgreSQL service publishes port 5432 to it, so the database is at `localhost`. In Lab 4 the API runs in a container on a Compose network, where Docker's DNS resolves the service name `db`, and `localhost` would be the API container itself. If the job ran in a container (`container: node:24-alpine`), the steps would be inside a container on the service's network, and the host would be the service label `db`.

**A4.** In PR #19 the required check `integration` failed (`Expected: 404`, `Received: 500`). It tested GitHub's temporary merge of my branch into `main`, not my branch alone. The ruleset stopped the merge: GitHub answered `Required status check "integration" is failing`. `image` was skipped because it needs `lint`, `unit` and `integration`. On my Part 2 PR the `image` job ran but did not push, because the login step and `push:` only apply to the `push` event, which happens on `main`; a PR only builds amd64.
