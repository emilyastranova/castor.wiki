A parser turns what a tool wrote (a file it saved or its stdout) into a typed value: a list of hosts, a table of services, a list of strings. Parsed results appear under **Results** on the card, become [assets](Assets), and can be wired into later [playbook](Playbooks) steps. Castor ships parsers for the tools it ships. Write your own, as a short YAML definition or a JavaScript function, for any other format.

## Where parsers run

A [command](Commands)'s `outputs:` name a parser:

```yaml
outputs:
  - name: services
    parser: nmap.services          # built-in or library parser
    source: "{{ work }}/service-scan.xml" # omit to parse stdout
    options:
      include_closed: false
```

When a job finishes, the server reads each output's input (the files that match `source`, or the job's stdout) and runs the parser in the background. The job's output definitions are copied onto the job when it is dispatched, so editing the command later doesn't change how earlier runs are read. A parser error shows on that output in Results and never fails the job. Inputs over 64 MB are not parsed.

Every parser produces one of these output types:

| Type | Items |
| --- | --- |
| `string`, `number`, `boolean` | a single value |
| `list<string>` | strings |
| `host`, `list<host>` | `{ip, hostnames[], status}` |
| `service`, `list<service>` | `{host, port, proto, state, name, product, version}` |
| `url`, `list<url>` | `{url, status, length, words, lines, title, content_type, tech[]}` |
| `smb_host`, `list<smb_host>` | `{host, port, name, domain, os, signing, smbv1}` |
| `object`, `list<object>` | objects with whatever fields the parser gives (a table) |

The fixed types matter because Castor knows what they mean. List results of `list<host>`, `list<service>`, `list<smb_host>` and `list<url>` become assets (hosts, services, URLs), and playbooks can check that a step's input is the type it expects. Use `list<object>` for anything that doesn't fit: a table with columns you choose.

## Built-in parsers

