# Lab 3 · Branch, review, release

<!-- Copy this file to lab3/README.md (Lab 3, step 1.4) and fill it in as you go.
     Keep the headings exactly as they are: the grader looks for them by name.
     Put command output in the ```text blocks. -->

- **Fork:** https://github.com/zaidh2003/turiba-devops-labs
- **Release:** https://github.com/zaidh2003/turiba-devops-labs/releases/tag/v0.1.0
- **Reviewer:** @__REVIEWER__

## Part 1 · Set up

Output of `ssh -T git@github.com` (or `gh auth status`):

```text
Hi zaidh2003! You've successfully authenticated, but GitHub does not provide shell access.
```

Output of `git remote -v`:

```text
origin  git@github.com:zaidh2003/turiba-devops-labs.git (fetch)
origin  git@github.com:zaidh2003/turiba-devops-labs.git (push)
upstream        https://github.com/mleitass/turiba-devops-labs.git (fetch)
upstream        https://github.com/mleitass/turiba-devops-labs.git (push)
```

## Part 2 · Playground

The hash in `.git/refs/heads/main` (step 2.3): `594e8e5ed7b782b4da922db919fd72a6b3e6bbbe`

The first line of `git cat-file -p HEAD` (step 2.3): `tree 6246df39db4c0193d1ee086b4532c335d9cc4ad0`

The conflict block you saw in `config/app.env` (step 2.6):

```text
<<<<<<< HEAD
REPLICAS=2
=======
REPLICAS=3
>>>>>>> feature/scale-up
LOG_LEVEL=info
```

Which value you kept, and why: I kept `REPLICAS=3`, because three replicas still serve traffic if one instance fails, and the feature branch was made for exactly that scale-up.

The final `git log --oneline --graph --all` (step 2.6):

```text
*   4845dd6 Merge branch 'feature/scale-up'
|\  
| * bef2f13 feat: scale to 3 replicas
* | 484339b feat: scale to 2 replicas
|/  
*   07f7530 Merge branch 'feature/logging'
|\  
| * 0c7db89 feat: add log level
* | 46694fd docs: add README
|/  
* 87f587a feat: add health message
* 594e8e5 feat: print done after deploy
* 75ebc07 feat: add app config
* 1340a09 feat: add deploy script
```

`87f587a` is where the fast-forward put `main`: no merge commit, the branch pointer just moved. `07f7530` is the three-way merge. `4845dd6` is the merge where I resolved the conflict.

## Part 3 · Rescue missions

### m1 (worked example)

- PASS line: `PASS m1 2692fe85`
- Symptom: `deploy.sh` was edited and broken (a typo, `--scale api=0`, `sleep 99999`). Nothing was staged or committed.
- Command: `git restore deploy.sh`
- Why this command, and not a more dangerous one: it resets only this one file to the last commit. `git reset --hard` would also throw away every other uncommitted change in the repo, and deleting the folder would lose the history too. The broken edit is gone for good, which is what I wanted, because it was never committed.

### m2

- PASS line: `PASS m2 3580829f`
- Symptom: `git status` showed both `app.js` (the real PORT change) and `.env` (a database password) under "Changes to be committed".
- Command: `git restore --staged .env`, then `echo ".env" >> .gitignore`, `git add .gitignore app.js` and `git commit -m "feat: read port from PORT and ignore .env"`
- Why this command, and not a more dangerous one: `git restore --staged` only takes `.env` out of the index. The file stays on disk and the `app.js` change stays staged. `git reset --hard` would have wiped the real `app.js` work along with it. Committing first and deleting the file later would leave the password in history forever, and history is pushed to everyone. The `.gitignore` line stops a later `git add .` from staging it again.

### m3

- PASS line: `PASS m3 93502403`
- Symptom: the last commit was called `fxi typo` (no Conventional Commit type, and a typo of its own), and `CONTRIBUTING.md` was untracked instead of being in that commit. Nothing was pushed.
- Command: `git add CONTRIBUTING.md`, then `git commit --amend -m "docs: fix typos in README and add CONTRIBUTING"`
- Why this command, and not a more dangerous one: `--amend` replaces only the last commit with one that has the missing file and a proper message, so there is still one clean commit after `docs: add README`. This is safe only because the commit isn't pushed: nobody else has the old hash. `git reset --hard HEAD~1` followed by redoing the work would throw away the README fix. An extra "add forgotten file" commit leaves two commits where one belongs.

### m4

- PASS line: `PASS m4 01fc09ad`
- Symptom: `git log --oneline --graph --all` showed two commits (`feat: add cache settings`, `feat: turn on the cache`) on `main` ahead of `origin/main`. They belong on `feature/cache`. Nothing was pushed.
- Command: `git branch feature/cache` (the new branch points at the two commits), then `git reset --hard origin/main` (on `main`)
- Why this command, and not a more dangerous one: creating the branch first means the commits always have a name, so the reset only moves `main` back and loses nothing. The working tree was clean, so `--hard` had no uncommitted work to destroy. Resetting before creating the branch, or deleting and recreating the repo, would leave the commits reachable only through the reflog, or lose them. Nothing was pushed, so moving `main` rewrites no shared history.

### m5

- PASS line: `PASS m5 81b642b3`
- Symptom: `feat: set replicas to 0` was already on `origin`, and `git log --oneline` in `../m5-teammate` showed the teammate had it too.
- Command: `git revert --no-edit HEAD`, then `git push`. In `m5-teammate`, a plain `git pull` fast-forwarded to the revert.
- Why this command, and not a more dangerous one: `git revert` adds a new commit that undoes the bad one, so history only moves forward and the teammate can simply pull. `git reset --hard HEAD~1` plus `git push --force` would delete a commit the teammate already has. Their next pull would diverge, and their next push could bring the bad commit back or overwrite other people's work.

### m6

- PASS line: `PASS m6 aebc1939`
- Symptom: after `git reset --hard HEAD~3`, `git log --oneline` stopped at `chore: add .gitignore`, and the three newest commits seemed gone.
- Command: `git reflog` showed `b2b821b HEAD@{1}: commit: feat: add request logging` from just before the reset. Then `git reset --hard HEAD@{1}`.
- Why this command, and not a more dangerous one: a reset only moves the branch pointer, and the commits stay in the object store, listed in the reflog for about 90 days. Resetting to the reflog entry puts `main` back exactly where it was, with all three commits. Re-creating the work by hand, or deleting `.git` and cloning again, would lose the local-only commits for good. `git branch rescue b2b821b` would have been an equally safe alternative.

### m7

- PASS line: `PASS m7 771e9486`
- Symptom: `git status` said `HEAD detached from v1.0.0`. The fix commit `fix: validate input in 1.0` was on no branch.
- Command: `git switch -c hotfix/1.0.1`
- Why this command, and not a more dangerous one: it creates a branch at the current commit, so the fix now has a name and survives switching branches. Switching to `main` first would leave the commit orphaned, findable only through the reflog until garbage collection. Committing the fix onto `main` instead would mix it with unreleased work (`feat: add search`).

### m8

- PASS line: `PASS m8 47b862cb`
- Symptom: `./test.sh` passed on the first commit and failed on the latest. One of 20 `docs: add note` commits broke it.
- Command: `git bisect start`, `git bisect bad`, `git bisect good <first commit>`, `git bisect run ./test.sh`. This found `f20edaea55618a20f9cceed3eb16b708cd1ea76b` (`docs: add note 13`). I wrote the hash to `ANSWER` and ran `git bisect reset`.
- Why this command, and not a more dangerous one: bisect does a binary search, so about 5 test runs instead of up to 20. It only checks out commits and doesn't change any. Reverting or resetting commits at random to "see if it helps" would rewrite or clutter history without finding the cause.

## Part 4 · Protected main and pull requests

The rejected push to `main` (step 4.2):

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.        
remote: Review all repository rules at https://github.com/zaidh2003/turiba-devops-labs/rules?ref=refs%2Fheads%2Fmain        
remote: 
remote: - Changes must be made through a pull request.        
remote: 
To https://github.com/zaidh2003/turiba-devops-labs
 ! [remote rejected] main -> main (push declined due to repository rule violations)
error: failed to push some refs to 'https://github.com/zaidh2003/turiba-devops-labs'
```

