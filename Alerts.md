Alerts post to a chat service or any webhook when something happens in Castor: a card's run fails, a playbook run finishes, a step needs a decision, a trigger waits for approval, or something runs longer than it should. Use them so you don't have to keep the board open during a long run.

Alerts are separate from in-app notifications (the bell), which every user gets; see [People and Notifications](People-and-Notifications).

## Channels

A channel is one place alerts go. Admins set them up in **Settings → Alerts → New channel**. Each channel has a **Name**, a kind, the kind's fields, **Enabled**, and which events it receives for every card and run.

The kinds (`alerts.PRESETS`):

| Kind | Label | Fields | Sends |
| --- | --- | --- | --- |
| `slack` | Slack | Webhook URL (an incoming webhook from a Slack app) | `{"text": message}` |
| `google_chat` | Google Chat | Webhook URL (Space settings → Apps & integrations → Webhooks) | `{"text": message}` |
| `discord` | Discord | Webhook URL (Channel settings → Integrations → Webhooks) | `{"content": message}` |
| `teams` | Microsoft Teams | Webhook URL (an incoming webhook, or a Workflows "post to a channel when a webhook request is received" URL) | An Adaptive Card with title, body and link |
| `mattermost` | Mattermost | Webhook URL (Integrations → Incoming webhooks) | `{"text": message}` |
| `ntfy` | ntfy | Server (default `https://ntfy.sh`), Topic, Access token (optional, for protected topics) | Phone and desktop push; priority and tag follow the severity |
| `gotify` | Gotify | Server, Application token | A Gotify message; priority follows the severity |
| `telegram` | Telegram | Bot token, Chat id (the group, channel or user the bot posts to) | A bot message |
| `pushover` | Pushover | User or group key, Application token | A Pushover message; errors get priority 1 |
| `webhook` | Webhook | Method (`POST`, `PUT`, `PATCH`, `GET`), URL, Body (`json`, `form` or `text`), Headers (one `Name: value` per line), Body template | Whatever you write |

For any preset, **Customise the request (method, headers, body)…** turns it into a custom webhook with the same request filled in, so you can change the body.

**Test** sends a sample alert ("Test from Castor: “Internal sweep” failed") and shows the HTTP answer. Each channel keeps a list of recent deliveries with their status or error.

### Secrets

Fields that are secrets (every webhook URL, tokens, Pushover keys, a custom webhook's URL and headers) are encrypted in the [vault](Variables-and-the-Vault) one field at a time. They are never sent back to the browser: when you edit a channel, a secret field shows empty, and leaving it empty keeps the stored value.

### Delivery

Alerts are sent in the background with a 10-second timeout. Like [HTTP actions](HTTP-Actions#where-requests-may-go), they never go to loopback, link-local or reserved addresses (or private ones, if an admin blocks them) unless an admin allows the address in Settings → General. A slow or dead endpoint never holds up a run; the failure is recorded in the channel's deliveries and the server log. Links in alerts are absolute only when `CASTOR_PUBLIC_URL` is set (see [Configuration](Configuration)); without it the `link` variable is empty.

## Events and rules

A channel's **Send for every card and run** list picks the events it receives everywhere:

| Event | Label | Sent when |
| --- | --- | --- |
| `job.failed` | A card's run fails | A command card's job fails or is lost (not cancelled) |
| `job.succeeded` | A card's run succeeds | A command card's job succeeds |
| `run.failed` | A playbook run fails | A playbook run ends failed |
| `run.succeeded` | A playbook run succeeds | A playbook run ends succeeded |
| `decision` | A playbook step needs a decision | A step pauses (`on_failure: ask` or `ai`, or output its parser can't read) |
| `approval` | A trigger waits for approval | An asset trigger wants to run and needs approval (see [Assets](Assets)) |
| `input` | An interactive job waits for input | A tty job shows a prompt |
| `long` | Something runs longer than… | A card's job or a playbook run is still running after the channel's **Minutes** |

Steps of a playbook run don't send `job.*` alerts of their own; the run sends `run.*` and `decision`. The long-running check runs every minute and alerts each channel once per job or run.

On top of a channel's own events, any card or playbook run can pick channels for itself:

- **A card**: the card menu → **Chat alerts…** (also **Add**/**Change** next to "No chat alerts" on the card). Pick channels, then **Send**: *When a run fails* (default), *When a run finishes (either way)*, or *Not when it ends*; and **Also if it's still running after (minutes)**. On a manual card, "finishes" means it was moved to Done.
- **A playbook run**: the **Alerts** section of the Run Playbook dialog, with the same choices plus **When a step needs a decision** (on by default).

The **Notify me** option on a card is the in-app version of the same idea: you get a notification when the card finishes.

Who can do what: admins create, edit, test and delete channels (`/api/alert-channels`, token scope `admin`). Anyone who can edit a card can choose its channels from the enabled ones.

## Templates and escaping

Every kind comes down to one request: method, URL, headers, content type and a body with `{{ name }}` placeholders. These variables are available:

| Variable | Value |
| --- | --- |
| `title` | One line: what happened |
| `body` | Details (may be empty) |
| `message` | Emoji, title, details and link, ready to post (up to 1900 characters) |
| `link` | Absolute link into Castor (needs `CASTOR_PUBLIC_URL`) |
| `event` | Event id, e.g. `run.failed` |
| `event_label` | Event in words |
| `severity` | `info`, `success`, `warning` or `error` |
| `emoji` | An emoji for the severity |
| `status` | `succeeded`, `failed`, `running`… |
| `project` | Project name |
| `project_code` | Project codename |
| `card` | Card title |
| `playbook` | Playbook name (runs) |
| `duration` | How long it ran, e.g. `12m 5s` |
| `agent` | Agent that ran it |
| `time` | When, ISO 8601 |

An unknown name renders as empty. Castor escapes each value for where it goes, so a card title can never break the request:

- `json` bodies: values are JSON-escaped for use inside a JSON string. After filling in, the body must be valid JSON, or the alert fails with the position of the problem. Put placeholders inside quotes: `"title": "{{ title }}"`.
- `form` bodies and the URL: values are URL-encoded.
- `text` bodies and headers: values go in as they are.

The custom webhook's default body:

```json
{
  "event": "{{ event }}",
  "severity": "{{ severity }}",
  "title": "{{ title }}",
  "body": "{{ body }}",
  "link": "{{ link }}",
  "project": "{{ project_code }}",
  "status": "{{ status }}"
}
```

## See also

- [Playbooks](Playbooks#alerts-on-runs)
- [People and Notifications](People-and-Notifications)
- [Variables and the Vault](Variables-and-the-Vault)
- [Configuration](Configuration)
