Variables hold the values commands need but shouldn't have written into them: credentials, SSH keys, API tokens, listener addresses, and lists of targets. A **kind** is a template of typed fields. A **set** is one filled-in instance of a kind, such as "Lab domain admin" or "Lab network". Secrets and files are encrypted in the vault, sent only to the agent running the job, and never rendered into a command line.

## Kinds and sets

A kind defines fields. The built-in `credential` kind has `username`, `password`, `nt_hash` and `domain`. A set of that kind stores values for them. A [command](Commands) declares a **slot** of a kind:

```yaml
vars:
  - name: creds
    kind: credential
command: nxc smb targets.txt -u {{ creds.username }} -p {{ creds.password }}
```

Each card (or playbook step) that uses the command binds the slot to a set. The same command runs against different accounts on different cards, and changing a password in the set updates every card that uses it.

### Built-in kinds

| Id | Name | Fields |
| --- | --- | --- |
| `credential` | Credential | `username` (text), `password` (secret), `nt_hash` (secret, "NT hash", for pass-the-hash instead of the password), `domain` (text). All optional: leave them empty for a null session. |
| `ssh-key` | SSH key | `username` (text, required), `private_key` (secret file, required), `passphrase` (secret) |
| `listener` | Listener | `host` (host, required): where a callback or reverse connection should land |
| `target-list` | Target list | `entries` (list, required): hosts, IPs, CIDR ranges, domains or URLs |
| `choice-list` | Choice list | `options` (list, required): values commands offer as a dropdown (`choices_from`) |
| `api-token` | API token | `token` (secret, required), `base_url` (text, "Base URL") |
| `webhook` | Webhook | `url` (secret, required, "Address"): a Slack, Teams, Discord or Mattermost webhook, or an ntfy topic. Whoever has it can post, so it's a secret. |
| `jira-api` | Jira | `base_url` (text, required, "Site"), `email` (text, required), `token` (secret, required, "API token") |

