# Lab 9 · Package it with Helm

GitHub user: zaidh2003 · Fallback image used: no · Fallback Mission 8 files used: no

Predictions marked "(written after the run)" were written after I had seen the output, not before. Everything in the output blocks is copied from my own terminal.

## 1 · The chart

```text
$ helm lint charts/course-app
==> Linting charts/course-app
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed

$ helm template course-app charts/course-app -n course --set api.replicas=2 | grep -E 'replicas:|image:'
  replicas: 2
          image: postgres:17-alpine
          image: "ghcr.io/zaidh2003/turiba-devops-labs/api:0.2.0"
  replicas: 1
          image: postgres:17-alpine

$ helm template course-app charts/course-app -n course | grep -E 'replicas:|image:'      (without --set)
  replicas: 3
          image: postgres:17-alpine
          image: "ghcr.io/zaidh2003/turiba-devops-labs/api:0.2.0"
  replicas: 1
          image: postgres:17-alpine
```

- 🔮 Before running `helm template … --set api.replicas=2`: which lines of the output change, and which file decides that? I predicted (written after the run) that only the API's `replicas:` line changes, and that `values.yaml` decides it when I don't use `--set`, because the template reads `.Values.api.replicas`. What happened: exactly that. The API line went from 3 to 2; the db line (`replicas: 1`) is fixed in its own template and did not change. Without `--set` the output said 3, the number in `values.yaml`.
- In my own words, why the Namespace and the Secret are **not** in the chart: Helm only manages objects it made, and it refuses to take over an object that already exists without its own labels (`invalid ownership metadata`). The Namespace has to exist before the release, because `helm install -n course` puts the release record into it. The Secret holds the password, and anything in the chart is a file in Git, so the password would be in the repository. Both are made with `kubectl` before the install.

## 2 · Install, upgrade, rollback

```text
$ helm install course-app charts/course-app -n course        (the second install, from step 4; the first run's output scrolled off)
NAME: course-app
LAST DEPLOYED: Sun Nov 29 01:35:13 2026
NAMESPACE: course
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete

$ helm upgrade course-app charts/course-app -n course --set api.image.tag=does-not-exist
(no error: the upgrade was accepted; see the history below, revision 2 "Upgrade complete")

$ kubectl -n course get pods -l app=api        (about 30 seconds later; the first line scrolled off)
api-598cc98599-qlkzb   1/1     Running        0          2m26s
api-598cc98599-zk2nl   1/1     Running        0          2m26s
api-ccdc4965d-rslm7    0/1     ErrImagePull   0          41s

$ curl -s localhost:8081/api/todos             (during the bad upgrade)
[{"id":1,"title":"packaged by helm","done":false,"created_at":"2026-11-28T23:34:29.695Z"}]

$ helm history course-app -n course            (before the rollback)
REVISION        UPDATED                         STATUS          CHART                   APP VERSION     DESCRIPTION
1               Sun Nov 29 01:32:45 2026        superseded      course-app-0.1.0        0.2.0           Install complete
2               Sun Nov 29 01:34:29 2026        deployed        course-app-0.1.0        0.2.0           Upgrade complete

$ helm rollback course-app 1 -n course
Rollback was a success! Happy Helming!

$ helm history course-app -n course            (after the rollback)
REVISION        UPDATED                         STATUS          CHART                   APP VERSION     DESCRIPTION
1               Sun Nov 29 01:32:45 2026        superseded      course-app-0.1.0        0.2.0           Install complete
2               Sun Nov 29 01:34:29 2026        superseded      course-app-0.1.0        0.2.0           Upgrade complete
3               Sun Nov 29 01:35:11 2026        deployed        course-app-0.1.0        0.2.0           Rollback to 1
```

