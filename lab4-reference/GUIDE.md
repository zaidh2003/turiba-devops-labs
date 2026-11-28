# Lab 4 · Reference solution and study guide

This folder is a **reference**, not a submission. The grader reads `compose.yaml`, `lab4/README.md` and `lab4/clinic/`. Nothing in `lab4-reference/` counts. Your write-up must come from **your own** runs: the "what I saw" column and the backup output have to be your real terminal output.

What's here:

| Path | What it is |
|---|---|
| `../compose.yaml` (on this branch) | The finished course-app stack. Passes the grader's static gates G2–G8 and G11 |
| `clinic/c1` … `clinic/c7` | The fixed files for each clinic mission. Each one passes the clinic's static rule checks |
| `GUIDE.md` | This file: every step, every prediction and every mission, with the reasoning |

---

## 1 · The stack in one picture

```mermaid
flowchart LR
  B["Browser on your laptop"]
  subgraph front["network: front"]
    W["web: nginx :80"]
  end
  A["api :5000 · networks: front, back"]
  subgraph back["network: back"]
    D[("db :5432")]
  end
  V[("volume pgdata")]
  B -->|"HTTP localhost:8080"| W
  W -->|"HTTP api:5000"| A
  A -->|"PostgreSQL db:5432"| D
  D --- V
```

**The arrow that crosses from the laptop into Docker:** Browser → web, through the published port `8080:80`. It is the only one. Every other arrow stays inside Docker networks and uses service names.

### The three rules behind everything

1. **Names, not localhost.** Inside a container, `localhost` is *that container*. Containers find each other by **service name** through Docker's DNS, but only if they **share a network**.
2. **One door in.** Only `web` has `ports:`. `EXPOSE` (shown as `5000/tcp` without an arrow) is documentation, not a door.
3. **Data lives on the volume, not in the container.** `down` removes containers and networks. `down -v` also removes the named volume.

---

## 2 · compose.yaml, line by line

| Line | Why |
|---|---|
| `name: course-app` | Fixes the project name, so the volume is always `course-app_pgdata`, whichever folder you run from |
| `POSTGRES_PASSWORD: ${DB_PASSWORD:?…}` | **Compose** reads `.env` and substitutes the value into the file. The container only gets what you list under `environment:`. `:?` makes Compose stop with an error if the variable is missing, instead of silently passing an empty password |
| `pgdata:/var/lib/postgresql/data` | A named volume at PostgreSQL 17's data path. It's declared again under top-level `volumes:` |
| healthcheck `pg_isready -h localhost` | The check runs **inside db**, so here `localhost` *is* the database. This is the one place today where localhost is right |
| `db` has no `ports:` | Nothing on your laptop can reach the database. Only api can, over `back` |
| `DB_HOST: db` | The service name, resolved by Docker DNS on `back` |
| `condition: service_healthy` | "Started" means the process exists. "Healthy" means `pg_isready` says it accepts connections. api needs the second |
| api `networks: [front, back]` | api is the bridge: web reaches it on front, and it reaches db on back |
| web `ports: "8080:80"` | HOST:CONTAINER. 8080 on your laptop, 80 where nginx listens |
| web `depends_on: api: restart: true` | When api is recreated (new IP), web is restarted too, so nginx doesn't keep a stale address and answer 502 |
| `restart: unless-stopped` | Comes back after a crash or a Docker restart, but not after you stop it yourself |
| nginx `proxy_pass http://api:5000;` | nginx runs inside Docker on `front`, so it can resolve `api` |

---

## 3 · Step by step, with the "Explain it" answers

**2.1 `.env`.** Compose reads `.env`, not the container. `DB_PASSWORD` reaches a container only because `compose.yaml` maps it into `environment:`. `.env` is git-ignored, and `.env.example` (the placeholder) is committed.

**2.2 db.** `up -d --wait db` returns once the health check passes. The volume shows as `course-app_pgdata`: project name + volume name. Why localhost is right in the health check: the command runs inside the db container.

**2.3 api.** `exec api getent hosts db` prints an address because api and db share `back`. `wget localhost:5000` works inside api because api itself listens on 5000. `localhost:5432` wouldn't: PostgreSQL runs in a *different* container. Expected log line: `Database ready`. `wget` prints `[]`.

**2.4 web.** `app.js` calls `/api/todos`, a relative URL. The browser sends it to the page's own origin (`localhost:8080`), and nginx forwards it to `api:5000`. `http://api:5000/...` would fail: the browser runs on your laptop, which has no idea what `api` is. `5432/tcp` in `ps` has no arrow, so it isn't published, and your laptop can't reach it.

