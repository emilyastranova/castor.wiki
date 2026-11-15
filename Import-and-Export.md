Castor can pack projects, library items and variable sets into one `.castor.zip` archive and bring such an archive into another instance (or the same one). Use it to move work between instances, share commands and playbooks with another team, or keep an offline copy of a finished engagement.

## What an archive holds

An archive is a zip file named `<label>….castor.zip`. Inside (`transfer.py`):

| Path | Contents |
| --- | --- |
| `manifest.json` | Format version, Castor version, who exported it and when, what it contains, and how secrets were handled |
| `library/{parsers,commands,tools,playbooks,themes}/<id>.yaml` | Library items and custom [themes](Themes), as their YAML |
| `library/variable_kinds.json` | Variable kinds |
| `library/mcp_servers.json` | [MCP servers](MCP-Actions) (also brought along by the MCP actions exported), without secrets: their variable set comes from the file or matches one of the same name. Only admins import them; one that exists here can be skipped or replaced, not copied (definitions name its id) |
| `variable_sets.json` | Variable sets (secrets only with a passphrase, see below) |
| `projects/<id>.json` | Every row of each project |
| `files/<attachment id>` | Attachment files (uploads, screenshots, artifacts) |
| `users.json` | The people the archive mentions: username and display name (never password hashes or tokens) |
| `clients.json`, `set_names.json` | The projects' clients; names of variable sets cards use but the archive doesn't carry |

Built-in library items are never exported: every Castor has them.

### What travels with a project

A project's rows go in this order (`PROJECT_TABLES`): columns, playbook runs, cards, jobs, job outputs, job logs, comments, attachments, notes, variable sets (the one-off sets of its cards and runs), assets, asset observations, asset links, asset triggers, asset trigger fires, and activity. The project's members come along too, matched by username.

Cards, comments, files, notes, playbook runs and assets always come along. Two parts are optional when you export:

- **Job history (runs, logs and parsed results; can be large)**
- **Activity timeline**

### Ids are remapped

Every id in an archive is the source instance's. Importing gives every row a new id and rewrites every reference to it, including ids inside JSON and text (a run's step-to-card map, image links in card descriptions and comments, activity payloads). So the same archive can be imported twice, side by side, without clashing.

People are matched by **username**. Variable sets a card uses but the archive doesn't carry are matched by name.

### Secrets

Vault-encrypted values (secret fields of variable sets, their files, and credential secrets on assets) only leave when you turn on **Include secrets** and give a **Passphrase** (at least 8 characters, entered twice). They're then re-encrypted with a key derived from that passphrase. The instance's vault key never goes into an archive, and secrets are never written in plain text.

Without a passphrase, "passwords, hashes, keys and credential secrets are left out; they come in empty." On import, the passphrase unlocks them and they're stored in the receiving instance's vault. A wrong passphrase is refused; without one they come in empty.

## Exporting

| What | Where | Who |
| --- | --- | --- |
| One project | The project board's menu → **Export project…** | Anyone who can see the project; including secrets needs an operator |
| Your library items | **Export** (download icon) on the Library, Parsers, Playbooks and Variables pages, and Settings → Themes | Anyone; secrets need an operator |
| Everything | **Settings → Import and export → Export everything…** | Admins |

Library-page exports take your own items on that page (commands, tools and the parsers they use on the Library page; parsers; playbooks; variable sets; variable kinds) as one `.castor.zip`. To share a single command, tool or playbook, open it and export it alone as YAML.

"Export everything" takes every user-made library item, every variable set, every project and client, and every user (with their role, whether they're disabled, and their profile picture).

The API is `POST /api/export` with `{"projects": [...], "commands": [...], "tools": [...], "parsers": [...], "playbooks": [...], "variable_kinds": [...], "variable_sets": [...], "everything": false, "jobs": false, "activity": false, "passphrase": null, "label": "..."}` (token scope `transfer`). Every export is recorded in the activity log.

## Importing

| What | Where |
| --- | --- |
| A project | **Projects** page → **Import project…** |
| Library items | **Import** (upload icon) on the Library, Parsers, Playbooks and Variables pages, and Settings → Themes (themes: admins only) |
| Any archive | **Settings → Import and export → Import…** |

You can import a `.castor.zip`, or a single command, tool or playbook as a `.yaml` file. Importing needs the operator role.

Choosing a file shows a preview first: nothing changes until you press **Import**. Items are grouped by kind (variable kinds, parsers, commands, tools, playbooks, variable sets, projects), each with what's already here and a **Do** choice:

| State | Choices | Default |
| --- | --- | --- |
| New here | **Import**, **Skip** | Import |
| You already have one with that id (or name) | **Skip**, **Replace yours**, **Keep both** | Skip |
| A built-in has that id | **Skip**, **Keep both** | Skip |
| Identical to what's here | **Nothing to do** | |
| A project whose codename exists | **Keep both**, **Skip** | Keep both |

**Keep both** imports the item under a free id: the preview shows what it "Comes in as" (for example `nmap-ping-sweep-2`, or a project codename with `-copy`). For library items, **Keep both** rewrites the YAML's top-level `id`.

The preview also warns about what won't work: a command whose tool isn't here, a command needing a variable kind that isn't here, a variable set whose kind is missing (it's skipped), YAML that doesn't parse (skipped), and an archive exported without secrets.

**People.** The preview lists the people the archive names, and which of them exist here (by username). An admin can tick **Create them (an admin sets their passwords in Settings → Users)**: they're created with their role and no usable password. Otherwise, references to people who don't exist here are dropped (a card's creator left empty, for example).

The whole import runs in one transaction: if anything fails, nothing is kept. Archives from a newer format than the server understands are refused. Uploads can be up to 2 GiB (8 GiB unpacked).

The API is `POST /api/import/preview` (multipart `file`, or a `token` from an earlier preview plus a `passphrase`), which returns the plan, then `POST /api/import` with the choices.

## Settings → Import and export

The admin page (**Settings → Import and export**) has **Export everything…**, **Import…**, and a **History** of past imports and exports from the activity log (`GET /api/transfer/history`). It's for moving a whole instance, or keeping a full copy of one.

## Duplicating a card

To copy one card within its project, open it and choose **Duplicate…** from the card menu. The copy lands at the top of the project's To Do column, titled `<title> (copy)`, with new ids. It always gets the card's blueprint (title, description, command, arguments, fields, tags...), and you choose:

- **Keep the assignees**
- **Comments**
- **Files and screenshots**
- **Output**: finished runs with logs, results and artifacts

Links to copied files in the description and comments follow the copies. One-off variable sets are cloned. Nothing runs. Playbook run cards and step cards can't be duplicated. The API is `POST /api/tasks/{id}/duplicate`.

## See also

- [Projects and Boards](Projects-and-Boards)
- [Commands](Commands), [Tools](Tools), [Parsers](Parsers), [Playbooks](Playbooks)
- [Variables and the Vault](Variables-and-the-Vault)
- [Cards](Cards)
