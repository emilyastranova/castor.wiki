A playbook chains library commands into a graph: a ping sweep feeds a port scan, whose open web ports feed an HTTP probe, and so on. You start a playbook against a project, Castor runs every step that's ready (in parallel where it can), passes parsed results from one step to the next, and stops to ask you when something looks wrong. Use one whenever you'd otherwise run the same few cards in order by hand.

This page is the user guide. The complete authoring reference, with every key and rule, is [docs/PLAYBOOK_SPEC.md](https://github.com/emilyastranova/castor/blob/main/docs/PLAYBOOK_SPEC.md).

![A playbook run](https://raw.githubusercontent.com/emilyastranova/castor/main/.github/assets/screenshots/playbook.png)

## What a playbook is

A playbook is a YAML document with an `id`, a `name`, optional `inputs` (values you're asked for when it starts) and a list of `steps`. There are two kinds of step:

- **Command steps** run a command from the [command library](Commands) on an agent. Each becomes a card on the project's board, and its output files are parsed into typed values (lists of hosts, services, URLs...).
- **Transform steps** run on the server. They filter or reshape values produced by earlier steps. They need no agent and have no card.

A step starts once every step it depends on has finished successfully or was skipped. A run uses the playbook as it was when the run started, so editing a playbook never changes runs already in progress.

Built-in playbooks (the files in `playbooks/`) are read-only in the UI. To change one, open it in the editor: saving makes a new playbook of your own.

## Running a playbook

On the **Playbooks** page, the **Playbook Library** tab lists every playbook. Press the play button (**Run Playbook**) on one to open the **Run Playbook** dialog:

- **Target Project**: the board whose cards the run creates. It starts on the current project.
- **Playbook Parameters**: one field per input. Fields start from the input's `default`, or its `example` if there's no default. Inputs with `choices` show a dropdown, booleans a switch. A `varset` input shows the variable sets of its kind that the chosen project may use, plus **Enter manually…** for one-off values that belong to this run only (see [Variables and the Vault](Variables-and-the-Vault)).
- **Agent**: where every step of the run goes. The choices are the same as a card's:
  - **any available agent**;
  - **any agent tagged X**;
  - **a named agent**;
  - **every agent tagged X**, which starts **one run per connected agent** with the tag, each with its steps pinned to that agent. Their run cards are titled "<playbook> · <agent>", so each vantage point's results stay apart. The dialog lists the agents it will start runs on, and refuses if none is connected.
- **Alerts**: which chat channels hear about this run (see [Alerts on runs](#alerts-on-runs)).

Press **Launch Playbook**. A required input left empty, with no default, refuses the run.

You can also start runs from the API (`POST /api/playbooks/{id}/run` with `project_id`, `inputs` and optionally `agent_selector`, scope `playbooks:run`; with `"all": true` the response is the first run, with the others in `sibling_run_ids`) or from an AI assistant over the [MCP server](MCP-Server) (`run_playbook`).

## A run is one board card

Each run gets one card on the board, titled with the playbook's name. It sits in the active column while the run goes and moves to Review when the run ends (unless you've moved it yourself in the meantime). Open it and the card dialog has a **Run** tab, which shows:

- any steps waiting for a decision, first;
- the run state (Running, Succeeded, Failed, Cancelled, or **Needs you** when a step waits), "N of M steps done" and a progress bar;
- the inputs the run was started with;
- what changed since the playbook's previous run in the project (below);
- the live graph, coloured by step status;
- the list of steps. Clicking a command step opens its own card on top of the run card. A `for_each` step lists its per-item cards. A transform step expands in place to show what went in and what came out.

Once a run has finished, a folded line under its progress says what changed since the playbook's previous run in the same project, for example "3 new · 1 gone since the run 2 days ago · in Scan ports". Open it to see the changes step by step, in the same form as a card's **Changes** view (see [Jobs and Output](Jobs-and-Output#what-changed-since-an-earlier-run)). The run is compared with the latest finished run of the playbook by default, and you can pick another. Steps only one of the runs had results for are marked as such. **Copy as Markdown** copies every step's changes. The API is `GET /api/playbook-runs/{id}/changes`, and the MCP tool is `run_changes`.

**Open in Playbooks** shows the same run on the Playbooks page (**Runs & Visualizer** tab). **Cancel run** stops running steps and starts nothing else.

Step cards (one per command step, titled `[<playbook name>] <step name>`) are kept off the board itself so a run doesn't flood your columns; you reach them through the run card. Re-running a failed step card, possibly after editing its command, continues the run: a failed run reopens and blocked steps go ahead if the re-run succeeds.

## The visual editor

**New → Playbook** on the Playbooks page opens the editor at `/playbooks/edit/new`. The edit button on a playbook opens it there too (**Copy into the editor** for a built-in). It has two tabs, **Visual** and **YAML**, and a status chip that reads Checking, Valid, or "N problems".

![Playbook graph](https://raw.githubusercontent.com/emilyastranova/castor/main/.github/assets/playbook.svg)

The Visual tab has three panes:

- **The step list (palette)** on the left: **Add a step** lists library commands grouped by tool (commands already in the playbook first) and, under **Reshape results**, a transform step. Drag one onto the canvas, or press `/`, type a name and press `Enter`. Each `Enter` after that adds the next step already connected to the selected one; `Shift+Enter` adds it on its own.
- **The canvas**: the graph. Connect two steps by dragging from a step's handle to another; the editor offers what the connection can mean (which output feeds which argument). Delete an edge to remove the dependency.
- **Settings** on the right: the selected step's fields (name, arguments, conditions, failure handling...), or, with nothing selected, the playbook's own (id, name, description, tags, inputs).

Keyboard shortcuts (press `?` in the editor for the list):

| Keys | Does |
| --- | --- |
| `/` | Search the steps to add |
| `Enter` / `Shift+Enter` | In the list: add after the selected step, connected / add on its own |
| `←` `→` | Select what the step reads from, or what reads from it |
| `↑` `↓` | Select the step above or below |
| `Esc` | Deselect (the playbook's settings show) |
| `Ctrl+D` | Duplicate the selected step |
| `Delete` | Delete the selected step |
| `Ctrl+Z` | Undo |
| `Ctrl+Shift+Z` or `Ctrl+Y` | Redo |
| `Ctrl+S` | Save (works in the YAML tab and while typing) |
| `F` | Fit the graph in view |
| `[` / `]` | Show or hide the step list / the settings |

On a Mac, `Cmd` works wherever `Ctrl` is listed.

The **YAML** tab shows exactly what saving writes. Edit it there and press **Apply** to update the visual editor, or **Discard**. Its **Problems** pane lists what's wrong. Saving from the editor rewrites the YAML, so comments in a playbook's YAML are lost (the editor warns you).

Every change is checked on the server, a moment after you make it: the YAML is parsed and then checked against the live library (each `command_ref` exists, each argument is one of the command's, required arguments are bound, literal values fit the argument's type, regex and choices, referenced outputs exist and have a parser, variable slots are bound to sets of the right kind). **Save** (or **Create**) stays disabled while there are problems. The same check is available without saving as `POST /api/playbooks/validate` (scope `library:read`).

Editing playbooks needs a laptop-sized screen; on a phone the editor shows the graph read-only.

Other ways in: **New → From YAML** pastes a playbook, and **New → Generate a playbook…** (when AI is set up) drafts one from a description. See [AI](AI).

## Steps

Every step has an `id` (unique in the playbook, used in references) and a `name` (the card title). A step is either a command step (`command_ref` + `args`) or a transform step (`transform`), never both.

Values flow along references:

```yaml
{{ inputs.<input name> }}
{{ steps.<step id>.outputs.<output name> }}
```

A step that references another step depends on it automatically, so you rarely write `depends_on` yourself. You only need it to order steps that share no data (`depends_on: [other_step]`) or to say where branches meet (see `join` below). Cycles are rejected.

When an argument is exactly one reference to a list, it's turned into comma-separated text: host records give their IPs, service records their hosts, URL records their URLs. Each argument becomes one shell-quoted word, so values can never inject shell syntax. For anything other than "the list as hosts/IPs/URLs" (for example `host:port` pairs), put a transform in between.

A few other step keys you'll use:

| Key | What it does |
| --- | --- |
| `skip_if_empty: true` | If a value the step takes from an upstream step is empty, mark the step `skipped` instead of running it. Set it on command steps whose required arguments come from upstream. |
| `for_each` | Run the command once per item of a list: one card and one job per item, `{{ item }}` (or `{{ item.<field> }}`) in `args`. Optional `concurrency` and `max_items` (default 100, at most 1000). |
| `rate_limit` | HTTP action steps: the most requests the step makes (`60/minute`), on top of its credential's limit. |
| `send_from` | HTTP action steps: send its requests through an agent, `{tags: [lab]}` or `{agent_id: …}`; without it, from the Castor server. |
| `vars` | Bind a command's variable slots to a `varset` input or a named set. Values never appear in the command line or the card. |

## Transforms

A transform step takes one reference (or a list of references, concatenated) and applies `ops` in order. Its result is published as `output.name` (default `items`) for later steps.

```yaml
  - id: web_targets
    name: Web services to URLs
    transform:
      input: "{{ steps.svc_scan.outputs.services }}"
      ops:
        - filter: { field: name, in: [http, http-proxy] }
        - format: "http://{{ host }}:{{ port }}/"
        - unique: true
      output: { name: urls }
```

The operations (from `playbook_transforms.py`):

| Op | Meaning |
| --- | --- |
| `filter` | Keep items whose field passes one test: `equals`, `not_equals`, `in`, `not_in`, `contains`, `matches` (regex), `exists`. Add `ignore_case: true` for text. Chain several filters for AND. |
| `pluck` | Each record's field (`pluck: ip`); items without it are dropped. Gives plain strings or numbers. |
| `format` | Render each item through a template (`"http://{{ host }}:{{ port }}/"`). Gives strings. |
| `unique` | Drop repeats, by the whole item (`unique: true`) or by a field (`unique: ip`), keeping the first. |
| `sort` | Sort by the item (`sort: true`) or a field (`sort: port`; `sort: -port` for descending). Numbers before text, missing last. |
| `limit` | Keep the first N items (`limit: 20`). |

Comparisons are type-sensitive: `port` is a number (`in: [80, 443]`) and `signing` a boolean (`equals: false`). Results are capped at 10,000 items. The record fields you can use (`host`, `service`, `url`, `smb_host`) are listed in the spec, section 10.

## Branching

### `when`: run only if

```yaml
    when:
      value: "{{ steps.unsigned.outputs.hosts }}"
      count: { gt: 0 }
```

A condition is checked once, when the step could start. If it's false the step is **not taken**: it never runs, and the steps that need it aren't taken either. A condition is one of:

- `{ value: <ref>, <tests> }`: tests on a value (`empty`, `count`, `equals`, `not_equals`, `in`, `not_in`, `contains`, `not_contains`, `matches`, `not_matches`, and `some`/`every`/`none` with an item test written like a `filter`);
- `{ step: <id>, status: <status> }`: how another step ended (`succeeded`, `failed`, `cancelled`, `skipped`, `not_taken`). A step with a status test waits for that step to end however it ends, which is how a failure branch works;
- `{ all: [...] }`, `{ any: [...] }`, `{ not: ... }` to combine them.

The run records how each condition evaluated, test by test, and the run view shows it.

### `join`: where branches meet

| `join` | The step may start when… |
| --- | --- |
| `all` (default) | every dependency succeeded or was skipped |
| `any` | every dependency has ended and at least one succeeded (or was skipped); use it where an if/else meets again |
| `always` | every dependency has ended, whatever happened (clean-up, a final report) |

### `expect`: what a good result looks like

```yaml
    expect:
      outputs:
        smb_hosts: { empty: false }
      log:
        not_matches: "STATUS_ACCESS_DENIED|Connection refused"
```

Checked after a command step's job succeeds and its outputs are parsed. `outputs` applies value tests to parsed outputs; `log` tests the end of the job's output with `contains`, `not_contains`, `matches`, `not_matches` or `empty`. If a test fails, the step counts as failed ("unexpected output: …") and `on_failure` decides what happens.

### `on_failure`: what a failure means

| `on_failure` | Effect |
| --- | --- |
| `stop` (default) | The step fails; what needs it is blocked, and the run fails (unless a `when` condition handles the failure). |
| `continue` | The step fails, but what needs it goes ahead with whatever exists, and the run can still succeed. |
| `ask` | The step pauses (status `attention`) and everyone is notified. Its dependents wait for a person. |
| `ai` | Pauses like `ask`, then the AI resolver decides, within the step's `ai` settings. Anything it may not do alone waits for a person with its suggestion shown. |

Before `on_failure`, a step whose command says how to retry only what failed ([Commands](Commands#retrying-only-what-failed-retry_failed)) can do that by itself: `retry_failed: 2` runs it again up to twice with just what failed (an Ansible run's failed and unreachable hosts as its limit). The step's outputs are then the last attempt's. If a run failed before any host's result, `on_failure` applies at once. A step with `preview: true` (its command has a [preview](Commands#a-dry-run-first-preview)) waits for a person to approve the real run after its check run.

The `ai` block on a step (all optional):

| Key | Default | Meaning |
| --- | --- | --- |
| `allow` | `[retry, skip]` | What the resolver may do on its own: any of `retry`, `continue`, `skip`, `fail` |
| `edit_command` | `false` | Whether a retry with a changed command may go ahead without a person |
| `draft_parsers` | `true` | Whether output its parser can't read may be read with a parser the AI drafts |
| `confidence` | `0.7` | Below this, it asks a person |
| `max_retries` | `2` | AI retries of this step per run (0 to 10) |
| `instructions` | `""` | Guidance for the model, up to 2000 characters |
| `max_wait_s` | `900` | [HTTP actions](HTTP-Actions#letting-the-ai-recover-playbooks): the longest it may choose to wait in one go |

`edit_command` is off by default on purpose: the output the model reads can come from the systems you're testing, and could try to talk it into running something else.

## Decisions

A step in `attention` shows a "This step needs a decision" panel at the top of the run's **Run** tab (and on the step's own card), with why it paused. Choose one and press **Apply decision**, optionally with a note for the run's history:

| Choice | What happens (`services.resolve_step`) |
| --- | --- |
| **Retry** | Run it again. A command step re-runs its card as it is now, so edit the command first if that's the fix; a transform (or a step that couldn't start) is evaluated again. For a `for_each` step only the items that didn't succeed run again. |
| **Continue** | Accept it as succeeded and carry on with whatever outputs it produced. |
| **Skip branch** | Leave this step and the steps that need it out (`not_taken`). Asks for confirmation. |
| **Fail** | Fail it. The steps after it are blocked, unless a `when` condition handles the failure, in which case that branch runs. Asks for confirmation. |

Every decision (who, the action, the reason and your note) stays on the run. When an AI provider is configured, **Ask AI** asks the resolver what it would do on any paused step, whatever its `on_failure`. It only suggests: you see the action, how sure it is, which model answered and any changed command, and **Apply: …** takes the suggestion in one click.

The same decisions are available as `POST /api/playbook-runs/{run id}/steps/{step id}/resolve` with `{"action": "retry", "note": "…"}` (scope `playbooks:run`) and as the MCP tool `resolve_step`.

## When a step's output can't be parsed

Sometimes a job succeeds but its output isn't in the format its parser reads: a tool changed its output, or printed text where XML was expected. A step with `on_failure: ask` or `ai` then pauses instead of carrying on with nothing, and if an AI model is set up Castor drafts a parser for that output straight away and checks it on the real output (`ai.draft_parsers`):

- with `ask`, the draft waits on the decision panel: **Use it and carry on** reads the output again with it and continues the run;
- with `ai` and `draft_parsers: true`, the run uses the draft by itself and carries on. Set `draft_parsers: false` to have a person look first.

A drafted parser is only used for that run. **Keep in the library…** saves it, and that is always a person's choice. Steps with `stop` or `continue` don't pause; their card's results offer the same draft. See [Parsers](Parsers).

## Alerts on runs

The **Alerts** section of the Run Playbook dialog picks chat channels for this run: **Send** when the run fails, when it finishes either way, or not when it ends; **Also if it's still running after (minutes)**; and **When a step needs a decision** (on by default). Steps of a run don't alert on their own; the run does. Channels are set up by an admin; see [Alerts](Alerts).

## Shipped playbooks

| Playbook | Inputs | What it does |
| --- | --- | --- |
| `network-baseline` (Network baseline) | `targets`, `top_ports` (default 1000) | Ping sweep, keep live hosts, scan their top TCP ports, probe the web ports with httpx, check TLS certificate expiry. Hosts, services and URLs become assets. |
| `smb-signing-discovery` (SMB Signing Status Discovery) | `targets`, `ports` (default `445`) | Nmap scan for open SMB, then NetExec SMB on those hosts to report signing requirements. |
| `ssh-version-discovery` (SSH Version Discovery) | `subnet`, `ports` (default `22`) | Ping sweep, keep live hosts, Nmap service/version scan of SSH on them. |
| `tls-review` (TLS review) | `endpoints`, `severity` (default `MEDIUM`) | Certificate expiry for all endpoints, plus a testssl.sh scan of each one (`for_each`, two at a time). |
| `web-attack-surface` (Web attack surface) | `domain`, `severity` (default `medium,high,critical`) | Passive subdomain discovery with subfinder, probe for HTTP(S) with httpx, then Nuclei on the live sites and a security-headers check of each (`for_each`). Live URLs become assets. |

Demo playbooks that need no network (`pipeline-demo`, `branching-demo`, `ai-resolver-demo`) live in `server/tests/fixtures/` as test fixtures. To watch branching and the AI resolver in the UI, copy them and their commands into `playbooks/` and `commands/` on a local instance and run an agent with `--allow-host --max-concurrency 4`.

## Worked example

This playbook finds SMB hosts, checks which don't require signing, and scans the services on those (relay candidates). It pauses for a person if the SMB check comes back empty or refused, and falls back to a top-ports scan if that person decides to fail the check. It validates against the built-in library.

```yaml
id: smb-relay-check
name: SMB relay check
description: >-
  Find hosts with SMB open, check which ones don't require signing, and look at
  what else those hosts run. Stops to ask a person if the SMB check finds nothing.
tags: [network, smb]
inputs:
  - name: targets
    type: string
    description: Range in scope (CIDR, range or comma-separated hosts)
    required: true
    example: 192.168.1.0/24
steps:
  - id: smb_scan
    name: Find SMB hosts
    command_ref: nmap-port-445
    args:
      targets: "{{ inputs.targets }}"

  - id: smb_live
    name: Hosts with 445 open
    transform:
      input: "{{ steps.smb_scan.outputs.hosts }}"
      ops:
        - filter: { field: status, equals: up }
        - pluck: ip
        - unique: true
      output: { name: ips }

  - id: signing
    name: SMB signing audit
    command_ref: netexec-smb
    skip_if_empty: true
    on_failure: ask
    expect:
      outputs:
        smb_hosts: { empty: false }
      log:
        not_matches: "Connection refused"
    args:
      targets: "{{ steps.smb_live.outputs.ips }}"

  - id: unsigned
    name: Signing not required
    transform:
      input: "{{ steps.signing.outputs.smb_hosts }}"
      ops:
        - filter: { field: signing, equals: false }
        - pluck: host
        - sort: true
      output: { name: hosts }

  - id: services
    name: Services on relay targets
    command_ref: nmap-service-scan
    when:
      value: "{{ steps.unsigned.outputs.hosts }}"
      count: { gt: 0 }
    args:
      targets: "{{ steps.unsigned.outputs.hosts }}"
      ports: "1-1024"

  - id: fallback
    name: Top ports instead
    command_ref: nmap-top-ports
    when: { step: signing, status: failed }
    args:
      targets: "{{ inputs.targets }}"
      top: 100
```

How it runs:

1. `smb_scan` runs `nmap-port-445` on the input range.
2. `smb_live` (a transform, no card) keeps hosts that are up and turns them into a list of IPs. It depends on `smb_scan` because it references it.
3. `signing` runs NetExec on those IPs. If there were none, `skip_if_empty` skips it. If its job fails, or the `expect` fails (no SMB hosts parsed, or "Connection refused" in the log), it pauses with `on_failure: ask`.
4. If you choose **Fail**, `fallback` runs (its `when` watches for `signing` failing) and the failure doesn't fail the run; `unsigned` and `services` are not taken. **Retry** runs NetExec again; **Continue** carries on with what it parsed.
5. `unsigned` keeps the `smb_host` records with `signing: false` and plucks their host.
6. `services` runs only if that list isn't empty.

Check it before saving:

```bash
curl -s -X POST http://localhost:8000/api/playbooks/validate \
  -H "Authorization: Bearer $CASTOR_TOKEN" -H "content-type: application/json" \
  --data "$(jq -Rs '{yaml: .}' smb-relay-check.yaml)"
```

`"ok": true` means it parses and fits the library. Save it with `POST /api/playbooks` (`{"yaml": "..."}`, scope `library:write`), paste it into **New → From YAML**, or import the file (see [Import and Export](Import-and-Export)).

## See also

- [docs/PLAYBOOK_SPEC.md](https://github.com/emilyastranova/castor/blob/main/docs/PLAYBOOK_SPEC.md): the full authoring reference
- [Commands](Commands) and [Parsers](Parsers): what steps run and how outputs are read
- [AI](AI): the resolver and parser drafts
- [Alerts](Alerts)
- [Jobs and Output](Jobs-and-Output)
