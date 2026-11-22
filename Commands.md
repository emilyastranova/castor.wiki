A library command is a reusable, typed command line: a template with named arguments, the tool it runs with, and the outputs Castor should collect and parse when it finishes. Cards and playbook steps pick a command and fill in its arguments, so nobody has to retype (or mistype) an nmap invocation. Write one whenever you run the same tool the same way more than once.

## How a command becomes a job

1. A command definition (YAML) lives in the library: shipped as a built-in from [`commands/`](https://github.com/emilyastranova/castor/tree/main/commands), or written by you on the **Library** page.
2. A card picks the command and fills in its arguments. The server checks every value against the argument's type, `regex` and `choices`, then renders the command line with every value shell-quoted and stores it on the card. A card linked to a library command can't have its raw command or image edited; use **Detach from library** in the card's menu first.
3. When the card moves into the project's active column, a job is queued. The dispatcher picks an agent that can run the command's [tool](Tools), sends it the command line and, separately, any [variable](Variables-and-the-Vault) values.
4. The agent runs it in the job's own directory (`{{ work }}`), collects the declared output files plus anything under `{{ work }}/artifacts/`, and uploads them.
5. The server runs each output's [parser](Parsers) and shows the typed results on the card (Output tab, **Results**). Results of certain types also become [assets](Assets).

### The work directory

Every job has its own work directory. Where it is depends on where the job runs:
- **In a container:** `/work`.
- **In an agent's shell** (`--allow-host`) **or on an [SSH host](Agents#ssh-hosts):** the job's own directory on that machine.

Write files there as `{{ work }}/name`, never as a literal `/work/...`, which only exists in containers. `{{ work }}` becomes `"${CASTOR_WORK}"` in the command line, and every runtime sets that variable, so the same command works everywhere. The first line of a job's output shows where it went (`/work/scan.xml` in a container). `work` can't be used as an argument name.

In a card's own shell command (not from the library), write `"$CASTOR_WORK"` directly.

## The YAML format

`command_spec.py` is the authority; this is every key it accepts.

```yaml
id: nmap-service-scan          # required
name: Nmap service scan        # required
schema_version: 1
description: Version-detect open TCP ports on the given hosts
tags: [network, service, nmap]
tool: nmap                     # a tool from the library...
# image: docker.io/instrumentisto/nmap   # ...or an image directly (not both)
container_flags:
  - --privileged
  - --network=bridge
tty: false
args:
  - name: targets
    type: list
    description: Hosts to scan
    required: true
    example: 192.168.0.10,192.168.0.11
  - name: ports
    type: string
    description: Port spec for -p
    default: "1-1000"
  - name: exclude
    type: list
    separator: ","
    regex: '^[0-9a-zA-Z./:_-]+$'
    flag: --exclude
command: nmap -sV -p {{ ports }} -oX {{ work }}/service-scan.xml {{ targets }} {{ exclude }}
outputs:
  - name: services
    type: list<service>
    parser: nmap.services
    source: "{{ work }}/service-scan.xml"
```

### Top-level keys

| Key | Required | Default | Meaning |
| --- | --- | --- | --- |
| `id` | yes | | Unique id: lowercase letters, digits and dashes, starting with a letter or digit, up to 63 characters. Can't be changed after saving. |
| `name` | yes | | Display name. |
| `schema_version` | no | `1` | Format version. |
| `description` | no | `""` | One line on what it does. Shown in the library and searched. |
| `tags` | no | `[]` | Free-form tags. The Library page filters by them. |
| `tool` | no | | A [tool](Tools) id from the library. The tool decides the image (or host install) per agent. |
| `image` | no | | A container image to run in directly. Give `tool` or `image`, not both. With neither, the command runs in the agent's host shell (the agent needs `--allow-host`). |
| `container_flags` | no | `[]` | Extra flags passed to `docker run` / `podman run`. A list, or one string; each item is split shell-style. `container_args` is accepted as an older spelling. |
| `tty` | no | `false` | Run in an interactive terminal (a pty): people can type into it from the card, full-screen tools work, and an automated run that stops at a prompt alerts people. See [Jobs and Output](Jobs-and-Output). |
| `args` | no | `[]` | Typed arguments (below). |
| `vars` | no | `[]` | Variable slots: credentials, keys and other values from [Variables](Variables-and-the-Vault) (below). |
| `command` | yes | | The shell template. `{{ arg }}` and `{{ slot.field }}` placeholders are filled in. Multi-line scripts work (`command: |`). |
| `outputs` | no | `[]` | Files and stdout to collect and parse (below). |
| `confirm` | no | `false` | A person approves each run before it starts ([Asking before each run](Cards#asking-before-each-run)), for commands and actions that change things outside Castor. |
| `preview` | no | | A dry run before each real run, approved by a person ([A dry run first](#a-dry-run-first-preview)). |
| `retry_failed` | no | | How to run again only what failed ([Retrying only what failed](#retrying-only-what-failed-retry_failed)). |
| `kind` | no | `command` | `http` for an [HTTP action](HTTP-Actions), `mcp` for an [MCP action](MCP-Actions); `plugin` is written by plugins ([Plugins](Plugins#library-actions-on-cards-and-in-playbooks)). |

There is no timeout key: a card sets its own **Timeout (s)** in the card dialog.

### Arguments

| Key | Default | Meaning |
| --- | --- | --- |
| `name` | | Letters, digits and underscores, not starting with a digit. Unique within the command, and not the same as a `vars` slot. |
| `type` | `string` | `string`, `number`, `boolean`, `list` or `text` (several lines: a playbook, extra vars; one word on the command line). (`varset` exists only for playbook inputs; commands take variable sets through `vars`.) |
| `description` | `""` | Help text on the card form. |
| `required` | `false` | The card can't be saved without a value (or a `default`). |
| `default` | | Used when the card leaves the argument empty. |
| `example` | | Shown as a placeholder on the form. |
| `regex` | | The value must fully match this pattern. For a list, every item must. |
| `choices` | | A fixed list of allowed values (a dropdown). |
| `choices_from` | | `{set: <variable set name>, field: <field>}`: take the dropdown from a variable set's text or list field instead. Not together with `choices`. |
| `separator` | `" "` | List arguments only. A space renders each item as its own word; anything else (e.g. `","`) joins the items into one word. |
| `flag` | | Render as `<flag> <value>`, and as nothing when the value is empty. On a boolean, the flag alone when on. Must look like `-k`, `--dns-server`, or `--port=` (a trailing `=` attaches the value: `--port='445'`; not allowed on booleans). |
| `show_if` | | The name of a boolean argument in the same command. This argument is only shown, required and used while that toggle is on. One level only: the toggle can't have `show_if` itself. |

How each type is read and rendered:

| Type | Accepts | Renders as |
| --- | --- | --- |
| `string` | any text | one quoted word |
| `number` | anything that parses as a number; whole numbers become integers | one word, e.g. `100` |
| `boolean` | `true/false`, `yes/no`, `1/0`, `on/off` | `true` or `false`, or with `flag`: the flag when on, nothing when off |
| `list` | a YAML list, or text split on commas and newlines | one quoted word per item, or one joined word with a non-space `separator` |

An empty value (and an off boolean with `flag`) renders as nothing, and the server collapses the doubled spaces this leaves. That collapse applies to the whole rendered line, so runs of spaces or tabs anywhere in your template, inside quoted strings too, become a single space.

### Why every value is shell-quoted

`command_render.py` inserts every value with Python's `shlex.quote`, so each value is exactly one shell word (or one word per list item) whatever it contains. A target typed as `10.0.0.0/24; id` reaches nmap as the literal string `'10.0.0.0/24; id'`. It is never run as a second command. The command line is built from your template plus quoted words. Values are never pasted in as plain text.

What this means when you write templates:

- Don't wrap a placeholder in quotes. `"{{ url }}"` would hand the tool the quote characters too. Write `{{ url }}`.
- Put `regex` on arguments that take hostnames, ports and paths anyway. Quoting stops shell injection, but it can't stop a value that is valid shell and wrong for the tool, such as a value starting with `-` that the tool reads as a flag.
- Shell syntax you need (pipes, redirects, `&&`, loops) goes in the template itself. `http-security-headers` and `netexec-auth` are real multi-line examples.

### Target lists and assets as argument values

A `string` or `list` argument can take a saved **target list** instead of typed values. On the card (or in New card, or the playbook Run dialog), use the list button at the end of the field (**Use a saved list or import a file**) to pick a list, import a file or paste text. The card then stores `{"list": "<set id>"}` as the value.

A linked list is expanded each time the card's command is rendered or the card runs (`command_library.apply_library`), so editing the list updates every card that uses it. A `list` argument gets the entries as separate values. A `string` argument gets them comma-joined. Each entry is still checked against the argument's `regex`. The nmap built-ins take an `exclude` list for exclusion lists. See [Variables and the Vault](Variables-and-the-Vault#target-lists).

The same field can also take values from the project's assets (**From assets…** in the picker). See [Assets](Assets).

### Input files (`inputs`)

A command can get files before it runs (a playbook, an inventory, a config). Each is filled from the arguments as written (`{{ name }}`: no shell quoting, since it's a file; a list is one value per line), and the command refers to it as `{{ input.name }}`: the file's path, in the job's `.castor/inputs/` (removed after the job, never collected as an artifact).

```yaml
args:
  - {name: playbook, type: text, required: true}
  - {name: hosts, type: list}
inputs:
  - name: playbook
    filename: site.yml
    content: "{{ playbook }}"
  - name: inventory
    content: "[all]\n{{ hosts }}\n"
command: ansible-playbook -i {{ input.inventory }} {{ input.playbook }}
```

| Key | Meaning |
| --- | --- |
| `name` | Lowercase letters, digits and underscores; `{{ input.<name> }}` in the command line. |
| `filename` | The file's name (default: the name), for tools that look at the extension. |
| `content` | What's in it, with `{{ argument }}` placeholders. Never variable values (those stay in the environment). |
| `executable` | Make it executable (a script). |

A plugin's command can have its inputs filled by the plugin as the job is sent (see [Plugins](Plugins#hooks)): the [Ansible plugin](https://github.com/emilyastranova/castor-plugins/tree/main/plugins/ansible) builds an inventory from the project's assets that way. A run's **Output** shows the input files it was given, under **Input files**.

### Variable slots (`vars`)

A command that needs a credential, key, listener address or token declares a **slot** of a variable kind instead of an argument:

```yaml
vars:
  - name: creds          # lowercase letters, digits and underscores, up to 32 characters
    kind: credential     # a variable kind id: credential, ssh-key, listener, api-token, ... or your own
    description: Account to log in with
    required: true       # default; false lets the card leave it empty
command: nxc smb targets.txt -u {{ creds.username }} -p {{ creds.password }}
```

`{{ slot.field }}` renders as `"${CASTOR_VAR_<SLOT>_<FIELD>}"` (upper-cased), for example `"${CASTOR_VAR_CREDS_PASSWORD}"`. The agent sets that environment variable when the job runs. The stored command line never contains the value, so a secret can't leak into the card, the job history or an export. File fields (such as `ssh-key.private_key`) are written into the job directory with mode 0600, and the variable holds the file's path.

Rules for slots:

- The shell expands `"${CASTOR_VAR_…}"` after it has parsed the command line and never re-parses the value, so quotes, `$`, backticks and `*` in a value are safe. Don't switch to single quotes: `'${CASTOR_VAR_…}'` is not expanded at all.
- Don't put a slot placeholder inside your own quotes either. Inside a longer quoted string, use the variable directly: `"user $CASTOR_VAR_CREDS_USERNAME"`.
- Optional fields work with shell expansion: `${CASTOR_VAR_CREDS_DOMAIN:+-d "$CASTOR_VAR_CREDS_DOMAIN"}`.
- Saving a command checks that every slot's kind exists and every `{{ slot.field }}` names a field of that kind.

`netexec-auth`, `netexec-smb-auth` and `netexec-shares` are the shipped examples. How sets are bound and how values reach the agent is on [Variables and the Vault](Variables-and-the-Vault).

### Dropdowns from a variable set (`choices_from`)

```yaml
args:
  - name: protocol
    required: true
    default: smb
    choices_from: { set: NetExec protocols, field: options }
command: nxc {{ protocol }} {{ targets }}
```

The options are read from the set whenever the command is shown, rendered or validated, so editing the set updates every command that uses it. A value outside them is rejected like any `choices`. The field must be a text or list field; the built-in **Choice list** kind has one `options` list. A "NetExec protocols" set is created once on first start, and `netexec-auth` uses it. If the set is later deleted or emptied, the argument becomes a free text field.

### Optional flags and toggles

```yaml
args:
  - name: use_dns
    type: boolean
    description: Specify DNS server
  - name: dns_server
    flag: --dns-server   # --dns-server '10.0.0.53' when filled, nothing when empty
    show_if: use_dns     # only shown (and used) while use_dns is on
    required: true       # required only while shown
  - name: kerberos
    type: boolean
    flag: -k             # -k when on, nothing when off
  - name: port
    type: number
    flag: --port=        # one word: --port='445'
command: nxc ldap {{ targets }} {{ dns_server }} {{ kerberos }} {{ port }}
```

While a `show_if` toggle is off, the server ignores the argument's value, so a value left over from earlier can't end up in the command.

### Outputs

```yaml
outputs:
  - name: hosts              # letters, digits, underscores; unique
    parser: nmap.hosts       # a parser from the Parsers page
    type: list<host>         # optional: defaults to the parser's type
    source: "{{ work }}/ping-sweep.xml"   # a path or glob in the work directory; omit to parse stdout
    options:                 # parser options
      include_down: false
```

| Key | Meaning |
| --- | --- |
| `name` | The output's name, shown in Results and used by playbooks to wire it into later steps. |
| `parser` | A built-in or library [parser](Parsers). Unknown names and invalid options are rejected when you save. |
| `type` | Optional. If given, it must equal the parser's type. |
| `source` | A file path or glob in the job's work directory, written `"{{ work }}/scan.xml"`, `"{{ work }}/*.xml"` or `"{{ work }}/artifacts/**"` (quoted, because YAML reads a value starting with `{` as a map). `/work/…` means the same. Without it, the parser reads the job's stdout. |
| `options` | That parser's options. Needs a `parser`. |
| `asset` | For a `list<string>` output: what each value is, so it becomes one of the project's [assets](Assets#lines-a-command-says-what-they-are): `host`, `domain`, `url`, `service`, `share`, `login`, `vulnerability`, `file` or `download`. |

An output needs a parser, a source, or both. An output with only a `source` is collected as a file and not parsed. When a glob matches several files, a list parser reads each and concatenates the results; a single-value parser reads the first. Files over 64 MB are not parsed. A parse failure shows on the card and does not fail the job. When the parser can't read output that is there, Castor can draft one for it; see [Parsers](Parsers#when-a-parser-cant-read-the-output).

### Artifacts

The agent collects every output `source`, plus everything the job writes under `{{ work }}/artifacts/`, and uploads them to the card as attachments. It skips symlinks and anything outside the job directory. The server accepts up to `CASTOR_ARTIFACT_MAX_FILES` files per job (default 200) of up to `CASTOR_ARTIFACT_MAX_BYTES` each (default 100 MB). To keep a full report next to the parsed results, write it to `{{ work }}/artifacts/`:

```yaml
command: |
  mkdir -p {{ work }}/artifacts
  testssl.sh --quiet --jsonfile {{ work }}/artifacts/testssl.json {{ target }}
```

### Services: runs until stopped

A command that keeps running until someone stops it (a listener, a relay, a capture, a log tail) says so with `service:`:

```yaml
service:
  stop_signal: INT        # how it's built to stop: TERM (default), INT, HUP, QUIT, USR1, USR2
  stop_timeout: 10        # seconds to exit and free its ports before it's killed
  ready: "listening on"   # output that means it's up
  watch:                  # lines worth telling the card's people about
    - { match: 'connection from (\S+)', say: A client connected }
  parse_every: 15         # how often its outputs are parsed while it runs
```

It has no timeout, uses the agent's service slots, is parsed while it runs, and stops gracefully from its card (see [Services on cards](Cards#services-runs-until-stopped)). In a container it runs with `--init` so the stop signal reaches the program; keep a service to one command (no pipelines) so the right process gets it.

### A dry run first (`preview`)

A command that can show what it would do without doing it (Ansible's check mode, Terraform's plan) gets a `preview:`, argument values over the card's for a preview run:

```yaml
preview:
  label: Check run                  # what the card and the approval call it
  args: {check: true, diff: true}
  default: false                    # false: cards that turn "Check run first" on; true: every card unless it turns it off
```

Running the card starts the preview with those values (the card keeps its own). When it succeeds, the real run waits for approval, saying the preview is ready, with **Look at the check run** to read its output and results first; **Approve and run** sends the real run with the card's own arguments. A failed preview stops there. The card's switch (**Check run first**, named after the label) turns it on or off for that card; a [playbook](Playbooks) step has `preview: true|false`. A card run on every agent with some tags goes straight to the real runs.

### Retrying only what failed (`retry_failed`)

```yaml
retry_failed:
  output: results                         # one of its outputs: a list of rows
  field: host                             # what names a failure in a row
  where: {status: [failed, unreachable]}  # the rows that are failures
  arg: limit                              # the argument that gets them (a list argument gets a list)
  join: ","                               # how a text argument joins them
```

A finished run with failures shows **Retry what failed** on its Output, with what it found: it runs the card again with that argument set to only those (the card's own arguments stay), and no preview. A playbook step with `retry_failed: 2` does it by itself before its `on_failure` applies. Assistants have `retry_plan` and `retry_failed` ([MCP Server](MCP-Server)).

## The Library page

**Library** in the navigation rail is where commands and [tools](Tools) live together. Each tool is a folder, and the commands that name it are its rows. Commands that give an `image` or nothing are in a last folder, **Images and shell**. A folder header shows how ready the tool is on the connected agents.

- **Search** (`/`) matches names, ids, descriptions, tags, tool names and output types.
- **Filter chips**: **Yours** (definitions you or your colleagues wrote), **Credentials** (commands with `vars`), **Unused** (no cards or playbooks use it), **Not ready** (tools not prepared on every agent). Click a tag in a detail pane to filter by it.
- **Keyboard**: arrow keys or `j`/`k` move, left/right fold a tool, `Enter` opens, `Esc` goes back to the list, `n` starts a new command in the selected tool, `?` lists the shortcuts.
- **Detail pane**: the **Overview** tab shows what the command runs with, the command line with its placeholders highlighted, its arguments, credentials and variables, its outputs, and **Used by** (the board cards you can see and the playbooks that run it). The **YAML** tab is the editor (Tab indents, Ctrl+S saves). It shows validation errors when you save.
- **Buttons**: **Export** downloads the YAML. For your own commands, **Edit**, **Duplicate** and **Delete**. Built-ins are read-only: **Duplicate to edit** opens a copy with id `<id>-custom` and name `<name> (custom)`.
- **New → Command** starts from a template (with `tool:` filled in if a tool is selected). **New → Tool** starts a tool.
- The transfer button in the top bar exports or imports your commands and tools, along with the library parsers they name. See [Import and Export](Import-and-Export).

Links: `/library?c=<command id>` opens a command, `/library?t=<tool id>` a tool, `/library?new=command` a blank command. The old `/commands` and `/tools` addresses redirect here.

Viewers can browse. Operators and admins can create, edit, duplicate and delete. Deleting your command doesn't break cards: they keep their rendered command line and become plain command cards.

## Built-in commands

When the server starts, it loads every `*.yaml` / `*.yml` in `CASTOR_COMMANDS_DIR` (by default the repository's `commands/` folder) as a read-only built-in.

- A built-in's version goes up when its file changes.
- If you created a command with the same id, yours wins and the built-in is skipped, with a warning in the log.
- A file that doesn't parse is skipped with a warning.
- A built-in whose file has been removed is **retired** at the next start. Cards that used it keep their command line and become plain command cards. Nothing is retired on a start where any file failed to parse, because the broken file might be the missing one.

Shipped commands:

| Id | Name | Tool | Arguments | Outputs (parser) |
| --- | --- | --- | --- | --- |
| `dnsx-resolve` | Resolve names | dnsx | `names` (list) | `resolved`, `ips` (regex) |
| `ffuf-dir` | ffuf directory brute force | ffuf | `url`, `wordlist` | `paths` (ffuf.results) |
| `http-security-headers` | HTTP security headers | curl | `url` | `missing` (regex) |
| `httpx-probe` | httpx web probe | httpx | `targets` (list), `ports` | `urls` (httpx.results) |
| `gowitness-screenshots` | gowitness screenshots | gowitness | `targets` (list), `threads`, `timeout` | `pages` (gowitness.results: screenshots on URL assets) |
| `netexec-auth` | NetExec authenticated check (choose protocol) | netexec | `protocol`, `targets`, `use_dns`, `dns_server`, `kerberos`, `local_auth`; slot `creds` (credential) | `successes` (lines), `smb_hosts` (netexec.smb) |
| `netexec-shares` | NetExec SMB shares | netexec | `targets`; slot `creds` (credential) | `accessible` (lines), `smb_hosts` (netexec.smb) |
| `netexec-smb-auth` | NetExec SMB authenticated check | netexec | `targets`; slot `creds` (credential) | `smb_hosts` (netexec.smb) |
| `netexec-smb` | NetExec SMB signing check | netexec | `targets` | `smb_hosts` (netexec.smb) |
| `nmap-ping-sweep` | Nmap ping sweep | nmap | `targets`, `exclude` (lists) | `hosts` (nmap.hosts) |
| `nmap-port-445` | Nmap SMB port 445 scan | nmap | `targets`, `ports`, `exclude` | `hosts` (nmap.hosts) |
| `nmap-service-scan` | Nmap service scan | nmap | `targets`, `ports`, `exclude` | `services` (nmap.services) |
| `nmap-top-ports` | Nmap top ports scan | nmap | `targets`, `top`, `exclude` | `services` (nmap.services) |
| `nmap-udp-scan` | Nmap UDP scan | nmap | `targets`, `top`, `exclude` | `services` (nmap.services) |
| `nuclei-scan` | Nuclei vulnerability scan | nuclei | `targets`, `severity`, `tags` (lists), `rate_limit` | `findings` (lines) |
| `ssh-audit` | SSH configuration audit | ssh-audit | `target`, `port` | `problems` (lines) |
| `subfinder-enum` | Subdomain discovery | subfinder | `domain`, `all_sources` | `subdomains` (lines) |
| `tls-cert-expiry` | TLS certificate expiry | nmap | `targets` (list), `ports` | `certificates` (lines) |
| `tls-scan` | TLS configuration scan | testssl | `target`, `severity` | `issues` (regex) |
| `trivy-image` | Container image vulnerabilities | trivy | `image`, `severity` (list), `ignore_unfixed` | `vulnerabilities` (regex) |

The no-network demo commands used by the tests (`pipeline-demo`, `demo-*` and others) live in [`server/tests/fixtures/`](https://github.com/emilyastranova/castor/tree/main/server/tests/fixtures). They aren't shipped. Copy them into `commands/` locally if you want to watch a pipeline without touching a network (run an agent with `--allow-host`).

## Writing your own: a worked example

Say you want the page title of every web server on a network. nmap's `http-title` script does this, and the library already has an nmap tool.

1. Open **Library**, select the **Nmap** folder, and choose **New → Command** (or press `n`). The template starts with `tool: nmap`.
2. Replace it with:

```yaml
id: nmap-http-titles
name: Nmap HTTP titles
schema_version: 1
description: Read the page title of every web server on the given hosts
tags: [web, discovery, nmap]
tool: nmap
args:
  - name: targets
    type: list
    description: Hosts or networks to check
    required: true
    example: 10.0.0.0/24
    regex: '^[0-9a-zA-Z./:_-]+$'
  - name: ports
    type: string
    description: Ports to try
    default: "80,443,8000,8080,8443"
    regex: '^[0-9,-]+$'
  - name: exclude
    type: list
    separator: ","
    description: Hosts or ranges to skip
    regex: '^[0-9a-zA-Z./:_-]+$'
    flag: --exclude
  - name: fast
    type: boolean
    description: Aggressive timing (-T4)
    flag: -T4
command: nmap -p {{ ports }} --script http-title -oX {{ work }}/http-titles.xml {{ fast }} {{ targets }} {{ exclude }}
outputs:
  - name: services
    parser: nmap.services
    source: "{{ work }}/http-titles.xml"
  - name: titles
    parser: regex
    options:
      pattern: 'http-title: (.+)'
      group: 1
```

3. **Add command**. Problems are reported then: an undefined placeholder, an unknown parser, a bad option, a tool that isn't in the library.
4. On a board, create a card, choose **Nmap HTTP titles**, and fill in the targets (or link a target list). With targets `10.0.0.5, 10.0.0.6`, exclude `10.0.0.1` and fast on, the card's command line is:

```
nmap -p 80,443,8000,8080,8443 --script http-title -oX "${CASTOR_WORK}"/http-titles.xml -T4 10.0.0.5 10.0.0.6 --exclude 10.0.0.1
```

5. Move the card into the active column. When the job finishes, Results shows `services` as a table (they also become service assets) and `titles` as a list read from stdout (nmap prints script output there). The XML file is attached to the card.

To test a regex or parser options before you save, use the [Parsers](Parsers) page: paste some real output, adjust the options, and copy the `outputs:` entry it writes.

You can check how a command renders without making a card:

```bash
curl -s -X POST http://localhost:8080/api/commands/nmap-http-titles/render \
  -H "Authorization: Bearer $CASTOR_TOKEN" -H 'Content-Type: application/json' \
  -d '{"args": {"targets": ["10.0.0.5"], "fast": true}}'
```

The command endpoints are `GET/POST /api/commands`, `GET/PUT/DELETE /api/commands/{id}`, `GET /api/commands/{id}/usage` and `POST /api/commands/{id}/render`. Create and update take `{"yaml": "..."}`. Built-ins answer 409 to update and delete. See [API and Tokens](API-and-Tokens).

## Generating a command with AI

With an AI provider configured, the Library's **New** menu adds **Generate a command…** and **Generate a tool…**, and the YAML editor gets **Ask AI**. Describe what the command should do (or tick "Change the one in the editor rather than starting over"). The draft is checked with the same validation as saving and repaired if it doesn't pass. The dialog says whether it checks out. **Use this** puts it in the editor, and nothing is saved until you save it. See [AI](AI).

## See also

- [HTTP Actions](HTTP-Actions): definitions that make an HTTP request instead of running a command
- [Tools](Tools): what `tool:` points at and how agents get it
- [Parsers](Parsers): turning output into typed results
- [Variables and the Vault](Variables-and-the-Vault): credentials, keys and target lists
- [Cards](Cards) and [Jobs and Output](Jobs-and-Output)
- [Playbooks](Playbooks): chaining commands
