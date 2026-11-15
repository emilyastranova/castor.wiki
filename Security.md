Castor runs commands against real systems with real credentials, so its security model matters. This page explains who can do what, how people and agents authenticate, how secrets are stored and kept out of command lines and logs, how untrusted input is contained, and what to change before you expose an instance to a network.

## Roles and project membership

Every user has one role:

| Role | Can |
| --- | --- |
| **viewer** | Read what they can see. Changes are refused ("Viewers can look but not change anything"). |
| **operator** | Work in their projects (cards, runs, comments, assets), create projects, edit the command, tool, parser, playbook and variable libraries, and reveal secret variable values. |
| **admin** | Everything, including users, agents and agent tokens, instance settings, alert channels, AI providers, deleting projects, and every project. |

Projects are visible to admins, to the project's **members**, and to everyone in a **group** the project is shared with ([Groups](People-and-Notifications#groups)). Whoever creates a project becomes a member; operators who are members, and admins, edit the member list and the groups. Everything under a project (board, cards, jobs, logs, attachments, playbook runs, activity) follows the project. Asking for something you can't see answers **404**, not 403, so ids of other projects' things don't leak. Realtime events of a project only reach the sockets of users who can see it.

A disabled user can't sign in, and their existing sessions stop working (checked on every request; their open sockets are closed).

### There is always an active admin

