Everything the web UI does goes through Castor's REST API, so scripts, CI jobs and other tools can do the same. Personal API tokens let them act as you with only the access you pick: a token that can read one project's job results, say, and nothing else.

## The API reference

The server publishes an interactive OpenAPI reference at **`/api/docs`** (ReDoc at `/api/redoc`, the schema at `/api/openapi.json`). The **API reference** button on the API tokens page opens it. All endpoints are under `/api`; request and response bodies are JSON unless noted.

The examples below use `http://localhost:8000` (the API in a dev setup). With the Docker Compose stack, use the address you open Castor at.

## Authentication

There are two ways to authenticate, and both reach the same endpoints:

| | How | Used by |
| --- | --- | --- |
| Session | `POST /api/auth/login` with `{"username", "password"}` sets an httpOnly cookie (`castor_session`) and also returns the session JWT as `token`. The JWT works as `Authorization: Bearer <jwt>` too. Sessions last `CASTOR_SESSION_TTL_HOURS` (default 168, a week). | The browser |
| API token | `Authorization: Bearer castor_pat_…` | Scripts, CI, MCP clients |

A request acts as a user either way: their role (viewer, operator, admin) and the projects they can see still apply. A token narrows that further; it can never do more than its owner. Anything in a project you can't see answers 404.

`GET /api/auth/me` tells you who a token belongs to.

## Creating a token

Open your account menu → **API tokens** (`/tokens`) and press **New token**:

- **Name**: what it's for.
- **Access**: **Read only**, **Everything you can do**, or **Pick scopes**.
- **Projects**: **Every project you can see**, or **Only some**. A limited token can't see other projects at all ("Other projects don't exist as far as the token is concerned") and can't create projects.
- **Expires**: 30 days, 90 days, a year, or never.

**Create token** shows the token once, with a ready-made curl line under **Try it**. Copy it then: Castor keeps only its SHA-256 hash. Treat it like a password.

The same is available as `POST /api/tokens` with `{"name", "scopes": [...], "project_ids": [...] | null, "expires_in_days": 1–3650 | null}`, from a signed-in session.

### Scopes

Scopes are `<area>:read` and `<area>:write` (write includes read), plus a few single ones. A scope also needs the role shown; you can't give a token a scope your role can't use.

| Scope | Role | Allows |
| --- | --- | --- |
| `projects:read` | viewer | Projects, boards, cards, comments, attachments, notes, activity, the dashboard, search and people |
| `projects:write` | operator | Create and edit projects, columns, cards, comments, attachments and notes; move cards |
| `jobs:read` | viewer | Job status, logs, output, parsed results and artifacts |
| `jobs:write` | operator | Run command cards, cancel jobs, re-parse outputs, type into interactive jobs |
| `playbooks:run` | operator | Start, cancel and resolve playbook runs (reading runs needs `projects:read`) |
| `library:read` | viewer | Commands, tools, parsers, playbooks and variable kinds; render and validate them |
| `library:write` | operator | Create, edit and delete commands, tools, playbooks and variable kinds; prepare tools |
| `variables:read` | viewer | Variable sets (secret values stay hidden) |
| `variables:write` | operator | Create, edit and delete variable sets and their files |
| `secrets:reveal` | operator | Read secret variable values and stored credentials in plain text |
| `assets:read` | viewer | Assets, scope and triggers |
| `assets:write` | operator | Add, import and edit assets, scope and triggers; approve trigger fires |
| `notifications:read` | viewer | Your notifications |
| `notifications:write` | viewer | Mark your notifications as read |
| `ai:use` | viewer | Generate drafts, suggest regexes and explain jobs with the configured models |
| `transfer` | viewer | Export archives, preview and run imports |
| `agents:read` | viewer | Agents and whether they're connected |
| `agents:write` | admin | Rename, tag and forget agents |
| `admin` | admin | Users, agent tokens, instance settings, alert channels and AI providers |