**3.1 names.** web resolves `api` (they share `front`) but not `db` (web is not on `back`). The deciding line: `networks: [front]` on web.

**3.2 ports.** api reaches db over the `back` network. Your laptop is not on any Docker network, and db publishes nothing, so `nc` gets `Connection refused`.

**3.3 data.** The restore must run **after `up --wait db` and before api starts.** On startup, api runs `CREATE TABLE IF NOT EXISTS todos`. If api starts first, the table already exists (empty), and the dump's `CREATE TABLE todos` fails with `relation "todos" already exists`. The `COPY` of your rows then also conflicts or partially fails. With only db up, the database is empty, and the dump recreates the table *and* the data.

**3.4 healthy vs working.** Use `up -d --wait db`, not `start`: `--wait` returns only once db is healthy again, so the next `curl` doesn't race the database startup. `start` returns as soon as the container is running.

---

## 4 · The six predictions: answers and why

| # | Answer | The deciding output | Why |
|---|---|---|---|
| P1 | **b) nothing** | `docker compose exec web getent hosts db` prints nothing (exit code 2) | web is only on `front`, and db only on `back`. DNS answers only within a shared network |
| P2 | **b) refused** | `nc: connect to localhost port 5432 (tcp) failed: Connection refused` | db has no `ports:`, so nothing on the laptop listens on 5432. If it *connects*, you have PostgreSQL installed locally: write that in "why" |
| P3 | **a) still there** | `curl localhost:8080/api/todos` still lists "survive me" | `down` removes containers and networks, not named volumes |
| P4 | **c) the table is gone too** | `ERROR: relation "todos" does not exist` | `-v` deleted the volume, so the database is brand new. Only api creates the table, and api isn't running |
| P5 | **a) healthy · 500** | `ps`: api `Up … (healthy)`; `curl -i`: `HTTP/1.1 500` | The API's health check hits `/healthz`, which doesn't touch the database. The process is fine, but the request that needs PostgreSQL fails |
| P6 | **b) the name isn't found** | (by reasoning from P1) | The browser resolves names with your laptop's DNS, not Docker's. You'd see `ERR_NAME_NOT_RESOLVED`, exactly like clinic c4 |

A wrong prediction that you *explain* in the last column still earns full marks. So write your own guess first.

---

## 5 · Compose clinic: every mission

The checkpoints are from slide 26a: **name / path / port / app / config / data**.

### c1 · API can't reach the database (worked example)
- **Symptom:** `connect ECONNREFUSED 127.0.0.1:5432`
- **Checkpoint:** port, inside api
- **Fault → fix:** `DB_HOST: localhost` → `DB_HOST: db`
- **Tempting wrong fix:** publishing db's port. It "works", but it opens the database to the outside.

### c2 · Nothing answers on 8102
- **Symptom:** `ps` shows `0.0.0.0:3000->8102/tcp`. `curl localhost:8102` → `Connection refused`, and `curl localhost:3000` → `Empty reply` / reset.
- **Checkpoint:** port
- **Fault → fix:** `"3000:8102"` → `"8102:3000"`. The left number is the laptop side, and the right one is where nginx listens. In c2, nginx.conf says `listen 3000`.
- **Tempting wrong fix:** changing nginx.conf to listen on 8102. The mission is about the mapping, and the check requires nginx.conf to be unchanged.

### c3 · web can't find the API
- **Symptom:** `nginx: [emerg] host not found in upstream "api"`, and web exits or restarts.
- **Checkpoint:** name
- **Fault → fix:** api was on `[back]` only → `networks: [front, back]`
- **Tempting wrong fix:** putting web on `back`. web would then be able to reach db, and the check rejects it.

### c4 · The page loads, the list stays empty
- **Symptom:** browser console shows `GET http://api:5000/api/todos net::ERR_NAME_NOT_RESOLVED`
- **Checkpoint:** path (from the browser)
- **Fault → fix:** in `public/app.js`, `const API = 'http://api:5000/api/todos'` → `const API = '/api/todos';`
- **Tempting wrong fix:** publishing 5000 and calling `localhost:5000`. That opens a second door, runs into CORS, and the check rejects it.