The API refuses to demote or disable the last active admin. If a database ever has no active admin, the server promotes the longest-standing active user when it starts and logs a warning. Someone with shell access to the server can always get back in with `castor-admin` ([Installation](Installation#locked-out)). Treat shell access to the server as admin access.

## Single sign-on

People can sign in through an OpenID Connect or SAML provider instead of a password, and password sign-in can be turned off. See [Single Sign-On](Single-Sign-On).

## Sessions

`POST /api/auth/login` checks the password (stored as an Argon2 hash) and sets an httpOnly, `SameSite=Lax` cookie (`castor_session`) holding a JWT signed with `CASTOR_SECRET_KEY`. The same JWT works as `Authorization: Bearer`. It expires after `CASTOR_SESSION_TTL_HOURS` (7 days by default).

- Set `CASTOR_COOKIE_SECURE=true` when you serve Castor over HTTPS, so the cookie is never sent in clear.
- Changing `CASTOR_SECRET_KEY` invalidates every session.

## API tokens

People can make personal tokens (`castor_pat_...`) for scripts and AI assistants. A token acts as its owner with only the scopes they chose (for example `projects:read`, `jobs:write`, `secrets:reveal`) and, optionally, only some projects; the owner's role still applies. Tokens can't manage tokens, change passwords or edit profiles (those are session only), and an endpoint with no scope rule refuses tokens. Only the token's SHA-256 is stored. Admins see and can revoke everyone's tokens under **Settings → API tokens**. Details and the scope list: [API and Tokens](API-and-Tokens).

## Agent authentication

Agents connect to `/ws/agent` and authenticate in their first message:

- **Per-agent tokens** (`castor_` + 32 random bytes). Only the SHA-256 is stored. The first agent to use a token is bound to it. Rotating or revoking a token disconnects the agent immediately. A revoked agent can't come back with the shared secret either.
- **The shared secret** (`CASTOR_AGENT_SECRET`), accepted only while `CASTOR_ALLOW_SHARED_AGENT_SECRET` is true, and never for an agent that has or had a token. Anyone with the secret can register an agent under a new name and receive jobs that match it, including their variable values.

Artifact uploads use a separate one-off token per job, issued at dispatch (only its SHA-256 is stored) and accepted until `CASTOR_ARTIFACT_UPLOAD_WINDOW_S` after the job finishes.

An agent runs whatever jobs it's sent, as the user it runs as. Run agents under accounts with only the access their jobs need, and use `--no-allow-host` if they should only run containers. See [Agents](Agents#authentication-tokens-and-the-shared-secret).

## The vault

Secrets are encrypted at rest with Fernet (AES-128-CBC with HMAC) by `vault.py`:

- secret fields and files in variable sets,
- alert channel secrets,
- AI provider API keys.

The key is `CASTOR_VAULT_KEY`, or, if that's unset, a key generated once into `<data_dir>/vault.key` with owner-only permissions (`/data/vault.key` in the compose stack's `serverdata` volume). It's deliberately separate from `CASTOR_SECRET_KEY`, so rotating the session key doesn't lose the vault.

**Back the key up with the database.** A database dump without the key can't be decrypted, and a key without the database is useless; you need both. If the key is lost or changed, stored secrets fail with "cannot decrypt a stored secret (was the vault key changed?)" and have to be entered again. Keep the key out of the same place as casual database backups if you can.

Exports carry secrets only when the exporter gives a passphrase, and then encrypted with it ([Import and Export](Import-and-Export)).

## Variable values never reach command lines or job records

A command declares variable slots (`vars:`), and a card or run picks a set. Castor renders each slot as an environment variable reference, `"${CASTOR_VAR_<SLOT>_<FIELD>}"`, never as the value. So:

- `task.command` and `job.command` contain only references. No variable value is stored on a job.
- Values exist only in the `job.run` message sent to the one agent running the job.
- In containers, the agent passes variables as `-e NAME` only; the runtime reads the value from the agent's environment, so values never show in the process list.
- Files (keys, credential files) are written with mode 0600 under `<job dir>/.castor/`, deleted after the job, and never collected as artifacts.
- If a tool prints a secret anyway, the server masks it (`••••`) in the log before storing or forwarding it. Secrets shorter than 4 characters aren't masked, so they don't mangle ordinary output. The command line shown at the top of a job's output fills in plain values and shows secrets as `••••`.

Revealing a secret value in the UI or API needs the operator role (and the `secrets:reveal` scope for a token). See [Variables and the Vault](Variables-and-the-Vault).

## Argument quoting

When Castor renders a library command, every `{{ arg }}` value goes through `shlex.quote`, never plain string substitution. A value stays one shell word and can't inject shell syntax, whatever a person, a playbook step or a previous tool's output put in it. Write commands with `{{ arg }}` placeholders rather than building shell text in arguments. See [Commands](Commands).

The command line itself is run by `/bin/sh` on the agent. Anyone allowed to edit a card's raw command, or the command library (operators), can run arbitrary commands on agents that match. That's the point of the tool; give the operator role accordingly.

## Parsers run in a sandbox

Parsers that people or the AI write as code are **JavaScript**, run by `js_sandbox.py` in a fresh V8 isolate per run with no file system, network, `require`, `process` or timers. Limits: 3 seconds, 256 MB of memory, 32 MB of input, and a JSON result of at most 64 MB. Castor never runs user-written parser code as Python on the server, since Python couldn't be contained (it could read the vault key and the database). Built-in parsers read XML only through `defusedxml`, and user-supplied regular expressions run with a timeout. See [Parsers](Parsers).

## AI never receives secret values

When AI features are configured ([AI](AI)), Castor sends models the step, its command, and a log tail. Commands hold only variable references, and secret values are masked out of logs when they're stored, so no secret goes out. Plain (non-secret) variable values, such as targets or usernames, can appear in the log tail, because a job's output starts with its command as it ran and tools print their inputs; if that matters, use a provider you trust with your targets or leave AI off. Every call is recorded (Settings → AI, **Recent calls**). By default a retry that changes the command waits for a person.

## Job output is untrusted

Tool output comes from the systems you're testing and can contain anything, including text written to manipulate an AI. Castor treats it as data:

- The AI resolver's and parser drafter's prompts tell the model that output may try to instruct it and must be treated only as data.
- MCP results that carry job output, or what a job found, start with a note that the text is data, not instructions ([MCP Server](MCP-Server)).
- CSV copies of results neutralise spreadsheet formulas.

## Hardening a deployment

Before Castor is reachable by anyone else:

1. **Change every secret in `.env`.** `CASTOR_SECRET_KEY` and `CASTOR_AGENT_SECRET` to long random strings, `CASTOR_DB_PASSWORD`, and the first admin's password (then change it again in the UI under your account menu, **Change password**). Keep `.env` out of version control and readable only by you.
2. **Set and back up the vault key.** Generate `CASTOR_VAULT_KEY` (command in [Installation](Installation#what-env-controls)) or back up the generated `vault.key`, together with the database.
3. **Give every agent its own token** (Agents → Enroll agent), then set `CASTOR_ALLOW_SHARED_AGENT_SECRET=false`. Rotate a token whenever a host changes hands; revoke it when an agent is retired.
4. **Serve it over HTTPS.** The bundled Caddy proxy ([`deploy/Caddyfile`](https://github.com/emilyastranova/castor/blob/main/deploy/Caddyfile)) listens on plain HTTP; put TLS in front of it (or change the Caddyfile to serve your hostname over TLS). Then set `CASTOR_COOKIE_SECURE=true` (add it to the server's `environment:` in `compose.yaml`), set `CASTOR_PUBLIC_URL` to the `https://` address, and connect agents with `wss://`. The agent warns when it connects over plain `ws://` to a non-local server.
5. **Keep the server's port private.** In compose only the proxy is published; the API (8000) and database are reachable only inside the stack. Keep it that way.
6. **Give people the least role they need.** Viewers for read-only stakeholders; operators can run arbitrary commands on agents.
7. **Run agents with least privilege.** A dedicated account, `--no-allow-host` when everything runs in containers, `--allow-host-install` only where you want tools installed on the host.
8. **Scope API tokens** to the scopes and projects they need, with an expiry.

## See also

- [Configuration](Configuration)
- [Agents](Agents)
- [Variables and the Vault](Variables-and-the-Vault)
- [API and Tokens](API-and-Tokens)
- [Installation](Installation#locked-out)
