# Lab 4 · Multi-service app with Compose

GitHub user: zaidh2003 · Reference files used (Lab 2 fallback): no

## 1 · Architecture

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

Which arrow crosses from your laptop into Docker: Browser → web, through the published port `8080:80`. It is the only published port.

## 2 · Predictions and what happened

| # | I predicted | What I saw (command → the deciding output line) | Match? | If not: why |
|---|-------------|--------------------------------------------------|--------|-------------|
| P1 | b) nothing (written after testing: web is not on `back`, so it cannot resolve `db`) | `docker compose exec web getent hosts db` → no output, `exit code: 2` | yes | web is only on `front` and db only on `back`, so Docker's DNS never answers `db` for web |
| P2 | b) refused (written after testing: db publishes no port) | `nc -zv -w 3 localhost 5432` → `Connection refused` | yes | db has no `ports:`, so nothing on my laptop listens on 5432 |
| P3 | a) still there (written after testing: `down` keeps named volumes) | `down` then `up -d --wait`, `curl localhost:8080/api/todos` → still lists `lucas: survive me` (id 3) | yes | `down` removes containers and networks, not the named volume `course-app_pgdata` |
| P4 | c) the table is gone too (written after testing: `-v` deletes the volume, and only api creates the table) | after `down -v` and `up -d --wait db`: `ERROR:  relation "todos" does not exist` | yes | `-v` deleted the volume, so the database was brand new, and only api creates the table |
| P5 | a) healthy · 500 (written after testing: the health check does not touch the database) | `docker compose stop db`: `ps` shows api `Up … (healthy)`, `curl -i` → `HTTP/1.1 500 Internal Server Error`; after `up -d --wait db` → `HTTP/1.1 200 OK`, api uptime unchanged | yes | the health check calls `/healthz`, which does not touch the database, but `/api/todos` does |
| P6 | b) the name is not found (written after testing: the browser is not on a Docker network) | `docker compose exec web getent hosts api` → `172.20.0.2 api`; the browser is not on a Docker network, so it cannot resolve `api` (the c4 console error `ERR_NAME_NOT_RESOLVED` shows it) | yes | names resolve only inside Docker networks, not in the browser on the laptop |

## 3 · Backup and restore

```text
$ mkdir -p backup
$ docker compose exec -T db pg_dump -U todo -d todo > backup/todo.sql
$ grep 'survive me' backup/todo.sql
3       lucas: survive me       f       2026-11-28 19:57:58.082422+00
$ docker compose down -v
 ✔ Container course-app-web-1 Removed
 ✔ Container course-app-api-1 Removed
 ✔ Container course-app-db-1  Removed
 ✔ Network course-app_back    Removed
 ✔ Network course-app_front   Removed
 ✔ Volume course-app_pgdata   Removed
$ docker compose up -d --wait db
 ✔ Network course-app_back   Created
 ✔ Volume course-app_pgdata  Created
 ✔ Container course-app-db-1 Healthy
$ docker compose exec db psql -U todo -d todo -c 'select count(*) from todos'
ERROR:  relation "todos" does not exist
LINE 1: select count(*) from todos
$ docker compose exec -T db psql -U todo -d todo < backup/todo.sql
SET (x6)
CREATE TABLE
ALTER TABLE
CREATE SEQUENCE
ALTER SEQUENCE
ALTER SEQUENCE
ALTER TABLE
COPY 3
 setval
--------
      3
ALTER TABLE
$ docker compose up -d --wait
 ✔ Container course-app-db-1  Healthy
 ✔ Container course-app-api-1 Healthy
 ✔ Container course-app-web-1 Healthy
$ curl -s localhost:8080/api/todos
[{"id":1,"title":"Buy Porsche","done":false,"created_at":"2026-11-28T19:55:19.257Z"},{"id":2,"title":"lucas: first","done":false,"created_at":"2026-11-28T19:55:36.772Z"},{"id":3,"title":"lucas: survive me","done":false,"created_at":"2026-11-28T19:57:58.082Z"}]
```

(The terminal output is shortened where it only repeated timings. The last GET is the same request, re-run after the restore: all three todos were back.)

Why the restore must run before `api` starts: when api starts it creates an empty `todos` table. The dump then tries `CREATE TABLE todos` and fails with "already exists". With only db running, the database is empty and the dump creates both the table and the rows.

## 4 · Compose clinic

### c1 (worked example)
- Error line (copied): `connect ECONNREFUSED 127.0.0.1:5432`
- Checkpoint: port, inside `api`
- Fix: `DB_HOST: db`
- Why this fix, and not the tempting one: inside `api`, `localhost` is `api` itself, and nothing listens on 5432 there. Docker's DNS answers `db` with the database container's address. Publishing `db`'s port would "work" by opening a door into the database.
- Hints used: 0

