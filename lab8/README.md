# Lab 8 · Run the whole app

GitHub user: zaidh2003 · Fallback image used: no · Fallback Mission 7 files used: no

Predictions marked "(written after the run)" were written after I had seen the output, not before. Everything in the output blocks is copied from my own terminal.

## 1 · Database with storage

- 🔮 Before deleting the database Pod: will your todo still be there afterwards? I predicted yes (written after the run) because the data lives in the PVC `db-data`, not in the Pod, and the new Pod mounts the same claim at `/var/lib/postgresql/data`. What happened: the todo with id 1 was still there after the Pod was replaced.
- 🔮 PVC right after apply: I predicted Pending (written after the run), because kind binds a claim only when a Pod uses it. It was Pending after 1 second and Bound once the db Pod started.

```text
$ kubectl -n course get pvc          (right after apply)
NAME      STATUS    VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
db-data   Pending                                      standard       <unset>                 1s

$ kubectl -n course get pods,pvc     (after the rollouts)
NAME                       READY   STATUS    RESTARTS   AGE
pod/api-598cc98599-4xmvm   1/1     Running   0          100s
pod/api-598cc98599-5pvtq   1/1     Running   0          100s
pod/api-598cc98599-dp5zm   1/1     Running   0          100s
pod/db-6bbcd9d867-dljvr    1/1     Running   0          100s

NAME                            STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/db-data   Bound    pvc-f4e3756e-eaff-4c84-863b-e590063bb73f   1Gi        RWO            standard       <unset>                 100s

$ curl -s -X POST -H 'Content-Type: application/json' -d '{"title":"survive a restart"}' localhost:8081/api/todos
{"id":1,"title":"survive a restart","done":false,"created_at":"2026-11-28T22:51:36.434Z"}

$ kubectl -n course get pods -l app=db        (before the delete)
NAME                  READY   STATUS    RESTARTS   AGE
db-6bbcd9d867-kx6xq   1/1     Running   0          12m

$ kubectl -n course delete pod -l app=db
pod "db-6bbcd9d867-kx6xq" deleted from course namespace

$ kubectl -n course get pods -l app=db        (after the delete)
NAME                  READY   STATUS    RESTARTS   AGE
db-6bbcd9d867-8m8s2   1/1     Running   0          3s

$ curl -s localhost:8081/api/todos
[{"id":1,"title":"survive a restart","done":false,"created_at":"2026-11-28T22:51:36.434Z"}]
```

The Pod name changed from `kx6xq` to `8m8s2`, and the todo is the same one (same id, same `created_at`).

## 2 · Connect the API

```text
$ kubectl -n course logs deployment/api -c wait-for-db
db:5432 - no response
waiting for db:5432
db:5432 - no response
waiting for db:5432
db:5432 - no response
waiting for db:5432
db:5432 - no response
waiting for db:5432
db:5432 - no response
waiting for db:5432
db:5432 - no response
waiting for db:5432
db:5432 - accepting connections
```

The init container waited about 12 seconds while the database started, then the API container started.

- 🔮 Before looking: will `kubectl -n course get secret db-secret -o yaml` show your password? I predicted no, only something encoded (written after the run), because Secrets are stored base64-encoded. What I saw, in words (I did not paste the value): the YAML has `data:` with one key, `password`, and a long base64 string. That is not readable text, but it is encoding, not encryption: anyone who can read the Secret can decode it. That is why the Secret is created with a command and is never a file in Git.

## 3 · Health and resources

- 🔮 On my working copy only, I pointed the **liveness** probe of the API at `/nope` and applied it. Will those Pods get traffic? Will they be restarted? I predicted yes to both (written after the run): the readiness probe still asks `/healthz`, so the Pods become Ready and get traffic, but the liveness probe gets 404 and the kubelet restarts the container. What happened: exactly that. The Pods were `1/1` and Ready, and RESTARTS grew (1, 1 and 2 within a minute).

```text
$ kubectl -n course get pods -l app=api       (about a minute later)
NAME                   READY   STATUS    RESTARTS      AGE
api-56fdbddfbc-b6plt   1/1     Running   1 (28s ago)   68s
api-56fdbddfbc-vxxjt   1/1     Running   1 (26s ago)   66s
api-56fdbddfbc-z2vmr   1/1     Running   2 (10s ago)   81s

$ kubectl -n course describe pod api-56fdbddfbc-vxxjt         (only the Events)
Events:
  Type     Reason     Age                From               Message
  ----     ------     ----               ----               -------
  Normal   Scheduled  66s                default-scheduler  Successfully assigned course/api-56fdbddfbc-vxxjt to kind-control-plane
  Normal   Started    26s (x2 over 65s)  kubelet            spec.containers{api}: Container started
  Warning  Unhealthy  26s (x2 over 65s)  kubelet            spec.containers{api}: Readiness probe failed: Get "http://10.244.0.14:5000/healthz": dial tcp 10.244.0.14:5000: connect: connection refused
  Normal   Killing    26s                kubelet            spec.containers{api}: Container api failed liveness probe, will be restarted
  Warning  Unhealthy  6s (x5 over 46s)   kubelet            spec.containers{api}: Liveness probe failed: HTTP probe failed with statuscode: 404
```

The first readiness warning is the normal start-up gap: the API was not listening yet. The liveness line shows the 404 from `/nope`.

- How I made Git and the cluster agree again afterwards: I never committed the change. I ran `git restore k8s/` and then `kubectl apply -f k8s/`. `git diff` was empty afterwards and the Deployment rolled out three new Pods with RESTARTS 0.

## 4 · What broke and how I found it

- 🔮 Before applying the teammate's branch, I expected this to go wrong first: the Pods would not start at all (written after the run). In fact the first problem was the new Pod stuck in `Init:0/1`, while the three old Pods kept serving.

| # | What I saw | The command, and the line of output that showed it | My fix (commit) |
|--:|------------|-----------------------------------------------------|-----------------|
| 1 | New Pod stuck at `Init:0/1` for minutes; the old Pods still ran | `kubectl -n course logs <pod> -c wait-for-db` showed `waiting for database:5432` and `database:5432 - no response`; `kubectl -n course get configmap app-config -o jsonpath='{.data.DB_HOST}'` printed `database`. The Service is called `db` | `01e27e7` fix(k8s): point DB_HOST back at the Service named db |
| 2 | New Pod `0/1 CreateContainerConfigError` | `kubectl -n course describe pod <pod>` Events: `Error: couldn't find key pasword in Secret course/db-secret` | `b7705bf` fix(k8s): read DB_PASSWORD from the Secret key password |
| 3 | New Pod `0/1 Running`, never Ready | `kubectl -n course describe pod <pod>` Events: `Readiness probe failed: Get "http://10.244.0.20:5001/healthz": dial tcp 10.244.0.20:5001: connect: connection refused`. The API listens on 5000 | `5c00349` fix(k8s): point the readiness probe at port 5000 |

After the third fix, `kubectl apply -f k8s/` rolled out three new Pods, all `1/1` with RESTARTS 0, and `curl -s localhost:8081/api/todos` still listed my todo.

Because ConfigMap changes do not reach running Pods, I also ran `kubectl -n course rollout restart deployment/api` after fix 1.
