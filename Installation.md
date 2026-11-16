Castor runs as a small stack: the API server, the web UI, a Postgres database and a Caddy reverse proxy, all defined in [`compose.yaml`](https://github.com/emilyastranova/castor/blob/main/compose.yaml). This page covers installing that stack, signing in for the first time, upgrading, recovering a locked-out account, and running Castor from source for development.

Agents (the processes that actually run jobs) are covered on their own page: [Agents](Agents).

## Requirements

- Docker with Compose v2 (`docker compose`), or Podman with a compose provider (`podman compose`, for example podman-compose). The same `compose.yaml` works with both.
- For running from source: Python 3.12+ for the server, Node 22+ for the web UI. Agents need only Python 3.10+.

## Install with Docker or Podman Compose

You need two files, no clone: `compose.yaml` and the example settings, both attached to every [release](https://github.com/emilyastranova/castor/releases).

```bash
mkdir castor && cd castor
curl -fsSLO https://github.com/emilyastranova/castor/releases/latest/download/compose.yaml
curl -fsSL https://github.com/emilyastranova/castor/releases/latest/download/env.example -o .env
# edit the secrets in .env, then:
docker compose up -d
```

This runs the published images from Docker Hub, built for amd64 and arm64 by every release:
- [`emilyastranova/castor`](https://hub.docker.com/r/emilyastranova/castor): the server, with the built-in library of commands, tools, playbooks and themes;
- [`emilyastranova/castor-web`](https://hub.docker.com/r/emilyastranova/castor-web): the web interface;
- [`emilyastranova/castor-agent`](https://hub.docker.com/r/emilyastranova/castor-agent): the agent, used with `--profile agent`.

`CASTOR_VERSION` in `.env` picks which images to run:
- `latest` (the default) is the newest release;
- a version such as `1.0.0`, or `1.0` for the newest 1.0.x, pins one;
- `edge` follows the main branch.

[Releases](https://github.com/emilyastranova/castor/releases) lists each version and what changed. To build the images from a checkout instead, see [The whole stack from a checkout](#the-whole-stack-from-a-checkout).

Open <http://localhost:8080> and sign in with the admin username and password from `.env`.

Compose refuses to start until `CASTOR_SECRET_KEY` and `CASTOR_AGENT_SECRET` are set (the error mentions `set CASTOR_SECRET_KEY in .env`). The values in `.env.example` are placeholders: change every secret before anyone else can reach the server.

### What `.env` controls

[`.env.example`](https://github.com/emilyastranova/castor/blob/main/.env.example) lists everything the compose file reads:

| Variable | Default in compose | Used for |
| --- | --- | --- |
| `CASTOR_VERSION` | `latest` | Which published images `docker compose pull` gets: a release (`1.0.0`, `1.0`), `latest` or `edge`. |
| `CASTOR_SECRET_KEY` | required | Signs login sessions. Any long random string. |
| `CASTOR_AGENT_SECRET` | required | The shared secret agents may connect with (see [Agents](Agents#authentication-tokens-and-the-shared-secret)). |
| `CASTOR_ALLOW_SHARED_AGENT_SECRET` | `true` | Set to `false` once every agent has its own token. |
| `CASTOR_VAULT_KEY` | empty | Fernet key that encrypts stored secrets. Empty: one is generated into the data volume on first start. |
| `CASTOR_NOTIFY_WEBHOOKS` | empty | Comma-separated webhook URLs that also receive notifications. |
| `CASTOR_PUBLIC_URL` | `http://localhost:8080` | Where people reach the UI, so links in webhook and alert messages work. |
| `CASTOR_ADMIN_USERNAME` / `CASTOR_ADMIN_PASSWORD` | `admin` / `castor` | The first admin, created only when the database has no users. |
| `CASTOR_DB_PASSWORD` | `castor` | Password of the bundled Postgres. |
| `CASTOR_HTTP_PORT` | `8080` | Port the proxy publishes on the host. |
| `CASTOR_AGENT_NAME`, `CASTOR_AGENT_TOKEN`, `CASTOR_AGENT_TAGS`, `CONTAINER_SOCKET` | `compose-agent`, empty, `lab`, `/var/run/docker.sock` | The optional in-stack agent (below). |

Generate a vault key with:

```bash
python3 -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

Only the variables listed in the server's `environment:` block in `compose.yaml` reach the server container. To set any other server setting (for example `CASTOR_COOKIE_SECURE` or `CASTOR_SESSION_TTL_HOURS`), add it to that block, or to a compose override file. [Configuration](Configuration) lists every setting.

### The services

| Service | Image | Role |
| --- | --- | --- |
| `db` | `postgres:16-alpine` | Database, in the `pgdata` volume. |
| `server` | `emilyastranova/castor` | API, UI WebSocket, agent gateway and dispatcher on port 8000 (not published). Its data directory is the `serverdata` volume at `/data`. The built-in commands, tools, playbooks and themes are inside the image (`/app/library`). |
| `web` | `emilyastranova/castor-web` | The SvelteKit UI (Node, port 3000). It reaches the API at `API_INTERNAL_URL=http://server:8000`. |
| `proxy` | `caddy:2-alpine` | Publishes `CASTOR_HTTP_PORT` and routes requests. |
| `agent` | `emilyastranova/castor-agent` | Optional sample agent, only started with the `agent` profile. |

The proxy's configuration is written into `compose.yaml` itself (the `CADDYFILE` setting), so the compose file needs nothing beside it. It serves plain HTTP on port 80 inside the container and sends `/api/*` and `/ws/*` to `server:8000` and everything else to `web:3000`, so the browser sees one origin. The API reference is proxied too, at `/api/docs`. For HTTPS, put Castor behind your own reverse proxy or change the `CADDYFILE` setting.

### The in-stack agent (`agent` profile)

```bash
docker compose --profile agent up -d --build
```

This starts an agent inside the stack that connects to `ws://server:8000/ws/agent` and runs jobs as sibling containers through the host's container socket. Before you start it:

- Set `CONTAINER_SOCKET` to the socket your host has: `/var/run/docker.sock` for Docker, or the Podman socket (for rootless Podman, typically `/run/user/1000/podman/podman.sock`). It is mounted into the agent at `/var/run/docker.sock`; the agent image has the Docker CLI only, which also talks to Podman's Docker-compatible socket.
- The agent mounts the host's `/work` at `/work`. Jobs' directories are created there and bind-mounted into job containers by the host's container engine, so the path has to be the same on both sides. Create `/work` on the host first.
- It connects with the shared `CASTOR_AGENT_SECRET` unless you give it its own token: create one under **Agents → Enroll agent** and set `CASTOR_AGENT_TOKEN` in `.env`.

For real work, run agents on dedicated hosts instead; see [Agents](Agents#running-an-agent-on-a-real-host).

## First login

On first start the server creates one admin from `CASTOR_ADMIN_USERNAME` and `CASTOR_ADMIN_PASSWORD`, but only if the database has no users at all. Changing those variables later does nothing to existing accounts.

After signing in:

1. Change the admin's password from your account menu.
2. Add people under **Settings → Users**. Each person is a **viewer** (read-only), **operator** (works in their projects and edits the command, playbook and variable libraries) or **admin** (everything). See [Security](Security#roles-and-project-membership).
3. Connect an agent ([Agents](Agents)) and create a project ([Projects and Boards](Projects-and-Boards)).

## SQLite or Postgres

The server talks to whatever `CASTOR_DATABASE_URL` names:

- **Postgres** (`postgresql+asyncpg://...`) is what `compose.yaml` uses.
- **SQLite** (`sqlite+aiosqlite:///./data/castor.db`) is the default outside compose and is what the development loop and the test suite use.

Be aware that the Postgres path has had less exercise than SQLite: the tests and day-to-day development run on SQLite. Back up before upgrades either way.

If you run the server image on its own without setting `CASTOR_DATABASE_URL`, the SQLite file lands in `./data` relative to the container's working directory (`/app/data`), not in the `/data` volume. Point it at the volume explicitly, for example `CASTOR_DATABASE_URL=sqlite+aiosqlite:////data/castor.db`.

## Migrations on startup

The server brings the database schema up to date every time it starts (`CASTOR_AUTO_MIGRATE`, on by default):

- An empty database is created from scratch.
- A database created before Castor used Alembic is stamped at the baseline revision first, then upgraded.
- **SQLite:** before applying migrations the server copies the database file to `data/backups/` (named `castor-before-upgrade-<revision>.db`).
- **Postgres:** the server can't copy the database itself; it logs a warning asking you to make sure you have a backup. Take one with `pg_dump` before upgrading (below).

`castor-admin` also runs migrations before it does anything.

## Upgrading

Back up the database, then get the new images:

```bash
# Compose (Postgres)
docker compose exec -T db pg_dump -U castor castor > castor-$(date +%F).sql
docker compose pull && docker compose up -d   # add --profile agent if you use it
# to restore: docker compose exec -T db psql -U castor castor < castor-YYYY-MM-DD.sql
```

With `CASTOR_VERSION` pinned, change it to the new version before pulling. The built-in library comes with the server image, so there's nothing else to update. `compose.yaml` itself rarely changes: when a release needs a new one, its notes say so, and you download it again from that release (keep your `.env`). The version that's running shows at the bottom of the account menu and of Settings (which links to its release notes), and `GET /api/health` reports it. If the web app and the server are on different versions (one upgraded, the other not yet), both are shown, with a warning in Settings. Migrations run on startup (above).

The database is not everything. The `serverdata` volume (`/data` in the server container) holds:

- `vault.key`, if you didn't set `CASTOR_VAULT_KEY`. Without it every stored secret (variable sets, alert channel secrets, AI provider keys) is unreadable. Back it up together with the database.
- `uploads/` (attachments and job artifacts) and `avatars/`.

For example, `docker compose exec server cat /data/vault.key` prints the generated key so you can store it somewhere safe.

People with Castor open don't need to be told to reload: a page notices when a newer Castor is running (a new web build, or a new server version) when its tab comes back into view, when its live connection comes back after the restart, and every 10 minutes. It then shows **A newer Castor is running** with **Refresh** (and **Later**, which hides it for an hour), and the next move to another page loads the new version by itself. Opening a card or changing a filter on the same page doesn't reload it, so nothing being typed is lost.

While the rebuilt containers start, the proxy may answer **502** for a short time; wait until the server logs `castor server ready`. See [Troubleshooting](Troubleshooting#502-bad-gateway-right-after-a-rebuild).

Upgrading an older install to roles keeps everyone's access: users who were admins stay admins, everyone else becomes an operator, and every existing user becomes a member of every existing project.

## Locked out

Castor always keeps one active admin. The API refuses to demote or disable the last one, and if a database ever has no active admin, the server makes its longest-standing active user an admin when it starts (or re-enables the longest-standing user if none is active), and logs a warning.

A lost password is reset from the server's shell with `castor-admin`:

```bash
docker compose exec server castor-admin reset-password admin    # compose
.venv/bin/castor-admin reset-password admin                     # dev checkout
```

| Command | What it does |
| --- | --- |
| `castor-admin list-users` | Lists users with their role and whether they're active or disabled. |
| `castor-admin reset-password <username> [--password ...]` | Sets a new password and re-enables the account. Without `--password` it prompts; leave the prompt empty (or run without a terminal) and it generates and prints one. At least 8 characters. |
| `castor-admin enable <username>` | Re-enables a disabled account. |
| `castor-admin password-login on` | Turns password sign-in back on, for when [single sign-on](Single-Sign-On) is broken (`off` turns it off). |
| `castor-admin promote <username>` | Makes the user an admin and enables them. |
| `castor-admin create-admin <username> [--password ...]` | Adds a new admin (fails if the username exists). |

`castor-admin` uses the same settings as the server (`CASTOR_DATABASE_URL` and the rest), so run it where those are set: inside the server container, or from a checkout with the same environment.

## Running from source (development)

### The whole stack from a checkout

[`compose.dev.yaml`](https://github.com/emilyastranova/castor/blob/main/compose.dev.yaml) builds the images from a clone instead of pulling them, and mounts the checkout's `commands/`, `playbooks/`, `tools/` and `themes/` over the image's built-in ones, so your edits are used at the next server restart:

```bash
git clone https://github.com/emilyastranova/castor.git && cd castor
cp .env.example .env      # then edit the secrets
docker compose -f compose.yaml -f compose.dev.yaml up -d --build
```

Put `COMPOSE_FILE=compose.yaml:compose.dev.yaml` in `.env` to make plain `docker compose` commands use both files. The order matters: `compose.yaml` first. `compose.dev.yaml` on its own is refused ("depends on undefined service db"), since it only adds to `compose.yaml`. The UI is on port 8080 either way: the web container's port 3000 is only inside the stack, behind the proxy. The images are tagged `castor/server:dev`, `castor/web:dev` and `castor/agent:dev`, so they never stand in for the published ones. To make a release, see `scripts/release.sh` in the repository.

### Each part on its own

One virtualenv at the repository root serves both Python packages:

```bash
python3 -m venv .venv
.venv/bin/pip install -e "./server[dev]" -e "./agent[dev]"
(cd web && npm install)
```

Run the three parts in separate terminals, API first (the agent and the Vite proxy both target `:8000`):

```bash
.venv/bin/castor-server                 # API + WebSocket on :8000, SQLite in ./data
```

```bash
cd web && npm run dev                   # UI on :5173, proxies /api and /ws to :8000
```

```bash
.venv/bin/castor-agent --secret change-me-agent-secret --name dev-agent \
                       --allow-host --max-concurrency 4
```

Open <http://localhost:5173> and sign in as `admin` / `castor`. The server reads `CASTOR_*` settings from the environment and from a `.env` file in the directory you start it in. The Vite dev server proxies to `CASTOR_API_URL` (default `http://localhost:8000`).

Checks:

| Check | Command |
| --- | --- |
| Server tests | `.venv/bin/python -m pytest server/tests` |
| Agent tests | `.venv/bin/python -m pytest agent/tests` |
| One test by name | `.venv/bin/python -m pytest server/tests/test_flow.py -k job` |
| Lint | `.venv/bin/ruff check server/castor_server agent/castor_agent` |
| Type check (UI) | `cd web && npm run check` |
| Production build (UI) | `cd web && npm run build` |

Creating a migration (from `server/`, against an up-to-date database):

```bash
cd server && ../.venv/bin/python -m alembic revision --autogenerate -m "..."
cd server && ../.venv/bin/python -m alembic upgrade head      # CASTOR_DATABASE_URL picks the DB
```

The demo commands and playbooks that need no network (`pipeline-demo`, `branching-demo`, `ai-resolver-demo`, `demo-*`) are test fixtures in `server/tests/fixtures/`, not shipped. To watch them in the UI, copy them into `commands/` and `playbooks/` locally and run an agent with `--allow-host --max-concurrency 4`.

## See also

- [Agents](Agents): connecting machines that run jobs
- [Configuration](Configuration): every server setting
- [Security](Security): hardening a deployment
- [Troubleshooting](Troubleshooting)