### c5 · Todos disappear after down and up
- **Symptom:** no error at all. `docker volume ls` shows a new anonymous volume after every `up`: the image's `VOLUME` creates one, and `down` + `up` gets a fresh one.
- **Checkpoint:** data
- **Fix:** under db, `volumes: - pgdata:/var/lib/postgresql/data`, and a top-level `volumes: pgdata:`
- **Tempting wrong fix:** a bind mount to a laptop folder. It keeps the data, but database files belong on a named volume (permissions, and speed on WSL/macOS). The check rejects it.

### c6 · The first start fails
- **Symptom:** `docker compose logs migrate` shows `psql: error: connection to server at "db" … failed: Connection refused`, and migrate `Exited (2)`, so api never starts. db deliberately waits 8 s before starting PostgreSQL.
- **Checkpoint:** app (startup order / readiness)
- **Fix:** give db a health check (`pg_isready -h localhost -U todo -d todo`), and change migrate's `depends_on: [db]` to `depends_on: db: condition: service_healthy`
- **Why:** the short `depends_on: [db]` means `service_started`: the container exists, not that PostgreSQL accepts connections.
- **Tempting wrong fix:** `sleep 10` or a retry loop in migrate. It hides the race instead of declaring readiness, and breaks on a slower machine. The check rejects it.

### c7 · db stops right after it starts
- **Symptom:** `WARN … The "DB_PASS" variable is not set. Defaulting to a blank string.` Then db logs `Database is uninitialized and superuser password is not specified.`
- **Checkpoint:** config
- **Fault → fix:** `${DB_PASS}` → `${DB_PASSWORD:?set DB_PASSWORD in .env}` in both db and api. `.env` defines `DB_PASSWORD`, not `DB_PASS`.
- **Tempting wrong fixes:** writing the password into compose.yaml (a secret in Git) or `POSTGRES_HOST_AUTH_METHOD=trust` (no password at all). The check rejects both.
- **Bonus:** the `:?` form would have turned the silent warning into a clear error.

### c8 · Stretch: the password was rotated
- **Symptom:** db logs `password authentication failed for user "todo"`
- **Checkpoint:** data. The *old* password lives inside the volume, because `POSTGRES_PASSWORD` is applied only when the volume is empty.
- **Fix (a command, no file):**
  ```bash
  docker compose exec db psql -U todo -d todo -c "ALTER USER todo PASSWORD 'clinic-c8-new'"
  docker compose restart api
  ```
  Local connections inside the container need no password.
- **Tempting wrong fix:** `down -v`. It works, and it deletes every todo.

To use a fixed file: after `clinic.sh setup`, copy it over the mission's file, run `clinic.sh check N` (it must pass on *your* machine), then `clinic.sh export` from the root of your fork.

---

## 6 · Notes for A1–A4 (write them in your own words)

- **A1:** `127.0.0.1` was the **api container itself**. Each container has its own network namespace, so its own localhost. `db` works because Docker's embedded DNS (127.0.0.11) resolves service names to container IPs on shared networks.
- **A2:** Browser → `localhost:8080` (published) → web/nginx `:80` → `proxy_pass http://api:5000` over `front` → api `:5000` → `db:5432` over `back` → PostgreSQL writes to the `pgdata` volume. db has no `ports:` because only api needs it. Publishing it would open the database to anyone who can reach your laptop.
- **A3:** In the named volume `course-app_pgdata`, mounted at `/var/lib/postgresql/data`. `down` removes containers and networks. `-v` also removes the named volumes declared in the file (and anonymous ones).
- **A4:** api's health check calls `/healthz`, which only proves the Node process answers HTTP. `/api/todos` needs PostgreSQL, so it returned 500. `service_healthy` protects against **starting too early** (api waiting for db at startup). It does **not** watch db afterwards: Compose doesn't stop or restart api when db goes away. A `/readyz` that queries the database would detect it, with the trade-off that a database blip would mark api unhealthy (and could get it restarted).

---

## 7 · Things to fix in your fork before you submit

- `Lab4/` (capital L) holds another student's write-up, and `lab4/README.md` names `ikaran34` as the GitHub user. Delete both and start from the template. A copied write-up will very likely be flagged.
- The current `lab4/README.md` has the predictions in the wrong columns, an empty backup section, and A1–A4 answered with *different* questions than the template asks. Use the template's headings and questions exactly: the grader finds sections by name.
- You need at least 4 of c2–c7 in `lab4/clinic/`. Your c2, c3 and c4 are correct. Add one more (c5 is the quickest), and make sure it passes `clinic.sh check` on your machine before you export.
