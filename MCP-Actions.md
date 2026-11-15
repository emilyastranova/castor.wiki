An MCP action calls one tool on another [Model Context Protocol](https://modelcontextprotocol.io) server. That makes Castor an MCP *client*, the other way round from its own [MCP Server](MCP-Server). Use it to reach anything that ships an MCP server: a threat intelligence service, a ticketing system, a code host, a local tool wrapped as an MCP server. A card using one works like any command card, with its arguments, runs, parsed results, alerts and playbook steps. The design is in [ACTIONS.md](https://github.com/emilyastranova/castor/blob/main/docs/ACTIONS.md).

## MCP servers (admins)

**Settings → MCP servers → New MCP server** adds one. Castor reaches it in one of two ways:

| | How | Where it runs |
| --- | --- | --- |
| **Over HTTP** | The server's address (Streamable HTTP) and headers | Requests go from the Castor server, under the [address rules](HTTP-Actions#where-requests-may-go) |
| **Over HTTP with SSE (older servers)** | The address of a server that still uses the 2024-11-05 HTTP+SSE transport, and headers | As above. The server must name a message address on the same host and port as its URL; anything else is refused |
| **A program an agent runs** | A program that speaks MCP on stdin and stdout (`npx …`, `uvx …`), on the agent's host, from a container image, or from a [tool](Tools) in the library | On an agent the server picks (one that matches its **Agent** choice, can run it and is up to date) |

- **Secrets** come from a **variable set**: `{{ field }}` in the headers (HTTP) or the environment (`NAME={{ token }}`, stdio) is filled in from that set when it's used, so the token stays in the [vault](Variables-and-the-Vault). A container gets them by name (`-e NAME`), never on its command line, and they're masked in every log.
- **Check** connects and reads the server's name and its tools; each tool shows its description and inputs, with **Make an action**.
- **Projects:** a server can be limited to some projects; others' cards can't call it. A stdio server must be: you choose its projects, and each project gets its own running program on the agent, so one project's calls never share a program (or anything it keeps between calls) with another's.
- A stdio program keeps running between calls and is stopped after **Stops after idle** seconds (300 by default). If it stops in the middle of a call, the call is tried again and the agent starts it anew.

Agents run stdio servers from Castor 1.3 on.

**Export / Import** on the MCP servers page moves them between instances (templates only: their secrets stay in the variable set). Exporting an MCP action from the Library brings its server along. See [Import and Export](Import-and-Export).

## The format

**Make an action** (or **New → From an MCP tool…** in the [Library](Commands#the-library-page)) drafts a definition from the tool's input schema: its inputs become typed arguments (text, numbers, true/false, lists, choices), ready to edit and save.

```yaml
id: shodan-host
name: Shodan host lookup
kind: mcp
args:
  - {name: ip, type: string, required: true}
  - {name: history, type: boolean}
mcp:
  server: shodan                 # the MCP server's id
  tool: host_lookup
  arguments:                     # optional; without it, every argument as it is
    ip: "{{ ip }}"
    history: "{{ history }}"     # only a placeholder: keeps its type, left out when empty
  timeout_s: 120
outputs:
  - {name: host, parser: json-records}
```

The tool gets its arguments as JSON values, so there's nothing to escape; a field that is only a placeholder keeps its type (a list argument becomes an array).

## A run

```
> Shodan (shodan-mcp 1.2, from the server): host_lookup
  {"ip": "203.0.113.5"}
[info] looking up 203.0.113.5
progress 1 of 2
< result (412 ms, 2 content blocks, structured)
{ "ip": "203.0.113.5", "ports": [22, 443], … }
```

- The server's own log messages and progress show as they arrive.
- The tool's **structured result** (or its text) is the run's output, read by [parsers](Parsers) (`json-records`, `json-value`).
- **Images, audio and files** it returns are kept on the card ([Files](Files)); links it returns are listed in the log.
- A tool that **reports an error** fails the run with what it said.
- [Rate limits](HTTP-Actions#rate-limits), retries and, in playbooks, [AI recovery](HTTP-Actions#letting-the-ai-recover-playbooks) work as for HTTP actions.
- What a tool returns comes from another system: it's shown and parsed like any job's output, never followed as instructions.

## See also

- [HTTP Actions](HTTP-Actions): requests to APIs without an MCP server
- [MCP Server](MCP-Server): Castor's own MCP server, for assistants to drive Castor
- [Agents](Agents): `mcp_stdio`, and what an agent needs to run a program
