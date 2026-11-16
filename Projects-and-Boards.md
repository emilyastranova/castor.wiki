A project is one piece of work (an engagement, a pipeline, a lab) with its own board, Home dashboard, assets and members. The board is a Kanban board: cards move through columns, and moving a command card into the *active* column runs it on an agent.

![The board](https://raw.githubusercontent.com/emilyastranova/castor/main/.github/assets/screenshots/board.png)

## Projects

### Creating a project

Operators and admins create projects from the project picker (**New project**, or **New project** in the project title's menu). The dialog asks for:

| Field | Notes |
| --- | --- |
| Codename | Required and unique across the instance, e.g. `ACME-26-001`. Search uses it (`in:ACME-26-001`). |
| Name | Required, e.g. "ACME external perimeter". |
| Type | A label: `pipeline` (default), `automation`, `dataflow`, `infrastructure`, `scheduled`, `internal`, `external` or `other`. It is shown on the project's tile and changes nothing else. |
| Client | Optional. Pick one or choose **+ New client…** to create it on the spot. |
| Description | Optional, shown on the project's tile. |

Whoever creates a project becomes a member of it. A new project gets six columns (see [Columns and their roles](#columns-and-their-roles)) and the `auto_advance` setting turned on.

**Edit project** (operators) and **Delete project** (admins only) are in the board's project menu (the ⋮ button). Deleting removes every card, comment, attachment and job history in it and cannot be undone. **Export project…** in the same menu writes a `.castor.zip`; see [Import and Export](Import-and-Export). **Archived cards…** lists the cards taken off the board, to open or restore them; see [Cards](Cards#archiving-cards).

### The current project

Everything project-shaped in the UI is about one **current project**: Home, Board and Assets in the navigation all open that project. Castor remembers it per person, in the browser, so you pick it once.

- **Pick or switch** from the project title at the top of Home, Board or Assets (it is a menu: your eight most recently updated other projects, then **All projects…** and **New project**). Switching keeps you on the same view (Home, Board or Assets) in the other project.
- The account menu (avatar in the rail, or **More** on a phone) has **Switch project**, which opens the picker at `/projects`.
- Ctrl+K (Cmd+K) offers **Switch project** as a page, and finds projects by name or codename. See [Search and Shortcuts](Search-and-Shortcuts).
- Opening any project URL (a link from a notification, search or a bookmark) makes that project current. When that changes the project, a snackbar says "Switched to CODENAME" so you don't act in the wrong one.

If you haven't picked one yet, Home, Board and Assets go to the picker. `/` redirects to the current project's Home.

### The project picker

`/projects` ("Choose a project") shows a tile per project you can see: codename, name, client, description, type, `done/total` cards, a progress bar and a "N running" badge while jobs run. Clicking a tile makes it current and opens its Home. Operators also get **Import project…** here.

The library (commands, tools, playbooks, variables, parsers), agents and people are shared across projects; only Home, Board and Assets are per project.

### Members

**Members** in the board's project menu lists who can see the project. Admins see every project anyway; everyone else sees only the projects they are a member of. Operators who are members, and admins, can change the list; viewers see it read-only. Anything under a project (board, cards, jobs, logs, attachments, runs, activity) follows its membership: to someone who isn't a member it doesn't exist (the API answers 404).

## The project's Home

Home (`/projects/<id>/dashboard`) is the project's dashboard.

![A project's Home](https://raw.githubusercontent.com/emilyastranova/castor/main/.github/assets/screenshots/dashboard.png)

From the top:

- **Greeting and headline.** A line that rotates every 8 seconds between what's moving, what's yours and a fact about the work (or general trivia). Hover holds it; a click shows the next one.
- **Pinned notes.** A few titled markdown notes (status, objectives, scope, contacts...). Operators add them (**Pin a note** / **Add note**) and edit them (the pencil, or **Edit** in the note menu): the note grows out of its place into a large sheet in the middle of the screen, with the title, the note's colour and the same editor as comments (Write and Preview, toolbar, images), then shrinks back into its place when you save (Ctrl+Enter) or cancel (Esc, **Cancel** or a click outside). They can reorder them (**Move left** / **Move right** in the note menu), recolour them (palette button) and remove them. Every edit keeps the previous version: **History** in the note's menu shows them and restores one. Notes are all the same height; **Expand** shows a long one in full. You can paste images into a note. The number of notes per project is an instance setting (`notes_per_project`, default 4, Settings → General).
- **Headline numbers** for the last 24 hours: Open cards, Comments today, New cards today, Jobs succeeded, Jobs failed.
- **What's been happening**: the project's timeline, grouped by day, with **Show older** at the end. Click an entry to go to what it's about: a comment opens its card at that comment, a job its output, a file the card's Files, a card or move the card, a playbook step the run, a library change that command, tool, parser or playbook, and settings or agent changes their page. Names, hashtags, images and links inside an entry still do their own thing, selecting text doesn't navigate, and Ctrl/Cmd-click or a middle click opens it in a new tab. Entries about something since deleted don't go anywhere.
- **Posting to the timeline**: the box above the timeline is for notes that don't belong to any card: what was agreed on a call, a finding, a screenshot. It's one line until you click into it, or simply start typing anywhere on Home (when nothing else has the keyboard, the first key you press goes straight into it), then the same editor as comments (Write and Preview, a formatting toolbar and shortcuts; see [Comments](Cards#comments)). Write markdown, `@mention` people or groups (they're notified), and paste, drop or pick screenshots (Castor asks for a name and stores them in the project's files, not on a card). Ctrl+Enter posts. An unsent post is kept in this browser as a draft. Posts show in full in the timeline (long ones fold, with **Show all**); the ⋮ menu on your own post edits it, deletes it, or **Move to a card…** makes it a comment on a card you pick (searched by title or tag), keeping its author, text and time (admins can change anyone's). A comment on a card can come the other way, from the card. Viewers read posts but don't write them. Posts count as comments (the **Comments** filter and *Comments today*), are found by search (`type:post`), and travel with project exports.
- **Hashtags**: write `#recon`, `#web-app` and so on in a post to tag it (a letter first; not inside code or links; any case). Hashtags show as chips; click one, or one in the row of hashtags under the box, to see only the posts with it. The link (`?tag=recon`) can be shared, and `×` or **Whole timeline** goes back. Search finds them with `tag:recon`.
- **Needs attention**: playbook steps waiting for a decision, jobs waiting for input, cards whose latest run failed in the last week and aren't done, unread mentions of you, and asset trigger runs waiting for approval. "Nothing waiting on you." when it's empty.
- **Live now**: running playbook runs with progress, queued and running jobs with how long they've taken, and agents with their busy slots.

### Timeline filters

The chips above the timeline filter it:

| Chip | Shows |
| --- | --- |
| Mine | Only what's about you, done by someone else: events on cards assigned to you, opened by you or commented on by you, and comments that mention you |
| Comments, Jobs, Cards, Moves, Playbooks, Files, Notes, Assets, Agents | That kind of event. Comments include edits and deletions; Cards include edits to a card's title, description, command, priority, tags and so on |
| Board | Columns added, renamed or removed, and changes to the project's settings |
| Library | Commands, tools, parsers, playbooks and variable kinds added, changed or removed. The library is shared, so these show in every project's timeline; the entry links to the item |
| Admin | Users, projects, agents, variable sets (admins only) |

The default is "the work": Comments, Jobs, Cards, Playbooks, Files and Plugins (changes to the shared library are under **Library**, off by default). **Show everything** turns every kind on; **Just the work** goes back to the default. The filters are remembered per browser and shared by every project.

### Exporting the timeline

**Export** (at the end of the filter chips) saves the project's timeline as a **PDF** (A4 pages with page numbers, to share, print or attach) or a single **HTML** file that opens in any browser. You pick what goes in like the timeline's filters (it opens with the ones you're using): kinds, **Only what's about me**, or only the posts with a hashtag; and **When**: all time, today, the last 7 or 30 days, this month, or any dates (inclusive, in your time zone); and **Order**: newest or oldest first. It reads like Home: entries by day with who, what and when, comments and posts in full, jobs with their outcome, duration, agent and the start of the command.

Pictures stored in Castor (this project's screenshots and attachments, uploaded profile pictures) are embedded, so the file stands on its own; any other image or link stays a link, so opening an export never contacts another server. An export holds at most the newest 5,000 entries, and only what you can see. Each export is recorded in Settings → Activity log (not on the project's timeline).

## Columns and their roles

A column can have a **role**, which is how Castor knows what a column means. New projects get:

| Column | Role | What the role does |
| --- | --- | --- |
| Backlog | `backlog` | Nothing special |
| To Do | `todo` | New cards land here when no column is given; duplicates go to the top of it |
| In Progress | `active` | A command card moved in runs (see below). Playbook run cards start here. |
| Review | `review` | A card whose run succeeds moves here when `auto_advance` is on; a playbook run card moves here once when the run ends |
| Done | `done` | Counts as finished. A manual card moved here tells the people who asked to be notified. |
| Reported | `reported` | The final step (the work is in the report). Counts as finished, like Done. |

Columns can also have no role. The web UI has no column editor yet: add, rename, reorder, re-role or remove columns through the API (`POST /api/projects/{id}/columns`, `PATCH` and `DELETE /api/projects/{id}/columns/{column_id}`; a column with cards in it can't be deleted). See [API and Tokens](API-and-Tokens).

### The active column runs command cards

The rule lives in `services.move_task` ([services.py](https://github.com/emilyastranova/castor/blob/main/server/castor_server/services.py)). Moving a card **into** a column whose role is `active` queues a job when all of these hold:

- the card is a command card,
- its **Run when moved to In Progress** switch (`run_on_move`) is on,
- its command line isn't empty,
- it has no job already queued or running.

Moving a card within the same column never runs it. Creating a command card directly in the active column runs it at once (the New card dialog warns you). Pressing **Run** on a card moves it into the active column (if the project has one) and queues a job without queuing a second one. A snackbar ("Queued …", with **Open**) confirms a run started by a move.

The active column's header says "Command cards dropped here run on an agent".

### auto_advance

`auto_advance` is a project setting (in `projects.settings`, on by default for new projects). While it is on, a card whose job **succeeds** is moved to the project's `review` column, if there is one and the card isn't already there. The UI has no switch for it; turn it off with the API by sending the project's settings with `"auto_advance": false`:

```bash
curl -X PATCH https://castor.example.com/api/projects/$PROJECT_ID \
  -H "Authorization: Bearer $CASTOR_TOKEN" -H "Content-Type: application/json" \
  -d '{"settings": {"auto_advance": false}}'
```

`PATCH` replaces the whole `settings` object, so include any other keys it holds (such as `scope`, which the Assets page sets). Read them first with `GET /api/projects/{id}`.

### WIP limits

A column can have a work-in-progress limit (`wip_limit`, set through the column API). Its header then shows `count/limit`, and the count turns red when the column holds more cards than the limit. The limit is a warning: it doesn't stop you adding or moving cards.

## Board and list views

The two buttons at the top right switch between **Board** (columns) and **List** (rows grouped by column). The choice is remembered per browser.

### Board view

Cards show their kind (a person icon for manual cards, a terminal for commands, a graph for playbook runs), title, priority, the command line, the latest run's status, up to three tags, comment and attachment counts and assignee avatars. A running card has an outline; a run card shows a progress bar and its state (Running · 3/7, Needs you, Done, Failed · 2 steps, Cancelled). A card waiting at a prompt shows an **input** chip.

Each column's **+** adds a card to it. The **Activity** button (wide screens) opens the project's recent activity beside the board.

### List view

Every card is a row: Card, Status, Priority, Assignees, Tags, Updated (narrower windows drop columns). Groups follow the board's column order.

- **Sorting.** Click a header to sort within each column: the first click sorts the most useful way (priority and updated newest first, the rest A to Z), the second reverses, the third goes back to board order. Status sorts what needs you first: waiting for you, running, queued, failed, then the rest. Ties keep board order.
- **Folding.** Click a group's header to fold or unfold that column. Folded groups and the sort are remembered per browser.
- **Moving.** The ⋮ on a row has **Move to** with every other column; the card goes to the end of that column, with the same run-on-move rule as dragging.

## Filtering

| Control | Where | What it does |
| --- | --- | --- |
| Filter cards | Header, wide screens | Matches the card's title, command line or tags (case-insensitive) |
| Assigned to me | Header; on phones **Only cards assigned to me** in the project menu | Only cards with you as an assignee. Remembered per browser. |

Both apply to the board and the list. For searching across projects and everything else, use Ctrl+K ([Search and Shortcuts](Search-and-Shortcuts)).

The header also shows status chips on wide screens: "N running" while jobs run, and "N agents online" (click it for the Agents page). Viewers see a **View only** chip in place of **New card**.

## Drag and drop

With a mouse, drag a card to another place in its column or to another column. The new position is computed from the neighbours, the move shows at once and is undone if the server refuses it. Moves other people make glide into place live.

On a touch screen a swipe scrolls instead: hold a card to start arranging. See [Using Castor on a Phone](Using-Castor-on-a-Phone).

Viewers can't drag or add cards.

## See also

- [Cards](Cards)
- [Jobs and Output](Jobs-and-Output)
- [People and Notifications](People-and-Notifications)
- [Assets](Assets)
- [Using Castor on a Phone](Using-Castor-on-a-Phone)
