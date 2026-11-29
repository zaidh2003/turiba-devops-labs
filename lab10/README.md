# Lab 10 · Build it from code with OpenTofu

GitHub user: zaidh2003 · Fallback chart used: no

Predictions marked "(written after the run)" were written after I had seen the output, not before. Everything in the output blocks is copied from my own terminal. Where the output is shortened with `head` or `tail`, the command shows it.

## 1 · The cluster and the app from code

```text
$ tofu plan                                    (Part 1: the end of the first plan)
Plan: 1 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + kube_context = (known after apply)

$ time tofu apply -auto-approve                (Part 2, first apply on the existing cluster: 4 resources, last lines)
Apply complete! Resources: 4 added, 0 changed, 0 destroyed.

Outputs:

kube_context = "kind-course"

real    1m41.407s

$ time tofu apply -auto-approve                (from zero, in a fresh clone with no cluster: last lines)
Outputs:

kube_context = "kind-course"

real    2m54.571s

$ tofu plan                                    (right after the first Part 2 apply)
helm_release.course_app: Refreshing state... [id=course-app]

No changes. Your infrastructure matches the configuration.

$ grep -c '"result"' terraform.tfstate
2
```

- 🔮 Before the first plan (Part 1): how many resources will it add, and which values will be `known after apply`? I predicted 1 resource, the cluster, and that `kube_context` would be known after apply (written after the run), because only `kind_cluster.course` exists and its context name only exists once the cluster is made. What happened: `Plan: 1 to add` and `kube_context = (known after apply)`. The cluster's own attributes (endpoint, certificates) are also unknown until it exists.
- 🔮 Before the second plan (Part 2): what will `tofu plan` say right after `tofu apply`? I predicted "No changes" (written after the run), because the state now matches the code. What happened: `No changes. Your infrastructure matches the configuration.`
- 🔮 Where is the database password now? I predicted that it is in the cluster as a Secret and also in the OpenTofu state file in plain text (written after the run), because `random_password` stores its result in the state so that it can give the same value to the Secret every time. What happened: `grep -c '"result"' terraform.tfstate` printed `2`, so the state has the value. `tofu state show kubernetes_secret_v1.db` lists the `data` field too (I hid its value). This is why the state never goes into Git.

## 2 · Change, drift, rebuild

```text
$ tofu apply -var api_replicas=2               (the plan: the symbol and the value that changes)
  # helm_release.course_app will be updated in-place
Plan: 0 to add, 1 to change, 0 to destroy.

$ helm history course-app -n course
REVISION        UPDATED                         STATUS          CHART                   APP VERSION     DESCRIPTION
1               Sun Nov 29 10:01:36 2026        superseded      course-app-0.2.0        1.0.0           Install complete
2               Sun Nov 29 13:56:05 2026        deployed        course-app-0.2.0        1.0.0           Upgrade complete

$ kubectl -n course get deployment api
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
api    2/2     2            2           3h54m

$ tofu plan -var api_replicas=2                (after kubectl -n course delete secret db-secret)
  # kubernetes_secret_v1.db will be created
Plan: 1 to add, 0 to change, 0 to destroy.

$ tofu plan -var api_replicas=2                (after kubectl -n course scale deployment api --replicas=1; the Secret is still deleted)
  # kubernetes_secret_v1.db will be created
Plan: 1 to add, 0 to change, 0 to destroy.

$ kubectl -n course get deployment api         (after the scale)
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
api    1/1     1            1           3h54m

$ tofu apply                                   (the plan, and how many API Pods run afterwards)
  # helm_release.course_app will be updated in-place
  # kubernetes_secret_v1.db will be created
Plan: 1 to add, 1 to change, 0 to destroy.

$ kubectl -n course get deployment api         (20 seconds after that apply)
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
api    3/3     3            3           3h55m

$ time tofu destroy -auto-approve / time tofu apply -auto-approve      (the last lines and the times)
Destroy complete! Resources: 5 destroyed.
real    0m16.632s

Outputs:

kube_context = "kind-course"
real    2m34.437s

$ curl -s localhost:8081/api/todos             (after the rebuild; I used port 8081 because 8080 was in use before)
[]

$ kubectl -n course get pods                   (after the rebuild)
NAME                   READY   STATUS    RESTARTS   AGE
api-66ff94f8db-6b4hs   1/1     Running   0          80s
api-66ff94f8db-cm5ln   1/1     Running   0          80s
api-66ff94f8db-pdhtf   1/1     Running   0          80s
db-6bbcd9d867-nqgx7    1/1     Running   0          80s

$ tofu plan                                    (after the rebuild)
No changes. Your infrastructure matches the configuration.
```