- 🔮 Before the upgrade with a tag that doesn't exist: will `helm upgrade` say that it failed? Will `GET /api/todos` still answer? I predicted (written after the run) that Helm would not say it failed and that the todos would still answer, because Helm only reports that the cluster accepted the Deployment, and a rolling update keeps the old Pods until a new one is Ready. What happened: no error; the new Pod was `ErrImagePull` while the two old Pods stayed `1/1`, and `GET /api/todos` returned my todo. Revision 2 is marked `deployed` even though its Pod never started.
- 🔮 Before the rollback: which revision number will `helm rollback course-app 1` create? I predicted 3 (written after the run), because a rollback is a new revision with the old settings, and history never goes backwards. What happened: revision 3, with the description "Rollback to 1".
- 🔮 Before `helm uninstall` and a new `helm install`: will your todo still be there? I predicted no (written after the run), because the PVC belongs to the release and is deleted with it. What happened: the todo list was empty.

```text
$ helm uninstall course-app -n course
release "course-app" uninstalled

$ kubectl -n course get pvc,secret
NAME                            STATUS        VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/db-data   Terminating   pvc-ca036c7c-ab6d-4ffd-94b6-cbfc8f40c8f7   1Gi        RWO            standard       <unset>                 2m27s

NAME               TYPE     DATA   AGE
secret/db-secret   Opaque   1      2m28s

$ kubectl -n course wait --for=delete pvc/db-data --timeout=120s
persistentvolumeclaim/db-data condition met

$ curl -s localhost:8081/api/todos             (after uninstall and install)
[]

$ kubectl -n course get pods
NAME                   READY   STATUS    RESTARTS   AGE
api-598cc98599-26sm9   1/1     Running   0          23s
api-598cc98599-28ltl   1/1     Running   0          23s
api-598cc98599-vvbpt   1/1     Running   0          23s
db-6bbcd9d867-skcjk    1/1     Running   0          23s
```

The Secret stayed (it is not part of the release); the PVC went with the release, and the data with it.

## 3 · What broke and how I found it

- 🔮 Before upgrading with the teammate's branch, I expected this to go wrong first: (written after the run) that the upgrade would fail at once. It did: the first problem was a template error, before anything reached the cluster.

| # | What I saw | The command, and the line of output that showed it | My fix (commit) |
|--:|------------|-----------------------------------------------------|-----------------|
| 1 | `helm upgrade` failed at once and the release stayed at revision 1 | `helm upgrade course-app charts/course-app -n course`: `nil pointer evaluating interface {}.repository` at `api-deployment.yaml:31:28`, in `<.Values.api.images.repository>`. The value is called `api.image` | `2deacad` fix(chart): spell api.image.repository the way values.yaml does |
| 2 | `helm upgrade` failed again, history still revision 1 | `helm upgrade course-app charts/course-app -n course`: `Namespace "course" ... exists and cannot be imported into the current release: invalid ownership metadata`. The teammate had added `templates/namespace.yaml` | `401fb7d` fix(chart): take the Namespace out of the chart |
| 3 | `helm upgrade` said `Upgrade complete`, but the API had only 1 Pod | `kubectl -n course get deployment api` showed `1/1`; `helm template course-app charts/course-app -n course \| grep -B1 -A1 'replicas:'` showed an empty `replicas:`; `values.yaml` said `replicaCount: 3` while the template reads `.Values.api.replicas` | `81012b3` fix(chart): name the value api.replicas again |

After the third fix: `helm upgrade` made revision 3 ("Upgrade complete"), `kubectl -n course rollout status deployment/api` said "successfully rolled out", and `kubectl -n course get deployment api` showed `3/3`.

```text
$ kubectl -n course get deployment api
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
api    3/3     3            3           7m2s

$ helm history course-app -n course
REVISION        UPDATED                         STATUS          CHART                   APP VERSION     DESCRIPTION
1               Sun Nov 29 01:35:13 2026        superseded      course-app-0.1.0        0.2.0           Install complete
2               Sun Nov 29 01:40:46 2026        superseded      course-app-0.1.0        0.2.0           Upgrade complete
3               Sun Nov 29 01:42:12 2026        deployed        course-app-0.1.0        0.2.0           Upgrade complete
```
