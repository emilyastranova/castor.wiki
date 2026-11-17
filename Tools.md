A tool is the program a [command](Commands) runs with, plus instructions for how an agent gets it: pull a published image, build an image from a recipe, or use a copy installed on the agent's own host. A command says `tool: nmap` and each agent works out the rest. Write a tool when your command needs software that isn't in an image you can name directly, or when several commands share the same software.

## Why tools aren't in the agent image

The agent is deliberately bare. Its container image has Python and a container CLI, and nothing else. Baking scanners into it would make every agent image large, slow to build, and out of date the moment a tool releases. It would also tie every agent to one version of every tool. Instead, each agent gets a tool the first time a job needs it and caches it. A machine with Python 3 and Docker or Podman can be an agent without installing any scanner. See [Agents](Agents).

## The YAML format

`tool_spec.py` is the authority. Unknown keys are rejected.

```yaml
id: netexec                # required: lowercase letters, digits and dashes
name: NetExec              # required
description: Network service exploitation tool (nxc), pinned to a commit on main
tags: [network, smb, ldap, credentials]
homepage: https://github.com/Pennyw0rth/NetExec

# Give one or more of these three:
image: docker.io/someone/netexec:1.5        # A) a published image, used as-is

build:                                      # B) a recipe, built once per agent
  base: docker.io/library/python:3.13-slim-bookworm
  install: |
    apt-get update
    apt-get install -y --no-install-recommends git g++ libffi-dev libxml2-dev libxslt-dev libssl-dev
    pip install --no-cache-dir "git+https://github.com/Pennyw0rth/NetExec@f08f65a4596fdf4a4e98c958e292accf31801422"
  check: nxc --version | grep -q "f08f65a4"

host:                                       # C) on the agent's own host
  check: command -v nxc
  install: pipx install "git+https://github.com/Pennyw0rth/NetExec@f08f65a4596fdf4a4e98c958e292accf31801422"
```

(The shipped `netexec` tool has only `build` and `host`. The `image` line is here to show the key.)

| Key | Required | Meaning |
| --- | --- | --- |
| `id` | yes | Unique id: lowercase letters, digits and dashes. Commands name the tool by it. |
| `name` | yes | Display name. |
| `description` | no | One line. |
| `tags` | no | Free-form tags (the Library filters by them). |
| `homepage` | no | A link for people. |
| `image` | one of the three | One image reference, e.g. `docker.io/instrumentisto/nmap`. |
| `build.base` | with `build` | The base image (one reference, no spaces). |
| `build.install` | with `build` | Shell script run on top of the base. It runs with `sh -e`, so any failing line fails the build. |
| `build.check` | no | Shell script run as the build's last step. It must exit 0, or the build fails. |
| `host.check` | with `host` | Shell command that exits 0 when the tool is installed on the host. |
| `host.install` | no | Shell command that installs it. Run only on agents that allow host installs. |

A tool needs at least one of `image`, `build` or `host`.

### Images need `/bin/sh`

The agent runs every containerised job as `<runtime> run --rm ... --entrypoint /bin/sh <image> -c '<command>'`. The entrypoint is overridden because many tool images set it to the tool itself. The image therefore needs a `/bin/sh`; distroless images without a shell won't work. (Commands can still call the tool by name, as with `nmap` in `instrumentisto/nmap`.)

### Recipes: what gets built

The server turns a recipe into a small build context: a Dockerfile and two scripts.

```dockerfile
FROM <base>
LABEL castor.tool="<id>"
COPY castor-install.sh /tmp/castor-install.sh
RUN sh -e /tmp/castor-install.sh && rm -f /tmp/castor-install.sh
COPY castor-check.sh /tmp/castor-check.sh
RUN sh -e /tmp/castor-check.sh && rm -f /tmp/castor-check.sh
```

The scripts are files, not `RUN` lines, so any shell text works without escaping. Because `check` is the last build step, a broken install fails the build ahead of time. Otherwise the first job would find out. Pick a `check` that proves the install worked: `nxc --version` prints the version but exits 1, so the netexec tool checks what it prints instead.

The image is tagged `castor-tools/<id>:<hash>`, where the hash is the first 12 hex characters of a SHA-256 over the tool id, `base`, `install`, `check` and a format version. Any change to the recipe gives a new tag, so agents rebuild and stale builds are never reused. The Library shows the tag for each recipe.

## How an agent gets a tool

When the dispatcher matches a job to an agent, it asks the tool how that agent should run it (`ToolSpec.way_for`). The first way the agent can use wins:

1. **image**, if the agent has a container runtime (Docker or Podman);
2. **build**, if the agent has a container runtime;
3. **host**, if the agent accepts host jobs (`--allow-host`). The install script is sent only if the agent was started with `--allow-host-install` (and `--allow-host`).