Built-ins are Python in [`parsers.py`](https://github.com/emilyastranova/castor/blob/main/server/castor_server/parsers.py). Each has sample input in [`parser_samples/`](https://github.com/emilyastranova/castor/tree/main/server/castor_server/parser_samples) for the Parsers page.

| Name | Type | Reads | Options |
| --- | --- | --- | --- |
| `nmap.hosts` | `list<host>` | nmap XML (`-oX`) | `include_down` (default `true`): keep hosts nmap reported as down |
| `nmap.services` | `list<service>` | nmap XML (`-oX`); `version` joins version and extra info | `include_closed` (default `false`): also keep closed and filtered ports (`open\|filtered` counts as open) |
| `ffuf.results` | `list<url>` | ffuf JSON (`-of json`) | `status` (list of codes; empty keeps everything) |
| `httpx.results` | `list<url>` | httpx JSON lines (`-json`), with title, content type, technologies, final URL and favicon hash (`-favicon`); failed probes skipped | `status` (list of codes; empty keeps everything) |
| `gowitness.results` | `list<url>` | gowitness JSON lines (`--write-jsonl`): status, title, technologies, final URL, certificate, headers and the screenshot's file name (kept on the URL asset as evidence); default ports dropped | `status`, `with_screenshot` (only pages it took a picture of) |
| `netexec.smb` | `list<smb_host>` | NetExec SMB stdout (colour codes stripped) | `signing_only` (default `false`): only hosts with signing disabled; `unique` (default `true`): drop repeated hosts |
| `lines` | `list<string>` | any text, one value per non-empty line (trimmed) | `match` (regex filter), `ignore_case` (default `false`), `unique` (default `false`) |
| `regex` | `list<string>` | every match of a pattern in any text | `pattern` (required), `group` (number or name, default `0` = whole match), `ignore_case` (default `false`), `unique` (default `true`) |
| `text` | `string` | the whole output, trimmed | none |
| `json-records` | `list<object>` | JSON: an array, or the array at a dot path (an API's response; see [HTTP Actions](HTTP-Actions)); items that aren't objects become `value` | `records` (dot path, e.g. `results` or `data.items`; empty: the document) |
| `json-value` | `string` | JSON: one value by dot path (a new issue's key); objects and lists come back as JSON text | `path` (required, e.g. `key` or `data.0.id`) |

Notes:

- The nmap parsers refuse unsafe XML (they parse through `defusedxml`) and say so when the XML is cut off ("was the scan interrupted?") or when nmap recorded a fatal error, so an empty result always means "nothing found".
- Patterns run in multi-line mode (`^` and `$` match at each line) with a 2-second time limit, so a pathological pattern fails with a message instead of hanging the server.
- Unknown options and invalid patterns are rejected when you save the command, not after a run.

## Parsers in the library (YAML)

When no built-in fits, write a parser definition. It is YAML like commands and tools: a `format` that says how to find records in the text, and an output `type` the records are mapped onto. `parser_spec.py` is the authority.

```yaml
id: masscan.list
name: masscan list output
description: Open ports from masscan -oL
type: list<service>
format: regex
pattern: '^open (?P<proto>\w+) (?P<port>\d+) (?P<host>\S+) \d+$'
sample: |
  open tcp 80 10.0.0.5 1731052800
  open tcp 443 10.0.0.5 1731052801
```

Library parsers are named in commands exactly like built-ins (`parser: masscan.list`). They take no `options`, because everything is in the definition.

### Every key

| Key | Default | Meaning |
| --- | --- | --- |
| `id` | | Lowercase letters, digits, dots, dashes and underscores, up to 63 characters. Can't be a built-in's name. |
| `name` | | Display name. |
| `description` | `""` | One line. |
| `type` | | One of the output types above. |
| `format` | | `lines`, `regex`, `json`, `jsonl`, `csv`, `xml` or `javascript`. |
| `pattern` | | `regex`: required; one record per match. `lines`: optional; keep only matching lines. |
| `ignore_case` | `false` | For `pattern`. |
| `records` | | `json` / `jsonl`: a dot path to the records (`data.hosts`, `results.0.items`). `xml`: an element path (`.//host`). |
| `delimiter` | `,` | `csv`: one character; `\t` or `tab` for tabs. |
| `header` | `true` | `csv`: the first row names the columns. |
| `code` | | `javascript`: defines `parse(text)`. Only for that format. |
| `fields` | `{}` | Output field → where it comes from in a record. Unmapped fields are read from a record field of the same name. |
| `values` | `{}` | Output field → a constant. |
| `types` | `{}` | `object` types only: what a field's text becomes: `str`, `int`, `float`, `bool` or `list`. |
| `unique` | `true` | Drop repeated results. |
| `sample` | `""` | Example input. The Parsers page and the editor test against it. |

### What a record is, per format

| Format | One record per | Fields in the record |
| --- | --- | --- |
| `lines` | non-empty line (trimmed); with `pattern`, matching lines only | `line` (the whole line), `value` (group 1 if the pattern has groups, else the matched text), named groups |
| `regex` | match of `pattern` | `0` (whole match), `1`, `2`… (groups), named groups, `value` (group 1, or the match) |
| `json` | item of the array at `records` (or the document) | the object's keys; non-objects become `value` |
| `jsonl` | non-empty line, each parsed as JSON (then `records` applied) | the object's keys; non-objects become `value` |
| `csv` | row (after the header, if any); blank rows skipped | column names (with a header) and `0`, `1`… indexes |
| `xml` | element found by `records` (or the root) | read with paths: `@attr`, `child`, `child/sub`, `child/@attr`, `.` or `text()` for the element's own text |
| `javascript` | item of the array `parse(text)` returns | the object's keys; non-objects become `value` |

In `fields`, a source with dots digs into nested objects (`response.title`, `items.0.name`).

### Mapping onto a type

For the fixed types, every field of the type is filled from `values`, else from `fields`, else from a record field with the same name. Then it is converted to the field's kind: `port` and `status` to integers, `signing` to a boolean, `hostnames` and `tech` to lists (text splits on commas, semicolons and spaces). Missing optional fields get defaults: a host's `status` is `up`, a service's `proto` is `tcp` and its `state` is `open`, an SMB host's `port` is 445.

A record without a required field (a host's `ip`, a service's `host` or `port`, a URL's `url`, a string's `value`) is left out. If every record was left out, the parser fails with a message such as `found 3 record(s) but none had a host (check `fields`)`, which usually means a field name is wrong.

For `string`, `number` and `boolean`, the result is the first record's `value`, and an input with nothing to read is an error. A parser produces at most 100,000 records.

For `object` and `list<object>`, the result is:

- the fields in `fields`, if you give any;
- otherwise the record as read: named groups for `regex` (or `value` when there are none), the columns for `csv` with a header, `line` plus named groups for `lines`, an element's attributes plus its leaf children's text (and `text`) for `xml`, and the object itself for `json`, `jsonl` and `javascript`.

`values` are then added, and `types` converted. Text from `regex`, `csv` and `xml` stays text unless `types` says otherwise. Results with no non-empty field are dropped.

### Examples for each format

`lines`: keep whole lines that mention an access level. Without `fields: {value: line}`, the value would be just the matched text (`READ`).

```yaml
id: open-shares
name: Open shares
type: list<string>
format: lines
pattern: 'READ|WRITE'
fields:
  value: line
```

`json`: hosts from a nested array, with renamed fields.

```yaml
id: scan-hosts
name: Scan hosts
type: list<host>
format: json
records: data.hosts
fields:
  ip: address
  hostnames: names
# {"data": {"hosts": [{"address": "10.0.0.5", "names": ["fs01.lab"]}, {"address": "10.0.0.9"}]}}
# -> [{"ip": "10.0.0.5", "hostnames": ["fs01.lab"], "status": "up"}, {"ip": "10.0.0.9", "hostnames": [], "status": "up"}]
```

`jsonl`: one JSON object per line, fields from nested paths.

```yaml
id: probe-urls
name: Probe URLs
type: list<url>
format: jsonl
fields:
  url: target.url
  status: response.code
  title: response.title
```

`csv`: a table, with two columns converted.

```yaml
id: inventory
name: Inventory
type: list<object>
format: csv
types:
  port: int
  internet_facing: bool
# host,port,owner,internet_facing
# 10.0.0.5,443,web team,yes
# -> [{"host": "10.0.0.5", "port": 443, "owner": "web team", "internet_facing": true}]
```

`xml`: attributes and child paths. Parsed through `defusedxml`, so entity tricks are refused.

```yaml
id: hosts-xml
name: Hosts from XML
type: list<host>
format: xml
records: .//host
fields:
  ip: '@addr'
  status: state/@value
  hostnames: name
# <scan><host addr="10.0.0.5"><state value="up"/><name>fs01.lab</name></host></scan>
# -> [{"ip": "10.0.0.5", "hostnames": ["fs01.lab"], "status": "up"}]
```

XML paths are relative to each record element, and `..` (the parent) isn't supported. Choose `records` at the level that holds what you need.

### JavaScript parsers

For formats a pattern can't express, use `format: javascript`. `code` must define `parse(text)`. It gets everything the input contained as one string and returns the results: an array of objects for a list type, or a single value.

```yaml
id: fail-count
name: Failed login count
type: number
format: javascript
code: |
  function parse(text) {
    return text.split('\n').filter((l) => l.includes('Failed password')).length;
  }
```

The code runs in a fresh V8 isolate (`js_sandbox.py`) on every run:

- no file system, network, `require`, `process`, imports or timers: it can only compute on the text;
- 3 seconds per run (an endless loop fails with "the code took longer than 3s"), and 256 MB of memory;
- input up to 32 MB;
- the return value must be plain data (objects, arrays, strings, numbers), passed back as JSON;
- defining `parse` at the top level must be quick (it is checked when you save).

What you return is mapped onto the type exactly like records from the other formats, so `fields`, `values` and `types` still apply. Parsers people or the AI write in code are JavaScript, not Python, because Python can't be sandboxed in the server process: a Python parser could read the vault key and the database.

## Worked example: an SSH auth log

Goal: a table of SSH logins (time, result, user, source IP) from `/var/log/auth.log` lines like these:

```
Nov  8 09:14:02 bastion sshd[2211]: Failed password for root from 203.0.113.45 port 50122 ssh2
Nov  8 09:14:05 bastion sshd[2211]: Failed password for invalid user admin from 203.0.113.45 port 50124 ssh2
Nov  8 09:20:41 bastion sshd[2290]: Accepted publickey for emily from 192.0.2.10 port 51822 ssh2: ED25519 SHA256:q0bS3xYv
Nov  8 09:21:10 bastion sshd[2290]: pam_unix(sshd:session): session opened for user emily(uid=1000) by (uid=0)
Nov  8 09:30:17 bastion sshd[2402]: Accepted password for deploy from 198.51.100.7 port 40210 ssh2
```

### With a regex

Named groups become the columns. `types` turns the port into a number. `unique: false` keeps repeated attempts, since each line is an event.

```yaml
id: ssh-auth
name: SSH logins
description: Accepted and failed sshd logins from an auth log
type: list<object>
format: regex
pattern: '^(?P<time>\w{3} +\d+ [\d:]{8}) \S+ sshd\[\d+\]: (?P<result>Accepted|Failed) (?P<method>\S+) for (?:invalid user )?(?P<user>\S+) from (?P<ip>[0-9a-fA-F.:]+) port (?P<port>\d+)'
types:
  port: int
unique: false
```

### The same in JavaScript

```yaml
id: ssh-auth-js
name: SSH logins (JavaScript)
description: Accepted and failed sshd logins from an auth log
type: list<object>
format: javascript
code: |
  function parse(text) {
    const re = /^(\w{3} +\d+ [\d:]{8}) \S+ sshd\[\d+\]: (Accepted|Failed) (\S+) for (?:invalid user )?(\S+) from ([0-9a-fA-F.:]+) port (\d+)/;
    const out = [];
    for (const line of text.split('\n')) {
      const m = line.match(re);
      if (m) out.push({ time: m[1], result: m[2], method: m[3], user: m[4], ip: m[5], port: Number(m[6]) });
    }
    return out;
  }
```

Both give the same four rows. The `pam_unix` line doesn't match and is skipped.

```json
[
  {"time": "Nov  8 09:14:02", "result": "Failed", "method": "password", "user": "root", "ip": "203.0.113.45", "port": 50122},
  {"time": "Nov  8 09:14:05", "result": "Failed", "method": "password", "user": "admin", "ip": "203.0.113.45", "port": 50124},
  {"time": "Nov  8 09:20:41", "result": "Accepted", "method": "publickey", "user": "emily", "ip": "192.0.2.10", "port": 51822},
  {"time": "Nov  8 09:30:17", "result": "Accepted", "method": "password", "user": "deploy", "ip": "198.51.100.7", "port": 40210}
]
```

To use it, add an output to a command that prints or saves the log, for example:

```yaml
outputs:
  - name: logins
    parser: ssh-auth
    source: "{{ work }}/auth.log"
```

If you only want the source addresses as hosts (so they become assets), map the type instead:

```yaml
id: ssh-sources
name: SSH source addresses
type: list<host>
format: regex
pattern: 'sshd\[\d+\]: (?:Accepted|Failed) \S+ for .* from (?P<ip>[0-9a-fA-F.:]+) port'
```

## The Parsers page

**Parsers** in the navigation rail lists every parser, built-ins first, then the library's.

For a **built-in**, the page is a live playground:

- **Options**: a form for the parser's options, checked as you type.
- **Sample input**: paste output, **Insert sample** (the built-in sample), **Load from a file**, or **Clear**. Test input is limited to 2 MB.
- **Result**: updates as you type ("Parsed in N ms"), shown the same way as on a card.
- **Use in a command**: the `outputs:` entry for what you've set up (options left at their defaults are omitted), with a copy button. Paste it into a command on the [Library](Commands#the-library-page) page.
- For `regex`, with AI configured: **Describe what to pull out**, then **Suggest** writes the pattern and tries it on your sample.

For a **library parser** (or **New parser**), the page is an editor:

- **Start from**: **A pattern and fields** or **JavaScript** templates.
- The YAML pane, checked while you type against the **Test input**. The check shows the result, or the problem.
- **Save this input with the parser as its sample** (on by default): the test input is stored as `sample`.
- **Reference** opens "Writing a parser": how a parser works, every key, an example per format (each loads into the editor), the output types and their fields, mapping fields, JavaScript, using it in a command, and the limits. Its types and limits come from `GET /api/parsers/reference`, so they match the server.
- With AI configured: **What to read (optional)** and **As** (the type to produce, or "Let it choose"), then **Draft from the sample** or **Change with AI**. The draft is run on the sample before you see it.
- **Delete** is disabled while commands use the parser.

The transfer button in the top bar exports or imports library parsers ([Import and Export](Import-and-Export)). Viewers can browse and test. Operators and admins can create, edit and delete.

API: `GET /api/parsers`, `GET /api/parsers/reference`, `POST /api/parsers/validate` (`{"yaml", "input"}`: check and run without saving), `POST /api/parsers/draft`, `POST /api/parsers` (`{"yaml"}`), `GET/PUT/DELETE /api/parsers/{name}`, `POST /api/parsers/{name}/test` (`{"input", "options"}`).

## When a parser can't read the output

Tools change their output, and a command sometimes points at the wrong format. When an output's input was there but its parser failed on it, the output in Results offers a fix (`ParserFix`). It doesn't appear when there was nothing to read, such as no matching file or empty output, because a different parser wouldn't help with that.

- **Write one** opens the Parsers page on a new parser with that job's output as the test input (`/parsers?new=1&job=<id>&output=<name>`).
- **Draft a parser** (with AI configured) asks the AI for a parser. It runs every draft on the real output and feeds problems back for up to two repair turns. The result is a **ParserProposal** showing how many results it read, a preview, and the YAML.

With a ready draft:

- **Use it** (in a playbook run, **Use it and carry on**) re-reads this job's output with the draft. The draft is attached to this job only. Nothing is added to the library.
- **Keep in the library…** saves it under an id you choose (**Keep as parser**, **Keep it**). Then commands can name it. Tick **Read *output* with it in this card's command from now on** to point the card's library command at the new parser. This only applies if the command is yours. Built-ins aren't changed.
- **Edit it first** opens it in the parser editor. **Not this** dismisses it.

Saving to the library is always a person's choice. Nothing the AI drafts is kept unless someone keeps it.

### In playbooks

A step with `on_failure: ask` or `on_failure: ai` pauses for attention when its job succeeded but an output can't be read, and that output is used later in the playbook or named in the step's `expect`. If AI is configured, a parser is drafted straight away, so the decision is one click when someone looks. With `on_failure: ai`, the resolver uses a working draft by itself and the run carries on, unless the step's `ai:` settings say `draft_parsers: false`:

```yaml
on_failure: ai
ai:
  draft_parsers: false   # default true: may read the output with a draft, for this run only
```

The draft is used for that run only. Keeping it in the library is still up to a person. See [AI](AI).

API: `GET /api/jobs/{job_id}/parser-proposals`, `POST /api/jobs/{job_id}/outputs/{name}/parser-proposal`, `GET /api/jobs/{job_id}/outputs/{name}/input`, `POST /api/parser-proposals/{id}/apply` (`{"save_as", "use_in_command"}`), `POST /api/parser-proposals/{id}/dismiss`.

## See also

- [Commands](Commands#outputs): the `outputs:` block
- [Jobs and Output](Jobs-and-Output): Results on a card
- [Assets](Assets): what typed results become
- [Playbooks](Playbooks): wiring outputs into later steps
- [AI](AI)
