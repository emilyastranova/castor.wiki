Castor is built for a team: cards have assignees, comments mention people, and Castor tells you when something needs you. This page covers accounts and roles as a user sees them, person pages, your profile, and the notification inbox.

## Accounts and roles

Every user has one role:

| Role | Can |
| --- | --- |
| `viewer` | See the projects they're a member of, read-only: no editing, dragging, running or commenting |
| `operator` | Change things in their projects (cards, runs, comments, notes, members, assets), create projects, edit the command, tool, playbook and variable libraries, reveal secrets |
| `admin` | Everything an operator can, in every project, plus users, agents and agent tokens, deleting projects, and the Settings pages |

Admins see every project; everyone else sees the projects they are a member of (a project's **Members**, see [Projects and Boards](Projects-and-Boards#members)). Your role shows under your name in the account menu ("@username · role").

Admins manage accounts in **Settings → Users** (`/settings/users`): **Add user** (username, display name, role, password of at least 8 characters, and optionally "Make them a member of every existing project"), and per user the display name, role, a new password, and whether they can sign in. A disabled user can't sign in and their open sessions stop working. **Delete account** (in the user's edit dialog; not for yourself or the last active admin) removes an account for good, after a confirmation: their sign-ins, API tokens, single sign-on links, project memberships and notifications go, and they're taken off the cards they were assigned to; their comments, posts, cards and runs stay, shown as by a deleted user. Disable the account instead to keep their name on their work. There is always at least one active admin: the last one can't be demoted or disabled. If nobody can sign in, `castor-admin` recovers accounts from the server's shell; see [Security](Security).

## People pages

**People** in the navigation (`/people`) lists everyone active, with their open assigned cards and when they were last active. Sort by **Name**, **Most assigned** or **Recently active**, or filter by name.

A person's page (`/people/<username>`) shows their picture, role, when they joined and were last active, and their projects, then:

- numbers: Open cards assigned, Comments (30 days), Cards created (30 days), Runs started (30 days),
- **What they did**: their activity timeline,
- **On their plate**: open cards assigned to them, by priority,
- **Mentioned in**: comments that mention them.

Everything on these pages counts only what's in projects **you** can see. Names lead here from the timeline, comment authors, mention chips, assignees and search results. Admins get a **Manage users** button.

## Your profile

**Account and password** in the account menu (the avatar at the bottom of the rail, or **More** on a phone) opens your account:

