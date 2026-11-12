Plugins extend what Castor can do: bring another tool's results into a project, enrich what Castor found, add actions to projects, cards and assets. Anyone can write one; admins install them. Every plugin runs **sandboxed**: in its own process with no access to the server's files, network or programs, acting in Castor only as its own account, with the permissions an admin approved, in the projects the admin chose.

This is phase A of the [plugin plan](https://github.com/emilyastranova/castor/blob/main/docs/PLUGINS.md): actions (which can take a file), settings, storage and logs. Events, network access, panels in the UI, unrestricted plugins and a public directory come later.

## Installing a plugin

**Settings → Plugins → Install plugin** (admins only). Drop the plugin's `.zip` (or give an https link to it) and press **Check it**. Nothing of it runs yet; you see:

- what it is: name, version, publisher, licence, homepage, size;
- **Sandboxed**, and what that means;
- **It can**: each Castor permission it asks for, in words ("Change assets: add, import and edit assets…");
- **It adds**: its actions, and where they show (the Assets page, cards, assets);
- anything this Castor can't run yet (a plugin asking for network access, say), in which case it can't be installed;
- for an update, what it now asks for that you hadn't approved before, marked **New**.

Choose its projects (every project, or some), fill in its settings, tick **I've read what it can do and allow it**, and **Install**. It starts straight away.

Castor's own plugin, **Nessus import**, is in the repository's [`plugins/nessus-import`](https://github.com/emilyastranova/castor/tree/main/plugins/nessus-import). Pack it with:

```bash
python3 plugins/pack.py plugins/nessus-import
```

and install `plugins/dist/nessus-import-1.0.0.zip`.

## Managing plugins

Each plugin on **Settings → Plugins** shows its version, status (**Running**, **Stopped**, **Crashed** or **Won't start**, with why), the projects it's in, what it can do and what it adds.

- **On/off**: a plugin that's off doesn't run and its actions aren't offered.
- **Settings, runs and log**: change its settings (secret ones are stored in the vault and never shown again; typing replaces one) and projects (saving restarts it); see who ran its actions and how they went; read its log (what it logged, and anything it printed).
- **Start again**: after a crash. A plugin that crashes three times in a minute isn't started by itself again until an admin does this.
- **Remove**: stops it and removes its files, settings, storage, runs and log. What it recorded in projects (assets, relationships) stays, still saying it came from the plugin.
- **Updating**: install the newer `.zip`; Castor recognises the plugin by its id, keeps its settings and projects, and asks you to approve anything new it wants.

Installs, updates, changes and removals are in **Settings → Activity log**.

## Using a plugin's actions

A plugin's actions appear where it says, in the projects it's enabled in, for people who can change the project:

- on a project's **Assets** page, next to Import and Add;
- in a card's **⋮** menu;
- in an asset's dialog.

An action that takes a file asks for one. It then runs in the background: a bar on the Assets page shows how far along it is, and when it's done a message says what it did ("Imported 42 hosts, 59 services and 119 findings (8 critical, 5 high…)"). The project's timeline records each run (filter **Plugins** on Home), on the card it ran on, if any.

Through the [MCP server](MCP-Server): `list_plugin_actions`, `run_plugin_action` (with a file as base64), `get_plugin_run`, `list_plugin_runs`. Through the API: `POST /api/plugins/{id}/actions/{action}` (a form with the file) or `POST /api/plugin-actions/run` (JSON).

## What "sandboxed" means

Castor runs each plugin with [Deno](https://deno.com) and none of Deno's permissions:

| | A sandboxed plugin |
| --- | --- |
| This server's files | Can't read or write any (it gets an action's file only through Castor, in chunks) |
| Network | None (declared hosts come in a later version) |
| Programs, environment, native code | None |
| Imports | Only files in its own folder and Castor's SDK; Castor checks the plugin's imports before each start and refuses one that reaches outside. No remote or npm imports: a plugin ships what it needs |
| Castor | Only through its own account: a fresh token each start, with exactly the approved permissions, seeing only its projects. It can never call sign-in, tokens, plugins or MCP endpoints, administer Castor, or act as the person who ran it |
| Memory | 512 MB |

Its account is named after it (`plugin-<id>`); it doesn't appear among people, can't sign in, and what it records says it came from the plugin.

## Writing a plugin

A plugin is a folder with `castor-plugin.yaml` and its TypeScript (or JavaScript), zipped. Start from `plugins/nessus-import`.

```yaml
id: hello-assets              # lowercase letters, digits and dashes
name: Hello assets
version: 1.0.0                # semver
publisher: you
description: Adds a host, to show how.
license: MIT
main: main.ts
permissions: [projects:read, assets:write]   # Castor API scopes (not admin)
actions:
  - id: add-host
    label: Add a demo host
    icon: add_circle          # a Material Symbols name
    on: [project, card]       # where it's offered: project, card, asset
    # file: { accept: [".txt"], max_mb: 10 }
settings:
  - { name: address, label: Address, type: text, default: 10.0.0.1 }
  # types: text, number, bool, select (with options), secret (stored in the vault)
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
| `ctx.assets.bulk(projectId, {assets, links, task_id})` | Many assets and [relationships](Assets#relationships) at once, merged like a tool's results; `ref` names an asset so links can point at it. Returns what was created, updated and skipped |
| `ctx.storage.get/set/delete/list(…, {project})` | Its own key-value storage, instance-wide or per project (values up to 1 MB) |
| `ctx.settings` | The settings an admin set, secret ones included |
| `ctx.log`, `console.log` | Its log, on Settings → Plugins |
| `ctx.actions.on(id, handler)` | What an action does. The handler gets `run`: `user`, `project`, `task`, `asset`, `file` (`name`, `size`, `text()`, `bytes()`, `stream()`), `progress({done, total, text})`, `log`; what it returns is shown to the person who ran it |

To work on it with plain Deno, give the folder a `deno.json` that maps `@castor/plugin` to Castor's SDK (`server/castor_server/plugin_sdk/mod.ts`), as `plugins/nessus-import/deno.json` does; Castor ignores that file. Then `deno check main.ts`, write tests with `deno test`, and pack it with `python3 plugins/pack.py <folder>` (tests, `samples/` and `deno.json` are left out).

A manifest Castor doesn't understand is refused with the reason; so is a plugin asking for something this version can't do yet (`network`, `events`, `hooks`, `ui`, `contents`, `runtime: unrestricted`).

## See also

- [The plugin plan](https://github.com/emilyastranova/castor/blob/main/docs/PLUGINS.md): what's coming, and why it's built this way
- [Assets](Assets) and its relationships, which most plugins write to
- [API and Tokens](API-and-Tokens): the scopes a plugin asks for
