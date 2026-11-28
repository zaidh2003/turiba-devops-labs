# Lab 7 · Run it on a cluster

GitHub user: zaidh2003 · Fallback image used: no

<!-- Keep every heading as it is: the grader finds the sections by name. Replace every blank (four underscores). Paste command output inside the ```text blocks. -->

## 1 · Deploy

- 🔮 Before my first `apply`: how many Pods, and what their names start with? I predicted 3 Pods, with names starting with `api-` (written after the run, I did not note it down before), because the Deployment says `replicas: 3` and a Pod is named after its ReplicaSet. What happened: 3 Pods, `api-869ccb9fb8-…`, all `1/1 Running` after about 45 seconds.

```text
$ kubectl -n course get deploy,rs,pods
NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/api   3/3     3            3           43s

NAME                             DESIRED   CURRENT   READY   AGE
replicaset.apps/api-869ccb9fb8   3         3         3       43s

NAME                       READY   STATUS    RESTARTS   AGE
pod/api-869ccb9fb8-6fx6f   1/1     Running   0          43s
pod/api-869ccb9fb8-nm4mz   1/1     Running   0          43s
pod/api-869ccb9fb8-wnz47   1/1     Running   0          43s

$ curl -s localhost:8081/        (port-forward service/api 8081:80; 8080 was taken by my Lab 4 stack)
{"name":"course-api","version":"0.1.0"}
```

## 2 · Heal and scale

- 🔮 After deleting one Pod, two seconds later I expected to see 3 Pods, one of them new (written after the run), because the ReplicaSet keeps the count at the `replicas` of the YAML and starts a replacement at once. What happened: a new Pod `api-869ccb9fb8-sfsb5` with an age of 4 seconds took the place of the deleted `…6fx6f`.

```text
$ kubectl -n course get pods        (after the delete)
NAME                   READY   STATUS    RESTARTS   AGE
api-869ccb9fb8-nm4mz   1/1     Running   0          3m39s
api-869ccb9fb8-sfsb5   1/1     Running   0          4s
api-869ccb9fb8-wnz47   1/1     Running   0          3m39s

$ kubectl -n course get pods        (with replicas: 5)
NAME                   READY   STATUS    RESTARTS   AGE
api-869ccb9fb8-mgtvn   1/1     Running   0          8s
api-869ccb9fb8-nm4mz   1/1     Running   0          3m48s
api-869ccb9fb8-qvrr7   1/1     Running   0          8s
api-869ccb9fb8-sfsb5   1/1     Running   0          13s
api-869ccb9fb8-wnz47   1/1     Running   0          3m48s
```

Setting it back to 3 and applying again removed two Pods, and `git diff` was empty.

## 3 · Roll and roll back

- 3a: I rolled from the tag `0.2.0` to the tag `2e4b6db12f74f30fc56204d0c8c0f00bf938c25d` (the commit SHA of the newest `main`, built by CI), through PR #27.

```text
$ kubectl -n course rollout status deployment/api
Waiting for deployment "api" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "api" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "api" rollout to finish: 1 old replicas are pending termination...
deployment "api" successfully rolled out

(new ReplicaSet api-cfdc5b5bb 3/3, old api-869ccb9fb8 at 0; rollout history shows REVISION 1 and 2)
```

- 3b: 🔮 With the tag 9.9.9, I predicted that 3 old Pods keep running (written after the run), because a rolling update starts a new Pod first and only stops an old one when the new one is Ready. What happened: all 3 old Pods stayed `Running`, and the new one stuck in `ErrImagePull`; `rollout status` timed out after 30 seconds.

```text
$ kubectl -n course get pods        (during the stall)
NAME                   READY   STATUS         RESTARTS   AGE
api-58bf745465-28shz   0/1     ErrImagePull   0          30s
api-cfdc5b5bb-ghtk8    1/1     Running        0          67s
api-cfdc5b5bb-h7lc7    1/1     Running        0          61s
api-cfdc5b5bb-tpnvs    1/1     Running        0          62s

$ kubectl -n course rollout undo deployment/api
Warning: resource deployments/api was previously managed with 'kubectl apply'. Rolling back will not update the kubectl.kubernetes.io/last-applied-configuration annotation, which may cause unexpected behavior on future 'kubectl apply' operations. Consider using 'kubectl apply' with your previous configuration file instead.
deployment.apps/api rolled back
```

- What the `rollout undo` warning means, in my own words, and what I did so that Git and the cluster agree again: `kubectl apply` remembers the file it applied last in an annotation, and `rollout undo` changes the cluster without updating that annotation, so the cluster and my YAML file could disagree and a later `apply` could behave unexpectedly. To make them agree again I ran `git restore k8s/` (back to the committed file, which still had the good tag) and `kubectl apply -f k8s/`; `rollout status` then said the rollout was done and `git diff --stat` printed nothing.

## 4 · What broke and how I found it

- 🔮 Before applying the teammate's branch, I expected this to go wrong first: a Pod that cannot start, probably an image problem (written after the run), because the teammate changed the Deployment file and a bad image is the most common first failure.

| # | What I saw | The command, and the line of output that showed it | My fix (commit) |
|--:|------------|-----------------------------------------------------|-----------------|
| 1 | A new Pod in `ImagePullBackOff` while the 3 old Pods kept running | `kubectl -n course describe pod -l app=api \| grep Image:` showed `api:0.2.O`, with the letter O, not the digit 0 | `fix(k8s): correct the image tag, 0.2.O to 0.2.0` |
| 2 | The Service had no endpoints: `ENDPOINTS <unset>` | `kubectl -n course get svc api -o jsonpath='{.spec.selector}…'` printed `{"app.kubernetes.io/name":"api"}`, while `get pods --show-labels` showed `app=api` | `fix(k8s): select the Pods by their real label, app: api` |
| 3 | The Service pointed at the wrong container port | the same `jsonpath` command printed `port=80  targetPort=8080`, but the API listens on 5000; after the fix `get endpointslices` showed `PORTS 5000` with three endpoint addresses and `curl` through the port-forward answered `{"name":"course-api",…}` | `fix(k8s): send the Service traffic to port 5000` |