- **Picture**: **Initials** (the default), **Upload** (PNG, JPEG, WebP or GIF, up to 2 MB), **Image URL** (an `https://` link) or **Gravatar** (the picture for an email at gravatar.com).
- **Display name**.
- **Theme**: **Castor** (the default: soft Material 3, light or dark, coloured from your theme colour), **AstraLabs** (carbon and bone with an acid accent, after the [AstraLabs design system](https://astralabs.dev/design): square corners, hairline rules, mono labels; dark only), or any theme your admins added ([Themes](Themes)). Saved as you pick, follows your account to other browsers, and only you see it; this browser remembers it for the sign-in page too.
- **Theme colour**: Default, ten presets (Blue, Teal, Green, Amber, Orange, Red, Pink, Purple, Brown, Slate) or any colour. In Castor the whole interface is coloured from it, in light and dark; in AstraLabs it takes the place of the acid accent (primary actions, focus, selection), in a vivid shade that reads on carbon, and Default is acid. It is saved as you pick, follows your account to other browsers, and only you see it.
- **Companion**: off unless you switch it on. A small figure sits on the newest comment in a project's timeline (Home), legs dangling over it; bring your own picture if you like (see [Your companion](#your-companion)). Saved as you go, follows your account, and only you see it.
- **Change password**: current password, and the new one twice (at least 8 characters).

Light and dark mode is the sun/moon button in the rail (**Light theme** / **Dark theme** in More on a phone); a dark-only theme hides it. Your personal API tokens are under **API tokens** in the same menu ([API and Tokens](API-and-Tokens)).

## Your companion

Switch on **Companion** in your account (the account menu → **Account and password**) and a small figure sits on the newest comment in a project's timeline, legs hanging over the front of it. The built-in one is a girl in a hoodie; you can use your own picture instead, and only you see it.

![The companion template: the seat line at 60.5% from the top, the body above it and the legs below](https://raw.githubusercontent.com/emilyastranova/castor/main/web/static/companion/template.png)

### Making your own

1. **Start from the template.** Download it from the account dialog (**Template**, next to the buttons) or from the image above: 600 × 880 pixels, transparent, with a faint built-in companion to show the pose.
2. **Draw (or place) your figure sitting on the seat line**, the dashed line 60.5% of the way down. That line is the top edge of the comment they sit on: their seat, or the hand they lean on, goes on it. Everything above it (head and body) shows above the comment; everything below it (legs, feet) hangs down over the comment's front.
3. **Delete the guides** (the labels, the line, the shading and the faint figure) and keep the background **transparent**. Save as **PNG or WebP**, up to 3 MB. GIF and JPEG work too, but a JPEG can't be transparent, so it shows as a box.
4. In the account dialog, under **Companion**, choose **Use your own picture** and pick the file.
5. **Check the preview.** It shows a comment exactly like the timeline's, with your companion sitting on it at the same size and place. If they float above the comment or sink into it, drag **Seat line** until their seat sits on the comment's top edge; the percentage is how far down the picture that edge is. It's saved as you let go.

Pictures of any size work: they're shown 150 pixels tall (116 on a phone) at their own proportions, and the seat line is a proportion of the height, so a picture drawn on the template sits right without touching the slider. If you started from a picture of your own, set the seat line once in the preview.

**Change picture** replaces it; **Back to the built-in one** removes your picture and restores her seat line. The comment's words wrap around the corner under the companion's legs (on a phone, the line above the comment does too), so the companion never hides any text; the space kept clear follows your picture's width and seat line. The companion is decorative only: screen readers skip it and clicks go straight through it.

## Groups

Admins put people in groups in **Settings → Groups**: a team, a client's testers, the on-call rota. A group has a name and an **@handle**. Handles and usernames share one namespace, so `@name` always means one thing.

- **Mentioning a group:** typing `@` in a comment suggests groups as well as people. Mentioning one (`@red-team`) notifies everyone in it who can see the project; people in the group who can't see the project aren't notified. A group mention shows as a chip with a groups icon, highlighted when you're in the group.
- **Sharing a project:** a project's **Members** dialog (on the board menu) has a **Groups** section. Everyone in a group the project is shared with can see it, as if each were a member, and can be assigned and mentioned there. The dialog marks people who see it "through @group". Removing someone from the group, or removing the group, takes away the projects they saw only through it.
- **Assigning a group:** a card's **Assignees** menu lists groups under the people. A card assigned to a group is everyone's in it who can see the project: it counts on their Home, matches the board's **Assigned to me** filter and `is:mine` in search, and they're told when a job on it waits for input. Assigning a group notifies those people ("*Name* assigned @group (you're in it)"), except you and anyone already assigned by name. Who's in the group is read at the time, so someone added later has the card too.
- **Following a sign-on group:** give a group a **Sign-on group** (a group name at your [single sign-on](Single-Sign-On) provider). Each time someone signs in through single sign-on, they're added to the group if the provider lists them in that group, and removed if it doesn't. This only happens when the provider sends groups at all. Groups without a sign-on group are managed by hand only.

- **Approving:** a project's **Approvers** (Edit project), a card's **Who approves its runs** and an asset trigger's **Who approves what waits** leave approvals to groups. Runs that ask before they start ([Cards](Cards#asking-before-each-run)) and triggers waiting outside the scope ([Assets](Assets)) are then approved, rejected or skipped only by people in those groups and by admins, and only they are notified (if the groups have nobody in them, everyone on the project is, so nothing waits unseen). A card's or trigger's own groups win over the project's. Only someone who may approve under the current groups, or an admin, can change them. With no approver groups, anyone who can change the project approves, as before.
- **Telling a group when a card finishes:** a card's **Groups told** (under **When it finishes**, next to **Notify me**) notifies everyone in the group who can see the project when its run ends, its playbook run ends, or (a manual card) it reaches Done. Over MCP: `set_card_alerts` with `groups`.

Everyone who sees a project through a group gets its notifications, the same as its members.

Exporting a project carries the handles of every group it names: the groups it's shared with, cards' assignees and approvers, groups told, and triggers' and the project's approvers. Importing it maps them onto the importing instance's groups that have the same handles, if there are any.

## Mentions and assignments

- **Assigning** someone to a card notifies them: "*Name* assigned you *card*" (not when you assign yourself).
- **Due dates** notify a card's assignees (or whoever made it) once when it's due within a day and once when it's overdue, and a card that was waiting on others tells them when it **can start**. See [Cards](Cards#due-dates).
- **Mentioning** someone in a comment (`@username`) notifies them with the start of the comment; the link opens the card on that comment. Only people who can see the project can be mentioned; editing a comment notifies only people it adds. See [Cards](Cards#comments).
- **Reactions** to your comment or timeline post notify you ("*Sam* and *Ana* reacted to your comment on *card*", with the emoji); reactions to the same thing fold into one notification while it's unread. Your own reactions, and taking one back, notify nobody. See [Cards](Cards#comments).
- Unread mentions of you head **Needs attention** on Home, and the timeline's **Mine** filter shows what's about you: your assigned and opened cards, cards you commented on, and comments that mention you.

Mentions, assignments and reactions are in-app only: they never go to webhooks or chat channels.

## The inbox

The bell at the bottom of the rail (**Inbox** in a phone's bottom bar) shows a badge with your unread count. It opens a panel:

- Each notification has a title, a short body, how long ago, and a severity icon. Click it to open what it's about (and mark it read), or press **Mark read**.
- **Mark all read**, and **Show all** / **Unread only** to include read ones.
- **Desktop notifications**: **Turn on** asks the browser for permission; after that a switch turns them on or off for this browser.

What notifies you:

| Notification | Who gets it |
| --- | --- |
| A card assigned to you | The new assignees, and the people of a newly assigned group who can see the project |
| A mention in a comment | The people mentioned |
| A playbook step needs a decision | Everyone who can see the project |
| A playbook run succeeded or failed | Everyone who can see the project |
| A job is waiting for input | Whoever started it, the card's creator, its assignees (and assigned groups' people) and **Notify me** people (and the run's starter for a playbook step) |
| A card you asked about finished | People who turned on **Notify me** on the card, except whoever finished it |
| An asset trigger wants approval | Everyone who can see the project |

"Everyone who can see the project" means its members and the admins. Dealing with something (deciding a step, for instance) clears the related notifications.

## Webhooks

`CASTOR_NOTIFY_WEBHOOKS` is a comma-separated list of webhook URLs that also receive the project-wide notifications above (step decisions and run results; not mentions, assignments, "Notify me" or input prompts). Slack incoming webhooks (`hooks.slack.com`) and Discord webhooks get their own message format, ntfy topics (a host starting with `ntfy.` or a URL containing `/ntfy`) get ntfy's, and anything else gets JSON. Set `CASTOR_PUBLIC_URL` so the links in them are absolute. They're posted in the background, so a dead webhook never holds up a run.

```bash
CASTOR_NOTIFY_WEBHOOKS=https://hooks.slack.com/services/T000/B000/XXXX,https://ntfy.sh/castor-team
CASTOR_PUBLIC_URL=https://castor.example.com
```

For chat alerts you set up in the UI and aim at particular cards, runs or events (Slack, Google Chat, Teams, Discord, ntfy, Telegram and more), use [Alerts](Alerts). See [Configuration](Configuration) for every setting.

## The activity log

Every change is an activity event: a project's events are its Home timeline and each card's History tab. Admins also have **Settings → Activity log** (`/settings/activity`): everything across all projects, filterable by project. Actions an AI assistant made through the MCP server are marked "via MCP", as are comments it wrote.

## See also

- [Projects and Boards](Projects-and-Boards)
- [Cards](Cards)
- [Alerts](Alerts)
- [API and Tokens](API-and-Tokens)
- [Security](Security)