An agent that can't use any of them is not offered the job. Among the agents that can, the dispatcher prefers one that already has the recipe built, then the least busy one. The image a tool resolves to on that agent is recorded on the job.

Before the job's command runs, the agent prepares the tool (`agent/castor_agent/tools.py`). Progress goes into the job's console as `[castor] preparing <tool>: ...` lines.

| Way | What the agent does |
| --- | --- |
| image | `image inspect`; if missing, `pull`. The container runtime caches it. |
| build | `image inspect` on the tag; if missing, builds it with the runtime's `build`, streaming the build log into the console. Only one build per tag runs at a time on an agent, and jobs waiting on it reuse the result. The build stays in the agent's local image cache. |
| host | Runs `check`. If it fails, runs `install` when the agent allows host installs, then `check` again. Otherwise the job fails with the install command in the message, e.g. `NetExec isn't installed on this agent's host. Install it with: pipx install ... (or start the agent with --allow-host-install)`. |

A failed pull, build or install fails that job with the reason. Builds are cached per agent. There is no shared registry yet, so each agent builds a recipe once for itself.

### Preparing ahead of time

A first build can take minutes. To do it before anyone is waiting, open the tool in the Library and click **Prepare on agents**: every connected agent that can run the tool pulls or builds it now. The tool's **Agents** section lists each connected agent's state: ready, "pulls the image", "builds on first use", "on its host", "preparing…", "prepare failed", or "can't run it". In the list, a folder header and the "N of M tools aren't ready on every agent yet" line show the same thing at a glance. The **Not ready** filter chip narrows the list to those tools.

## The Library page for tools

Tools share the **Library** page with commands: each tool is a folder, and its commands are inside. A tool's detail pane shows **How agents get it** (image, recipe with its base and cache tag, host), **Agents**, its commands (with **New command** to add one already pointing at it) and tags. The YAML editor has **Check**, which validates the definition without saving it.

Built-in tools are read-only. **Duplicate** gives you an editable copy. You can delete your own tools, but not while a command uses them. With AI configured, **New → Generate a tool…** and **Ask AI** in the editor draft a tool for you to review. See [AI](AI).

API: `GET/POST /api/tools`, `GET/PUT/DELETE /api/tools/{id}`, `POST /api/tools/validate`, `POST /api/tools/{id}/prepare`.

## Built-in tools and retirement

