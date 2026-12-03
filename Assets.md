Assets are a project's inventory of what it has found: hosts, services, URLs, domains, users, credentials, shares, files and vulnerabilities, kept as records Castor understands rather than as files. Scans add to them automatically, several tools reporting on the same thing add to one record, Castor records how they're connected (these credentials work on that host, this user is an admin there, this file came from that share), and triggers can run a command or playbook when something new turns up. Anything people or tools merely *mention* (in a comment, a post, a card, a note, output no parser reads, or a picture the AI reads) is suggested, waiting for someone to confirm it.

"Assets" are not "artifacts": artifacts are the files a job uploads ([Jobs and Output](Jobs-and-Output#artifacts)).

![The Assets page](https://raw.githubusercontent.com/emilyastranova/castor/main/.github/assets/screenshots/assets.png)

## Types and identity

Each asset has a type and an **identity key**: anything reported with the same key, in the same project, is the same asset. The types and their fields are built in ([assets.py](https://github.com/emilyastranova/castor/blob/main/server/castor_server/assets.py)); an asset can also hold extra fields with any name.

| Type | Fields | Identity (key) |
| --- | --- | --- |
| Host | `ip` (Address), `hostname`, `os`, `domain`, `status`, `smb_signing` (SMB signing required, yes/no), `smbv1` (yes/no), `mac`, `netbios_name`, `site` (AD site), `roles` (a list: dc, server, workstation, jumpbox, pivot, compromised…), `gateway`, `dns_servers` | The address, or the hostname if there's no address (`10.0.0.5`) |
| Service | `host`, `port`, `proto` (default `tcp`), `name` (Service), `product`, `version`, `state`, `tls`, `cert_subject`, `cert_expires` | `host:port/proto` (`10.0.0.5:445/tcp`) |
| URL | `url`, `status`, `title`, `length`, `content_type`, `webserver`, `tech` (technologies) | The URL |
| Domain | `name`, `ips` (Addresses), `netbios_name`, `forest_root`, `functional_level`, `sid` | The name, lower case |
| User | `username`, `domain`, `enabled`, `groups`, `sid`, `admin_count` (yes/no), `kerberoastable` (has an SPN, yes/no), `spns`, `asreproastable` (yes/no), `privileges` (SeDebugPrivilege…), `ad_description` | `domain\username`, lower case |
| Credential | `username`, `domain`, `kind` (default `password`; also `ntlm_hash`, `kerberos_ticket`, `ssh_key`…), `fingerprint`, `valid_until`, `elevated` (yes/no) | User, kind and a fingerprint of the secret |
| Share | `host`, `name` (Share), `access`, `remark` | `\\host\name`, lower case |
| Vulnerability | `id` (a CVE, a nuclei template, a check), `target`, `title`, `severity` (info, low, medium, high, critical), `cves`, `tool` (Found by), `detail` | `id@target`, lower case (`cve-2021-41773@shop.acme.test`), or just the id when there's no target |
| File | `path`, `name`, `host`, `share`, `size`, `sha256`, `attachment` (Downloaded copy) | The path, lower case: `\\host\share\dir\file` on a share (written that way whether it came as `//host/share/…` or `smb://…`), `host:/path` on a host |

`ip` is accepted as a type name and stored as a host. Hostnames and domain names are lower-cased and lose a trailing dot; addresses are normalised.

Assets are connected by [relationships](#relationships): a service is **on** a host, a credential **works on** it, a user is **admin on** it.

## Where assets come from

### Parsed results (mapped parsers)

After a job's outputs are parsed, results of these parsers are recorded in the card's project:

| Parser | Records |
| --- | --- |
| `nmap.hosts` | Each host that's up (address, first hostname), and a domain for each hostname, linked to it |
| `nmap.services` | Each open port as a service, linked to its host (created if needed) |
| `netexec.smb` | The host with its name, domain, OS, SMB signing and SMBv1, and an SMB service (port 445 unless given) |
| `ffuf.results`, `httpx.results`, `gowitness.results` | Each URL (with its status, title, web server, technologies, favicon hash and certificate), linked to a host already known by that URL's hostname; gowitness's screenshot, certificate and headers become its [evidence](#evidence-screenshots-certificates-headers) |

A parser from the library (one you or the AI wrote) feeds assets too when its output type is `list<host>`, `list<service>`, `list<smb_host>` or `list<url>`: its results are mapped like the built-in of that type. See [Parsers](Parsers).

### Lines a command says what they are

Generic parsers (`lines`, `regex`) produce plain text; a command's output says what each line is with `asset:` ([Commands](Commands#outputs)), and the lines become assets:

| `asset:` | A line like | Records |
| --- | --- | --- |
| `host` | `10.0.0.5` or `dc01.corp.local` | A host |
| `domain` | `api.acme.example` | A domain |
| `url` | `https://acme.example/login` | A URL |
| `service` | `10.0.0.5:3389` | A service, on its host |
| `share` | `10.0.0.5 SYSVOL READ` | A share with its access, on its host |
| `login` | NetExec's `SMB 10.0.0.5 445 DC01 [+] corp\alice:… (Pwn3d!)` | A credential that **works on** that host and its service (with the protocol and port), the user it **belongs to**, and with Pwn3d! that user **admin on** the host; the secret is kept only if the line shows it unmasked |
| `vulnerability` | nuclei's `[template] [http] [critical] https://… `, a line with a CVE, or a check name | A vulnerability with its severity and target (the card's `target`/`host`/`url`/`image` argument when the line doesn't say), which **affects** the URL, service or host it was found on when that's known |
| `file` | `\\10.0.0.5\Finance\q3.xlsx`, `//10.0.0.5/SYSVOL/…/Groups.xml [size:1234]` (NetExec's spider), or `/etc/passwd` | A file **on** its share (and the share on its host), or on the card's target host |
| `download` | the same | A file **downloaded from** its share or host; when the job kept a file of the same name as an artifact, the asset links to that **Downloaded copy** |

The built-in commands use them: subfinder and dnsx (domains, hosts), NetExec shares and logins, nuclei, trivy, testssl, ssh-audit and the HTTP security headers check (vulnerabilities).

Each batch writes one entry to the timeline ("Found 3 hosts and 5 services", feed kind Assets), and one for new relationships ("Found 4 relationships (works on ×3, admin on ×1)").

**Collect from past results** (shown while the inventory is empty; **Look through past notes and results** under Suggested) records assets from every result the project's jobs already produced, oldest first, and suggests what the project's comments, posts, cards and notes already mention. Triggers don't fire for these.

### Mentioned anywhere: suggestions

Whatever is mentioned but not reported by a tool becomes a **suggested** asset:

- **Comments, timeline posts, card descriptions and pinned notes**, when they're saved or edited.
- **Job output no parser read** (a command without outputs, or whose outputs aren't assets): its stdout, without the command line itself.
- **Pictures**, when the project turns on **Read pictures for assets with AI**: screenshots and images added to cards, comments, posts and notes, and image artifacts, go to the **Assets** model chain (Settings → [AI](AI)), which lists what it can read in them. Off by default, since the picture leaves Castor for the AI provider; it needs a model that reads images.

From text, Castor picks out IPv4 addresses (not loopback, broadcast or masks, nor ranges like `10.0.0.0/24`), domain names with a real top-level domain (not file names like `scan.xml`, nor tools' own sites like `nmap.org`), URLs, `host:port`, `\\host\share`, `DOMAIN\user` and CVE ids. It runs on the server; nothing is sent anywhere. Turn it off per project with **Suggest assets that are mentioned** (the project's **Edit project** dialog; on by default).

Suggested assets stay apart: they're not in the inventory, search, asset arguments or triggers. The **Suggested** tab lists them with where they were mentioned and the words around it (a link to the comment, post, card, note, run or picture). **Confirm** puts one in the inventory (to triggers it's new); **Dismiss** hides it, and later mentions don't bring it back. **Confirm all shown** and **Dismiss all shown** act on the filtered list; **Show dismissed** lists the dismissed ones to restore. A tool's results or a person adding the same thing confirms a suggestion by itself, and confirms a dismissed one too. The timeline says "Spotted 2 hosts to confirm in a comment".

**Sort with AI** (when an AI model is set up) helps with a long list. Give it optional **guidance** in your own words ("only 10.40.0.0/16 and acme.local are ours; vendor, CDN and tool sites are noise"; kept for the project in your browser) and press **Sort**: the AI reads the suggestions shown (up to 200; filter to sort the rest), where each was mentioned and the project's scope, and marks each **Likely real**, **Likely noise** or **Not sure**, with a short reason. Likely real ones move to the top. It only advises: **Confirm N likely real** and **Dismiss N likely noise** act on its picks after you check them, or decide one by one. The words around each mention are sent with secret-looking values (after `password:`, `token=`…) replaced. It uses the **Assets** chain (Settings → [AI](AI)), or Default.

### Confidence

Every observation carries how sure its source is, and the asset keeps the best: a person (added, set, imported or confirmed by hand) 100, an import 90, a tool's parsed results 85, a mention in writing 50, a picture the AI read 45, a run's raw output 40. The asset dialog shows it in words ("Confirmed by a person", "From a tool's results", "Mentioned"), and each history entry its source, with the words around a mention.

### By hand

- **Add** opens "Add an asset": pick a type and fill in its fields (identity fields are marked `*`). A credential also takes a **Secret (password, hash or key)**.
- **Import** takes one value per line (or comma separated) as Hosts (addresses), Hosts (addresses or hostnames), Domains, URLs or Users. Values that can't be identified are skipped and listed.
- In an asset's dialog you can write a **Description** (markdown, with @mentions and pasted pictures: what it is, who owns it, why it matters), **Set** a field by hand (the identity fields can't change) or **Remove** the asset. Rows with a description show a notes mark; search finds words in descriptions, and addresses or names mentioned in one are suggested like any other mention.

Viewers can look but not add, import, edit or remove.

## Merging

Every report is an **observation**: which source said what (a parser on a job and card, an import, a person, a mention), and when. The asset's fields are the merge of all of them, the newest value winning. When a tool reports a different value than the current one, the asset dialog keeps it as "also seen: … from …", so conflicts are visible rather than lost. Its label is the richest one seen (`10.0.0.5 · dc01.corp.local` beats `10.0.0.5`). It keeps when it was **first seen** and **last seen**.

**The same machine by name and by address** is one host. A host recorded by its name (`web01.corp.local`) and later reported with its address and that name is folded into the host at that address, and the services and shares recorded on the name move onto the address. A report by name alone goes to the host already known by that name.

**By hand**: in an asset's dialog, **Same as…** merges it into another asset of the same type that you pick: its observations, links, trigger history and values move over and it's removed.

## The Assets page

**Assets** in the navigation opens the current project's assets (`/projects/<id>/assets`). It has seven tabs, **Inventory**, **Gallery**, **Changes**, **Reachability**, **Suggested** (with the number waiting), **Relationships** and **Triggers**.

The Inventory tab shows:

- the project's **Scope** (see below), with **Edit scope**,
- a chip per type with its count, and **All**, then **Not seen** (only what the latest run that covered it didn't find),
- **Import** and **Add**,
- the filter box, then the table: with one type picked, a column per field of that type; with **All**, the type and a Details summary; then each asset's links and when it was last seen.

Click a row for the asset dialog: whether it's **In scope** or **Outside scope**, **What's known** (each value with its source, card link and age, plus other values seen), the secret for credentials, its **Evidence** (see below), a file's **Downloaded copy**, its **Relationships**, **Triggered runs** and its **History** (see [One picture from many runs](#one-picture-from-many-runs)). An asset a run covered and didn't find shows **Not seen since …** at the top and a *not seen* tag in the table.

### Choosing several

Tick the box at the start of a row to choose assets, on the Inventory and Suggested tabs. Shift-click ticks a range, the box in the table's header chooses everything shown, and once something is chosen a click on a row (or Ctrl/Cmd-click at any time) chooses it instead of opening it. A bar at the bottom acts on what's chosen:

- **Copy**: their names, one per line.
- **CSV** (Inventory): a download with each one's type, name, fields, scope groups and when it was last seen.
- **Delete** (Inventory): asks first, then removes them with their history, relationships and evidence, as one entry in the feed. A run that finds one again records it as new.
- **Confirm** and **Dismiss** (Suggested), or **Restore** while showing the dismissed ones.

**All N** chooses everything listed, and Esc or the × clears the choice. Over the API it's `POST /api/projects/{id}/assets/delete` with `{"ids": [...]}` (MCP `delete_assets`).

### Filtering

The filter box takes the same syntax the server's `parse_where` reads:

| You type | Matches assets where |
| --- | --- |
| `windows` | the word appears in the label, key or any field |
| `field:value` | text contains the value; yes/no and numbers match exactly; a list contains it |
| `field=value` | the field equals the value |
| `field!=value` | it doesn't (or isn't set) |
| `field>n`, `>=`, `<`, `<=` | compared as numbers |
| `title:"Sign in"` | quoted values can have spaces |
| `valid_on:dc01` | it has that [relationship](#relationships) to an asset whose name says `dc01` (`*` for any); each kind works by its name or its reverse (`accepts`, `has_admin`, `gave`, `affected_by`…), `linked:` for any kind |
| `has_admin!=*` | it has no such relationship |

Several terms must all match. Examples:

```text
smb_signing:false            hosts that don't require SMB signing
port:445                     SMB services
port>1000 name:http          web services on high ports
os:windows domain:corp       Windows hosts in the corp domain
status=200                   URLs that answered 200
accepts:*                    hosts some credential works on
has_admin:svc_backup         hosts svc_backup is an admin on
valid_on:10.0.0.5            credentials that work on 10.0.0.5
affected_by:*                what a vulnerability was found on
```

## One picture from many runs

Every run that reports assets adds to the same inventory, whichever card, playbook or agent it came from: two port scans of overlapping ranges, a probe per subnet, a rescan a week later.

**History.** An asset's dialog lists what each report did, newest first: **New** (with what it reported), **Changed** (`version 1.24 → 1.26`, a field reported for the first time shows as `title: Login`), **Seen** (reported again, nothing different), **Not seen**, **Still not seen** and **Back**. Each line names the source, the card it ran on, the agent it ran through and when.

**Not seen.** A finished, successful run also records what it covered and didn't find, which is different from never having looked. What it covered is the card's targets (its `targets`, `hosts`, `url`… arguments, with target lists and assets expanded, minus its `exclude`); a scan of 10.0.1.0/24 says nothing about 10.0.2.5. Only these say what they didn't see:

| Results | Speak for | Covered when |
| --- | --- | --- |
| `nmap.hosts` | hosts | the host is in the targets. Not for scans with `--open`, which only list hosts with an open port. |
| `nmap.services` | services | the host is in the targets and the scan tried the port (nmap's own record of the ports it scanned, or the card's `ports`); a scan of port 445 says nothing about port 22 |
| `httpx.results` | a host's root URL | the host is in the targets and didn't answer at all (httpx tries https before http, and doesn't look at paths ffuf found) |

A failed or cancelled run says nothing, and parsing a run again doesn't record it twice. The asset stays in the inventory; the next run that sees it brings it back. The feed says "Didn't see 1 service it covered, seen before".

**Changes tab.** Everything that changed in the project over a range (the last day, week, 30 or 90 days, or between two dates): new assets, changed values, what went unseen and what came back, grouped by day. Filter by type, scope group, the command that saw it and the agent it ran on, and by kind (**New**, **Changed**, **Not seen**, **Back**, each with its count). **CSV** downloads what's shown. The same is `GET /api/projects/<id>/assets/changes?since=…` and the MCP tool `asset_changes`.

## Reachability: what each segment reaches

Give agents a **network segment** ([Agents](Agents#network-segment-vantage-point)) and every run on them records where it looked from. The **Reachability** tab is the matrix: a row per host, service, URL or share, a column per segment, and in each cell that segment's latest word: **Reached** (with what it saw: a service's state, product and version; a page's status, title, server and certificate) or **Not reached** (a run from there covered it and didn't find it),, or a dash when nothing from there looked. What the segments disagree on is marked: values in a different colour, and "differs: reach, version…" under the asset. Filter by type, words and `field:value`, scope group, or **Only differences**.

It builds up from ordinary runs too, not only from scans made for the purpose. To compare one scan from everywhere, run a card on every agent with a tag (`all` agents with the tag) and click **Compare by segment** on the card's Output tab: the tab opens showing only that fan-out's results (**One fan-out run**, × to show everything).

Not being reached from one segment isn't the same as being gone: a service only ever seen from the server VLAN that a guest-network scan doesn't find shows as **Not reached from this segment** in its history and doesn't get *not seen*. It's *not seen* when a segment that used to reach it no longer does. The asset dialog shows **Seen from** (each segment, reached or not) when more than one segment has looked, and each History line names the segment.

### Segmentation rules and findings

**Segmentation rules** (above the matrix) say what a segment must not reach: a name, the segment, a type, a scope group (or any), optional `where` terms, and a severity, e.g. "Management from the guest network: Guest must not reach services in Management, high". When a run from that segment reaches a matching asset, Castor records a **finding**: a vulnerability asset (tool `segmentation`, the rule's severity, titled "*rule*: *segment* reaches *asset*") that affects it. Findings go to the feed ("Found 1 vulnerability"), fire triggers on new vulnerabilities, and go into reports like any other. Rows that break a rule come first in the matrix, marked with the rule. **Check now** applies the rules to what runs already saw (after you add or change a rule). Over the API and MCP: `reachability`, `get_segmentation`, `set_segmentation`, `check_segmentation`.

## Evidence: screenshots, certificates, headers

Some tools capture more than text. A URL asset keeps what they captured as its **evidence**, with the card, run and agent it came from:

- **Screenshots.** The newest is shown large in the asset dialog, with every earlier one listed beside it. Click one, or **Compare**, to see two side by side (pick either from the list; click a picture for full size).
- **Certificate.** Subject, issuer, names, validity, protocol and cipher, as last seen. A new one is kept only when it differs.
- **Response headers.** As last seen, kept again only when they change.
- **Files** a parser said belong to the asset.

Pictures and files stay when the card that took them is deleted.

**Looks.** Each screenshot gets a perceptual hash, its *look*. Two screenshots of the same page match even when a clock or a session id on it changed. The URL's **Look** only changes when a new screenshot looks different, so:

- its History and the **Changes** tab say **looks different** (Changes shows the before and after pictures);
- a trigger can run on it: asset type URLs, **changes**, with the condition **Look** *changed*;
- the earlier screenshot that looked different is marked *looks different* in the list.

### The Gallery

The **Gallery** tab shows every asset with a screenshot as a grid of its newest one, grouped by look: the same login page on 40 hosts is one group ("40 look alike"), and pages that look like nothing else come last, under **On their own**. Each picture shows its status code and title, and *not seen* if a later run didn't find it. Filter with the same words and `field:value` terms as the inventory (`status=200`, `title:login`, `tech:wordpress`), by scope group, or **Not seen**. Click a picture to open the asset.

### GoWitness

The built-in **gowitness screenshots** command (`gowitness-screenshots`, tool `gowitness`, image `docker.io/leonjza/gowitness`) loads each target in headless Chrome. Its `targets` are URLs, hosts or `host:port` pairs (bare hosts are tried over http and https on 80 and 443; an httpx probe's URLs work well). Its `pages` output (`gowitness.results`) records each page as a URL asset with its screenshot, certificate and headers. Default ports are left out, so `https://app:443` and httpx's `https://app` are one asset.

A parser of your own can do the same: a `list<url>` row with `screenshot` (an artifact's name; write pictures under `{{ work }}/artifacts/`), `certificate`, `headers` or `files` keeps them as evidence. See [Commands](Commands).

## Relationships

A relationship says how two assets are connected, read from either end:

| Kind | From → to | Reads |
| --- | --- | --- |
| `on` | service, share or URL → host; file → share or host | "on" / "has" |
| `resolves_to` | domain → host | "resolves to" / "resolved from" |
| `valid_on` | credential → host, service, URL or share | "works on" / "accepts" |
| `admin_on` | user or credential → host or service | "admin on" / "has admin" |
| `belongs_to` | credential → user | "belongs to" / "has credential" |
| `downloaded_from` | file → share, host, URL or service | "downloaded from" / "gave" |
| `affects` | vulnerability → host, service, URL or domain | "affects" / "affected by" |
| `joined_to` | host → domain | "joined to" / "has computer" (details: `role`) |
| `dc_of` | host → domain | "domain controller of" / "has domain controller" (`site`, `is_pdc`) |
| `in_domain` | user or credential → domain | "account in" / "has account" (`role`: standard_user, domain_admin, service_account) |
| `trusts` | domain → domain | "trusts" / "trusted by" (`type`: parent_child, tree_root, external, forest; `direction`; `transitive`) |
| `session_on` | user or credential → host | "has a session on" / "has a session of" (`session_type`: interactive, rdp, network, service; `logon_id`) |
| `authenticates_to` | user → host or service, credential → service | "authenticates to" / "authenticates" (`protocol`: Kerberos, NTLM, LDAP) |
| `uses_dns` | host → host | "uses DNS server" / "DNS server for" (`order`: primary, secondary) |
| `routes_via` | host → host | "routes through" / "gateway for" (`interface`, `network`) |
| `related` | any two | "related to" |

Each keeps where it came from (a tool's results on a card, or the person who noted it), when it was first and last seen, details (the protocol and port a login worked over) and a note. The details in brackets are the ones Castor offers to fill in when you add one by hand; any others can be recorded through the API. Use a specific kind rather than `related` with a description in its details: specific kinds read properly both ways, are checked against the types they connect, filter (`has_domain_controller:*`, `has_a_session_of:alice`) and can trigger runs.

**From results**: nmap, NetExec, httpx and ffuf put services and URLs on hosts and domains resolving to them; a NetExec login records where the credential worked, whose it is and who is admin; files listed or downloaded from shares are on or downloaded from them; a vulnerability affects what it was found on (see the tables above).

**By hand**: in an asset's dialog, **Relationships** → **Add**: pick how it relates ("works on", "accepts", "admin on"…, only the kinds that fit its type) and the other asset, with an optional note (how you know). The link-off button removes one; a tool that reports it again adds it back. Viewers can look but not change them.

**The Relationships tab** lists every relationship between confirmed assets, newest first, with a chip per kind and its count, and a search box (asset names, the kind, notes, details). **Graph** shows the same as a graph: each asset a circle coloured by type, each relationship an arrow. Drag the background to move around, scroll to zoom, drag a circle to move it; click one to highlight what it's connected to and list it, double-click (or **Open**) to open it. An asset's dialog has **Graph** to show it there. The graph fills the window below the tabs. The names button in its controls cycles through **Names when zoomed in** (the default: shown at 75% zoom or closer), **Names always** and **Names off**; a hovered or selected asset and its neighbours always show theirs, and only names on screen are drawn. Your choice is kept in your browser.

Relationships between assets that are only suggested stay out of the list, the feed and triggers until both ends are confirmed.

## Scope

A project's scope is what you're allowed to touch: addresses, CIDR ranges and domains (a domain covers its subdomains, so `corp.local` includes `dc01.corp.local`), in **named groups** such as Internal, External, Sensitive or OT, plus **exclusions**, which win over every group. Set it with **Edit scope**: each group has a name and its entries, one per line; **Add a group**, or one of the quick names (+ External, + OT…), adds another; **Excluded (from every group)** takes the exclusions.

```text
Internal:   10.20.0.0/16
            corp.local
External:   203.0.113.0/24
            acme.example
Sensitive:  10.20.5.0/24
Excluded:   10.20.99.0/24
```

An asset is in scope when one of its addresses or names (a host's address or hostname, a service's or share's host, a domain's name, a URL's hostname) matches an entry in any group and none matches an exclusion. It can be in several groups (a host in `10.20.5.0/24` above is Internal and Sensitive). With no scope set, nothing is in scope. A scope from before groups shows as one group called "Scope".

On the Assets page the scope bar shows each group: click a group to show only what's in it, or **Outside scope** for what's in none (click again for everything). A short scope shows every entry in the bar; a long one shows each group's first entry and how many more, and how many are excluded. **All N** (or **Check**, for a short scope) opens the whole scope: type to find entries, or type an address, hostname or URL to see whether it's in scope, in which groups, through which entries, or which exclusion takes it out. Each group there has **Show its assets** and a copy button. Over the API and MCP: `GET /api/projects/<id>/scope/check?q=…`, `check_scope`. Each row in the inventory shows its groups, and the asset dialog says **In scope: Internal, Sensitive**.

**Adding to the scope from an asset**: when an asset's dialog says **Outside scope · Add to scope**, click it to pick what to add (just this address, its /24 network, the name and its subdomains, or its parent domain) and the group (an existing one or a new one), then **Add to scope**. If an exclusion still covers it, Castor says so.

It is stored in the project's settings (`settings.scope`: `groups` and `exclude`). The scope only decides whether triggers run by themselves; it doesn't stop you running anything.

## Triggers

A trigger runs a command or a playbook when an asset of some type is found or changes, or gets a new relationship. Create one on the Triggers tab with **New trigger**:

| Part | Choices |
| --- | --- |
| Name | e.g. "Sweep new hosts" |
| When | an asset type, and **is found (new)**, **changes**, **is found or changes**, **gets a new relationship** (then the **Relationship**, e.g. "works on", and **With**, the other end's type) or **isn't seen any more** (a run that covered it didn't find it: a port that closed, a host gone quiet) |
| Only if (all of these) | conditions on the asset's fields: is, is not, contains, is set, is empty, >, <, ≥, ≤, and **changed** (this report changed it: **Look** changed is "the page looks different") |
| Run | **A command** or **A playbook** from the library, with its arguments or inputs |
| Guards | **Once per asset** (default on), **At most per hour** (default 20, up to 1000), **Enabled** |

Argument values can use the asset: `{{ asset.ip }}`, `{{ asset.port }}`, `{{ asset.key }}`, `{{ asset.label }}` or any field. A value that is only the placeholder gets the field's raw value (a list stays a list); inside other text it is filled in as text, e.g. `http://{{ asset.host }}:{{ asset.port }}/`.

A relationship trigger also has the asset at the other end, `{{ other.ip }}`, and the relationship's details, `{{ link.protocol }}`, `{{ link.port }}`, `{{ link.note }}`. For example, "when a credential works on a new host, list that host's shares": asset type Credentials, **gets a new relationship**, **works on**, with **Host**, running `netexec-shares` with `targets` = `{{ other.ip }}`. It fires once for each new host the credential works on (**Once per relationship**), and the scope is checked on the host.

What happens when a trigger matches (`fire_triggers`, `run_fire`):

- **Inside the scope**, it starts at once. A command becomes a new command card in the project's In Progress column (or To Do if there's none), titled "*trigger*: *asset*", tagged `trigger`, and is queued. A playbook starts a run, with the playbook's defaults for inputs you left empty.
- **Outside the scope** (or with no scope), it waits. The project's people (or only the trigger's or project's approver groups, when it has them: see [Groups](People-and-Notifications#groups)) get a notification ("… wants to run on …"), chat channels with the `approval` event are alerted ([Alerts](Alerts)), it shows in Needs attention on Home and under **Waiting for approval** on the Triggers tab, with **Run** and **Skip**.
- **Once per asset** skips assets the trigger already started, waits on or was skipped for (for a relationship trigger, **Once per relationship**: the same pair).
- Over the hourly limit, the match is recorded as limited and doesn't run.

**Recent runs** on the Triggers tab lists each match with its state (started, waiting, failed, limited, skipped) and **Open card** or **Open run**. A trigger that fails to start (a missing command, bad arguments) records why.

## Assets as command arguments

A string or list argument of a library command can take its values from the project's assets instead of being typed. In the argument's list picker choose **From assets…** ("Use the project's assets"):

- **Assets**: the type (Hosts, Services…),
- **Where (optional)**: a filter in the syntax above, e.g. `smb_signing:false port:445`,
- **Value to use**: which field goes in (a host's Address by default, or **Identity (key)**).

The dialog previews what matches now. The card keeps the query, not the values: each run uses the assets as they are at that moment ("Hosts where smb_signing:false → Address · 12 now"). Through the API the argument value is:

```json
{"assets": {"type": "host", "where": "smb_signing:false", "field": "ip"}}
```

See [Cards](Cards#command-arguments).

## Credentials and the vault

A credential's secret (password, hash or key) is encrypted with the vault key and stored apart from its fields; only a fingerprint (the first 12 hex characters of its SHA-256) is kept in `fields`, so the same user with a different password is a different credential. The asset dialog shows `••••••••` and a **Reveal** button for operators; revealing is recorded in the project's activity ("Revealed the secret of …"). Search never looks inside secrets. See [Variables and the Vault](Variables-and-the-Vault) for the vault key.

## See also

- [Parsers](Parsers)
- [Jobs and Output](Jobs-and-Output)
- [Cards](Cards)
- [Playbooks](Playbooks)
- [Alerts](Alerts)
- [Variables and the Vault](Variables-and-the-Vault)
