A **route** is the way to a network your agents can't reach on their own: through a jumpbox over SSH, a SOCKS proxy on a box you got into, an HTTP proxy, or several of those in a row. Pick a route on a card and Castor gets that card's traffic there. It brings the chain up on the agent, checks every hop, and sends the tool through it in the way that tool takes best. Nothing about the route is written into the card's command, and its passwords and keys stay in Castor's vault.

Open **Routes** in the navigation rail.

## Making a route

Click **New route**, name it, and build **The way through** from the agent outwards. Each hop is reached through the one before it, and the last one reaches the targets:

| Hop | What it is | Signs in with |
| --- | --- | --- |
| **SSH jump** | A jumpbox | A key (Castor makes one, or you paste yours) or a password. A user is required. |
| **SOCKS5** | A SOCKS5 proxy | Nothing, or a user and password |
| **HTTP proxy** | An HTTP proxy that allows `CONNECT` | Nothing, or a user and password |
| **SOCKS4** | An older SOCKS4(a) proxy | A user id at most |

Click a hop in the chain to edit it; **+** on a link inserts a hop there, and the arrows move it. A hop's **Host** is the address *as the hop before sees it*: an SSH hop's `127.0.0.1:1080` is a proxy on the jumpbox itself.

For an SSH hop that signs in with a key, Castor makes an ed25519 key when you save and shows its public half: put that line in `~/.ssh/authorized_keys` for the hop's user on that host. A pasted key is decrypted with its passphrase and kept in the vault. Nobody can read a hop's password or private key back, not even admins. The API returns `has_secret` and the public key only.