- 🔮 Step 1, `-var api_replicas=2`: which symbol, and which value changes? I predicted `~` (an update in place) of the `helm_release`, with the value `api.replicas` going from 3 to 2 (written after the run), because the variable only feeds the chart's `set` value. What happened: `helm_release.course_app will be updated in-place`, `Plan: 0 to add, 1 to change`. Helm made revision 2 and the Deployment became 2/2.
- 🔮 Step 2, the deleted Secret and the scaled Deployment: what will each plan show? I predicted that the deleted Secret would show up as `+` (to be created) and that the scale would not show up (written after the run), because OpenTofu manages the Secret itself but sees only the Helm release as a whole, not the objects inside it. What happened: exactly that. The deleted Secret appeared as `will be created`. After the `kubectl scale`, the plan still said only `1 to add`: the Deployment going from 2 to 1 Pod was invisible. (The Secret was still deleted at that point, which is why the same line is in both plans.)
- 🔮 Step 3, a plain `tofu apply`: what will the plan contain, and how many API Pods afterwards? I predicted that it would create the Secret and update the release in place, and that 3 API Pods would run (written after the run), because the plain apply uses `api_replicas = 3` again and Helm renders a new revision with `replicas: 3`. What happened: `Plan: 1 to add, 1 to change`, and the Deployment was 3/3. The hand-made scale to 1 was overwritten, but only because I also changed a value in the release. A plan that only differed by the scale would have said "No changes".
- 🔮 Step 4, after `tofu destroy` and `tofu apply`: is the todo still there? I predicted no (written after the run), because destroy deletes the whole cluster, including the PVC with the database. What happened: `[]`. The todo I saved before (id 1, "before the rebuild") is gone. The rebuild took 16 s to destroy and 2m34s to apply, and `tofu plan` afterwards said "No changes".

## 3 · What broke and how I found it

- 🔮 Before `tofu plan` on the teammate's branch, I expected this to go wrong first: that `tofu plan` would fail at once (written after the run). In fact the first problem came one step earlier: `tofu init` failed. Only one of the three faults ran without an error and was visible only in the plan. I did not apply the broken branch.

| # | What I saw | The command, and the line of output that showed it | My fix (commit) |
|--:|------------|-----------------------------------------------------|-----------------|
| 1 | `tofu init` stopped with an error | `tofu init`: `Error: Failed to query available provider packages` / `Could not retrieve the list of available versions for provider hashicorp/kind`. The kind provider is `tehcyx/kind` | `12e4931` fix(infra): use tehcyx/kind as the kind provider source |
| 2 | `tofu plan` stopped with an error | `tofu plan`: `Error: Error locating chart` / `Unable to locate chart ./../chart/course-app`. The folder is `charts/course-app` | `7432bd7` fix(infra): point the chart path at ../charts/course-app |
| 3 | `tofu plan` worked, but it wanted to replace the release | `tofu plan`: `# helm_release.course_app must be replaced`, `~ namespace = "course" -> "courses" # forces replacement` and `Plan: 1 to add, 0 to change, 1 to destroy.` The teammate had written the namespace as the string `"courses"` | `1689efa` fix(infra): take the release namespace from the Namespace resource |

After the three fixes, `infra/` on `main` is the same as before the teammate's commit, and `tofu plan` says "No changes".

## 4 · In my own words

- Why `.terraform.lock.hcl` goes into Git and `terraform.tfstate` doesn't: the lock file records the exact version and checksum of every provider, so that I, the grader and anyone with a fresh clone download the same plugins. It holds no secrets. The state file is a record of what exists on my machine, and it holds every value in plain text, including the random database password (my `grep` found it) and the cluster's keys. Anyone who gets it can read them, and it belongs to my own cluster, not to the project.
- What `-/+ … # forces replacement` means, and what it would have cost me in Part 4: `-/+` means that OpenTofu cannot change the setting in place, so it destroys the resource and creates a new one. With the namespace changed to `"courses"`, the Helm release would have been uninstalled and installed again. The PVC belongs to the release, so the database and all todos would have been deleted. I saw the same thing in Mission 9 after `helm uninstall`: the todo list was empty afterwards.
- What I would lose by ending the day with `kind delete cluster` instead of `tofu destroy`: the cluster would be gone, but the state file would still say that it exists. Then every `tofu plan`, `apply` and `destroy` would stop with `could not locate any control plane nodes for cluster named 'course'`, and I would have to delete the state files by hand before I could build again. With `tofu destroy`, OpenTofu removes everything in the right order and updates the state.
