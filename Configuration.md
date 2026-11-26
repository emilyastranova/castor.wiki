Castor is configured in two places. **Server settings** are environment variables with the `CASTOR_` prefix, read when the server starts; they cover ports, the database, secrets, storage and limits. **Instance settings** are the few things admins change in the UI under **Settings**, stored in the database. This page lists both, plus the web UI's own variables. Agent flags are on the [Agents](Agents#command-line-flags) page.

## How server settings are read

The server uses `pydantic-settings` ([`server/castor_server/config.py`](https://github.com/emilyastranova/castor/blob/main/server/castor_server/config.py)):

- Each setting is an environment variable named `CASTOR_` plus the setting name in upper case, for example `CASTOR_DATABASE_URL`.
- A `.env` file in the directory the server starts in is read too. Real environment variables win.
- List values (`CASTOR_CORS_ORIGINS`) are written as JSON: `'["https://castor.example.internal"]'`.
- Booleans accept `true`/`false` (and `1`/`0`).
- Changing a setting needs a server restart.

**With compose**, only the variables named in the server's `environment:` block of `compose.yaml` reach the server container; `.env` feeds that block, it isn't read inside the container. To set anything else, add it to the block (or a compose override file). [Installation](Installation#what-env-controls) lists what `.env` sets.

## Server settings reference

### Server

| Variable | Default | What it does |
| --- | --- | --- |
| `CASTOR_HOST` | `0.0.0.0` | Address `castor-server` listens on. |
| `CASTOR_PORT` | `8000` | Port it listens on (API, `/ws/ui`, `/ws/agent`). |
| `CASTOR_LOG_LEVEL` | `info` | Log level for the server and uvicorn. |
| `CASTOR_CORS_ORIGINS` | `["http://localhost:5173"]` | Origins allowed to call the API cross-origin with credentials. Compose sets `["http://localhost:8080"]`. Behind the bundled proxy the UI and API share one origin. |

### Database

| Variable | Default | What it does |
| --- | --- | --- |
| `CASTOR_DATABASE_URL` | `sqlite+aiosqlite:///./data/castor.db` | SQLAlchemy async URL. SQLite (`sqlite+aiosqlite:///path`) or Postgres (`postgresql+asyncpg://user:pass@host:5432/db`). Compose points it at its Postgres service. See [Installation](Installation#sqlite-or-postgres). |
| `CASTOR_AUTO_MIGRATE` | `true` | Apply database migrations on startup. |
| `CASTOR_DB_NULL_POOL` | `false` | Use no connection pool. Meant for tests that run on several event loops; SQLite always uses no pool. |

### Sign-in and sessions

| Variable | Default | What it does |
| --- | --- | --- |
| `CASTOR_SECRET_KEY` | `change-me-castor-dev-secret` | Signs session tokens (HS256 JWT). Set a long random value. Changing it signs everyone out. It does not affect the vault. |
| `CASTOR_SESSION_TTL_HOURS` | `168` (7 days) | How long a login lasts (cookie and token expiry). |
| `CASTOR_COOKIE_NAME` | `castor_session` | Name of the session cookie. |
| `CASTOR_COOKIE_SECURE` | `false` | Mark the cookie `Secure`, so browsers only send it over HTTPS. Turn on when Castor is served over HTTPS. |
| `CASTOR_ADMIN_USERNAME` | `admin` | Username of the first admin, created only when the database has no users. |
| `CASTOR_ADMIN_PASSWORD` | `castor` | That admin's password. |

### Agents and dispatch

| Variable | Default | What it does |
| --- | --- | --- |
| `CASTOR_AGENT_SECRET` | `change-me-agent-secret` | The shared secret agents can connect with. An empty value disables it. |
| `CASTOR_ALLOW_SHARED_AGENT_SECRET` | `true` | Accept the shared secret as well as per-agent tokens. Turn off once every agent has a token. |
| `CASTOR_AGENT_HEARTBEAT_INTERVAL` | `15` | Seconds between agent heartbeats; sent to each agent when it connects. |
| `CASTOR_AGENT_OFFLINE_AFTER` | `45` | Seconds without hearing from an agent before it counts as offline: its running jobs are marked lost and its connection is closed, so a hung agent stops getting work and a live one reconnects. Keep it a few times `CASTOR_AGENT_HEARTBEAT_INTERVAL`. |
| `CASTOR_DISPATCH_INTERVAL` | `5.0` | Seconds between dispatcher passes when nothing wakes it sooner (a new job, an agent connecting, a job finishing). |

### HTTP actions and outbound requests

| Variable | Default | What it does |
| --- | --- | --- |
| `CASTOR_HTTP_ALLOW_ADDRESSES` | empty | Addresses or networks (comma separated, `127.0.0.1/32`) that [HTTP actions](HTTP-Actions) and alert channels may reach although they're loopback, link-local or reserved. Added to the list in Settings → General. |
| `CASTOR_SERVER_RUNNER_SLOTS` | `8` | HTTP actions the server runs at once; more wait their turn. |
| `CASTOR_HTTP_MAX_BYTES` | `52428800` (50 MB) | The most of a response an HTTP action reads; a bigger one fails the job. |

### Storage and uploads

| Variable | Default | What it does |
| --- | --- | --- |
| `CASTOR_DATA_DIR` | `./data` | Server data directory: `uploads/` (attachments and artifacts), `avatars/`, `imports/`, `vault.key` if generated, and SQLite's `backups/`. Compose uses `/data` (the `serverdata` volume). |
| `CASTOR_ARTIFACT_MAX_BYTES` | `104857600` (100 MB) | Largest artifact file an agent may upload. |
| `CASTOR_ARTIFACT_MAX_FILES` | `200` | Most artifact files one job may keep. |
| `CASTOR_ARTIFACT_UPLOAD_WINDOW_S` | `600` | Seconds after a job finishes during which its artifacts are still accepted. |

### Vault and variables

| Variable | Default | What it does |
| --- | --- | --- |
| `CASTOR_VAULT_KEY` | unset | Fernet key (URL-safe base64, 32 bytes) that encrypts variable-set secrets and files, alert channel secrets and AI provider keys. Unset: generated once into `<data_dir>/vault.key` with owner-only permissions. Losing it makes every stored secret unreadable, so back it up with the database. See [Security](Security#the-vault). |
| `CASTOR_VARIABLE_FILE_MAX_BYTES` | `1048576` (1 MB) | Largest file a variable set's file field may hold. |

### Notifications

| Variable | Default | What it does |
| --- | --- | --- |
| `CASTOR_NOTIFY_WEBHOOKS` | empty | Comma-separated URLs that also receive notifications (a step waiting for a decision, a run finishing). Slack and Discord incoming webhooks and ntfy topics (`https://ntfy.sh/<topic>`) get their own format; anything else gets JSON. Posted from a background thread, so a dead webhook never blocks a run. |
| `CASTOR_PUBLIC_URL` | empty | Where people reach the UI (e.g. `https://castor.example.internal`). Makes links in webhook and alert messages absolute. Compose defaults it to `http://localhost:8080`. |

Per-channel alerts (Slack, email, generic webhooks with rules) are configured in the UI instead; see [Alerts](Alerts).

### Built-in libraries

| Variable | Default | What it does |
| --- | --- | --- |
| `CASTOR_COMMANDS_DIR` | `commands/` in the repository | Built-in command definitions (`*.yaml`), synced into the library at startup. |
| `CASTOR_TOOLS_DIR` | `tools/` in the repository | Built-in tool definitions, synced at startup. |
| `CASTOR_THEMES_DIR` | `themes/` in the repository | Built-in themes for the web UI, synced at startup ([Themes](Themes)). |
| `CASTOR_PLAYBOOKS_DIR` | `playbooks/` in the repository | Built-in playbooks, synced at startup. |
| `CASTOR_DOCS_DIR` | `docs/` in the repository | Where the server finds `PLAYBOOK_SPEC.md`, the playbook format the [AI](AI) reads when it writes or fixes a playbook. The server image carries it at `/app/library/docs`. |

The server image carries the built-in library at `/app/library/` and points these there. Compose instead mounts the repository's folders read-only at `/commands`, `/tools`, `/playbooks`, `/themes` and `/docs`, so a checkout's own files win. A built-in whose file is removed is retired at the next start; cards that used it keep their command line. See [Commands](Commands), [Tools](Tools) and [Playbooks](Playbooks).

### Plugins

| Variable | Default | What it does |
| --- | --- | --- |
| `CASTOR_PLUGIN_DIRECTORY_URL` | the castor-plugins `directory.json` on GitHub | Where the plugin directory is read from (https only). Empty turns off browsing and update checks; plugins still install from a `.zip`. See [Plugins](Plugins#browsing-the-directory). |
| `CASTOR_GITHUB_API_URL` | `https://api.github.com` | The GitHub API releases are read from (a GitHub Enterprise server, say). |
| `CASTOR_GITHUB_TOKEN` | empty | A GitHub token for reading releases, for a higher rate limit than anonymous requests get. It needs no scopes. |
| `CASTOR_PLUGIN_GIT_PROTOCOLS` | `https:http:ssh:git:file` | The transports git may use for [plugin repositories](Plugins#your-own-plugin-repositories), colon separated. Add a git remote helper's name (installed on the server) to allow it. `ext`, which runs a command, is off unless you add it. |
| `CASTOR_PLUGIN_GIT_TIMEOUT` | `180` | Seconds a plugin repository's fetch may take. |
| `CASTOR_PLUGIN_UPDATE_INTERVAL` | `86400` (a day) | Seconds between update checks, at least 300. Admins can turn the checks off on Settings → Plugins. |
| `CASTOR_PLUGINS_RESTRICTED` | `false` | Lock restricted mode on: unrestricted plugins can't be installed or run, and admins can't turn it off. |
| `CASTOR_PLUGINS_SAFE_MODE` | `false` | Start with every plugin stopped, to recover from one that breaks Castor. |

## Instance settings (Settings → General)

Admins change these in the UI. They apply to everyone on the instance, are stored in the database (`app_settings`), and take effect without a restart. A stored value that no longer fits its limits falls back to the default.

| Setting | UI | Default | What it does |
| --- | --- | --- | --- |
| `notes_per_project` | **Settings → General → Pinned notes per project** | `4` (1 to 12) | How many pinned notes a project's Home can have. More than 4 wraps onto a second row of the dashboard. |
| `http_allow_addresses`, `http_block_private`, `http_allowed_hosts` | **Settings → General → Outbound requests** | none, off, none | Addresses allowed despite the outbound block, blocking private networks too, and the hosts HTTP actions may call (empty: any). See [HTTP Actions](HTTP-Actions#where-requests-may-go). |
| `ai_chains` | **Settings → AI → Models** | none | The LLM models Castor uses per purpose, tried in order (later ones are fallbacks): `default` for generating things, `resolver` for deciding paused playbook steps (empty: use `default`). Each entry is a provider and a model name. See [AI](AI). |

Other admin pages under **Settings** (Users, API tokens, Alerts, AI providers, Activity log, Import and export) hold data rather than settings; they're covered on their own pages.

## Web UI variables

The web container (SvelteKit's Node adapter) reads:

| Variable | Default | What it does |
| --- | --- | --- |
| `API_INTERNAL_URL` | `http://localhost:8000` | Where the web server sends its own server-side `/api/*` requests (page loads), forwarding the browser's session cookie. Compose sets `http://server:8000`. |
| `PORT` | `3000` (the adapter's default; compose sets `"3000"`) | Port the web server listens on. |

In development, Vite's dev server proxies `/api` and `/ws` to `CASTOR_API_URL` (default `http://localhost:8000`); set it to run a second UI against another API.

## Compose-only variables

These are read by `compose.yaml`, not by the server: `CASTOR_DB_PASSWORD` (Postgres password), `CASTOR_HTTP_PORT` (published port, default 8080), `CONTAINER_SOCKET` (socket mounted into the in-stack agent), and the in-stack agent's `CASTOR_AGENT_NAME`, `CASTOR_AGENT_TOKEN`, `CASTOR_AGENT_TAGS` and `CASTOR_AGENT_RUNTIME`.

## See also

- [Installation](Installation)
- [Agents](Agents#command-line-flags): agent flags and their environment variables
- [Security](Security): which settings to change before exposing Castor
- [Variables and the Vault](Variables-and-the-Vault)
