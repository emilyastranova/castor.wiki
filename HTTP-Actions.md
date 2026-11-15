An HTTP action is a library definition that makes an HTTP request instead of running a command. The **Castor server** sends it: no agent, no container. Use it to open a ticket, post to a chat channel, push a notification, or read results from a scanner's or a service's API. A card that uses one works like any command card: fill in its arguments, pick its variable sets, run it (or move it to In Progress), and its output, parsed results, alerts and playbook steps work as for commands.

The built-in ones:

| Action | Does | Variable set |
| --- | --- | --- |
| `webhook-post` | Posts `{"title", "text"}` to any webhook | Webhook |
| `slack-message` | Posts a message to a Slack channel | Webhook (the channel's incoming webhook) |
| `ntfy-send` | Pushes a notification to an ntfy topic, with title, priority and tags | Webhook (the topic's address) |
| `jira-create-issue` | Opens a Jira issue; its result is the new key (`SEC-123`) | Jira |
| `github-issues` | Lists a repository's issues and pull requests, every page | API token (Base URL `https://api.github.com`) |

They're in the Library's **HTTP actions** folder (or the **HTTP** filter). **New → HTTP request** starts one of your own.

## The format

The same YAML as [commands](Commands), with `kind: http` and a `request` in place of `command`:

```yaml
id: jira-create-issue
name: Create a Jira issue
kind: http
args:
  - {name: project, type: string, required: true, regex: '^[A-Z][A-Z0-9_]+$'}
  - {name: summary, type: string, required: true}
  - {name: labels, type: list}
vars:
  - {name: jira, kind: jira-api}          # site, email, API token
request:
  method: POST                            # GET (default), POST, PUT, PATCH, DELETE, HEAD
  url: "{{ jira.base_url }}/rest/api/2/issue"
  query: {notifyUsers: "false"}           # optional
  headers: {Accept: application/json}
  auth: {basic: ["{{ jira.email }}", "{{ jira.token }}"]}   # or bearer: "{{ api.token }}"
  json:                                   # or form: {...}, or body: "..." with content_type
    fields:
      project: {key: "{{ project }}"}
      summary: "{{ summary }}"
      labels: "{{ labels }}"
  timeout_s: 30                           # per request (default 60)
  # save_as: report.pdf                   # keep the response as a file on the card
expect: {status: [201]}                   # success (default: any 2xx)
retry: {attempts: 3, backoff_s: 2, max_backoff_s: 60}       # the defaults
rate_limit: 100/minute                    # suggested for cards without their own
outputs:
  - {name: key, parser: json-value, options: {path: key}}
```

The full reference is in [commands/README.md](https://github.com/emilyastranova/castor/blob/main/commands/README.md#http-actions-kind-http), and the design (with the plans for MCP and plugin actions) in [ACTIONS.md](https://github.com/emilyastranova/castor/blob/main/docs/ACTIONS.md).

### Values are escaped for where they land

Command values are shell-quoted; an HTTP action's are escaped for their place in the request:

- **The URL.** A placeholder that starts it (a base URL from a variable set) goes in as it is and must be an `http://` or `https://` address. Any other value is percent-encoded, so `a/b` stays one path segment.
- **`query` and `form`.** Values are URL-encoded. A list argument repeats the parameter; an empty one is left out.
- **`json`.** A field that is only a placeholder keeps its type: a list becomes an array, a number stays a number, and an empty optional argument leaves the field out. Text around a placeholder makes a string.
- **Headers.** A value with a line break is refused, so nobody can add a header of their own.
- **A text `body`.** Escaped for its `content_type` (JSON, XML/HTML, form, or as is).

Variable fields (`{{ jira.token }}`) are filled in only as the request is sent, in the same pass as the arguments, so text in an argument that looks like a placeholder is never filled in. They're never stored on the card or the job.

## On the card

The card shows **Will send from the Castor server** with the request as it will go: method, address, headers (Authorization as `••••`) and body, with variables still as written. In place of the agent and image there's **Sent from** (below) and an optional **Rate limit**. An HTTP action's card can't be detached from its definition or have its request edited by hand: change the definition in the Library (duplicate a built-in to edit it). If the definition is deleted, its cards become manual cards.

The run's output reads like `curl -v`:

```
> POST https://acme.atlassian.net/rest/api/2/issue
  Accept: application/json
  Authorization: ••••
  Content-Type: application/json
  (214 B body, application/json)
< 201 Created (312 ms, 1.2 kB)
  content-type: application/json
{"id":"10042","key":"SEC-123", ...}
```

The response body is the job's output, which the parsers read: `json-records` (the records of a JSON document, optionally at a dot path such as `results`) and `json-value` (one value by dot path, such as `key`) are made for APIs, and any [parser](Parsers) works. A response that isn't text, or any response with `save_as`, is kept as a file on the card instead.

## Every page, and batches

`paginate` follows an API's pages and joins their records into one JSON array, so parsers see a single list:

```yaml
paginate:
  style: cursor                         # cursor | link | offset | page
  items: data                           # dot path to each page's records
  cursor: {from: meta.next_cursor, param: cursor}
  stop: {max_pages: 50, max_items: 10000}
```

- **cursor**: take the next cursor from each response (`from`) and send it back (`param`).
- **link**: follow the next page's address, from the body (`next: links.next`) or the `Link` header. Only on the same host.
- **offset** and **page**: count up a parameter (`param`, with `size_param` and `size`, and `start` for the first page number).

Paging stops at an empty page, a missing next cursor or link, a short page, or the `stop` limits. The log shows one line per page.

Past 20,000 records (or 8 MB), the records aren't printed as one array: they're kept as `records.jsonl` (one JSON record per line) in the run's files, the console shows the first 20, and the output's parsers read the file. `json-records` reads JSON lines as well as a JSON document.

`batch: {arg: hosts, size: 100}` sends one request per 100 values of the list argument `hosts` and joins the answers the same way.

## Sent from an agent's network

**Sent from** on the card says where the requests go out from:

- **The Castor server** (the default): from the server's own network, under the address rules below.
- **An agent, or any agent with a tag**: from that agent's network, for an API that's only reachable inside a lab or a client's network.

Either way the server runs the job: paging, retries, rate limits and progress are decided there, and the agent only sends each request and hands back the answer. The run's output says which agent it went through. If that agent disconnects mid-run, the job waits and carries on through one that's connected.

Agents send requests unless they're started with `--no-http` ([Agents](Agents)); SSH hosts and agents from before 1.2 don't, and aren't offered. The address rules below don't apply to requests an agent sends (that's its own network), but the list of allowed hosts does. In a playbook, an HTTP step is sent from the server whatever agent the run uses, unless the step says `send_from: {tags: [lab]}` (or `{agent_id: …}`); see the [playbook spec](Playbooks).

## When the API pushes back

- **429 or 503 with `Retry-After`**: Castor waits as told, and pauses every other request made with the same variable set meanwhile.
- **5xx, a timeout or a dropped connection**: tried again with backoff (`retry`).
- **Any other 4xx**: fails at once; the request itself is wrong.
- **Not the status in `expect`**: fails, saying what came back (`status 200, expected 201: …`).

Progress is saved after every page and batch, so a retry carries on where it stopped, not from page 1. A wait longer than 30 seconds turns the job **Waiting**: it shows when it will carry on, gives its slot back meanwhile, and **Cancel** ends it. A wait past the card's timeout fails the job instead. If the server restarts mid-run, the job carries on from its last page.

### Letting the AI recover (playbooks)

A playbook step with `on_failure: ai` gets one more chance when these rules run out: the AI ([AI](AI)) reads what went wrong (the status, rate-limit headers, the start of the answer, how far the run got; never a secret) and picks one move, carried out in the same job so nothing done is lost:

| Move | What happens |
| --- | --- |
| **wait** | Waits that long (at most the step's `ai.max_wait_s`, 15 minutes by default), then carries on |
| **smaller** | Carries on with fewer values per batch, or fewer records per page |
| **slower** | Sets a lower rate limit on the step's card and carries on |
| **skip batch** | Leaves out the batch that keeps failing (its values are recorded) and carries on with the rest |
| **ask** / **fail** | Stops; the step waits for a person |

It can't change the address, the method or the body. Wait, smaller and slower count as `retry` in the step's `ai.allow`, skip batch as `skip`; below `ai.confidence` it asks instead, and `ai.max_retries` caps the moves. Each move is in the log, and the card shows "The AI stepped in …" and how many values were skipped. See [Playbooks](Playbooks#decisions).

## Rate limits

A rate limit keeps Castor within what an API allows: `60/minute`, `5/second`, `1000/hour` or `10000/day`, optionally with `, 2 at once`.

- **On a variable set** (Variables → the set → Rate limit): every request made with its values, from every card, playbook and project together. APIs count per key, so this is usually the one to set.
- **On a card**: that card's own requests, so one big run doesn't use up a shared key. Without one, the definition's `rate_limit` applies. A playbook step can set its own with `rate_limit:` on the step.
- **In use now:** a variable set's dialog (and a plugin's, for its actions' limit) shows how much room is left, how many requests are in flight, and any pause the API asked for. An export carries a set's limit but not its counter: the importing instance starts with the whole limit.

A request waits until every limit that applies has room, and says so in the log (`Waiting 12 s (the Jira prod rate limit, 100/minute)`). Limits survive a restart.

## Try it

A definition's **Try it** tab in the Library sends it once: pick a project, fill in the arguments and credentials, and **Send it**. It runs on a card made for it and archived straight away (limits, approvals and masked secrets as for any run), and the tab shows the console and parsed results as they come. The card stays under **Archived cards** with its run. MCP and plugin actions have it too; assistants use `try_action`.

## Where requests may go

Admins decide in **Settings → General → Outbound requests**:

- Loopback, link-local (where cloud metadata services live), multicast and reserved addresses are always refused, unless listed under **Addresses allowed anyway** (or in `CASTOR_HTTP_ALLOW_ADDRESSES`). The check is made on the address a name resolves to when connecting, so a DNS trick can't get past it, and on every redirect.
- **Block private networks too** refuses 10/8, 172.16/12, 192.168/16 and fc00::/7.
- **Hosts HTTP actions may call** holds HTTP actions to a list (`api.example.com`, `*.atlassian.net`); empty allows any.

[Alert channels](Alerts) follow the same address rules (but not the host list). Responses are capped at `CASTOR_HTTP_MAX_BYTES` (50 MB), and the server runs `CASTOR_SERVER_RUNNER_SLOTS` (8) actions at once.

## See also

- [MCP Actions](MCP-Actions): tools on other MCP servers, the same way
- [Plugins](Plugins#library-actions-on-cards-and-in-playbooks): actions a plugin adds to the library
- [Commands](Commands): the format HTTP actions share
- [Variables and the Vault](Variables-and-the-Vault): the Webhook, Jira and API token kinds
- [Parsers](Parsers): `json-records` and `json-value`
- [Playbooks](Playbooks): HTTP actions work as steps
