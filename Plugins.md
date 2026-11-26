Plugins extend what Castor can do: bring another tool's results into a project, enrich what Castor found, add actions to projects, cards and assets. Anyone can write one; admins install them. Every plugin runs **sandboxed**: in its own process with no access to the server's files, network or programs, acting in Castor only as its own account, with the permissions an admin approved, in the projects the admin chose.

This covers phases A to E of the [plugin plan](https://github.com/emilyastranova/castor/blob/main/docs/PLUGINS.md): actions (which can take a file), settings, storage, logs, events (being told when something happens), network access to the hosts a plugin names, panels (a plugin's own pages in Castor), unrestricted plugins for the few that need the whole server, new kinds of asset and relationship, the plugin directory with update checks, and packs (plugins that add commands, tools, parsers, playbooks or themes to the library).

## Browsing the directory

**Settings → Plugins → Browse** (admins only) lists the plugins in the [plugin directory](https://github.com/emilyastranova/castor-plugins): search them, filter by tag, and open one for its page: who publishes it, its newest release and release notes, what it asks for and its README. A publisher's name leads to everything they publish.

Nobody reviews what's in the directory. It records who publishes each plugin (a publisher names the GitHub accounts its plugins live on) and where its releases are. **Install** (or **Update to …**) downloads the newest GitHub release, checks it against the SHA-256 published with it, and refuses it if its id, publisher or version isn't what the directory says. Then you get the same review as any other install, below.

The directory is read from `CASTOR_PLUGIN_DIRECTORY_URL`; setting it empty turns browsing and update checks off (a server with no internet access, say). See [Configuration](Configuration#plugins). To list your own plugin, see the directory's [CONTRIBUTING](https://github.com/emilyastranova/castor-plugins/blob/main/CONTRIBUTING.md).

## Your own plugin repositories

**Settings → Plugins → Repositories** (admins only) adds Git repositories of your own, public or private: your team's plugins on GitHub, GitLab, Gitea, Bitbucket, Azure DevOps or a server of your own. Castor's server fetches them with the real `git` client, so any address git takes works:

- `https://git.example.com/team/castor-plugins.git` (and `http://`)
- `ssh://git@git.example.com:2222/team/castor-plugins.git` or `git@git.example.com:team/castor-plugins.git`
- `git://…`, `file:///srv/castor-plugins.git` or a plain path on the server

Each folder in the repository with a `castor-plugin.yaml` is a plugin (the layout of [castor-plugins](https://github.com/emilyastranova/castor-plugins), whose `plugins/<id>/` folders work as they are). They show under **Browse**, above the directory, with **Install** or **Update to …**. Installing packs the folder as castor-plugins' `scripts/pack.py` does (without tests, `samples/`, `dist/`, `node_modules/` or `deno.json`) and shows the usual review below. Nothing in a repository is vetted, yours included.

**Branch or tag**: plugins come from the default branch unless you name one. **Fetch** (or saving) gets the newest; the daily update check fetches each repository a plugin was installed from, and a newer `version:` there shows as an update, as with the directory.

**Signing in** to a private repository:

- **Username and token** for https:// addresses. Use a token that can only read the repository. GitLab's username is `oauth2`, Bitbucket's `x-token-auth`, and GitHub takes any. Don't put the token in the URL: Castor refuses that, because the URL is shown to every admin.
- **SSH key** for ssh:// and `git@host:` addresses. Paste a private key (and its passphrase, if it has one), or let Castor **make a key** and add its public half to the repository as a read-only **deploy key**. The dialog stays open with **Fetch again** until the key is in place.

Tokens, keys and passphrases are encrypted in the vault and never shown again. They reach git only for the fetch: through its environment or a temporary file only Castor can read, never on a command line or in a URL. An SSH server's host key is trusted the first time (shown on the repository's Edit dialog); if it changes, fetches fail until you choose **Forget them**. Removing a repository leaves the plugins installed from it.

Git runs without any user's git config, credential helpers or SSH agent, and only with the transports in `CASTOR_PLUGIN_GIT_PROTOCOLS` ([Configuration](Configuration#plugins)). The server's own `/etc/gitconfig` and proxy settings still apply, so a proxy or an internal certificate authority set there is used.

## Installing a plugin

**Settings → Plugins → Install from a file** (admins only). Drop the plugin's `.zip` (or give an https link to it) and press **Check it**. Installing from the directory skips this step. Nothing of it runs yet; you see:

- what it is: name, version, publisher, licence, homepage, size;
- **Sandboxed**, and what that means;
- **It can**: each Castor permission it asks for, in words ("Change assets: add, import and edit assets…");
- **It connects to**: the hosts it may reach (and nowhere else), with a reminder that it can send there whatever it can read in Castor;
- **It's told when**: the events it gets ("a new asset is found");
- **It adds**: its actions, and where they show (the Assets page, cards, assets);
- **It adds to the library**: a pack's commands, tools, parsers, playbooks, themes and variable kinds;
- anything that stops it installing here: something this Castor can't do yet, a newer Castor than this one (the manifest's `castor:`), or a library item someone already has under the same id;
- for an update, what it now asks for that you hadn't approved before, marked **New**.

Choose its projects (every project, or some), fill in its settings (a pack has neither: it has no code), tick **I've read what it can do and allow it**, and **Install**. It starts straight away.

Castor's own plugins are in the directory, and their source is in the [castor-plugins](https://github.com/emilyastranova/castor-plugins) repository's `plugins/` folder:

- **Nessus import**: a `.nessus` scan becomes hosts, services and vulnerabilities, each linked to what it affects. No network.
- **Shodan enrichment**: when a public host in scope is found, it looks it up on Shodan (its only network: `api.shodan.io`) and records open ports, web servers, names and known CVEs; also **Look up on Shodan** on a host and **Look up every host on Shodan** on the Assets page. It needs your Shodan API key (a secret setting).
- **BloodHound bridge**: **Import SharpHound data** (a SharpHound CE `.zip` or `.json`) on the Assets page records users, computers and domains, with sessions, admin rights, domain membership and trusts as relationships; an **Attack paths** tab on the Assets page shows everyone with a way to Domain Admins and their shortest path, and users and hosts get a **Path to Domain Admins** panel. No network.
- **DOCX report**: **Write DOCX report** on a project or a card writes its findings (by severity, with what each affects), hosts and pinned notes as a Word document, attached to the card (or a new "Report" card). No network.
- **Source Code Review**: adds **repositories**, **source files** and **symbols** (functions, classes, routes…) as kinds of asset, with *imports*, *defines*, *calls*, *passes data to*, *tests*, *serves* and *deployed to* as relationships, and lets a finding *affect* a file or symbol. **Import source code** (a `.zip`, `.tar.gz` or `.tar` of a repository) lists its files, works out what imports what in a dozen languages and marks entry points, routes, sign-in code, SQL, tests and configuration; the **Code map** tab on the Assets page shows each repository as a folder tree with every file's relationships and review state, and adds files, symbols and relationships by hand. No network.
- **Mail DNS checks** (a pack, no code): adds a `dig` tool, a parser for TXT records, commands that read a domain's MX, SPF and DMARC records, and a **Mail DNS review** playbook that runs all three.
- **Watch folder** (*unrestricted*): files dropped in a folder on the Castor server (`/data/inbox/<project code name>/`) become cards with the file attached, and a plugin that imports that kind of file (Nessus, SharpHound) runs on them.

To build one yourself, in a castor-plugins checkout:

```bash
python3 scripts/pack.py plugins/nessus-import
```

and install `dist/nessus-import-1.0.0.zip` from the file.

## Managing plugins

Each plugin on **Settings → Plugins** shows its version, status (**Running**, **Stopped**, **Crashed** or **Won't start**, with why; a pack is **Library only**), the projects it's in, what it can do and what it adds.

- **On/off**: a plugin that's off doesn't run and its actions aren't offered.
- **Settings, runs and log**: change its settings (secret ones are stored in the vault and never shown again; typing replaces one) and projects (saving restarts it); see who ran its actions and how they went; read its log (what it logged, and anything it printed).
- **Start again**: after a crash. A plugin that crashes three times in a minute isn't started by itself again until an admin does this.
- **Remove**: stops it and removes its files, settings, storage, runs and log. What it recorded in projects (assets, relationships) stays, still saying it came from the plugin.
- **Updating**: Castor checks the directory (and your [repositories](#your-own-plugin-repositories)) for newer releases once a day (the **Daily** switch, or **Check now**, on Settings → Plugins). A plugin with one shows a banner, and admins get a notification; **Review the update** shows what changed and what it now asks for. Nothing updates by itself. You can also install a newer `.zip` from a file: Castor recognises the plugin by its id, keeps its settings and projects, and asks you to approve anything new it wants.

Installs, updates, changes and removals are in **Settings → Activity log**.

### Settings each person sets

Some settings are better each person's own: an API key for an outside service, say, so lookups are on each person's account. For each setting the plugin allows it for, tick **Each person's own** (at install or in its settings); the shared value goes, and the plugin's card says how many people have set theirs. Some plugins mark a setting as always each person's, or as always one value for everyone.

People set theirs in **Your plugin settings** (the account menu): the plugins they use that ask for something of theirs, with **Needs yours** or **Set**. Secret values go in the vault and are never shown again. Running an action that needs a value someone hasn't set tells them so, with **Set it**.

A person's own values are used for what they do: the actions they run, and events they cause: a host they add, results of a card's run they started, a playbook run they started. Changes nobody made by hand (or that a plugin made) have no person, so a plugin whose key is each person's can't act on those. Neither API tokens nor plugins can read anyone's values.

## Using a plugin's actions

A plugin's actions appear where it says, in the projects it's enabled in, for people who can change the project:

- on a project's **Assets** page, next to Import and Add;
- in a card's **⋮** menu;
- in an asset's dialog.

An action that takes a file asks for one. It then runs in the background: a bar on the Assets page shows how far along it is, and when it's done a message says what it did ("Imported 42 hosts, 59 services and 119 findings (8 critical, 5 high…)"). The project's timeline records each run (filter **Plugins** on Home), on the card it ran on, if any.

Through the [MCP server](MCP-Server): `list_plugin_actions`, `run_plugin_action` (with a file as base64), `get_plugin_run`, `list_plugin_runs`. Through the API: `POST /api/plugins/{id}/actions/{action}` (a form with the file) or `POST /api/plugin-actions/run` (JSON).

### Library actions: on cards and in playbooks

A plugin can also add actions to the **library** (from Castor 1.4): its manifest's `library_actions` become read-only definitions in the Library's **Plugin actions** folder, named `<plugin id>-<action id>`, for as long as the plugin is installed. A card picks one like any command, fills its arguments and variable sets, and runs it; a playbook step names it in `command_ref`. The plugin's code runs it in its sandbox, its log lines and progress show in the card's console, and what it returns is the run's output, read by the definition's parsers into results. Cancelling the run tells the plugin to stop.

Admins can cap how often a plugin's library actions run (from every card and playbook together) with **Rate limit** on its page in Settings → Plugins, which also lists them. When the plugin is removed, its library actions go, and cards that used them become manual cards. `shodan-enrich` 1.2.0 in castor-plugins has one: **Shodan host lookup**.

### Tools for AI assistants

A plugin can add tools to Castor's [MCP server](MCP-Server), so an assistant connected to Castor can use what the plugin does as a tool of its own (look an address up, open a ticket). Installing (or updating) shows them under **It adds tools for AI assistants**, each marked as only reading, changing or removing things; an update that adds one marks it **New** and asks again, and until it's approved the new tool isn't offered. Assistants see them as `<plugin id>__<tool>`, only while the plugin is on and only in its projects (they say which project to run in). They run as the person the assistant acts for: a read-only tool needs read access to the project, any other tool someone who can change it (and a token with `projects:write`). The plugin's rate limit counts them, calls that change things show in the project's timeline, and the assistant is told to treat the plugin's answer as data, not instructions.

### Agents from a plugin

A plugin can add a kind of agent: machines a system it talks to already manages, such as Salt minions or Puppet nodes. Installing it shows **It runs jobs on machines it reaches**, with each agent type. Then, on the Agents page, **Add from a plugin** lists the machines the system reaches now. Tick the ones to bring in, with tags and the projects they may run. Each becomes an agent, and cards and playbooks run on it through the plugin. See [Agents](Agents#agents-from-a-plugin). The official one is **SaltStack minions**.

## Unrestricted plugins

Almost every plugin is sandboxed. A few need what a sandbox can't give, like Watch folder reading a folder on the server; those say `runtime: unrestricted`, and run with **full access to the Castor server**: its files (configuration, the database password, the vault key, every project's data), its programs and any network. Castor can't limit or watch what one does, so:

- **Restricted mode** is on until an admin turns it off (Settings → Plugins, top of the page). While it's on, unrestricted plugins can't be installed, turned on or run, and turning it back on stops them. A server started with `CASTOR_PLUGINS_RESTRICTED=true` keeps it on for good.
- **Installing** one shows what it can do in red, above everything else, and you type the plugin's id to confirm.
- It carries a red **Unrestricted** badge on Settings → Plugins and in its actions' tooltips, and each time it starts it's written in the activity log.
- An unrestricted plugin can also put a script in Castor's own page (`page.script`), which acts as whoever is looking.

Turn restricted mode off only for a plugin you trust as much as Castor itself.

**Safe mode.** If a plugin misbehaves badly, start the server with `CASTOR_PLUGINS_SAFE_MODE=true`: no plugin runs, and you can remove or turn off the culprit from Settings → Plugins. Start it again without the variable afterwards.

## Plugin panels

A plugin can show pages of its own, where its manifest says:

- **a tab on the Assets page** (next to Relationships and Triggers), filling it;
- **a page in the navigation rail**, after Home, Board, Assets and Files (in a phone's **More**), filling the page; like those, it belongs to the current project, and shows only in projects the plugin is enabled in;
- **a tab on cards**, after History;
- **a panel in an asset's dialog**, for the asset types it names (the BloodHound bridge's Path to Domain Admins on users and hosts).

They show in the projects the plugin is enabled in, to everyone who can see the project. The install review lists them.

A panel is the plugin's own code, so Castor keeps it apart from yours:

- It runs in a **sandboxed frame** with an origin of its own: it can't read Castor's page, your cookies or your session, open windows or move the page.
- It has **no network at all**: it can't fetch anything, from Castor or anywhere else. It loads only the plugin's own files.
- Everything it does goes through Castor, **as the plugin** (its permissions, its projects), never as you. People who can only view the project can only read through it; anything that changes something needs someone who can change the project.
- Only Castor can frame it, and its address is signed, so only people Castor shows it to get it.

Panels follow your theme (light or dark, your colours, the theme you chose).

## What "sandboxed" means

Castor runs each plugin with [Deno](https://deno.com) and none of Deno's permissions:

| | A sandboxed plugin |
| --- | --- |
| This server's files | Can't read or write any (it gets an action's file only through Castor, in chunks) |
| Network | None, or only the exact hosts its manifest names (`network:`), which you approve at install; an update that adds one asks again. A plugin for a system whose address only you know (a Salt master) can instead reach the host you type into one of its settings: the review lists it as "the host you set in …" |
| Programs, environment, native code | None |
| Imports | Only files in its own folder and Castor's SDK; Castor checks the plugin's imports before each start and refuses one that reaches outside. No remote or npm imports: a plugin ships what it needs |
| Castor | Only through its own account: a fresh token each start, with exactly the approved permissions, seeing only its projects. It can never call sign-in, tokens, plugins or MCP endpoints, administer Castor, or act as the person who ran it |
| Memory | 512 MB |
| Calls to Castor | At most 1200 a minute |

Its account is named after it (`plugin-<id>`); it doesn't appear among people, can't sign in, and what it records says it came from the plugin.

## Packs: adding to the library

A plugin can bring library content: put YAML files in `library/<kind>/` (`commands`, `tools`, `parsers`, `playbooks`, `themes`, `variable_kinds`), in the same formats as the library's own, and list the kinds in the manifest's `contents:`. A plugin can be only that, with no code (no `main:` and no `main.ts`); actions and events need code.

What a pack adds shows in the library as **from <plugin>**, read-only like built-ins. An update replaces its items and retires the ones it no longer ships; removing the plugin retires them all. Cards keep their command lines either way, and a tool, parser or variable kind that something of yours still uses stays as your own. An item id someone already has stops the install. `plugins/mail-dns-checks` in castor-plugins is a worked example.

## Writing a plugin

A plugin is a folder with `castor-plugin.yaml` and its TypeScript (or JavaScript), zipped. Start from `plugins/nessus-import` in [castor-plugins](https://github.com/emilyastranova/castor-plugins).

```yaml
id: hello-assets              # lowercase letters, digits and dashes
name: Hello assets
version: 1.0.0                # semver
publisher: you
description: Adds a host, to show how.
license: MIT
main: main.ts                 # optional: main.ts is used if it's there; none for a pack
castor: ">=0.1"               # optional: the Castor versions it works with
icon: icon.svg                # optional: SVG, PNG or WebP, square, up to 256 KB
permissions: [projects:read, assets:write]   # Castor API scopes (not admin)
# network: [api.example.com]               # hosts it may reach; plain fetch() works for these only
# events: [asset.created]                   # what it's told about (see below)
# ui:                                       # its pages (see Panels below)
#   - { id: overview, slot: project.page, title: Overview, path: ui/overview.html, icon: dashboard }
actions:
  - id: add-host
    label: Add a demo host
    icon: add_circle          # a Material Symbols name
    on: [project, card]       # where it's offered: project, card, asset
    # file: { accept: [".txt"], max_mb: 10 }
settings:
  - { name: address, label: Address, type: text, default: 10.0.0.1 }
  # types: text, number, bool, select (with options), secret (stored in the vault)
  # per_user: allowed (the admin may make it each person's own; the default), required, or never
```

```ts
import { definePlugin } from "@castor/plugin";

definePlugin({
  activate(ctx) {
    ctx.actions.on("add-host", async (run) => {
      const r = await ctx.assets.bulk(run.project!.id, {
        assets: [{ ref: "h", type: "host", fields: { ip: String(ctx.settings.address) } }],
        task_id: run.task?.id,
      });
      return `Added ${r.created} host`;
    });
  },
});
```

What `ctx` offers:

| | |
| --- | --- |
| `ctx.api.get/post/patch/put/delete(path, …)` | Any of Castor's [REST endpoints](API-and-Tokens), as the plugin; throws `CastorError` (with `status`) on 4xx/5xx |
| `ctx.api.upload(path, {name, bytes, contentType}, fields?)` | An endpoint that takes a file, such as attaching one to a card: `` ctx.api.upload(`/api/tasks/${id}/attachments`, { name: "report.docx", bytes }) `` (up to 20 MB) |
| `ctx.assets.bulk(projectId, {assets, links, task_id})` | Many assets and [relationships](Assets#relationships) at once, merged like a tool's results; `ref` names an asset so links can point at it. Returns what was created, updated and skipped |
| `ctx.storage.get/set/delete/list(…, {project})` | Its own key-value storage, instance-wide or per project (values up to 1 MB) |
| `ctx.settings` | The shared settings an admin set, secret ones included. Settings each person sets for themselves are in `run.settings` and `event.settings` (the shared ones plus that person's) |
| `ctx.log`, `console.log` | Its log, on Settings → Plugins |
| `ctx.events.on(name, handler)` | What it does when something happens in a project it's enabled in. The handler gets `event`: `name`, `at`, `project`, `user` (who caused it, or null), `settings`, `data` |
| `ctx.ui.on(name, handler, {readOnly})` | Answers its panels' `Castor.call(name, args)`. The handler gets `call`: `name`, `args`, `panel`, `user` (with `can_write`), `project`, `task`, `asset`, `settings`; what it returns goes back to the panel. Viewers reach only handlers marked `readOnly: true` |
| `ctx.actions.on(id, handler)` | What an action (a button, or a library action) does. The handler gets `run`: `user`, `project`, `task`, `asset`, `file` (`name`, `size`, `text()`, `bytes()`, `stream()`), `settings`, `progress({done, total, text})`, `log`, and for library actions `args` (the card's values), `vars` (`{slot: {field: value}}`, the bound variable sets, secrets included: don't log them), `job` and `signal` (aborted when the run is cancelled). It returns text, or `{message, output}`: the message is shown, and a library action's `output` (text or anything JSON) is the run's output for its parsers |

To work on it with plain Deno, give the folder a `deno.json` that maps `@castor/plugin` to Castor's SDK (`server/castor_server/plugin_sdk/mod.ts`), as castor-plugins' `plugins/nessus-import/deno.json` does (from GitHub); Castor ignores that file. Then `deno check main.ts`, write tests with `deno test`, and pack it with castor-plugins' `python3 scripts/pack.py <folder>` (tests, `samples/` and `deno.json` are left out).

### Library actions

```yaml
library_actions:
  - id: crack                  # in the library as <plugin id>-crack
    name: Crack hashes
    description: Tries a word list against hashes
    args:                      # the command format's (Commands): typed, checked, with defaults
      - { name: hashes, type: list, required: true }
    vars:                      # variable sets the card binds
      - { name: creds, kind: credential, required: false }
    outputs:                   # parsers over what the handler returns as `output`
      - { name: cracked, parser: json-records, options: { records: cracked } }
    timeout_minutes: 30
    rate_limit: 10/minute      # a suggestion for cards; admins set the plugin's own
```

```ts
ctx.actions.on("crack", async (run) => {
  const hashes = run.args.hashes as string[];
  run.progress({ done: 0, total: hashes.length });
  const cracked = await crack(hashes, { signal: run.signal });
  return { message: `${cracked.length} cracked`, output: { cracked } };
});
```

When what the action did went wrong outside Castor (a job on another system that failed), return `{message, output, error}`: the card's job fails with `error`, and its `output` is still read by the parsers. A library action can also have `preview`, `retry_failed` and `confirm`, as a [command](Commands#a-dry-run-first-preview) does; the AWX plugin's job template action uses all three ways. Plugins that use these say `castor: ">=1.16.1"`.

Library actions and button actions share one set of ids, and `<plugin id>-<action id>` has to fit in 63 characters. A plugin with library actions should say `castor: ">=1.4"`; older Castors refuse the manifest.

### MCP tools

```yaml
mcp_tools:
  - name: shodan_host                     # assistants see it as <plugin id>__shodan_host
    description: What Shodan knows about an address.
    read_only: true                       # otherwise it needs someone who can change the project
    input_schema: { type: object, properties: { ip: { type: string } }, required: [ip] }
    timeout_seconds: 60
```

```ts
ctx.mcp.on("shodan_host", async (call) => {
  // call.args (check them), call.user, call.project, call.settings
  const ip = String(call.args.ip ?? "");
  if (!ip) throw new CastorError("ip: an address");
  return await lookUp(ip);                // text or JSON: the tool's answer
});
```

`project_id` is Castor's (it's added to the tool's inputs); a thrown `CastorError` is a failed call. Register handlers in `activate`.

### Agent types

```yaml
agent_types:
  - name: minion
    label: Salt minion
    description: Minions that answer the Salt master.
    icon: grain                 # a Material Symbols name
    containers: false           # true: its machines can run container jobs too
    max_concurrency: 2          # jobs at once per machine, to start with
    refresh_minutes: 10         # how often Castor asks for the machines (and their tags)
settings:
  - { name: api_url, label: Salt API URL, type: text, required: true, network: true }   # it may reach this host
```

```ts
ctx.agents.on("minion", {
  // The machines it reaches now. `id` must stay the same; tags go on the agent (and are refreshed).
  list: async () => [{ id: "web01", name: "web01", hostname: "web01.lab", os: "Ubuntu 24.04", tags: ["roles:web"] }],
  // One job on one machine (io.machine).
  async run(job, io) {
    // job.command, job.env and job.files (variables' values: give them to the machine without putting
    // them in a command line, and remove the files afterwards), job.timeoutS, job.tool, job.artifacts
    io.log("some output\n");                       // or io.log(text, "stderr")
    await io.artifact("scan.xml", bytes);           // files the job made (job.artifacts says which)
    if (io.signal.aborted) return { exitCode: null, error: "cancelled" };   // someone cancelled it
    return { exitCode: 0 };                         // or { exitCode: null, error: "why it couldn't run" }
  },
});
```

Castor connects each machine an admin brings in as an agent while the plugin runs and lists it, and takes them offline when the plugin stops. Jobs that were running then are lost, as when any agent disconnects. Output goes through Castor, which masks secrets. A job's tool comes whole (`job.tool`: its image, build recipe, host check and install), and how to provide it is up to the plugin: check and install it, or fail the job saying what's missing.

### Events

| Event | When | `event.data` |
| --- | --- | --- |
| `asset.created` | a confirmed asset is new to the project | `asset`: id, type, key, label, fields, in_scope, scope_groups, confidence |
| `asset.linked` | a new relationship between confirmed assets | `link`: id, kind, forward, from, to, fields |
| `job.finished` | a card's job finished | `job`: id, status, exit_code, command_ref; `task` |
| `run.finished` | a playbook run finished | `run`: id, playbook_id, status |
| `task.moved` | a card moved to another column | `task`, `from`, `to` |
| `comment.created` | someone commented on a card | `comment`: id, body, author; `task` |

They arrive after the change is saved, one at a time per plugin (a slow plugin holds up only itself), and are retried a few times if the handler throws, then dropped and logged. What the plugin does itself isn't told back to it, so it can't loop. Events while Castor restarts are lost: they're notifications, not a log.

```ts
ctx.events.on("asset.created", async (e) => {
  const { asset } = e.data as { asset: { type: string; fields: Record<string, unknown>; in_scope: boolean } };
  if (asset.type !== "host" || !asset.in_scope) return;
  const r = await fetch(`https://api.example.com/hosts/${asset.fields.ip}`);   // needs network: [api.example.com]
  // … ctx.assets.bulk(e.project.id, { assets, links })
});
```

### Hooks

Hooks are decisions Castor asks your code for while it works, each with a deadline (`timeout_seconds`, 15 by default, at most 60). They only run for projects the plugin is on, for the plugin's own library items.

```yaml
contents: [commands, parsers]
hooks:
  - kind: job.prepare        # commands: [ids]; default all of the plugin's commands
    timeout_seconds: 20
  - kind: assets.map         # parsers: [ids]; default all of the plugin's parsers
```

- **`job.prepare`**, `ctx.hooks.on("job.prepare", (call) => …)`: just before one of your commands is sent to a machine, with the command's checked arguments (`call.args`), its input files as its definition filled them (`call.inputs`), the card, project and machine. Return `{inputs: {name: content}, env: {NAME: value}}`: input files (the [command's](Commands#input-files-inputs), or new ones) and plain environment (capitals, not `CASTOR_…`; secrets come from the vault). If it throws, misses its deadline, or the plugin is off or not in the project, the job fails with the reason rather than running without what it should get.
- **`assets.map`**, `ctx.hooks.on("assets.map", (call) => …)`: after one of your parsers read a run, with what it read (`call.value`). Return `{assets, links}` as `ctx.assets.bulk` takes them; they're recorded as found by that run and parser. If it fails, the run's results stand and it's logged.

The [Ansible plugin](https://github.com/emilyastranova/castor-plugins/tree/main/plugins/ansible) uses both: an inventory from the project's assets, and the facts hosts report as the project's hosts.

### Asset types and relationship kinds

A plugin can add kinds of asset and of relationship, which then work like Castor's own: on the Assets page, in search, filters, the Relationships graph, triggers, command arguments and the MCP tools (`add_asset`, `link_assets`, `bulk_assets`).

```yaml
asset_types:
  - name: source_file              # lowercase, up to 16 characters, not one of Castor's (host, file…)
    label: Source file
    plural: Source files
    icon: code                     # a Material Symbols name
    fields:                        # text (the default), number, bool or list
      - { name: repo, label: Repository }
      - { name: path, label: Path }
      - { name: lines, label: Lines, type: number }
    identity: [repo, path]         # the same values are the same asset; all must be set
    label_template: "{repo}/{path}"
link_kinds:
  - name: imports                  # up to 24 characters
    forward: imports               # read from the first asset…
    reverse: imported by           # …and from the second
    pairs: [[source_file, source_file]]   # [from type, to type]; Castor's types or the plugin's
    details: [{ name: line, label: Line }]
  - name: affects                  # one of Castor's kinds, with only pairs: more types it connects
    pairs: [[vulnerability, source_file]]
```

Names are unique across plugins (installing one whose names another plugin already adds is refused). If the plugin is removed, its assets stay in their projects as a plain type until a plugin adds the type again. castor-plugins' `plugins/source-code-review/` is a worked example.

### Panels

A panel is an HTML page in the plugin (`path:`), with its CSS, scripts and pictures next to it. Slots: `project.page` (an Assets page tab), `nav.page` (a page in the navigation rail; `label:` is its word there, up to 14 characters, else its title, with its `icon:`), `card.tab`, `asset.panel` (with `asset_types: [host, user]` to limit it, and `height:` for its first height). Castor puts a small SDK, `Castor`, at the top of the page:

A panel's `icon:` is a Material Symbols name or a picture of its own in the plugin (`icon: ui/graph.svg`: SVG, PNG or WebP, up to 256 KB, checked like the plugin's icon). Castor draws it as a silhouette in the colour of the text around it, like the symbols, so it follows the theme and lights up with the rest of the rail: draw it in one colour on a transparent background, square, 24×24.

```js
const ctx = await Castor.ready();     // { plugin, panel, project, task, asset, user: { …, can_write } }
const hosts = await Castor.api.get(`/api/projects/${ctx.project.id}/assets`, { type: "host" });  // as the plugin
const paths = await Castor.call("paths", { sid });   // ctx.ui.on("paths", …) in main.ts
Castor.open({ asset: id });           // open an asset, or { card: id }
Castor.notify("Saved");
Castor.onTheme((theme) => redraw());  // the theme changed
```

The theme arrives as CSS variables: `--primary`, `--on-primary`, `--surface`, `--surface-container`, `--on-surface`, `--on-surface-variant`, `--outline-variant`, `--error-container` and Castor's other colour roles, `--font`, `--mono` and `--radius-small|medium|large`. The page's height follows its content (a tab or a rail page fills the space). `fetch` doesn't work in a panel; ask through `Castor.api` or a handler. castor-plugins' `plugins/bloodhound/ui/` is a worked example.

**Page scripts** (unrestricted plugins only): `ui: [{ id: badge, slot: page.script, title: Badge, path: ui/badge.js }]` loads `badge.js` into Castor's own page for people in the plugin's projects. It gets `window.castorPage` (`user`, `notify(text)`, `goto(path)`, `onNavigate(fn)`, `onEvent(fn)`) and can `fetch` Castor's API as the person looking.

**The icon** shows in the install review, on Settings → Plugins and Your plugin settings, and while its actions run, on a white tile so brand colours read in every theme. An SVG icon may only draw: one with scripts, event attributes (`onload=`), `foreignObject`, entities or links to anything but `#…` or a `data:image/…` is refused. If it's someone's logo, say where it came from and under what licence (the official plugins keep that in `ICON-CREDITS.md`).

A manifest Castor doesn't understand is refused with the reason; so is a plugin asking for something this version can't do yet (`hooks`).

## See also

- [castor-plugins](https://github.com/emilyastranova/castor-plugins): the directory and the official plugins' source
- [The plugin plan](https://github.com/emilyastranova/castor/blob/main/docs/PLUGINS.md): what's coming, and why it's built this way
- [Assets](Assets) and its relationships, which most plugins write to
- [API and Tokens](API-and-Tokens): the scopes a plugin asks for
