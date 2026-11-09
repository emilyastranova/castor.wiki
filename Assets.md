Assets are a project's inventory of what it has found: hosts, services, URLs, domains, users, credentials and shares, kept as records Castor understands rather than as files. Scans add to them automatically, several tools reporting on the same thing add to one record, and triggers can run a command or playbook when something new turns up.

"Assets" are not "artifacts": artifacts are the files a job uploads ([Jobs and Output](Jobs-and-Output#artifacts)).

![The Assets page](https://raw.githubusercontent.com/emilyastranova/castor/main/.github/assets/screenshots/assets.png)

## Types and identity

Each asset has a type and an **identity key**: anything reported with the same key, in the same project, is the same asset. The types and their fields are built in ([assets.py](https://github.com/emilyastranova/castor/blob/main/server/castor_server/assets.py)); an asset can also hold extra fields with any name.

| Type | Fields | Identity (key) |
| --- | --- | --- |
| Host | `ip` (Address), `hostname`, `os`, `domain`, `status`, `smb_signing` (SMB signing required, yes/no), `smbv1` (yes/no), `mac` | The address, or the hostname if there's no address (`10.0.0.5`) |
| Service | `host`, `port`, `proto` (default `tcp`), `name` (Service), `product`, `version`, `state` | `host:port/proto` (`10.0.0.5:445/tcp`) |
| URL | `url`, `status`, `title`, `length`, `content_type` | The URL |
| Domain | `name`, `ips` (Addresses) | The name, lower case |
| User | `username`, `domain`, `enabled`, `groups` | `domain\username`, lower case |
| Credential | `username`, `domain`, `kind` (default `password`), `fingerprint` | User, kind and a fingerprint of the secret |
| Share | `host`, `name` (Share), `access`, `remark` | `\\host\name`, lower case |

`ip` is accepted as a type name and stored as a host. Hostnames and domain names are lower-cased and lose a trailing dot; addresses are normalised.

Assets are linked to each other: a service or URL is **on** a host, and a domain **resolves to** a host (a third kind, a credential **valid on** a host, exists in the model but nothing creates it yet). The asset dialog shows links both ways ("on" / "has").

## Where assets come from

### Parsed results (mapped parsers)

After a job's outputs are parsed, results of these parsers are recorded in the card's project:

| Parser | Records |
| --- | --- |
| `nmap.hosts` | Each host that's up (address, first hostname), and a domain for each hostname, linked to it |
| `nmap.services` | Each open port as a service, linked to its host (created if needed) |
| `netexec.smb` | The host with its name, domain, OS, SMB signing and SMBv1, and an SMB service (port 445 unless given) |
| `ffuf.results`, `httpx.results` | Each URL, linked to a host already known by that URL's hostname |

A parser from the library (one you or the AI wrote) feeds assets too when its output type is `list<host>`, `list<service>`, `list<smb_host>` or `list<url>`: its results are mapped like the built-in of that type. Generic parsers such as `lines`, `regex` and `text` don't create assets. See [Parsers](Parsers).

Each batch writes one entry to the timeline ("Found 3 hosts and 5 services", feed kind Assets).

**Collect from past results** (shown while the inventory is empty) records assets from every result the project's jobs already produced, oldest first. Triggers don't fire for these.

### By hand

- **Add** opens "Add an asset": pick a type and fill in its fields (identity fields are marked `*`). A credential also takes a **Secret (password, hash or key)**.
- **Import** takes one value per line (or comma separated) as Hosts (addresses), Hosts (addresses or hostnames), Domains, URLs or Users. Values that can't be identified are skipped and listed.
- In an asset's dialog you can **Set** a field by hand (the identity fields can't change) or **Remove** the asset.

Viewers can look but not add, import, edit or remove.

## Merging

Every report is an **observation**: which source said what (a parser on a job and card, an import, a person), and when. The asset's fields are the merge of all of them, the newest value winning. When a tool reports a different value than the current one, the asset dialog keeps it as "also seen: … from …", so conflicts are visible rather than lost. Its label is the richest one seen (`10.0.0.5 · dc01.corp.local` beats `10.0.0.5`).

## The Assets page

**Assets** in the navigation opens the current project's assets (`/projects/<id>/assets`). It has two tabs, **Inventory** and **Triggers**.

The Inventory tab shows:

- the project's **Scope** (see below), with **Edit scope**,
- a chip per type with its count, and **All**,
- **Import** and **Add**,
- the filter box, then the table: with one type picked, a column per field of that type; with **All**, the type and a Details summary; then each asset's links and when it was last seen.

Click a row for the asset dialog: whether it's **In scope** or **Outside scope**, **What's known** (each value with its source, card link and age, plus other values seen), the secret for credentials, **Linked** assets and **Triggered runs**.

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

Several terms must all match. Examples:

```text
smb_signing:false            hosts that don't require SMB signing
port:445                     SMB services
port>1000 name:http          web services on high ports
os:windows domain:corp       Windows hosts in the corp domain
status=200                   URLs that answered 200
```

## Scope

A project's scope is the list of what you're allowed to touch: addresses, CIDR ranges and domains (a domain covers its subdomains, so `corp.local` includes `dc01.corp.local`), plus exclusions, which win. Set it with **Edit scope** ("In scope" and "Excluded", one per line):

```text
In scope:   10.20.0.0/16
            corp.local
Excluded:   10.20.99.0/24
```

It is stored in the project's settings (`settings.scope`). An asset is in scope when one of its addresses or names (a host's address or hostname, a service's or share's host, a domain's name, a URL's hostname) matches an included entry and none matches an exclusion. With no scope set, nothing is in scope.

The scope only decides whether triggers run by themselves; it doesn't stop you running anything.

## Triggers

A trigger runs a command or a playbook when an asset of some type is found or changes. Create one on the Triggers tab with **New trigger**:

| Part | Choices |
| --- | --- |
| Name | e.g. "Sweep new hosts" |
| When | an asset type, and **is found (new)**, **changes** or **is found or changes** |
| Only if (all of these) | conditions on the asset's fields: is, is not, contains, is set, is empty, >, <, ≥, ≤ |
| Run | **A command** or **A playbook** from the library, with its arguments or inputs |
| Guards | **Once per asset** (default on), **At most per hour** (default 20, up to 1000), **Enabled** |

Argument values can use the asset: `{{ asset.ip }}`, `{{ asset.port }}`, `{{ asset.key }}`, `{{ asset.label }}` or any field. A value that is only the placeholder gets the field's raw value (a list stays a list); inside other text it is filled in as text, e.g. `http://{{ asset.host }}:{{ asset.port }}/`.

What happens when a trigger matches (`fire_triggers`, `run_fire`):

- **Inside the scope**, it starts at once. A command becomes a new command card in the project's In Progress column (or To Do if there's none), titled "*trigger*: *asset*", tagged `trigger`, and is queued. A playbook starts a run, with the playbook's defaults for inputs you left empty.
- **Outside the scope** (or with no scope), it waits. The project's people get a notification ("… wants to run on …"), chat channels with the `approval` event are alerted ([Alerts](Alerts)), it shows in Needs attention on Home and under **Waiting for approval** on the Triggers tab, with **Run** and **Skip**.
- **Once per asset** skips assets the trigger already started, waits on or was skipped for.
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
