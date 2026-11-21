A job is one run of a command card: queued by the server, sent to an agent, run in a container or the agent's shell, with its output streamed back into the card. This page covers the job's life, the console, interactive terminals, artifacts and parsed results.

## The job lifecycle

A job is created when a command card enters the active column, when you press **Run**, when a playbook step starts, or when an asset trigger fires. Its status moves through:

| Status | Meaning |
| --- | --- |
| `queued` | Waiting for an agent that matches. Stays here while no online agent fits. |
| `dispatched` | Sent to an agent (`job.run`), not started yet. |
| `running` | The agent started it. |
| `succeeded` | Finished with exit code 0 and no error. |
| `failed` | Non-zero exit code, a timeout, or an error (for example variables that couldn't be resolved, a tool that couldn't be prepared). |
| `cancelled` | Someone cancelled it. |
| `lost` | The agent disconnected while the job was in flight. |
| `approval` | Waiting for a person to approve it ([Asking before each run](Cards#asking-before-each-run)): approved, it's `queued`; rejected, `cancelled` with the reason. |
| `waiting` | An [HTTP action](HTTP-Actions) waiting for a rate limit or the API's `Retry-After`, until the time it shows. It holds no slot; Cancel ends it. |

[HTTP actions](HTTP-Actions) aren't sent to an agent: the Castor server runs them, and their output shows the request and response.

The dispatcher looks at queued jobs oldest first whenever a job is queued, an agent connects, a job finishes, and every `CASTOR_DISPATCH_INTERVAL` seconds (default 5). It picks the first online agent that matches the card's agent choice (a specific agent or tags), has a free slot, and can run the job: a job with an image needs podman or docker, a job with a tool needs an agent that can provide it (one that already has it is preferred), and an interactive job needs an agent that supports terminals. See [Agents](Agents).

When a job succeeds and the project's `auto_advance` setting is on, the card moves to the Review column ([Projects and Boards](Projects-and-Boards#auto_advance)). A card has at most one queued or running job at a time.

Each run shows as a chip on the card's Output tab (when, status, duration); pick one to see its output. Above the output: the agent, the image (or "host shell") and when it was queued. With AI set up, a failed or lost run has **Explain this failure** ([AI](AI)).

## The console

The console is a terminal (xterm.js) that shows the job's output live. It loads what the job has written so far, then follows new output as it arrives.

- **stdout** is shown as is, **stderr** in red, and Castor's own lines (`system`: preparing a tool, the `$ command` line, `[castor] exit code 0`, `[castor] timed out after 600s`, `[castor] cancelled`) dimmed. ANSI colours from the tool come through.
- The header shows the status, exit code, duration, "terminal" and its size for interactive jobs, and the job's error if it has one.
- Buttons: **Cancel job** (while it runs), **Snapshot** (a picture of the output, see [Snapshots](Snapshots)), **Copy output (or the selection)** (without Castor's own lines and colour codes), **Download output** (`/api/jobs/{id}/output`, plain text) and **Expand output** (full window; Esc collapses it again).
- It keeps 20,000 lines of scrollback.

Secrets from variable sets are masked as `••••` in the log before it is stored or shown. See [Variables and the Vault](Variables-and-the-Vault).

## Snapshots

**Snapshot** (the camera in the console's header) makes a picture of the output for a report: pick lines, hide what shouldn't be seen, highlight what matters, and copy, download or attach it. Select lines in the console first to start with just those. See [Snapshots](Snapshots).

## Interactive terminals

A card with **Interactive terminal** on (or whose library command says `tty: true`) runs under a real terminal (a pty) on the agent. Full-screen programs (tmux, vim, htop) work, output is one raw stream, and you can type into the job while it runs. Other jobs get their input from `/dev/null`, so nothing can hang waiting on it.

- **Take control** (operators on the project, while the job runs) connects your keyboard to the job through `/ws/jobs/{id}/terminal`, expands the console and sends your window size. "You're in control" shows while you type; Esc goes to the program, not the dialog. **Send Ctrl+C** interrupts it; **Release** hands control back. Others watching see the output at your terminal size.
- Your first keystroke is recorded as "taken over" in the card's activity. Keystrokes themselves are never stored.
- **Waiting for input.** The agent watches for prompts: output that stops for 3 seconds at a line that asks for something (a password, y/n, a confirmation), or for 10 seconds at a line that ends like a prompt. Until someone takes control, the console shows "Waiting for input: …", the card shows an **input** chip, Needs attention on Home lists it, and the people on the card (whoever started the job, the card's creator, assignees and anyone who turned on **Notify me**) get a notification. Chat channels that take the `input` event are alerted too ([Alerts](Alerts)).
- An interactive job waits in `queued` until an agent that can run terminals is online ("Agents started before this feature need a restart").

## Timeouts and cancelling

- **Timeout (s)** on the card sets a limit for each run; empty means none. When it runs out, the agent stops the process, writes `[castor] timed out after Ns`, and the job fails with that error.
- **Cancel** marks the job `cancelled`. A queued job is simply dropped. A running one is stopped on the agent: a container is killed (`podman kill` / `docker kill`), and the process group gets SIGTERM. If the agent can't be reached, the job is closed with "agent unreachable".
- Cancelled jobs are not parsed.

## Artifacts

Each job runs in its own directory on the agent, mounted at `/work` in a container and the working directory of a host job; `$CASTOR_WORK` (`{{ work }}` in commands) is that directory either way. After the process exits, the agent uploads:

- the paths the command's outputs name as their `source` (see [Commands](Commands)), and
- everything under `{{ work }}/artifacts/`,

skipping symlinks and anything outside the job directory. They become attachments of the card (kind `artifact`) and show under **Files from this run** on the Output tab, in Attachments and in the project's [Files](Files). Uploads are accepted until 10 minutes after the job finishes, capped per file (`CASTOR_ARTIFACT_MAX_BYTES`, 100 MB) and per job (`CASTOR_ARTIFACT_MAX_FILES`, 200). Variable files under `/work/.castor/` are never collected. See [Configuration](Configuration).

## Parsed results

A library command can declare **outputs**: a parser turns a tool's output (stdout or an artifact file) into typed results such as hosts, services or URLs. After a job finishes the server runs them in the background, and the Output tab gets a **Console / Results · N** switch. A finished run with outputs opens on Results. See [Parsers](Parsers) for the parsers and types.

Each output is a card with its name, type, a summary ("3 up of 5", "12 open ports on 3 hosts", "4 SMB hosts (2 signing disabled)"), the files it read, and **Parse again**. Known table types get their own columns (hosts: IP, Hostnames, Status; services: Host, Port, Proto, State, Service, Product, Version; SMB hosts: Host, Port, NetBIOS name, Domain, OS, Signing, SMBv1; URLs: URL, Status, Length, Words, Title). Any other list of objects gets a column per field (up to 24). Hosts that are down are hidden behind **Show N down**; closed ports and hosts that require signing are dimmed.

If no results were parsed (for example a run from before the command had outputs), **Parse results** runs the parsers on demand.

### Filtering results

Each table has a filter box ([resultFilter.ts](https://github.com/emilyastranova/castor/blob/main/web/src/lib/resultFilter.ts)):

| You type | Matches rows where |
| --- | --- |
| `admin` | the word appears anywhere in the row |
| `field:value` | the field contains the value (`os:windows`) |
| `field=value` | the field equals the value |
| `field!=value` | the field doesn't equal the value |
| `field>n`, `>=`, `<`, `<=` | the field compared as a number (`port>1000`) |
| `os:"Windows Server"` | values with spaces go in quotes |

A field is a column's key or its label without spaces, case-insensitive: `netbiosname`, `signing`. The filter works on the raw value, not what the cell shows, so `signing:false` finds the hosts shown as "Not required (relayable)". For booleans and empty values `:` is exact (`signing:false`, `name:`). Several terms must all match. A field that isn't a column is pointed out ("No column x: try host, port, …"). Esc clears the box.

Examples:

```text
signing:false                 SMB hosts that don't require signing
port>1000 state:open          open high ports
product:apache version!=2.4.62
status=200 title:login        URLs that answered 200 with "login" in the title
```

### Sorting and copying

- Click a column header to sort: A to Z, then reversed, then back to the original order. Numbers sort as numbers, IP addresses part by part, text naturally (`host2` before `host10`); empty values stay last.
- **Copy as CSV** copies what's shown (filtered and sorted). Cells that a spreadsheet would read as a formula (starting with `=`, `+`, `-`, `@`, a tab or CR) get a leading apostrophe ([csv.ts](https://github.com/emilyastranova/castor/blob/main/web/src/lib/csv.ts)): tool output carries untrusted strings such as PTR names and HTTP titles, and pasting them into Excel must not run anything.
- **Copy the … list** copies the first column's values (or the column you sorted by, when it holds identifiers such as addresses, ports or URLs), one per line, without repeats: handy as the targets of the next command.

## What changed since an earlier run

Next to **Console** and **Results**, a run with results has **Changes**: what's new, gone and changed in them since an earlier run. It answers questions like which ports opened or closed since last week's scan, which hosts are new, or which findings went away.

- **Compared with** is the run before it on the same card by default. If the card has none, Castor looks for an earlier run of the same playbook step, then of the same library command anywhere in the project, then of the same command line. So a fresh card, or the next run of a playbook, still compares with the last scan. Pick any other run from the list to compare with that one instead.
- The top says it in a line ("2 new · 1 gone · 1 changed since the run 3 days ago"). **New**, **Gone** and **Changed** show only those.
- Each output lists one line per record. A new one has a plus, a gone one is struck through, and a changed one shows what changed in it (`10.0.0.5:445/tcp`, state `open → filtered`). How many stayed the same is in the output's heading.
- **Copy as Markdown** copies the changes for a report or a comment.

Records are matched by what they are, not their position:
- hosts by IP;
- services by host, port and protocol;
- SMB hosts by host and port;
- URLs by the URL;
- other tables by the first fields every record has and no two share, such as a finding's template and where it matched.

Lists of plain values compare as sets. An output that couldn't be parsed in either run is shown as not compared, rather than as everything gone. The first run of something says there's nothing earlier to compare with.

Linking to a card with `?view=changes` opens this view. Scripts and assistants can ask for the same with `GET /api/jobs/{id}/changes` (`?base=<job id>` to choose the other run) or the `job_changes` MCP tool.

## When a parser can't read the output

A parse error never changes the job's status; it shows on that output. When the input was there but wasn't in the format the parser reads (as opposed to no file or empty output), the output gets a box: "This isn't in the format `parser` reads."

- **Draft a parser** (with AI set up): the AI writes a parser for this job's real output and tries it on it. You see how many results it reads and a preview, and can **Show the parser**.
- **Use it** re-reads this job's output with the draft (in a playbook: **Use it and carry on**).
- **Keep in the library…** saves it under a parser id, optionally with "Read *output* with it in this card's command from now on" (for commands you made; a built-in stays as it is).
- **Edit it first** opens it in the Parsers page; **Write one** starts a new parser there with this output loaded; **Not this** puts the draft aside.

Nothing is added to the library without a person choosing it. In a playbook, a step whose output couldn't be read can pause for a decision, or with `on_failure: ai` use the draft by itself. See [Parsers](Parsers) and [AI](AI).

## Parsing output you bring in

Output you didn't get from a run (something you ran by hand, pasted into a comment, or did in a [shell card](Cards#shell-cards)) can be parsed like a run's:

- **Parse output…** in a card's menu (paste it), the `{}` button on a comment (its code blocks, when it has any), **Parse its output…** on a timeline post, or the `{}` button on a finished run's console (all of it, or the selected text).
- Castor tries every parser on it and lists the ones that read something, the ones that know the format first, with how many results each reads and the first one; the general ones (one per line, the whole text) come after. Pick one, **Another parser**, or **Have the AI draft a parser**.
- It becomes a run on the card ("Output from a comment, brought in …"): its results show in Output, become the project's assets and relationships, and compare with the card's other runs. A timeline post asks which card, or makes one. A manual card gets an Output tab once it has one.
- With the AI, the run is brought in unread and the AI drafts a parser for it, as in [When a parser can't read the output](#when-a-parser-cant-read-the-output): **Use it** reads it, **Keep in the library…** keeps the parser for next time.
- A run brought in this way never marks assets as gone: a pasted part isn't a whole scan.

Over the API and MCP: `POST /api/parsers/try` (`try_parsers`) and `POST /api/tasks/{id}/manual-runs` (`parse_output`).

## Assets from results

Results of the nmap, NetExec SMB, ffuf and httpx parsers (and library parsers of the same types) are also recorded as the project's assets. See [Assets](Assets).

## See also

- [Cards](Cards)
- [Agents](Agents)
- [Commands](Commands)
- [Parsers](Parsers)
- [Assets](Assets)
- [Troubleshooting](Troubleshooting)
