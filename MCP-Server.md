Castor has a built-in [Model Context Protocol](https://modelcontextprotocol.io) server, so AI assistants such as Claude Code, Claude Desktop, VS Code or Gemini CLI can use it directly: read boards, create and move cards, run commands and playbooks, read results, decide paused steps and write parsers. Use it when you want an assistant to drive or summarise your work in Castor. (For the other direction, cards calling tools on other MCP servers, see [MCP Actions](MCP-Actions).)

## How it works

The server is at **`POST /api/mcp`** (Streamable HTTP, stateless: every reply is plain JSON, with no server-initiated stream; `GET` answers 405). It speaks protocol versions `2025-06-18`, `2025-03-26` and `2024-11-05`.

It needs a bearer token: an [API token](API-and-Tokens) (`Authorization: Bearer castor_pat_…`), or a session JWT sent the same way. Cookies are not accepted, so a web page can't drive it with someone's browser session.

Each tool is one REST endpoint, called inside the server with your own `Authorization` header. A tool can therefore do exactly what your token can do over HTTP, with the same scopes, role, project limit and validation. `tools/list` shows only the tools your token's scopes allow: a read-only token only gets tools that look.

## Tools

| Tool | What it does | REST endpoint | Scope |
| --- | --- | --- | --- |
| `search` | Search cards, comments, output, assets and the library (filters `in:CODE`, `type:`, `by:`, `tag:`, `is:mine`, `status:`) | `GET /api/search` | `projects:read` |
| `list_projects` | Projects you can see, with ids and codenames | `GET /api/projects` | `projects:read` |
| `get_board` | A project's columns (with roles) and cards | `GET /api/projects/{project_id}/board` | `projects:read` |
| `get_card` | One card: title, description, command, latest job | `GET /api/tasks/{task_id}` | `projects:read` |
| `list_comments` | A card's comments, newest first | `GET /api/tasks/{task_id}/comments` | `projects:read` |
| `create_card` | Create a manual or command card (a shell `command`, or `command_ref` + `command_args`), optionally in a column, with tags and an agent selector | `POST /api/projects/{project_id}/tasks` | `projects:write` |
| `move_card` | Move a card to a column; into the active column runs a command card (a blocked card needs `force`) | `POST /api/tasks/{task_id}/move` | `projects:write` |
| `comment` | Add a markdown comment (`@username` mentions notify people) | `POST /api/tasks/{task_id}/comments` | `projects:write` |
| `attach_file` | Attach a file (base64); the result includes markdown to show it in a comment. Snapshots are drawn in the browser, so they have no tool of their own | `POST /api/tasks/{task_id}/attachments` | `projects:write` |
| `read_file` | Open a file: a card's attachment, a job artifact, a snapshot or a picture in a note or post. Pictures come back as images the assistant can look at (larger than 2048 px or 4 MB: scaled down), text files as text, anything else as a blob (20 MB at most) | `GET /api/attachments/{attachment_id}/download` | `projects:read` |
| `list_alert_channels` | Chat and webhook channels alerts can go to: ids, names and kinds (no settings) | `GET /api/alert-channels/brief` | `projects:read` |
| `list_people` | Everyone who can see a project, for alert people and `@mentions` | `GET /api/projects/{project_id}/people` | `projects:read` |
| `set_card_alerts` | Set when a card's runs alert (`on`: `finish`, `failure` or `none`), to which `channels` and `people`, plus `long_minutes` and `decisions`; replaces the card's alert settings, and empty channels and people turn them off | `PATCH /api/tasks/{task_id}` | `projects:write` |
| `run_card` | Run a command card now; `agent_selector` (optional) sets where first, including `{"tags": [...], "all": true}` for every connected agent with the tags; a blocked card needs `force` | `POST /api/tasks/{task_id}/run` | `jobs:write` |
| `list_jobs` | A card's runs, newest first | `GET /api/tasks/{task_id}/jobs` | `jobs:read` |
| `get_job` | A job's status, exit code, agent and times | `GET /api/jobs/{job_id}` | `jobs:read` |
| `get_job_output` | A job's output as plain text (the end, if long) | `GET /api/jobs/{job_id}/output` | `jobs:read` |
| `get_job_results` | A job's parsed results (hosts, services, URLs…) | `GET /api/jobs/{job_id}/outputs` | `jobs:read` |
| `cancel_job` | Cancel a queued or running job | `POST /api/jobs/{job_id}/cancel` | `jobs:write` |
| `approve_job` | Let a run that [needs approval](Cards#asking-before-each-run) go; only what a person asked for | `POST /api/jobs/{job_id}/approve` | `jobs:write` |
| `reject_job` | Don't let it run: it's cancelled, with the `reason` | `POST /api/jobs/{job_id}/reject` | `jobs:write` |
| `list_commands` | The command library | `GET /api/commands` | `library:read` |
| `get_command` | One command with its arguments and outputs | `GET /api/commands/{command_id}` | `library:read` |
| `list_playbooks` | The playbook library: ids, inputs and steps | `GET /api/playbooks` | `library:read` |
| `run_playbook` | Start a playbook run in a project, with inputs and optionally `agent_selector` (with `all`, one run per agent) | `POST /api/playbooks/{playbook_id}/run` | `playbooks:run` |
| `get_run` | A run: status, inputs, each step's status, steps waiting for a decision | `GET /api/playbook-runs/{run_id}` | `projects:read` |
| `resolve_step` | Decide a paused step: `retry`, `continue`, `skip` or `fail`, with a note | `POST /api/playbook-runs/{run_id}/steps/{step_id}/resolve` | `playbooks:run` |
| `list_assets` | What a project found (hosts, services, URLs, users…), filtered by type and `where` | `GET /api/projects/{project_id}/assets` | `assets:read` |
| `list_parsers` | Parsers commands can use, with output type and (library ones) YAML | `GET /api/parsers` | `library:read` |
| `get_output_input` | What a job output's parser read: the sample to write a parser against | `GET /api/jobs/{job_id}/outputs/{name}/input` | `jobs:read` |
| `check_parser` | Check a parser definition and run it on some output, without saving | `POST /api/parsers/validate` | `library:read` |
| `create_parser` | Add a parser to the library | `POST /api/parsers` | `library:write` |
| `list_parser_drafts` | Parsers the AI drafted for a job's outputs that its parser couldn't read | `GET /api/jobs/{job_id}/parser-proposals` | `jobs:read` |
| `use_parser_draft` | Re-read a job's output with a draft (a waiting playbook step carries on); `save_as` also keeps it in the library | `POST /api/parser-proposals/{proposal_id}/apply` | `jobs:write` |
| `list_agents` | Agents and SSH hosts: tags, slots, runtimes, connected or busy | `GET /api/agents` | `agents:read` |
| `update_agent` | Change an agent's tags, concurrent jobs or the projects it may work for (`project_ids`) | `PATCH /api/agents/{agent_id}` | `agents:write` |
| `forget_agent` | Remove a disconnected agent | `DELETE /api/agents/{agent_id}` | `agents:write` |
| `list_agent_tokens` | Enrollment tokens (prefixes only) and their agents | `GET /api/agent-tokens` | `admin` |
| `create_agent_token` | A token for a new agent (optionally limited to projects), with the `castor-agent` command to run on its machine | `POST /api/agent-tokens` | `admin` |
| `rotate_agent_token` | Replace an agent's token (the old one stops working) | `POST /api/agent-tokens/{token_id}/rotate` | `admin` |
| `revoke_agent_token` | Revoke a token and disconnect its agent | `POST /api/agent-tokens/{token_id}/revoke` | `admin` |
| `delete_agent_token` | Delete a revoked or unused token | `DELETE /api/agent-tokens/{token_id}` | `admin` |
| `list_ssh_hosts` | SSH hosts: state, error, route, public key, host key fingerprints | `GET /api/ssh-hosts` | `admin` |
| `add_ssh_host` | Add an SSH host, with a generated or pasted key | `POST /api/ssh-hosts` | `admin` |
| `update_ssh_host` | Change some of an SSH host's settings (including `project_ids`) | `PATCH /api/ssh-hosts/{host_id}` | `admin` |
| `reconnect_ssh_host` | Try to connect now | `POST /api/ssh-hosts/{host_id}/reconnect` | `admin` |
| `accept_ssh_host_key` | Trust a changed host key (the host's or a jump host's) | `POST /api/ssh-hosts/{host_id}/accept-host-key` | `admin` |
| `remove_ssh_host` | Disconnect and forget an SSH host | `DELETE /api/ssh-hosts/{host_id}` | `admin` |
| `list_routes` | Network routes you can use: the chain, each hop's address, user and host key fingerprint, the last test and where they're up now | `GET /api/routes` | `routes:read` |
| `create_route` | Make a route from hops (SSH, SOCKS5, SOCKS4, HTTP proxy); secrets are write-only, `generate_key` returns the public key to authorize | `POST /api/routes` | `routes:write` |
| `update_route` | Change a route; send kept hops with their `id` to keep their secrets | `PATCH /api/routes/{route_id}` | `routes:write` |
| `test_route` | Bring a route up on an agent and try it hop by hop, and a target beyond it | `POST /api/routes/{route_id}/test` | `routes:write` |
| `accept_route_host_key` | Trust an SSH hop's changed host key (only once a person has checked it) | `POST /api/routes/{route_id}/hops/{hop_id}/accept-host-key` | `routes:write` |
| `plan_route` | How a card would go through a route, or why it can't, before running it | `POST /api/routes/plan` | `routes:read` |
| `get_ssh_config` | The SSH config, its warnings and each host's route | `GET /api/ssh-config` | `admin` |
| `check_ssh_config` | Check a config without saving it | `POST /api/ssh-config/check` | `admin` |
| `save_ssh_config` | Replace the SSH config (every SSH host reconnects) | `PUT /api/ssh-config` | `admin` |

Beyond those, there's a tool for nearly everything a person can do in the UI. Each has the scope of its REST endpoint, and its inputs are taken from that endpoint's definition (see the [API reference](API-and-Tokens) at `/api/docs`):

| Area | Tools |
| --- | --- |
| Cards | `update_card` (title, command, library command and arguments, image, `agent_selector`, tags, priority, assignees, `group_assignees`, timeout, `due_at`, `waits_on`…), `card_dependencies`, `delete_card`, `archive_card`, `restore_card`, `archive_column`, `list_archived_cards`, `duplicate_card`, `consolidate_cards`, `add_subtasks`, `list_subtasks`, `release_subtask`, `order_subtasks`, `run_subtasks` (with `at_once`), `stop_subtasks`, `add_subtasks_for_targets`, `subtasks_as_playbook`, `activity_from_playbook` (and `create_card`'s `parent_id`; see [Cards with subtasks](Cards#cards-with-subtasks)), `card_history`, `list_attachments`, `list_project_files`, `delete_attachment`, `edit_comment`, `move_comment`, `delete_comment` |
| Jobs and results | `list_recent_jobs`, `list_job_files`, `job_changes`, `run_changes`, `reparse_job`, `draft_parser`, `dismiss_parser_draft`, `explain_failure` |
| Projects and boards | `get_project`, `create_project`, `update_project`, `delete_project`, `project_activity`, `list_activity`, `list_project_members`, `set_project_members`, `add_column`, `update_column`, `delete_column`, `list_clients`, `create_client`, `update_client`, `delete_client`, `dashboard_summary`, `dashboard_feed` |
| Timeline posts | `list_posts` (optionally one `tag`), `list_post_tags`, `post_to_timeline`, `edit_post`, `move_post`, `delete_post` |
| Notes | `list_notes`, `create_note`, `update_note`, `delete_note`, `note_history`, `restore_note`, `reorder_notes` |
| Assets | `list_asset_types`, `get_asset`, `add_asset`, `update_asset`, `delete_asset`, `import_assets`, `collect_assets`, `confirm_asset`, `dismiss_asset`, `decide_suggested_assets`, `sort_suggested_assets`, `merge_asset`, `list_link_kinds`, `list_asset_links`, `link_assets`, `update_asset_link`, `unlink_assets`, `add_to_scope`, `get_scope`, `check_scope`, `set_scope`, `bulk_assets`, `list_asset_triggers`, `create_asset_trigger`, `update_asset_trigger`, `delete_asset_trigger`, `list_trigger_fires`, `approve_trigger_fire`, `skip_trigger_fire` |
| Library | `create_command`, `update_command`, `delete_command`, `render_command`, `command_usage`, `list_tools`, `get_tool`, `create_tool`, `update_tool`, `delete_tool`, `check_tool`, `prepare_tool`, `get_playbook`, `create_playbook`, `update_playbook`, `delete_playbook`, `check_playbook`, `playbook_to_yaml`, `get_parser`, `update_parser`, `delete_parser`, `test_parser`, `parser_reference` |
| Plugins | `list_plugin_actions`, `run_plugin_action` (a file as base64), `get_plugin_run`, `list_plugin_runs`, `list_plugins`, `browse_plugin_directory`, `get_directory_plugin`, `get_plugin_publisher`, `check_plugin_updates` (admins) ([Plugins](Plugins)), and the tools plugins add, named `<plugin id>__<tool>` ([Tools for AI assistants](Plugins#tools-for-ai-assistants)) |
| MCP servers | `list_mcp_servers`, `get_mcp_server`, `draft_mcp_action` (a kind: mcp definition from one of a server's tools); `add_mcp_server`, `update_mcp_server`, `check_mcp_server`, `remove_mcp_server` (admins) ([MCP Actions](MCP-Actions)) |
| Themes | `list_themes`, `check_theme`, `create_theme`, `update_theme`, `delete_theme` (changing one needs an admin) |
| Playbook runs | `list_runs`, `cancel_run`, `ai_suggest_step`, `ai_apply_step` |
| Variables | `list_variable_kinds`, `create_variable_kind`, `update_variable_kind`, `delete_variable_kind`, `list_variable_sets`, `get_variable_set`, `create_variable_set`, `update_variable_set`, `delete_variable_set`, `upload_variable_file`, `delete_variable_file` |
| Tags | `card_tags`, `agent_tags`, `library_tags` (in use, most used first), `rename_card_tags`, `rename_agent_tags` (rename, or merge several into one) |
| AI, people, notifications | `get_job_summary`, `summarize_job`, `get_card_summary`, `summarize_card`, `get_run_summary`, `summarize_run`, `ai_status`, `ai_generate`, `ai_regex`, `list_everyone`, `get_person`, `list_notifications`, `mark_notification_read`, `mark_all_notifications_read`, `get_settings` |

Left out on purpose:
- **Revealing a secret** (variable sets, credential assets).
- **User accounts.**
- **AI providers and alert channels**, which hold API keys and webhook secrets.
- **Import and export, and zips of files.** `read_file` opens files one at a time.
- **Installing, configuring or removing plugins**: an admin approves what a plugin may do, in Settings → Plugins.

An admin token with every scope sees about 150 tools, around 60 KB of definitions. A token with narrower scopes sees only the tools it can use, which keeps an assistant's context smaller.

Tool results longer than 100,000 characters are cut: job output keeps its end (where errors are), JSON its start.

## Resources

Clients that support resources can attach these as context. `resources/list` lists every visible project's board; the others are reached through their templates. There are no subscriptions.

| URI | Name | Content | Scope |
| --- | --- | --- | --- |
| `castor://projects/{project_id}/board` | Board | A project's columns and cards (JSON) | `projects:read` |
| `castor://cards/{task_id}` | Card | One card with its latest job (JSON) | `projects:read` |
| `castor://jobs/{job_id}/output` | Job output | A job's output as plain text (untrusted) | `jobs:read` |
| `castor://runs/{run_id}` | Playbook run | A run with each step's status (JSON) | `projects:read` |
| `castor://attachments/{attachment_id}` | File | A file on a card or in the project: text files as text, anything else (pictures too) as a blob, untrusted | `projects:read` |

## Connecting a client

First make an API token (account menu → **API tokens** → **New token**) with the scopes you want the assistant to have. The **Connect an AI assistant** card on that page has these snippets with your server's address filled in; replace `<your token>`.

**Claude Code** (in a terminal):

```bash
claude mcp add --transport http castor https://castor.example.internal/api/mcp \
  --header "Authorization: Bearer <your token>"
```

**Claude Desktop** speaks stdio, so it goes through the `castor-mcp` bridge (below). In `claude_desktop_config.json`, after `pip install ./agent` from the Castor repository (use the full path to `castor-mcp` if Claude can't find it):

```json
{
  "mcpServers": {
    "castor": {
      "command": "castor-mcp",
      "args": ["--server", "https://castor.example.internal"],
      "env": { "CASTOR_TOKEN": "<your token>" }
    }
  }
}
```

**VS Code**, in `.vscode/mcp.json` (it asks for the token once):

```json
{
  "inputs": [
    { "type": "promptString", "id": "castor-token", "description": "Castor API token", "password": true }
  ],
  "servers": {
    "castor": {
      "type": "http",
      "url": "https://castor.example.internal/api/mcp",
      "headers": { "Authorization": "Bearer ${input:castor-token}" }
    }
  }
}
```

**Gemini CLI**, in `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "castor": {
      "httpUrl": "https://castor.example.internal/api/mcp",
      "headers": { "Authorization": "Bearer <your token>" }
    }
  }
}
```

Any other client that speaks Streamable HTTP with a bearer header works the same way.

## The castor-mcp stdio bridge

`castor-mcp` ships with the agent package (`agent/castor_agent/mcp_stdio.py`, standard library only). It reads JSON-RPC messages from stdin, one per line, forwards each to `<server>/api/mcp`, and writes the replies to stdout.

```bash
CASTOR_TOKEN=castor_pat_... castor-mcp --server https://castor.example.internal
```

| Setting | Meaning |
| --- | --- |
| `--server` | Castor's address. Default: `$CASTOR_URL`. |
| `CASTOR_TOKEN` | The API token. Only read from the environment, never an argument, so it stays out of the process list. |

If Castor can't be reached or answers with an error, the bridge replies with a JSON-RPC error saying why (and logs it to stderr), so the client doesn't hang. It handles one message at a time.

## Activity marked "via MCP"

Changes made through MCP are recorded as yours, with `via: "mcp"` in the activity payload. The activity feed, the project dashboard and a card's History tab show them as "via MCP", and so does a comment the assistant wrote, on the card itself. Library changes (commands, playbooks, tools, parsers, variable kinds), card edits and comment edits all show in the feed. Clients can't fake or hide this: the mark comes from a key the server makes at startup.

## Safety

- **Job output is untrusted data.** It's whatever a target or tool printed, and could contain text written to manipulate an assistant. Tool results and resources that carry job output, parsed results, assets or parser samples start with a note telling the model to treat what follows as data, not instructions. The server's instructions to clients say the same.
- Give the assistant a token with only the scopes it needs, limited to the projects it should see, with an expiry. Note that `projects:write` alone is enough to run a command card, by moving it into the active column. For an assistant that must not run anything, give it read scopes only (the **Read only** preset).
- The agent tools are for admins (`admin`, `agents:*`). Tools that remove, revoke or rotate something, or trust a changed host key, are marked destructive, so clients that ask before such actions do. A token made with `create_agent_token` or `rotate_agent_token` is in the tool result, so the assistant (and its client's logs) sees it. `accept_ssh_host_key` tells the assistant to accept a key only after the person has confirmed why it changed.
- Revoke the token to cut the assistant off at once.

## See also

- [API and Tokens](API-and-Tokens)
- [Security](Security)
- [Parsers](Parsers)
- [Playbooks](Playbooks)