A set can also have a **Rate limit** for [HTTP actions](HTTP-Actions#rate-limits) (`60/minute`): the most requests made with its values, from every card and playbook together.

Built-in kinds are read-only and are refreshed from the code at every start. If a built-in kind loses a field in a new release, that field's stored values are removed from its sets. On first start Castor also creates one set, **NetExec protocols** (a Choice list used by `netexec-auth`). After that it is an ordinary set you can edit or delete.

### Field types

| Type | Label in the UI | Stored | Notes |
| --- | --- | --- | --- |
| `text` | Text | plain | Can have `choices` (a dropdown) |
| `secret` | Secret | encrypted | Masked in job output |
| `host` | Host / IP | plain | Must be a hostname or an IP address |
| `port` | Port | plain | 1 to 65535 |
| `number` | Number | plain | |
| `boolean` | Yes / no | plain | Reaches the job as `true` / `false` |
| `list` | List | plain | One value per line (or comma separated). Can have `choices` (toggles). Reaches the job comma-joined. |
| `file` | File | encrypted | Uploaded. The job gets a path to it. |
| `secret_file` | Secret file | encrypted | As `file`, and treated as a secret |

Every file's contents are encrypted, not just secret files. A file field holds up to `CASTOR_VARIABLE_FILE_MAX_BYTES` (default 1 MB). Secret and file fields can't have defaults.

### Your own kinds

On the **Variables** page, open **Kinds**, then **New kind**. Give it a name and an **ID** (lowercase letters, digits and hyphens; commands ask for the kind by this id). Then add fields. Each field has a name (lowercase letters, digits and underscores, starting with a letter), a type, an optional label, description, required flag and, for text and list fields, choices. The **AI** button drafts a kind from a description. **Duplicate** copies a built-in kind as a starting point. A kind can't be deleted while sets use it.

Field and slot names are lowercase so they map cleanly onto `CASTOR_VAR_<SLOT>_<FIELD>`.

## The Variables page

**Variables** in the navigation rail has two tabs.

**Sets** groups sets by kind. Each card shows the set's fields (secrets as a lock, not the value), which projects can use it (**All projects** or project codes), and **Incomplete** when a required field has no value. Use **New set**, or **Add *kind*** in a group. **New target list** imports a list (below).

In a set's dialog:

- **Name** must be unique ("playbooks can refer to it by name").
- **Usable in every project**: turn it off to limit the set to specific projects, for example one client's credentials. A limited set is only listed for people who can see one of those projects, and a job in any other project is refused.
- Secret fields have **Reveal (recorded in the activity feed)**, **Copy**, **Hide**, **Replace** and **Clear**. Revealing a secret is an operator action, and it is logged as a `variable.revealed` activity.
- File fields are uploaded and can be removed.

Viewers can see the page. Operators and admins can create, change and delete sets and kinds. The transfer buttons export and import sets and your own kinds. Secrets travel only when the exporter gives a passphrase; see [Import and Export](Import-and-Export).

## Binding sets to cards and steps

When a card uses a library command with `vars`, the card shows one dropdown per slot, listing the sets of that kind the card's project may use:

- **Choose a set…** (or **None** for an optional slot), then the matching sets. Incomplete ones are marked "(incomplete)".
- **Enter manually…**: type values for just this card. The values are encrypted like any set, but they aren't added to Variables. They are used only by this card and deleted with it. Turn on **Save to Variables** in that dialog to keep them as a normal set. A manual entry that is never bound to a card is cleaned up a day later, at the next server start.

The card stores the binding as `var_bindings`: `{slot: set id}`. Through the API, pass it when creating or updating a card:

```json
{"command_ref": "netexec-smb-auth", "command_args": {"targets": "10.0.0.0/24"}, "var_bindings": {"creds": "<set id>"}}
```

The server checks that each set exists, has the slot's kind, is allowed in the project, and (for a manual entry) belongs to this card.

Playbooks bind slots per step, to a `varset` input the Run dialog asks for or to a set by name:

```yaml
inputs:
  - name: targets
    type: string
    required: true
  - name: creds
    type: varset
    kind: credential
steps:
  - id: shares
    name: List shares
    command_ref: netexec-shares
    args: { targets: "{{ inputs.targets }}" }
    vars: { creds: "{{ inputs.creds }}" }
```

The Run dialog offers **Enter manually…** too. Those values are shared by the run's steps and deleted with the run. See [Playbooks](Playbooks) and [`docs/PLAYBOOK_SPEC.md`](https://github.com/emilyastranova/castor/blob/main/docs/PLAYBOOK_SPEC.md).

## How values reach the job

No variable value is ever part of a command line, a card, or a stored job.

1. **Rendering.** `{{ creds.password }}` renders as `"${CASTOR_VAR_CREDS_PASSWORD}"`, a reference to an environment variable. That reference is what the card and job store.
2. **Dispatch.** When the job is sent to an agent, the server resolves the bindings (`variables.resolve`). It decrypts the values and puts them in the `job.run` message only. Text, number, boolean, list and secret fields become environment variables `CASTOR_VAR_<SLOT>_<FIELD>`. File fields become files to write. Unset optional fields are left out. A missing required set, or a set with a required field empty, fails the job with a message saying which one.
3. **Files.** The agent writes each file to `<job dir>/.castor/vars/<slot>/<field>` with mode 0600, and the environment variable holds its path: `/work/.castor/vars/<slot>/<field>` inside a container, the absolute path on the host. So `-i {{ key.private_key }}` works. The `.castor/` directory is removed when the job ends and is never collected as an artifact.
4. **Containers.** The agent passes variables into the container by name only (`-e CASTOR_VAR_CREDS_PASSWORD`). The container runtime reads the value from the agent's own environment, so values don't appear in the `docker run` arguments or the process list.
5. **Logs.** The server masks every secret value of 4 or more characters as `••••` in the job's output and error message before storing them. Plain field values (a username that happens to contain a secret, say) stay readable. The first line of the job's output shows the command as it ran, with plain values filled in and secrets as `••••`.

Secret values are never sent to an AI provider: the AI features see command lines (which hold variable references) and output with secrets already masked. Plain values can appear in that output (see Logs above), so they can reach the provider.

Because the shell parses the command before it expands the variable, any characters in a value are safe. See [Commands](Commands#variable-slots-vars) for the quoting rules (don't wrap `{{ slot.field }}` in quotes of your own, and use `${CASTOR_VAR_X:+...}` for optional fields).

One catch with files: they are owned by the agent's user with mode 0600. An image that runs as a different non-root user can't read them. Run it as root, or adjust with the command's `container_flags`.

## Target lists

A target list is a set of the `target-list` kind: a named list of hosts, IPs, CIDR ranges, IP ranges, domains or URLs, such as "Lab network", "Lab exclusion list" or "Test computer".

### Importing a list

**New target list** on the Variables page (or **Import from a file or paste…** from a card's list picker) opens the import dialog:

- Drop a file, choose one (text, CSV or any list; up to 2 MB), or paste.
- **Separated by**: Auto (lines, commas, semicolons, spaces), One per line, Comma, Semicolon, Spaces or tabs, or Custom….
- **Remove duplicates** and **Ignore # comments** (both on by default).
- A live preview classifies each entry as IP, CIDR, IP range, URL, Domain / host, or Unrecognised. Click a type's count to show only those entries.
- **List name**, then **Create list**. From a card, you can also use the entries once without saving, or **Save and use**.

You can also create a target list with **New set** and type the entries, one per line.

### Using a list as an argument

Any `string` or `list` argument of a library command can take a list. On the card (or in New card, or the playbook Run dialog), click the list button at the end of the field (**Use a saved list or import a file**), or drop a file on the field. **Use a saved list** shows the lists the project may use.

A picked list is **linked**. The card stores `{"list": "<set id>"}` and shows the list's name and entry count ("Linked: edits to this list apply the next time the card runs"). The entries are filled in each time the command is rendered and again when the card runs, so editing the list updates every card linked to it. A `list` argument gets one value per entry. A `string` argument gets them comma-joined. Each entry is still checked against the argument's `regex`. **Use a different list** swaps it, and **Unlink (type values instead)** copies the entries into the field as plain values.

The nmap built-ins take an `exclude` list argument, so an exclusion list works the same way. Through the API, a list is referenced by id or name: `"command_args": {"targets": {"list": "Lab network"}}`. Any set whose kind has a list field works; the `entries` field is used if there is one, otherwise the first list field.

## The vault

Secret values and all file contents are encrypted at rest with Fernet (AES-128-CBC with HMAC-SHA256), in `vault.py`. Plain fields are stored as JSON.

The key comes from `CASTOR_VAULT_KEY` (a Fernet key: 32 bytes, URL-safe base64). If that isn't set, the server generates one on first use into `<CASTOR_DATA_DIR>/vault.key` with owner-only permissions, and logs a warning to back it up. The vault key is separate from `CASTOR_SECRET_KEY`, so rotating the session key doesn't lose your secrets.

To generate a key yourself (for Docker deployments, where you'd rather set it in `.env`):

```bash
python3 -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

**Back up the key with the database.** Without it, stored secrets can't be read: jobs that need them fail with "cannot decrypt a stored secret (was the vault key changed?)". There is no recovery other than re-entering the values. See [Configuration](Configuration) and [Security](Security).

## API

| Method and path | Who | What |
| --- | --- | --- |
| `GET /api/variables/kinds` | anyone signed in | List kinds |
| `POST /api/variables/kinds`, `PUT/DELETE /api/variables/kinds/{id}` | operator | Your own kinds (built-ins are read-only) |
| `GET /api/variables/sets` (`?kind=`, `?project_id=`), `GET /api/variables/sets/{id}` | anyone signed in | Sets you can see (secrets never included) |
| `POST /api/variables/sets`, `PATCH/DELETE /api/variables/sets/{id}` | operator | Create, change, delete |
| `PUT/DELETE /api/variables/sets/{id}/files/{field}` | operator | Upload or remove a file field |
| `POST /api/variables/sets/{id}/reveal/{field}` | operator | Read a stored value (secrets are logged) |

See [API and Tokens](API-and-Tokens) for authentication and scopes.

## See also

- [Commands](Commands): `vars` slots, list arguments, `choices_from`
- [Playbooks](Playbooks): `varset` inputs
- [Security](Security): what is encrypted, masked and logged
- [Configuration](Configuration): `CASTOR_VAULT_KEY`, `CASTOR_DATA_DIR`
- [Import and Export](Import-and-Export)