At startup the server loads every `*.yaml` / `*.yml` in `CASTOR_TOOLS_DIR` (by default the repository's `tools/` folder) as a read-only built-in. As with commands, a user tool with the same id wins, and a file that doesn't parse is skipped with a warning. When a built-in's file is removed, the tool is retired at the next start, unless a command still names it. In that case it is kept as a user tool (editable and deletable), so those commands keep working.

| Id | Name | Provided as | Notes |
| --- | --- | --- | --- |
| `curl` | curl | image `docker.io/curlimages/curl` | HTTP client for header and endpoint checks |
| `dnsx` | dnsx | image `docker.io/projectdiscovery/dnsx` | DNS resolution and record lookups |
| `ffuf` | ffuf | recipe on `docker.io/secsi/ffuf` | Adds SecLists' `common.txt` at `/usr/share/wordlists/common.txt` |
| `httpx` | httpx | image `docker.io/projectdiscovery/httpx` | Live web servers with status, title and technologies |
| `gowitness` | gowitness | image `docker.io/leonjza/gowitness` | Screenshots web pages with headless Chrome, with their certificates and headers |
| `netexec` | NetExec | recipe on `docker.io/library/python:3.13-slim-bookworm`, or host | Pinned to a commit on main; host check `command -v nxc` |
| `nmap` | Nmap | image `docker.io/instrumentisto/nmap` | Alpine, has `/bin/sh` |
| `nuclei` | Nuclei | image `docker.io/projectdiscovery/nuclei` | Downloads its templates on the first run of each job |
| `ssh-audit` | ssh-audit | image `docker.io/positronsecurity/ssh-audit` | The script is `/ssh-audit.py` (not on `PATH`) |
| `subfinder` | subfinder | image `docker.io/projectdiscovery/subfinder` | Passive subdomain discovery |
| `testssl` | testssl.sh | image `docker.io/drwetter/testssl.sh` | TLS/SSL configuration and certificate checks |
| `trivy` | Trivy | image `docker.io/aquasec/trivy` | Downloads its vulnerability database on each job |

## Network routes

A tool says how it takes a [network route](Routes) in a `route:` block, and Castor picks the best way it has for each run:

```yaml
route:
  proxy: "-proxy {url}"   # its own proxy flag; {url} is the route's local end ({hostport}: without the scheme)
  scheme: http            # what that flag and the proxy variables speak: socks5h (default), socks5, socks4a, http
  env: true               # it honours ALL_PROXY / HTTPS_PROXY / HTTP_PROXY
  hook: true              # dynamically linked, so proxychains works (Python tools, nmap…)
  flags: "-sT -Pn"        # added wherever it's routed
  only: [native, hooked]  # the only ways that give true answers (a port scanner, a DNS tool)
  unroutable: "why"       # it can't go through a route at all
```

The flags go where a command says `{{ route }}`, which is empty when the card isn't routed: `nmap {{ route }} -sV -p {{ ports }} …`. A command can have its own `route:` block that overrides its tool's. A tool with no block still works in a container: the job joins the route box's network, where every connection goes through the route. The built-in tools say what they take (httpx, nuclei, ffuf, subfinder and dnsx their proxy flag; curl its flag and the variables; nmap, NetExec and ssh-audit proxychains).

## Writing your own: masscan

masscan has no image you'd want to trust blindly, but Debian packages it. This example builds it from a recipe, falls back to a host install, and adds a command and a parser so the results land as services.

> This walkthrough shows the shape of a tool, command and parser; it isn't one of the shipped tools and hasn't been run end to end. masscan sends raw packets, so depending on your container runtime and network it may need more than the two capabilities below (for example `--network=host`). Try it against a lab range first.

1. **The tool.** In **Library**, choose **New → Tool** and enter:

```yaml
id: masscan
name: masscan
description: Fast TCP port scanner (Debian package)
tags: [network, scanning]
homepage: https://github.com/robertdavidgraham/masscan
build:
  base: docker.io/library/debian:bookworm-slim
  install: |
    apt-get update
    apt-get install -y --no-install-recommends masscan libpcap0.8
    rm -rf /var/lib/apt/lists/*
  check: command -v masscan
host:
  check: command -v masscan
  install: sudo apt-get install -y masscan
```

Click **Check**, then **Create tool**, then **Prepare on agents** to build `castor-tools/masscan:<hash>` now.

2. **A parser** for masscan's `-oL` list output, on the [Parsers](Parsers) page (**New parser**):

```yaml
id: masscan.list
name: masscan list output
description: Open ports from masscan -oL
type: list<service>
format: regex
pattern: '^open (?P<proto>\w+) (?P<port>\d+) (?P<host>\S+) \d+$'
sample: |
  #masscan
  open tcp 80 10.0.0.5 1731052800
  open tcp 443 10.0.0.5 1731052801
  # end
```

3. **The command**, in the masscan folder (**New command**):

```yaml
id: masscan-sweep
name: masscan port sweep
description: Find open TCP ports across a range at a fixed packet rate
tags: [network, scanning]
tool: masscan
container_flags: [--cap-add=NET_RAW, --cap-add=NET_ADMIN]
args:
  - name: targets
    type: list
    separator: ","
    description: IPs or CIDR ranges
    required: true
    example: 10.0.0.0/24
    regex: '^[0-9./-]+$'
  - name: ports
    type: string
    description: Ports for -p
    default: "1-1024"
    regex: '^[0-9,-]+$'
  - name: rate
    type: number
    description: Packets per second
    default: 1000
command: masscan {{ targets }} -p {{ ports }} --rate {{ rate }} -oL {{ work }}/masscan.txt
outputs:
  - name: open_ports
    parser: masscan.list
    source: "{{ work }}/masscan.txt"
```

The `open_ports` output gets type `list<service>` from the parser, so its rows also become service assets in the project. A card with targets `10.0.0.0/24` and `10.0.1.0/24` renders as `masscan 10.0.0.0/24,10.0.1.0/24 -p 1-1024 --rate 1000 -oL "${CASTOR_WORK}"/masscan.txt` (`/work/masscan.txt` in a container).

Tips:

- Pin versions in `install` (a package version, a git commit, `pip install tool==1.2`). The tag only changes when the recipe text does, so an unpinned `pip install tool` stays at whatever version was current at the first build on each agent.
- Raw-socket scanners need capabilities; give them in the command's `container_flags`, as above, or `--privileged` as the nmap built-ins do. Agents run containers on `--network host` by default (`--network` on the agent).
- Variable files are mode 0600 and owned by the agent's user. An image that runs as a different non-root user can't read them; see [Variables and the Vault](Variables-and-the-Vault).

## See also

- [Commands](Commands): naming a tool with `tool:`
- [Agents](Agents): `--allow-host`, `--allow-host-install`, runtimes and the network
- [Parsers](Parsers)
- [Troubleshooting](Troubleshooting)
