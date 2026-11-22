An agent is the process that runs Castor's jobs. It connects out to the server over a WebSocket, says what it can do, and waits. When a command card enters the active column, the server's dispatcher picks a matching agent and sends it the job; the agent runs it in a container (podman or docker) or in its own shell, streams the output back into the card, and uploads the files the job produced.

You need at least one agent before command cards can run. Run them on machines that can reach both the Castor server and the targets you want to work on: a jump box, a lab VM, a CI runner.

If you can't or don't want to install anything on a machine, or it can't reach the server, add it as an [SSH host](#ssh-hosts) instead: Castor connects to it and runs jobs there.

## Installing

The agent is the `castor-agent` package in [`agent/`](https://github.com/emilyastranova/castor/tree/main/agent). Its only dependency is `websockets`, so it installs on almost any host with Python 3.10 or later:

```bash
pip install "castor-agent @ git+https://github.com/emilyastranova/castor.git@v1.0.0#subdirectory=agent"
castor-agent --help
```

Use the tag of the Castor release you run (`v1.0.0` here), or `main` for the newest. There's also an image, [`emilyastranova/castor-agent`](https://hub.docker.com/r/emilyastranova/castor-agent), with the docker CLI for running jobs in sibling containers through a mounted socket (the in-stack agent in `compose.yaml` uses it).

The package also installs `castor-mcp`, a stdio bridge for MCP clients (see [MCP Server](MCP-Server)); it has nothing to do with running jobs.

For containerised jobs, install podman or docker on the same host. The agent itself stays bare: tools are pulled or built as container images on demand (see [How tools get onto agents](#how-tools-get-onto-agents)), so you never install nmap, NetExec and the rest on the agent by hand unless you want them to run on the host.

## Running an agent on a real host

1. In the UI, open **Agents** and click **Enroll agent** (admins only).
2. Fill in **Agent name** and, optionally, **Tags (optional)**, then **Create token**. The token is shown once, with the command to run.
3. Run it on the host:

```bash
castor-agent --server wss://castor.example.internal/ws/agent \
             --token <token> --name jumpbox-1 --tags internal,linux \
             --workdir /opt/castor-work
```

The agent appears on the Agents page as soon as it connects. Use `wss://` whenever the agent crosses a network: the agent logs a warning when it connects over plain `ws://` to anything other than `localhost`, `127.0.0.1`, `::1` or `server`, because the token would travel unencrypted.

To keep it running, start it from your service manager (systemd, a container, whatever you use); the agent reconnects on its own after network failures and server restarts, backing off from 2 up to 30 seconds. It exits (code 2) instead of retrying when the server refuses its credentials.

## Command-line flags

Every flag can also come from an environment variable, which is handy in containers and service files.

| Flag | Environment variable | Default | What it does |
| --- | --- | --- | --- |
| `--server` | `CASTOR_SERVER_URL` | `ws://localhost:8000/ws/agent` | The server's agent WebSocket URL. Behind the compose proxy: `wss://<host>/ws/agent` (or `ws://<host>:8080/ws/agent`). |
| `--token` | `CASTOR_AGENT_TOKEN` | empty | This agent's own token, from **Agents → Enroll agent**. Preferred over the secret. |
| `--secret` | `CASTOR_AGENT_SECRET` | empty | The shared agent secret, if the server still accepts it. |
| `--name` | `CASTOR_AGENT_NAME` | the host name | Name shown in the UI. |
| `--runtime` | `CASTOR_AGENT_RUNTIME` | `auto` | Container runtime: `auto`, `podman`, `docker` or `host`. `auto` uses podman if it's on the `PATH`, else docker. `host` means no container runtime. |
| `--allow-host` / `--no-allow-host` | `CASTOR_AGENT_ALLOW_HOST` | on (`true`) | Whether jobs without an image may run in the agent's host shell. |
| `--no-http` | `CASTOR_AGENT_HTTP` | on (`true`) | Off: refuse to send [HTTP actions](HTTP-Actions#sent-from-an-agents-network)' requests from this machine's network. On, the agent makes single requests the server asks for (its own proxy settings apply). |
| `--allow-host-install` | `CASTOR_AGENT_ALLOW_HOST_INSTALL` | off (`false`) | Let tools with a host install command install themselves on this machine when missing. |
| `--default-image` | `CASTOR_AGENT_DEFAULT_IMAGE` | `docker.io/library/alpine:latest` | Image for a job that needs a container but names none. |
| `--tags` | `CASTOR_AGENT_TAGS` | empty | Comma-separated tags cards can target. |
| `--max-concurrency` | `CASTOR_AGENT_MAX_CONCURRENCY` | `1` | How many jobs it runs at once (at least 1). |
| `--max-services` | `CASTOR_AGENT_MAX_SERVICES` | `4` | How many services (jobs that run until stopped: listeners, relays, captures) it runs at once, besides those jobs; 0 for none. |
| `--workdir` | `CASTOR_AGENT_WORKDIR` | a temp directory | Parent directory of the per-job directories. |
| `--network` | `CASTOR_AGENT_NETWORK` | `host` | Container network mode passed as `--network`. |
| `--run-arg` | (none) | none | Extra argument for `<runtime> run`. Repeat it for several. |
| `--log-level` | `CASTOR_AGENT_LOG_LEVEL` | `INFO` | Python log level. |

Either `--token` or `--secret` is required; the agent refuses to start without one. If both are given, the token is used.

The boolean environment variables accept `1`, `true` or `yes`.

## Authentication: tokens and the shared secret

An agent proves who it is in its first message (`hello`) with either its own token or the shared secret.

**Per-agent tokens** (recommended):

- A token is `castor_` followed by 32 random bytes. The server stores only its SHA-256 and a short prefix, so it's shown once, when created or rotated.
- The first agent to connect with an unused token is bound to it and receives the tags and the project limit you gave the token (see [Limiting an agent to projects](#limiting-an-agent-to-projects)). From then on the token decides which agent this is: connecting with a different `--name` renames that agent.
- **Rotate** (on the agent's card, under **Auth**) makes a new token; the old one stops working at once and the connected agent is disconnected until you restart it with the new token.
- **Revoke** disables the token and disconnects the agent. A revoked agent can't reconnect with this token or with the shared secret. To use the machine again, **Forget agent** and enroll it with a new token.
- Tokens nobody has used yet are listed under **Tokens not used yet**, where you can revoke them and then delete them.

**The shared secret** (`CASTOR_AGENT_SECRET` on the server, `--secret` on the agent) is for quick setups. It works while the server's `CASTOR_ALLOW_SHARED_AGENT_SECRET` is `true` (the default), and the agent is identified by its name. It is never accepted for an agent that has, or ever had, a token: otherwise anyone with the secret could impersonate that agent or undo a revoke. On the Agents page, an agent connected this way shows **shared secret** under **Auth** (with "no longer accepted" once you turn the secret off).

Once every agent has a token, set `CASTOR_ALLOW_SHARED_AGENT_SECRET=false` on the server. See [Security](Security#agent-authentication).

## How the dispatcher picks an agent

The dispatcher runs whenever a job is queued, an agent connects, or a job finishes, and also every `CASTOR_DISPATCH_INTERVAL` seconds (5 by default). It walks queued jobs oldest first. An agent is a candidate for a job only if all of these hold (`dispatcher.agent_matches`):

1. **It may work for the job's project**: an agent limited to some projects only takes theirs (see below).
1. **It may work for the job's person**: an agent limited to some people only takes their work (see below).
2. **It has a free slot**: fewer running jobs than its max concurrency.
3. **Interactive jobs** go only to agents that support a terminal (any POSIX agent; not Windows).
4. **Runtime:**
   - a job whose command names a **tool** needs an agent that has a way to provide that tool (a container runtime for an image or build recipe, or the host shell for a host install; see below);
   - a job with an **image** needs podman or docker;
   - a plain **shell command** needs either the host shell (`--allow-host`) or a container runtime (it then runs in `--default-image`).
5. **Selector:** if the card names an agent, only that agent; if it lists tags, the agent must have every one of them. A job that is one of a card's runs on every tagged agent goes only to its own agent.

Among the candidates it prefers an agent that already has the tool built, then (for plain shell commands) one that runs them on the host rather than in its default image, then the one with the fewest running jobs.

A job no agent matches stays **queued** and is retried on every pass; nothing fails. A job whose tool isn't in the library, or whose variable set can't be resolved, fails right away with the reason on the card. See [Troubleshooting](Troubleshooting#a-job-stays-queued).

### Limiting an agent to projects

By default an agent runs jobs from any project. To keep one to some projects (a box inside one client's network, say, or one that only some projects' targets should come from), an admin chooses **Only some projects** under **Projects** and ticks them:

- on an existing agent: **Edit agent** on its card;
- on a new one: in **Enroll agent**, so the agent is limited from the moment it connects, before it can pick up other work. The agent that enrolls with the token gets the limit; you can change it later on the agent;
- on an SSH host: in **Add SSH host**, or by editing the host.

With **Only some projects** chosen and none ticked, the agent runs nothing (the dialog says so in red).

A limited agent:

- only takes jobs from its projects. Running a card on every agent with a tag, or a playbook run once per agent, leaves it out for other projects.
- can't be chosen for a card or playbook run in another project. The agent pickers there don't offer it, and naming it through the API or MCP is refused.
- isn't counted in "agents online" on other projects' boards.
- is only listed, for people who aren't admins, if it may work in one of their projects.

Its card on the Agents page shows **Projects**: "Any project", the projects' codenames, or **None (runs nothing)**. Only admins set the limit, or the enrollment token does; an agent can't change its own. When a project is deleted it leaves every agent's list, and an agent that was limited to only that project then runs nothing, rather than becoming free to run anything. Over the API and MCP it's `project_ids` on `update_agent`, `create_agent_token`, `add_ssh_host` and `update_ssh_host` (a list limits the agent; null lets it run any project's jobs).

### Limiting an agent to some people

By default anyone's work can go to an agent. To keep one for some people (a box with access only a few should use, say, or a team's own machine), an admin chooses **Only some people** under **Who can use it** in **Edit agent** and ticks people and groups. A group counts everyone in it, so people joining or leaving the group are covered as they change. Admins can always use every agent. With **Only some people** chosen and nobody ticked, only admins can.

Whose work a job is:

- a card someone runs, moves to In Progress or retries is theirs;
- a playbook step counts as the person who started the run, even when it starts later, after an earlier step;
- a trigger's run counts as whoever made the trigger;
- a plugin's work never goes to an agent limited to some people (its account can't be added).

Someone else's job doesn't go to the agent: it stays **queued** until someone who may use it runs it, or the agent's list changes. Running a card on every agent with a tag, or a playbook once per agent, leaves the agent out for people who may not use it. The agent pickers on cards, New card and Run playbook only offer agents you may use; a card already set to one that isn't yours says so under **Agent**. The agent stays on the Agents page for everyone, with a **For** line: its people for those who may use it, "Only some people, not you" for the others.

Over the API and MCP it's `people` on `update_agent`: `{users: [user ids], groups: [group ids]}`, or null for everyone. MCP servers that run on an agent (Settings → MCP servers) aren't limited by people: admins set those up for projects.

### Network route

An agent that only gets out through a jumpbox or a proxy can be given a [route](Routes): **Network route** under **Edit agent** (admins). Everything it runs goes through it, and a card's own route is chained after it. Over the API and MCP it's `route` on `update_agent`. SSH hosts and plugin machines can't take one.

### Network segment (vantage point)

Where an agent sits on the network matters as much as what it runs: the same scan from the server VLAN and from the guest Wi-Fi should see different things. An admin sets **Network segment** under **Edit agent** (free text, e.g. "VLAN 20 / user LAN"; empty means not said). Its card then shows **Segment**.

Every run on that agent records the segment on what it found, so the Assets page's **Reachability** tab can show, per host, service or URL, which segments reach it and what each sees ([Assets](Assets#reachability-what-each-segment-reaches)). Changing an agent's segment doesn't rewrite what earlier runs recorded. To compare segments on purpose, run a card on every agent with a tag (one agent per segment) and use **Compare by segment** on its Output tab. Over the API and MCP it's `segment` on `update_agent`. SSH hosts are agents too and take a segment the same way.

### Tags and choosing an agent

Tags come from three places and are merged: the agent's `--tags`, the tags on the token it enrolled with, and edits on the Agents page (**Edit agent → Tags**). Because they're merged, removing a tag from `--tags` doesn't remove it from the agent; remove it on the Agents page.

To rename an agent tag, or merge several into one, admins use the tag button at the top of the Agents page. The change applies to:
- agents and SSH hosts;
- unused enrollment tokens;
- every card and playbook run that targets agents by the tag, so they keep matching.

A connected agent matches the new name at once. An agent started with `--tags` brings the old one back when it reconnects, so change its `--tags` too.

On a card, the **Agent** field says where it runs:

- **Any available agent**.
- **Any agent tagged X**: one agent with the tag, whichever is free.
- **Every agent tagged X**: the card runs once on each connected agent with the tag, at the same time. Use it to run the same check from several vantage points.
- **A named agent**.

When a card runs on every agent tagged X:

- Each agent gets its own job, and the card's **Output** tab has a chip per agent, so each one's output and results stay separate.
- The card's status covers all of them: "1/3 agents" while they run, then "Succeeded on 3 agents", or "1 of 3 agents failed".
- The card moves to Review only when every one has succeeded.
- Only agents connected when the card starts get a job. If exactly one is connected, or none, it's an ordinary job that the first free agent with the tag takes.

In the API and over MCP, the field is the card's `agent_selector`:

| Choice | `agent_selector` |
| --- | --- |
| Any available agent | `{}` |
| A named agent | `{"agent_id": "…"}` |
| Any agent tagged X | `{"tags": ["internal"]}` (several tags means all of them) |
| Every agent tagged X | `{"tags": ["internal"], "all": true}` |

See [API and Tokens](API-and-Tokens).

A playbook run takes the same choice for all of its steps; see [Playbooks](Playbooks#running-a-playbook).

## Container runtimes

For a container job the agent builds this command line (from [`runtime.py`](https://github.com/emilyastranova/castor/blob/main/agent/castor_agent/runtime.py)):

```
<podman|docker> run --rm --name castor-<job>-<random>
    [-t -i -e TERM -e COLORTERM]          # interactive jobs only
    --network <network>                   # unless a run arg or the card's container flags set one
    -v <job dir>:/work:Z -w /work
    -e NAME ...                           # variables, by name only
    <--run-arg values> <card's container flags>
    --entrypoint /bin/sh <image> -c "<command>"
```

Things to know:

- **The entrypoint is always `/bin/sh`.** Tool images often set their entrypoint to the tool itself (`instrumentisto/nmap` uses `/usr/bin/nmap`), which would turn `/bin/sh -c <command>` into arguments for the tool. So every image a job uses must contain `/bin/sh`. Distroless or scratch images won't work; use or build an image with a shell.
- **`:Z`** relabels the job directory for SELinux hosts (Fedora, RHEL) so the container can write to it. It's harmless elsewhere.
- **Network:** `--network host` by default, so scanners see the agent's network directly. Change it with `--network`, or override per agent with `--run-arg --network=...`, or per card with container flags; if either sets `--network`/`--net`, the agent doesn't add its own.
- **Variables** are passed as `-e NAME` only. The runtime reads the value from the agent's environment, so values never show in the process list.
- **Cancel** runs `<runtime> kill <container name>`, then signals the process group.

### Host jobs

A job without an image (and without a tool) runs as `/bin/sh -c <command>` in the job's directory (`cmd /c` on Windows), with `$CASTOR_WORK` set to that directory. This needs `--allow-host`, which is on by default; start the agent with `--no-allow-host` to refuse host commands. An agent without host jobs still takes plain shell commands if it has a container runtime: they run in `--default-image`.

Host jobs run as the user the agent runs as, with that user's access. Run the agent under an account with only the rights its jobs need.

## MCP servers on agents

An [MCP server](MCP-Actions) that speaks stdio runs on an agent, never on the Castor server: when a card calls one of its tools, the server picks an agent that matches the server's **Agent** choice and can run it (a container runtime for an image or tool, `--allow-host` for a host command), and asks it to start the program (`mcp.start`). The agent relays JSON-RPC between the server and the program's stdin and stdout, keeps it running between calls, and stops it after its idle time. Its secrets come as environment variables, passed to a container by name. Agents from Castor 1.3 on can do this (they say so as `mcp_stdio`); there's no flag to turn it off, since it only ever runs what an admin set up in Settings → MCP servers.

## Job directories

Each job gets `<workdir>/<job id>/`. With no `--workdir` that's `castor-agent/` under the system temp directory. The directory is mounted at `/work` in a container job, and is the working directory of a host job. Either way the job finds it as `$CASTOR_WORK`, which is what `{{ work }}` in a command becomes (see [Commands](Commands#the-work-directory)).

- Variable files (keys, credential files) are written under `<job dir>/.castor/` with owner-only permissions and deleted when the job ends. They are never uploaded.
- The rest of the job directory is **left in place** after the job. The agent doesn't clean old job directories, so prune `--workdir` yourself on long-lived agents.

## Artifacts

After the process exits, and before it reports the job finished, the agent collects:

- the output files the command declares (`source` paths in its definition), and
- everything under `{{ work }}/artifacts/`,

skipping symlinks, anything that resolves outside the job directory, and `.castor/`. It uploads each file to `POST /api/jobs/{id}/artifacts` with a one-off token the server issued for that job, using the same host as `--server` (`wss://host/ws/agent` becomes `https://host/api/jobs/<id>/artifacts`). The files become attachments on the card, and the server's parsers read them. Server limits: `CASTOR_ARTIFACT_MAX_BYTES` per file, `CASTOR_ARTIFACT_MAX_FILES` per job, accepted until `CASTOR_ARTIFACT_UPLOAD_WINDOW_S` after the job finishes ([Configuration](Configuration#storage-and-uploads)). A file that fails to upload is reported in the job's output (`[castor] could not upload ...`) and the rest still go.

## Interactive (tty) jobs

A card with **Interactive terminal** on (or a command with `tty: true`) runs under a pseudo-terminal on the agent, with `TERM=xterm-256color` and `COLORTERM=truecolor`; container jobs add `-t -i`. People can take control from the card and type into it (tmux, vim and sudo prompts work). The agent watches for a quiet line that looks like a prompt (a password, `[y/n]`, "press enter"...) and reports it, so Castor can tell people an unattended run is waiting.

Only POSIX agents support this; the dispatcher won't send an interactive job to a Windows agent. Non-interactive jobs get stdin from `/dev/null`, so a tool that reads stdin gets end-of-file at once instead of hanging. See [Jobs and Output](Jobs-and-Output).

## How tools get onto agents

A command that says `tool: <id>` runs in that tool's environment ([Tools](Tools)). The server works out how this agent should get it, and the agent prepares it before running the job:

| The tool has | Agent needs | What the agent does |
| --- | --- | --- |
| `image` | podman or docker | Pulls the image unless it's already present. |
| `build` recipe | podman or docker | Builds it once as `castor-tools/<id>:<hash of the recipe>`; later jobs reuse the image. One build per tag at a time. |
| `host` | the host shell | Runs the tool's `check`. If it fails and the agent was started with `--allow-host-install`, runs the tool's `install` command, then checks again; otherwise the job fails with the install hint. |

Container ways are preferred over the host when the agent has a runtime. The preparation output appears at the top of the job's console. Built tool images carry the `castor.tool` label, and the agent reports which ones it has, so the dispatcher prefers agents that have a tool ready. **Prepare on agents** on a tool's page in the Library builds or pulls it ahead of time.

Never add tools to the agent's own image; that's what tool environments are for.

## Agents from a plugin

Plugins can reach machines a system already manages, such as Salt minions, Puppet nodes or a cloud's machines. With one installed, admins see **Add from a plugin** on the Agents page:

1. Pick the agent type (e.g. **Salt minion**). It shows how many of its machines are agents already, and if its system didn't answer, why.
2. Castor asks the plugin which machines it reaches now. Filter them by name, OS or tag, and tick the ones to bring in. Ones that are already agents are greyed out.
3. Add **tags** of your own on top of the ones their system gives them (Salt grains such as `os:Ubuntu` and `roles:web`), and choose which **projects** they may run.

Each machine is an agent like any other, so everything that applies to agents applies to it: cards pick it by name or tag, **Run on every agent with a tag** includes it, project limits apply, and output, results, artifacts, cancel, playbooks and network segments work the same way. Its card shows its hostname, the agent type and the plugin. The system's tags are refreshed every few minutes, and the ones you added stay.

A machine is online while its plugin runs and lists it. If the plugin is turned off, stops or crashes, or the machine leaves its system, it goes offline, and jobs running on it then are lost. If the system doesn't answer, the card says **System: not answering** with the reason. **Forget agent** removes one from Castor; the machine itself is untouched.

How a job reaches the machine is up to the plugin. With **SaltStack minions**, it's `cmd.run_all` through the Salt master's API, in a directory of its own, with variables passed as environment (never in a command line). Output comes when the job ends, and cancel kills the Salt job. A command's tool is checked on the minion, and installed there if you turned that on.

## SSH hosts

An SSH host works the other way around: the Castor server connects to the machine over SSH, so nothing is installed on it and it doesn't need to reach the server. It appears on the Agents page next to the other agents, with tags and slots, and cards are dispatched to it the same way.

To add one (admins), go to **Agents → Add SSH host**:

1. Give the host, port, username and a name for it. Leave **Generate a key** selected, or paste a private key you already use. A key with a passphrase is decrypted once, and Castor keeps it in its [vault](Security).
2. With a generated key, Castor shows a line to run on the host, which adds its public key to that account's `~/.ssh/authorized_keys`. Until you do, the host shows "Waiting for the key". Castor keeps retrying, or press **Try now**.
3. When it connects, the dialog says so and the host takes jobs.

What a job gets on the host:

- **A job directory**, `<work directory>/<job id>/`. The work directory defaults to `castor-jobs` under the account's home. Host commands run in it, with `$CASTOR_WORK` set to it.
- **Containers, if the host has them.** If podman or docker works for that account, image jobs and [tools](Tools) run there with the job directory at `/work`, as on an agent. The container network defaults to `host`; a command's own `--network` wins. Otherwise commands run in the host's shell (`/bin/sh`), so their tools must be installed there.
- **Variables** go into an owner-only file that the job's script reads and deletes before your command starts. Values never appear on a command line, so they don't show up in `ps`. Variable files are in `.castor/` while the job runs and are removed afterwards.
- **Artifacts:** a command's declared outputs and anything under `artifacts/` are copied back over SFTP to the card.
- **Cancel** stops the job's whole process group (and its container). **Interactive jobs** get a terminal, so Take control works.

### From an Ansible inventory

**Agents → From an inventory** adds many SSH hosts at once from an Ansible inventory: paste it as INI (ranges like `web[01:03]` work), YAML, or what `ansible-inventory --list` prints. Castor reads how to reach each host (`ansible_host`, `ansible_port`, `ansible_user`, from the host and its groups) and nothing else; templated values aren't evaluated, and hosts reached some other way (WinRM, `local`) are skipped and say why. Pick the hosts, a name prefix, a username for hosts with none, and one key for them all (generated, or the one Ansible already signs in with); their groups become tags. With a generated key, Castor shows the line for `authorized_keys` and an `ansible … authorized_key` command that puts it on every host.

A run that read an inventory offers the same on its Output (**Add its hosts**): the [Ansible plugin](Plugins)'s **Ansible inventory** command (a repository's inventory, static or dynamic) and the AWX plugin's **AWX inventory** action. Any command whose output named `inventory` is a list of `{name, host, port, user, groups}` rows does.

### Jump hosts and the SSH config

To reach a host through a bastion, use **Agents → SSH config**. It is one config, shared by every SSH host, in the same format as `~/.ssh/config`:

```
Host bastion
    HostName bastion.example.net
    User jump

Host lab-*
    ProxyJump bastion
    User kali
```

An SSH host's **Host** can then be an alias from it (`lab-web01`). Its port and username can be left empty to take them from the config; when set, they win over it, as `-p` and `-l` do for `ssh`. `ProxyJump` works as in OpenSSH:

- `ProxyJump a,b` goes through `a` and then `b`.
- Each jump host gets its own config: its `HostName`, `User` and `Port`, and its own `ProxyJump` when it's the only jump.
- A jump host without a user signs in with the SSH host's username.

The dialog checks the config as you type and shows the route each SSH host would take. The host's card shows the jump hosts under **Via**. Saving reconnects every SSH host.

Every hop signs in with the SSH host's own key, so add that key to the account on each jump host as well. Each jump host's key is trusted on first use, like the host's, and a changed key stops the connection the same way.

Castor reads the config itself. Only `Host` patterns (with `*`, `?` and `!`), `HostName` (with `%h`), `Port`, `User`, `ProxyJump`, `ConnectTimeout`, `ServerAliveInterval` and `ServerAliveCountMax` take effect. `ProxyCommand`, `Match` and `Include` are refused, because they would run commands or read files on the Castor server. Anything else, such as `IdentityFile` or `ForwardAgent`, is ignored with a note, so you can paste an existing config.

**Host keys** are trusted on first use: Castor remembers the key the host presents the first time it connects. If the key ever changes (the machine was reinstalled, its keys regenerated, or something else answers at that address), Castor stops connecting. The host's card then shows the old and new fingerprints, and an admin has to choose **Review and trust…** before it connects again.

**Settings** (Edit on the host's card, under **More settings**): the work directory, the container network, whether commands may run in the host's shell, whether tools may install themselves on the host, and an on/off switch. Changing tags or slots applies at once. Changing anything about the connection reconnects, and a job running there at that moment is lost.

**Limits.** Each running job uses one SSH channel, plus a few short-lived ones for file transfer and cancel. OpenSSH allows 10 per connection by default (`MaxSessions`), so keep a host's concurrent jobs well below that. If the connection drops, its running jobs are marked lost, as with an agent, and Castor reconnects.

## Concurrency

`--max-concurrency` (default 1) sets how many jobs the agent runs at once. You can also change it, and the tags, under **Edit agent** on the Agents page; that takes effect immediately. When the agent reconnects, the value it sends (`--max-concurrency`) replaces the one stored on the server.

## The Agents page

**Agents** in the navigation lists every agent the server knows, with how many are online. Each card shows:

- the name, `user@hostname`, and a status: `idle`, `busy` (with the number of running jobs) or `offline`;
- **OS**, **Runtimes** (`podman`/`docker` and `host`), **Slots** (running/max), **Projects** (which projects' jobs it may run), **Seen** (when it last connected);
- **Auth**: its token prefix with **Rotate** and **Revoke**, or "shared secret";
- its tags, and for admins **Edit agent** and **Forget agent** (only while it's disconnected).

Below the cards are **Tokens not used yet** and **Recent jobs** (status, command, agent, when queued, duration).

When an agent disconnects, any job it was running is marked **lost** ("agent disconnected"). A server restart marks in-flight jobs lost too ("server restarted"). Run the card again once the agent is back.

## See also

- [Installation](Installation): the in-stack compose agent
- [Tools](Tools) and [Commands](Commands): what agents run
- [Jobs and Output](Jobs-and-Output)
- [Security](Security#agent-authentication)
- [Troubleshooting](Troubleshooting)