- PR #1 (`.gitignore`): https://github.com/zaidh2003/turiba-devops-labs/pull/1
- PR #13 (first changelog line, merged first): https://github.com/zaidh2003/turiba-devops-labs/pull/13
- PR #14 (`/healthz` docs, with the conflict): https://github.com/zaidh2003/turiba-devops-labs/pull/14. The `/healthz` row and its changelog line were already on `main` (they came in with the course repo), so a new `/healthz` PR could not conflict. Following the troubleshooting table, I made `docs/changelog-a` and `docs/changelog-b` from the same `main`, each adding a different line at the end of `### Added`. PR #14 contains the resolved conflict.

How I resolved the conflict in PR #14: I squash-merged PR #13, then ran `git switch main && git pull`, `git switch docs/changelog-b` and `git merge main`. That gave `CONFLICT (content): Merge conflict in CHANGELOG.md`:

```text
<<<<<<< HEAD
- Git rescue missions in `lab03-branch-review-release/rescue.sh` (Lab 3)
=======
- Pull request template in `.github/pull_request_template.md` (Lab 3)
>>>>>>> main
```

I kept both lines, removed the three marker lines, checked with `git diff --check` (no output), and committed `Merge branch 'main' into docs/changelog-b`. After the push, PR #14's "Files changed" showed only its own changelog line, and I squash-merged it.