Every route is mapped to a scope in `api_tokens.RULES`; the reference at `/api/docs` lists the scope each endpoint needs. A route with no mapping refuses tokens (`API tokens can't use this endpoint`), so new endpoints stay closed until they're given one. A token without the right scope gets 403 with `This token doesn't have the <scope> scope`.

Note that a scope doesn't lift your role's limits: a viewer's token with `transfer` can export, but importing still needs an operator.

### What tokens can't do

Some things need a signed-in session, so a leaked token can't mint a broader one or take over the account:

- managing tokens (`/api/tokens/**`),
- changing your password or profile (`/api/auth/**` apart from login, logout and `me`),
- changing your avatar.

### Expiry, revoking and last use

The token list shows each token's scopes, projects, expiry, and when and from which address it was last used. **Revoke** stops it working at once (open WebSocket connections using it are closed too); removing a token revokes it first. An expired or revoked token answers 401 saying why.

## Worked examples

Set your token once:

```bash
export CASTOR=http://localhost:8000
export CASTOR_TOKEN=castor_pat_...
auth=(-H "Authorization: Bearer $CASTOR_TOKEN")
```

**List projects** (`projects:read`):

```bash
curl -s "${auth[@]}" "$CASTOR/api/projects" | jq '.[] | {id, codename, name}'
```

**Read a board** and find its columns by role (`backlog`, `todo`, `active`, `review`, `done`):

```bash
PROJECT=<project id>
curl -s "${auth[@]}" "$CASTOR/api/projects/$PROJECT/board" \
  | jq '.columns[] | {id, name, role}'
TODO=$(curl -s "${auth[@]}" "$CASTOR/api/projects/$PROJECT/board" | jq -r '.columns[] | select(.role=="todo") | .id')
ACTIVE=$(curl -s "${auth[@]}" "$CASTOR/api/projects/$PROJECT/board" | jq -r '.columns[] | select(.role=="active") | .id')
```

**Create a command card** from the library (`projects:write`). `command_ref` is a library command and `command_args` its arguments; the server renders the command line. Without `column_id` the card goes in the first column.

```bash
TASK=$(curl -s "${auth[@]}" -H "content-type: application/json" \
  -X POST "$CASTOR/api/projects/$PROJECT/tasks" \
  -d "{\"title\": \"Ping sweep lab\", \"kind\": \"command\",
       \"command_ref\": \"nmap-ping-sweep\", \"command_args\": {\"targets\": \"192.168.1.0/24\"},
       \"column_id\": \"$TODO\"}" | jq -r .id)
```

A one-off shell command works too: `"kind": "command", "command": "nmap -sn 192.168.1.0/24"`. Pick agents with `"agent_selector": {"tags": ["lab"]}` or `{"agent_id": "..."}`.

**Move it into the active column to run it** (`projects:write`). Moving a command card into the project's active column queues a job; without `position` it goes to the top:

```bash
curl -s "${auth[@]}" -H "content-type: application/json" \
  -X POST "$CASTOR/api/tasks/$TASK/move" -d "{\"column_id\": \"$ACTIVE\"}" | jq .latest_job
```

Or run it where it is with `POST /api/tasks/$TASK/run` (`jobs:write`), which returns the job and answers 409 if one is already queued or running.

**Wait for the job and read its output** (`jobs:read`):

```bash
JOB=$(curl -s "${auth[@]}" "$CASTOR/api/tasks/$TASK/jobs" | jq -r '.[0].id')
until curl -s "${auth[@]}" "$CASTOR/api/jobs/$JOB" | jq -e '.status | IN("queued","dispatched","running") | not' >/dev/null; do sleep 5; done
curl -s "${auth[@]}" "$CASTOR/api/jobs/$JOB" | jq '{status, exit_code, error}'
curl -s "${auth[@]}" "$CASTOR/api/jobs/$JOB/output"          # plain text
curl -s "${auth[@]}" "$CASTOR/api/jobs/$JOB/outputs" | jq '.[] | {name, type, error, value}'   # parsed results
```

`/outputs` holds each parsed output (`hosts`, `services`, ...) with its type and value; parsing runs just after the job finishes, so it can be empty for a moment. Artifacts are listed at `/api/jobs/$JOB/artifacts`.

**Start a playbook run** (`playbooks:run`) and follow it (`projects:read`):

```bash
RUN=$(curl -s "${auth[@]}" -H "content-type: application/json" \
  -X POST "$CASTOR/api/playbooks/network-baseline/run" \
  -d "{\"project_id\": \"$PROJECT\", \"inputs\": {\"targets\": \"192.168.1.0/24\"}}" | jq -r .id)
curl -s "${auth[@]}" "$CASTOR/api/playbook-runs/$RUN" | jq '{status, step_status}'
```

**Comment on the card** (`projects:write`):

```bash
curl -s "${auth[@]}" -H "content-type: application/json" \
  -X POST "$CASTOR/api/tasks/$TASK/comments" -d '{"body": "Sweep done, see results."}'
```

## Realtime events

The UI stays in sync through a WebSocket at **`/ws/ui`**, and clients can use it too. Authenticate with `Authorization: Bearer castor_pat_…` (scope `projects:read`) or the session cookie. API tokens are not accepted in the query string, so they stay out of URLs and logs. A refused socket closes with code 4401.

The server only sends; each message is JSON:

```json
{"type": "event", "name": "task.moved", "project_id": "…", "data": { … }}
```

You receive only events about projects your user (and token) can see, plus your own notifications. Event names include `task.moved`, `task.updated`, `job.log`, `playbook_run.updated` and `agent.updated`; the full list is in [docs/ARCHITECTURE.md](https://github.com/emilyastranova/castor/blob/main/docs/ARCHITECTURE.md). The socket closes if the token is revoked or you lose access.

```bash
websocat -H "Authorization: Bearer $CASTOR_TOKEN" ws://localhost:8000/ws/ui
```

## Managing everyone's tokens

Admins see every user's tokens under **Settings → API tokens**, with whose each one is, and can revoke or remove any of them. Creating and revoking tokens is recorded in the activity log (Settings → Activity log). Agents use their own, separate agent tokens; see [Agents](Agents).

## See also

- [MCP Server](MCP-Server): the same API for AI assistants
- [Security](Security)
- [Cards](Cards) and [Jobs and Output](Jobs-and-Output)
- [Playbooks](Playbooks)
