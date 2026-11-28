# Lab 6 · Test what you ship, ship a release

GitHub user: zaidh2003 · Reference pipeline used (Part 0 fallback): no

<!-- Keep every heading as it is: the grader finds the sections by name. Replace every blank (four underscores), and zaidh2003 in the first line and in section 3. -->

## 1 · Smoke test

- The names of my smoke-test steps in the `image` job: `Build for the smoke test (amd64, kept on the runner)` and `Smoke test the image`, both before `Build, and push from main only`
- What my smoke test asks, and what makes it fail: it builds the image for the runner with `load: true`, starts it with `docker run -d --name smoke -p 5000:5000`, and asks `GET /` with `curl --fail --retry 10 --retry-all-errors`. If the container never answers with a 2xx status, the step prints `docker logs smoke` and exits 1
- 🔮 Part 1, before my first run: will my code pass the smoke test? I predicted yes (written after the run, I did not note it down before) because the code answers `GET /` without a database. What happened: the smoke step passed on PR #22 and on the `main` run, and `curl` printed the `course-api` name and version
- 🔮 Part 2, before the checks finished: which checks will go red after `break.sh`? I predicted only `image` (written after the run) because `lint`, `unit` and `integration` run the source tree, and only the image is built from the build context

## 2 · What broke and how I found it

- The check and the step that went red: `image`, in the step `Smoke test the image` (PR #23, first commit `feat(api): log a startup banner`). `lint`, `unit` and `integration` were green
- The log line that showed the cause (copied from the log):

```text
Error: Cannot find module './banner'
Require stack:
- /app/server.js
```

- The cause, in my own words: the teammate's commit added `banner.js` and made `server.js` require it, but it also added `banner.js` to `api/.dockerignore`. The build context therefore did not contain the file, `COPY . .` could not copy it, and the container crashed on start with `Cannot find module`. `curl` never got an answer (`Connection refused`, then the retries ran out), and the step printed the container's log
- Why `lint`, `unit` and `integration` stayed green: they run on the runner against the source checkout, where `api/banner.js` exists. `.dockerignore` only affects what goes into the image, so only the check that starts the image could see the problem
- My fix, and the commit that made it: I deleted only the two `banner.js` lines (the comment and the entry) from `api/.dockerignore`, so `.env` and `node_modules` stay out of the image. Commit `fix(api): keep banner.js in the image`; all four checks were green on it, and PR #23 was merged after that

## 3 · Release

- Release page: https://github.com/zaidh2003/turiba-devops-labs/releases/tag/v0.2.0
- Image: `ghcr.io/zaidh2003/turiba-devops-labs/api:0.2.0`, platforms: `linux/amd64` and `linux/arm64` (built by the release workflow with `platforms: linux/amd64,linux/arm64`)
- One thing in Part 3 that didn't work the first time, and how I fixed it: the first `git push origin v0.2.0` failed with `HTTP 403` / `unexpected disconnect` from the environment I was working in, and no tag reached GitHub. `release.yml` was already merged, so I pushed the tag from my own machine, and the `release` run on `v0.2.0` succeeded