### c2
- Committed fix: `lab4/clinic/c2/`
- Error line (copied): `0.0.0.0:3000->8102/tcp` in `docker compose ps`; `curl localhost:8102` → `Connection refused`; `curl localhost:3000` → `Recv failure: Connection reset by peer`
- Checkpoint (name / path / port / app / config / data): port, on `web`
- Fix: `ports: - "8102:3000"` (was `"3000:8102"`)
- Why this fix, and not the tempting one: the mapping is HOST:CONTAINER, and nginx listens on 3000 inside the container (`listen 3000`). The file forwarded my laptop's 3000 to container port 8102, where nothing listens. Changing `nginx.conf` to listen on 8102 would also look like it works, but the fault is the mapping, and the check requires nginx.conf unchanged.
- Hints used: 0

### c3
- Committed fix: `lab4/clinic/c3/`
- Error line (copied): `container clinic-c3-web-1 exited (1)` (nginx cannot resolve the upstream `api`)
- Checkpoint (name / path / port / app / config / data): name, from `web`
- Fix: `networks: [front, back]` on `api` (was `[back]`)
- Why this fix, and not the tempting one: Docker's DNS resolves a service name only for containers that share a network. `web` was on `front` and `api` only on `back`. Putting `web` on `back` as well would also resolve the name, but then the web tier could reach the database directly.
- Hints used: 0

### c4
- Committed fix: `lab4/clinic/c4/`
- Error line (copied): `GET http://api:5000/api/todos net::ERR_NAME_NOT_RESOLVED`
- Checkpoint (name / path / port / app / config / data): path, from the browser
- Fix: in `public/app.js`, `const API = '/api/todos';`
- Why this fix, and not the tempting one: the JavaScript runs in the browser on my laptop, which cannot resolve `api`. A relative URL goes to the page's own origin (`localhost:8104`), and nginx forwards `/api/` to `api:5000` inside Docker. Publishing port 5000 and calling `localhost:5000` would open a second door and run into CORS.
- Hints used: 0

### c5
- Committed fix: `lab4/clinic/c5/`
- Error line (copied): no error. After `down` and `up`, `curl localhost:8105/api/todos` → `[]`, and `docker volume ls` showed only a hash-named volume
- Checkpoint (name / path / port / app / config / data): data, on `db`
- Fix: `volumes: - pgdata:/var/lib/postgresql/data` under `db`, and `volumes: pgdata:` at the bottom
- Why this fix, and not the tempting one: without a named volume, the postgres image's own `VOLUME` creates an anonymous one, and `down` + `up` starts with a new empty one. A named volume survives `down`. A bind mount to a laptop folder would keep the data too, but database files belong on a named volume.
- Hints used: 0

## 5 · Run in one command

```bash
git clone https://github.com/zaidh2003/turiba-devops-labs.git && cd turiba-devops-labs
cp .env.example .env
docker compose up -d --wait
```

Then open http://localhost:8080.

## 6 · Answers

### A1
In c1 the API logged `ECONNREFUSED 127.0.0.1:5432`. Which container was `127.0.0.1`, and why does `db` work instead?

`127.0.0.1` was the `api` container itself. Every container has its own network namespace, so its own localhost, and nothing listens on 5432 inside api. `db` works because Docker's embedded DNS resolves a service name to the container's address when the two containers share a network.

### A2
Trace `POST /api/todos` from your browser to PostgreSQL: each hop, with the name and port used. Why does `db` have no `ports:`?

The browser sends it to `localhost:8080`, which is published as `8080:80` on `web`. nginx (port 80, network `front`) matches `/api/` and forwards it with `proxy_pass http://api:5000`. The API (port 5000, on `front` and `back`) connects to `db:5432` over `back`, and PostgreSQL writes the row to the `pgdata` volume. `db` has no `ports:` because only api needs it, and publishing it would open the database to anything that can reach my laptop.

### A3
`docker compose down` kept your todos, and `docker compose down -v` deleted them. Where were they stored, and what exactly does `-v` remove?

In the named volume `course-app_pgdata`, mounted at `/var/lib/postgresql/data`. `down` removes the containers and networks but leaves the volume. `-v` also removes the named volumes declared in the file (and anonymous ones attached to the containers), so the database starts from nothing.

### A4
With `db` stopped, `docker compose ps` showed `api` as healthy, but `/api/todos` answered 500. Explain both. What does `service_healthy` protect against, and what not?

api's health check calls `/healthz`, which only proves the Node process answers HTTP, so it stayed healthy. `/api/todos` needs PostgreSQL, so it returned 500. `service_healthy` protects against starting too early: api (and web) wait until db accepts connections. It does not watch db afterwards. Compose does not stop or restart api when db goes away, and api recovered by itself when db came back.