Admins with [SSH hosts](Agents#ssh-hosts) can click **From an SSH host**: its jump hosts (from the shared SSH config) and the host itself become SSH hops, signing in with the host's key and keeping the host keys Castor already trusts.

### How jobs use it

- **Names resolved at the far end** (the default): the last hop looks names up, so internal names work and no lookup leaks from where the agent is. **Names resolved here**: the agent looks them up first.
- **Only through the route** (on by default): jobs run in a container whose only way out is the route. Anything that can't go through it (UDP, pings, a tool that ignores proxies) is dropped, not sent from the agent's own network. A command in an agent's shell can't be held to that, so it's refused: give the card an image or a tool (a shell card offers Debian and Alpine). Turn it off to let shell commands use the route on a best-effort basis.
- **Seen from (vantage point)**: what jobs through the route find is recorded as seen from here (the route's name if empty), so [Assets → Reachability](Assets#reachability-what-each-segment-reaches) compares routes the way it compares agents' segments.
- **Projects**: the projects whose cards, runs and defaults may use it. A route reaches into a client's network, so keep it to theirs. Only admins make routes for every project.

### Which agents can use it

A proxy is often only reachable from some agents: the one on the client's VPN, the one in that network segment. **Any agent** (the default) lets every agent use the route. **Only some agents** limits it to the agents you pick, and to agents with any of the tags you give (**Agents tagged**), so tag the boxes on the VPN `vpn-acme` and new ones are covered when they get the tag. The line below says which agents that comes to now.

Jobs on the route then only go to those agents: a card's runs, the steps of a playbook run, an HTTP action's sending agent, and **Every agent tagged …** cards and runs, which start only on the agents the route works from. A card's **Agent** list (and **Run playbook**'s) offers only those agents. A card set to an agent the route doesn't work from says so under **Agent** and waits until that changes. **Test it** picks one of them, and an agent's own route has to be one it may use. Renaming an agent tag renames it in routes too.

## Testing it

**Test it** has an agent bring the route up and try it hop by hop. The chain shows each hop's time, or the hop where it breaks and why: *it refused the key for ops*, *timed out connecting*, *couldn't reach 10.0.0.5:1080 from there: connection refused*. **Then reach** tries a `host:port` beyond the last hop too. The result stays on the route, and its line in the list says how it's doing: up on which agents and with how many jobs, broken at which hop, or when it last worked.

## Host keys

An SSH hop's host key is trusted the first time an agent reaches it, like an SSH host's. You can also pin it ahead of time (**Pin its key**, a line from `ssh-keyscan`). If the hop later shows a different key, the route stops at that hop. The hop shows the trusted and new fingerprints, and the route's maker and admins are notified. Jobs on it wait until someone checks the change with whoever runs the host and clicks **It's the right machine: trust the new key**. Checking the new key never sends the hop a password or key.

## Choosing a route

- **A card**: **Network route** under the agent, in the card's command settings. The project's default, **Direct**, or a route. Below it, Castor says how the card's runs would go through it, or why they can't (*nmap's SYN scan can't go through a route (use -sT -Pn: a connect scan)*), before you run anything.
- **A playbook run**: **Network route** in **Run playbook**, for the steps that don't name their own. A step can name one in its YAML, `route: DMZ through jump01` (or `route: none`); see the [playbook spec](https://github.com/emilyastranova/castor/blob/main/docs/PLAYBOOK_SPEC.md).
- **A project**: **Default network route** in the project's settings.
- **An agent** (admins): **Network route** under **Edit agent**. Everything it runs goes through it, and a card's own route is chained after it, for an agent that only gets out through a jumpbox.

A card whose route is deleted, isn't for its project, or has a changed host key waiting doesn't run. It never goes direct by mistake. Deleting a route in use asks first and lists what uses it.

A card that goes through a route to targets outside the project's [scope](Assets#scope) waits for a person to approve it, like a card that asks before each run.

## How each tool goes through

Castor picks the best way the tool takes, from what its [tool](Tools#network-routes) says:

| Way | What happens | For |
| --- | --- | --- |
| **Its own proxy setting** | The tool gets its flag, such as `-proxy …` | httpx, nuclei, ffuf, subfinder, dnsx, curl |
| **Proxy variables** | `ALL_PROXY`, `HTTPS_PROXY` and `HTTP_PROXY` point at the route | curl, most HTTP clients, shell commands |
| **proxychains** | Every connection the program makes goes through the route. In a container, Castor adds proxychains to the tool's image once. | nmap, NetExec, ssh-audit |
| **Everything in its network** | The job's container shares the route box's network, where every TCP connection and name lookup goes through the route whatever the tool does | anything else in a container |

The card's run shows which way it took (**through DMZ · proxychains** above the output), and its log says it too.

Some things can't go through a SOCKS or SSH chain: UDP, ICMP and raw packets. Castor refuses them with the reason rather than letting them out from the agent's own network: nmap's SYN, UDP and other raw scans, ping sweeps and OS detection; ping, traceroute, masscan and the like. Through a route, nmap runs a connect scan without pings (`-sT -Pn`, added by its command) under proxychains, which reports closed ports truthfully. Sending every connection through would make every port look open.

When a tool in the route box looks a name up, it gets a stand-in address (from 198.18.0.0/15) that turns back into the name when it connects, so the far end resolves it. Castor puts the names back into the parsed results, so Assets says `intranet.lab`, not `198.18.0.1`.

## On the agent

An agent with podman or docker runs each route in a **route box**: a small container (the built-in `castor-route` tool, built the first time it's needed) that holds the chain, OpenSSH for SSH hops, and the rules that keep the route's jobs inside it. It needs `NET_ADMIN` in its own network namespace, not on the host. The box starts when a job needs the route, is shared by every job on it, and stops a minute and a half after the last one. An agent without a container runtime runs the chain itself, for shell commands only, and needs `ssh` installed for SSH hops. On a shared machine, prefer an agent with a container runtime.

Agents from before Castor 1.13 can't bring routes up; routed cards wait for one that can.

## HTTP actions

An [HTTP action](HTTP-Actions) card with a route is sent through an agent that can bring it up (any one, or the one **Sent from** names), and only through the route.

## Over the API and MCP

`/api/routes` lists, makes, changes and deletes routes (`agents`: `{ids, tags}` limits which agents use it, `null` lets any); `POST /api/routes/{id}/test` tests one; `POST /api/routes/plan` says how a card would go through one. Cards, playbook runs and agents take `route`. Tokens need `routes:read` or `routes:write`. The [MCP server](MCP-Server) has `list_routes`, `get_route`, `create_route`, `update_route`, `delete_route`, `route_usage`, `test_route`, `accept_route_host_key`, `route_from_ssh_host` and `plan_route`, and `route` on `create_card`, `update_card`, `run_playbook` and `update_agent`.

Routes travel in [exports](Import-and-Export): their passwords and keys only under a passphrase.
