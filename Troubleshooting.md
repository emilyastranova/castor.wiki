This page covers the problems you're most likely to hit running Castor. Each entry gives the symptom, the cause and the fix. Messages in quotes are what Castor actually prints.

Two quick checks help with most of them:

- `GET /api/health` (no login needed) returns `{"ok": true, "agents_connected": N}` when the server is up.
- Server logs: `docker compose logs -f server`. Agent logs: the agent's own stdout.

## The stack won't start

**Symptom:** `docker compose up` stops with an error mentioning `set CASTOR_SECRET_KEY in .env` (or `CASTOR_AGENT_SECRET`).

**Cause:** `compose.yaml` requires both secrets.

**Fix:** `cp .env.example .env` and set both to long random strings. See [Installation](Installation).

## 502 Bad Gateway right after a rebuild

**Symptom:** after `docker compose up -d --build`, the UI at :8080 answers 502 for a while.

**Cause:** the Caddy proxy is up but the `server` or `web` container behind it isn't ready yet. On start the server runs migrations and syncs the built-in libraries before it accepts requests.

**Fix:** wait, and watch `docker compose logs -f server` until it logs `castor server ready`. If it never gets there, the log shows why (often a migration or database connection error; see [Migrations fail](#migrations-fail-on-startup)). Check `docker compose ps` that `web` is running too.

## Signed in but sent straight back to the login page

**Symptom:** the login succeeds but the next page asks you to sign in again.

**Cause:** `CASTOR_COOKIE_SECURE=true` while you're using plain `http://`, so the browser won't send the session cookie. Or `CASTOR_SECRET_KEY` changed (every session is invalid), or the account was disabled ("This account is disabled").

**Fix:** use HTTPS, or turn `CASTOR_COOKIE_SECURE` off for plain-HTTP setups. After a secret key change, everyone just signs in again.

## Locked out

**Symptom:** nobody can sign in as an admin: forgotten password, or the account is disabled.

**Fix:** from the server's shell:

```bash
docker compose exec server castor-admin list-users
docker compose exec server castor-admin reset-password admin
```

`reset-password` also re-enables the account; `promote` makes someone an admin; `create-admin` adds a new one. See [Installation](Installation#locked-out). Changing `CASTOR_ADMIN_PASSWORD` does nothing for an existing database; it's only used when there are no users.

## The agent won't connect

**Symptom:** the agent keeps logging `connection to ... failed: ...` and `reconnecting in Ns`.

**Cause:** it can't reach the WebSocket. Common mistakes: the wrong port (behind the compose proxy it's `:8080` or your TLS port, not `:8000`), a missing `/ws/agent` path, `ws://` against an HTTPS-only address, or a firewall.

**Fix:** use the URL the **Enroll agent** dialog shows (`wss://<host>/ws/agent` or `ws://<host>:8080/ws/agent`). From the agent's host, `curl https://<host>/api/health` should answer.

**Symptom:** the agent exits with `the server refused this agent: <reason>`.

| Reason | Cause | Fix |
| --- | --- | --- |
| `bad secret` | `--secret` doesn't match the server's `CASTOR_AGENT_SECRET`. | Use the right secret, or better, a token. |
| `this server only accepts agent tokens` | `CASTOR_ALLOW_SHARED_AGENT_SECRET=false` (or the secret is empty). | Enroll the agent with a token. |
| `unknown token (it may have been rotated)` | The token was rotated, mistyped, or belongs to another server. | Use the current token (Rotate shows a new one) or create a new one. |
| `token revoked` | Someone revoked it. | **Forget agent** on the Agents page, then enroll it again with a new token. |
| `agent <name> has its own token (or had one that was revoked); connect with its token, or forget the agent first` | You connected with the shared secret using the name of an agent that was enrolled with a token. | Use its token, or forget the agent and enroll it again. |
| `no token or secret` | Neither was sent. | Pass `--token` or `--secret` (the agent refuses to start without one). |

**Symptom:** the agent was connected, then is disconnected and logs `the server revoked this agent's credentials`.

**Cause:** its token was rotated or revoked. **Fix:** restart it with the new token.

## A job stays queued

**Symptom:** a command card is in the active column, the job says **queued**, and nothing happens.

**Cause:** no connected agent passes the dispatcher's checks. The job waits, and is retried every few seconds, until one does. Check, in order:

1. **Is any agent online?** The Agents page header says "N of M online".
   The board's "N agents online" counts only agents that may work in this project; an agent limited to other projects (its **Projects** line on the Agents page) never takes this project's jobs. See [Agents](Agents#limiting-an-agent-to-projects).
2. **Free slots.** Every matching agent is busy (Slots shows running/max). Raise `--max-concurrency` or **Edit agent → Max concurrent jobs**, or wait.
3. **The card picks an agent** (its **Agent** field) that's offline or busy. Set it to **Any available agent**.
4. **Tags.** A tag selector needs an agent with *every* tag listed. Compare with the tags on the Agents page.
5. **Runtime.** A job with an image, or a tool that only has an image or build recipe, needs an agent with podman or docker (Runtimes on its card). A tool that only has a host install needs an agent with `host` in its runtimes (not `--no-allow-host`). A plain shell command needs `host` or a container runtime.
6. **Interactive terminal.** Interactive jobs only go to agents that support a terminal; Windows agents don't.

Jobs that can't be sent at all fail instead of waiting, with the reason on the card: "the tool <id> isn't in the library", or "variables: ..." when the chosen variable set is missing or incomplete.

## The tool can't be prepared

**Symptom:** the job fails before the command runs, with one of these at the top of its output:

| Message | Fix |
| --- | --- |
| `<tool> needs a container runtime, and this agent has none` | Install podman or docker on the agent, or target another agent. |
| `couldn't pull <image> for <tool>` | The agent can't reach the registry, or the image name is wrong. Pull it by hand on the agent to see the error. |
| `building <tool> failed (exit N); see the output above, then fix the tool's recipe` | The recipe's build failed (its `check`, the last build step, must exit 0). Fix the recipe in the Library. |
| `<tool> isn't installed on this agent's host. Install it with: ... (or start the agent with --allow-host-install)` | Install it, or let the agent install it with `--allow-host-install`. |

See [Tools](Tools).

## The job fails at once in a container: no `/bin/sh`

**Symptom:** a container job fails immediately with an error from podman or docker about `/bin/sh` (not found, or no such file).

**Cause:** the agent always runs `--entrypoint /bin/sh <image> -c <command>`, because tool images often set their entrypoint to the tool itself. Images without a shell (distroless, scratch) can't run.

**Fix:** use an image that includes `/bin/sh`, or give the tool a build recipe based on one. See [Agents](Agents#container-runtimes).

## Permission denied writing to `/work` (Podman, SELinux)

**Symptom:** the tool can't write its output files under `/work`, or no files end up on the card.

**Cause:** on SELinux hosts a bind-mounted directory needs relabelling. The agent mounts the job directory with `:Z` to do that, so this usually means the mount was changed or the job directory sits somewhere the runtime can't relabel or the container's user can't write. With rootless Podman, files are owned through the user namespace.

**Fix:** keep `--workdir` on a local file system owned by the agent's user. Don't override the `/work` mount with `--run-arg`. Check the runtime's own error at the top of the job output.

## The in-stack compose agent can't run containers

**Symptom:** the `agent` profile's agent shows no `docker`/`podman` runtime, or jobs fail to start containers, or containers start but don't see the job's files.

**Cause and fix:**

- `CONTAINER_SOCKET` must point at your host's socket: `/var/run/docker.sock` for Docker, the Podman socket for Podman (rootless: typically `/run/user/1000/podman/podman.sock`). The Podman API socket has to be running.
- The host's `/work` is mounted at `/work` in the agent, because job containers are started by the host's engine, which resolves the job directory's path on the host. Create `/work` on the host, and don't change one side of that mount without the other.

## Job lost

**Symptom:** a job's status is **lost** with "agent disconnected" or "server restarted".

**Cause:** the agent's connection dropped while the job ran, or the server restarted. The server can't know how the job ended.

**Fix:** run the card again once the agent is back. In a playbook run, re-running the failed card continues the run.

## Files missing from the card

**Symptom:** the job ran but its files aren't attached, or the output says `[castor] could not upload <file>: ...`.

**Cause:** only the command's declared output paths and files under `{{ work }}/artifacts/` are collected, never symlinks or files outside the job directory. Uploads are refused past `CASTOR_ARTIFACT_MAX_BYTES` per file or `CASTOR_ARTIFACT_MAX_FILES` per job, or more than `CASTOR_ARTIFACT_UPLOAD_WINDOW_S` after the job finished. The upload goes to the same host as the agent's `--server` URL over HTTP(S), so that host must also serve `/api`.

**Fix:** write files to the declared path or `{{ work }}/artifacts/` (in a host shell or on an SSH host, a literal `/work` is the wrong place: use `{{ work }}`, or `"$CASTOR_WORK"` in a card's own command); raise the limits ([Configuration](Configuration#storage-and-uploads)) if needed.

## The parser couldn't read the output

**Symptom:** the card's results show "This isn't in the format `<parser>` reads", or an output error such as "no file matched ... (the tool may have stopped before writing it)".

**Cause:** either the tool didn't produce the file at all (check its console: it may have failed or been given bad arguments), or it produced output in a format the parser doesn't expect (a different tool version, an error page, a flag that changed the format).

**Fix:** for a format mismatch, use **Draft a parser** (if AI is configured) or **Write one**, then **Use it** for this job, and **Keep in the library…** if it should stay. In a playbook, a step can pause on this for a decision. After fixing the command's parser, **Parse again** on the job's results re-runs it. A parse failure never changes the job's status. See [Parsers](Parsers).

## Stored secrets can't be decrypted

**Symptom:** jobs that use a variable set fail with "variables: ..." mentioning "cannot decrypt a stored secret (was the vault key changed?)", or alerts or AI providers stop working; or the server reports "CASTOR_VAULT_KEY is not a valid Fernet key".

**Cause:** the vault key isn't the one the secrets were encrypted with: `CASTOR_VAULT_KEY` changed, or it's unset and `<data_dir>/vault.key` was lost (for example the data volume was recreated while the database was restored from a dump). An invalid key is a malformed value.

**Fix:** restore the original key (`CASTOR_VAULT_KEY`, or `vault.key` from your backup). If it's gone, the secrets can't be recovered: enter them again in the variable sets, alert channels and AI providers. Back up the key with the database from now on ([Security](Security#the-vault)).

## Migrations fail on startup

**Symptom:** the server stops during startup with an Alembic error, or logs warnings about the database revision.

**Cause and fix:**

- Back up before every upgrade. **SQLite:** the server already copied the database to `data/backups/castor-before-upgrade-<revision>.db`; restore that file if you need to roll back. **Postgres:** restore your `pg_dump` (the server only warns; it can't copy Postgres).
- "database is at orphaned revision ..." followed by "repaired orphaned revision ..." means the server reshaped a database stamped with a draft revision that no longer exists. It's informational; a SQLite copy is saved under `data/backups/` first.
- "existing database has no migration history; stamping ..." is expected for a database from before Castor used Alembic.
- Postgres has had less exercise than SQLite. If a migration fails on Postgres, keep the error and the backup, and open an issue.

## Disk filling up on an agent

**Symptom:** the agent host runs out of space over time.

**Cause:** each job's directory (`<workdir>/<job id>/`) is kept after the job; only the variable files under `.castor/` are deleted. Built tool images also accumulate in the container runtime.

**Fix:** prune old job directories under `--workdir` (by age, with a cron job or timer), and old `castor-tools/*` images when recipes change.

## See also

- [Installation](Installation)
- [Agents](Agents)
- [Configuration](Configuration)
- [Security](Security)
- [Jobs and Output](Jobs-and-Output)