## Part 5 · Release

- Release: https://github.com/zaidh2003/turiba-devops-labs/releases/tag/v0.1.0
- Why `0.1.0` and not `1.0.0`? Under Semantic Versioning, a 0.x version says the project is still in early development and its API can change at any time. `1.0.0` would promise a stable public API, and we will still change it in later sessions.

## Answers

1. In mission 5, why `git revert` and not `git reset --hard` plus a force push?

   The bad commit was already pushed, and the teammate had it. `git revert` adds a new commit that undoes the change, so shared history is only added to and everyone can simply `git pull`. `git reset --hard` plus `git push --force` rewrites history that others already have: their branches diverge from `origin`, their next push can bring the bad commit back, and a force push can also delete other people's commits that were pushed in the meantime. It also needs a force push to `main`, which our ruleset blocks.

2. Why couldn't Git resolve the `CHANGELOG.md` conflict by itself, and how did you decide what to keep?

   Both branches started from the same `main` and each added a different line at the same place, the end of the `### Added` list. Git merges line by line. When both sides change the same spot, it can't know whether you want one line, the other, or both, and in which order, so it stops and asks. I kept both lines, because each describes a real change that is now on `main`. A changelog that loses one of them would be wrong. Then I deleted the three marker lines and checked with `git diff --check`.

3. A colleague says "I'll make a PR to get the latest code." What do they mean, and which command is it?

   They have the words mixed up. A pull request asks others to review and merge your changes into a branch, so it sends code, it doesn't fetch it. To get the latest code, they need `git pull` (a `git fetch` followed by a merge of `origin/main`). For course updates in a fork, that's `git fetch upstream` and `git merge upstream/main`. Because our `main` is protected, that merge then goes in through a PR.

4. After `1.0.0`: what is the next version for (a) a bug fix, (b) a new `/api/todos/search` endpoint, (c) renaming `/api/todos` to `/api/tasks`?

   (a) `1.0.1`, a PATCH for a backwards-compatible bug fix. (b) `1.1.0`, a MINOR for a new, backwards-compatible feature. (c) `2.0.0`, a MAJOR, because renaming an endpoint breaks every client that calls `/api/todos`.
