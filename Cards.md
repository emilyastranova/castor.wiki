A card is one piece of work on a project's board. A **manual** card (a "human task") is something a person does; a **command** card is a shell command an agent runs. A playbook run also shows as one card. This page covers creating cards, the card dialog and everything on it.

![A command card](https://raw.githubusercontent.com/emilyastranova/castor/main/.github/assets/screenshots/card.png)

## Manual and command cards

| | Manual card | Command card |
| --- | --- | --- |
| Icon | person | terminal |
| Runs | never | when moved into the active column (In Progress), or with **Run** |
| Tabs | Comments, Attachments, Fields, History | Output first, then the same |

You can change a card's kind later with **Convert to command** / **Convert to human task** in the card menu (not for run or step cards).

### Shell cards

For when you know what you want to do but not yet which commands: **New card → Shell**, pick an agent and where it **Opens in** (the agent's own shell, **Debian**, **Alpine**, or another image you type), and **Open a shell**. The card is made, started (In Progress) and opened on a terminal you're already typing in: bash where the agent has it (a login shell, so your profile and aliases load), else sh, in the run's own folder, through the card's network route if it has one. It runs until you type `exit` or stop it; closing the browser leaves it running, and anyone who can change the project can **Take control** of it again. It never alerts for "waiting for input", since a shell always sits at its prompt, and leaving it counts as succeeded whatever your last command returned. Files you leave in `artifacts/` come back with the run, and what it printed can be parsed afterwards ([Parsing output you bring in](Jobs-and-Output#parsing-output-you-bring-in)). A shell in the agent's own shell can't go through a route that's set to **Only through the route** ([Routes](Routes)), so Castor refuses it before it starts: the dialog and the card say why and offer **Use Debian** or **Use Alpine**, where everything the shell does goes through the route. **Open a shell** starts a new one each time; **Make it a shell** / **Make it a command again** in the card menu switches a command card.

## Creating a card

**New card** in the board header (a **+** button on phones), or the **+** on a column, opens the New card dialog. Pick **Human task** or **Command**, then fill in:

| Field | Notes |
| --- | --- |
| Title | Required. Picking a library command fills it with the command's name if it's empty. |
| Description | Markdown, written in the same editor as comments. |
| Column | Defaults to the column you clicked, else the `todo` column, else the first one. |
| Priority | None, Low, Medium, High (shown as signal bars). |
| Tags | Typed as pills, with tags already in use suggested (see [Tags](#priority-assignees-and-tags)). |

For a command card, choose where the command comes from:

- **From library**: pick a command from the [Commands](Commands) library (your own first, then built-ins; type to search by name, id, tag or tool). Its argument form appears, plus a variable picker if the command has variable slots. See [Command arguments](#command-arguments).
- **Custom shell**: type the command line yourself. It runs in `/bin/sh` on the agent, in the job's own directory, `$CASTOR_WORK` (which is `/work` in a container); files the command writes under `"$CASTOR_WORK"/artifacts` come back to the card. Optionally give a **Container image** (empty means the agent's own shell, which the agent must allow with `--allow-host`) and **Container flags** passed to `docker run` / `podman run`.

Both have **Agent** (**Any available agent**, or a specific one) and **Run when moved to In Progress** (on by default). If you create a command card straight into the active column with that switch on, it is dispatched as soon as it is created.

Other ways cards appear:

- **Running a playbook** creates one run card in In Progress. See [Playbooks](Playbooks) and [Run cards](#run-cards-for-playbooks).
- **Asset triggers** create command cards (tagged `trigger`) for new or changed assets. See [Assets](Assets).
- **Duplicating** a card. See [Duplicating a card](#duplicating-a-card).
- The [API](API-and-Tokens) and the [MCP server](MCP-Server) (`create_card`).

## The card dialog

Click a card to open it. The card stays in the address (`?task=<id>`), so **Copy link** in the card menu gives a link straight to it. Esc or **×** closes it.

The header has the title (click to edit, Enter to save), the latest run's status, when it was created and updated, **Run** / **Re-run** / **Cancel** for command cards, the card menu (⋮) and close. On narrow screens a row of chips under the title shows the column (a menu that moves the card), priority and assignee count.

Below that: the command form (command cards), the **Description** (markdown; **Edit** opens the comment editor with **Save** and **Cancel**), then the tabs.

| Tab | What's there |
| --- | --- |
| Run | Playbook run cards only: the run's state, inputs, decisions to answer, the live graph and the steps. See [Playbooks](Playbooks). |
| Output | Command cards: one chip per run, the console or parsed results of the selected run, and files from that run. See [Jobs and Output](Jobs-and-Output). |
| Comments | The discussion, newest first under the box. |
| Attachments | Uploads, screenshots and job artifacts. |
| Fields | Custom fields. |
| History | The card's activity: created, moved, run, assigned and so on, with who and when. |

A card opens on the tab a link asks for (`?tab=`, `?comment=`), otherwise Run for run cards, Output for command cards, Comments for manual cards.

The side column (below the tabs on narrow screens) has **Column**, **Priority**, **Assignees**, **When it finishes** (see [Notifications when it finishes](#notifications-when-it-finishes)), **Tags** and **Details** (kind, last run, agent, id).

Fields save when you leave them (blur), and only fields you actually typed in. Viewers see everything read-only.

### Card menu

| Item | What it does |
| --- | --- |
| Convert to command / Convert to human task | Changes the kind |
| Detach from library | Library-linked cards only; see below |
| Chat alerts… | Choose chat channels for this card; see [Alerts](Alerts) |
| Duplicate… | Copy the card (not for run or step cards) |
| Run again… | Run cards: start the playbook again with the same inputs |
| Copy link | Copies the card's URL |
| Archive / Restore to the board | Takes the card off the board, keeping everything (see [Archiving cards](#archiving-cards)) |
| Delete card | Deletes it with its comments, attachments and job history (asks first) |

## The command form

A command card shows its command at the top of the dialog:

- **Command**: the command line. Edit it and leave the field to save.
- **Container image** (or **Tool**, a link into the [Library](Tools), when the card's command names a tool: the tool decides where it runs).
- **Container flags**: shown while an image is set.
- **Agent**: any available agent, any one agent with a tag, every agent with a tag (it runs on each at once), or one by name. See [Agents](Agents#tags-and-choosing-an-agent).
- **Run when moved to In Progress**.
- **Interactive terminal**: runs the job under a real terminal, so you can type into it. Locked on when the library command asks for one (`tty: true`). See [Jobs and Output](Jobs-and-Output#interactive-terminals).
- **Timeout (s)**: the job is stopped after this many seconds. Empty means no timeout.

On a phone, a command card that has already run opens with this form folded to one line (its name and command line); tap **Edit** to unfold it.

### Library-linked cards and detached cards

A card made **From library** points at a library command (`command_ref`) and keeps its argument values (`command_args`). The server renders the command line from the definition and the arguments, shell-quoting every value, so a value is always exactly one shell word. The form shows the command's name and whether it's **built-in** or **yours**.

Change arguments in the form, then **Save arguments** (or **Discard**). **Run** is disabled while there are unsaved arguments. The rendered command is shown under the arguments as you type ("Will run in …"), folded to its first line and how many lines it has; click it to see the whole command.

**Detach from library** (card menu) cuts the link: the rendered command line stays on the card as a plain shell command you edit by hand, and the card's variable bindings are dropped. The UI has no way to link it again; make a new card from the library instead.

### Command arguments

The argument form follows the command's definition (see [Commands](Commands)):

| Argument | Input |
| --- | --- |
| boolean | A switch. With a `flag`, the hint says "adds `--flag`". |
| with `choices` | A dropdown; optional ones have **(default)**. Choices can come from a variable set (`choices_from`). |
| string, list | A text field (lists: one per line or comma separated). Its list button offers saved lists, import from a file or paste, and **From assets…**. You can also drop a file on it. |
| number and others | A text field. |

`required` arguments are marked `*`, and an argument with `show_if` appears only while the boolean it names is on. The server checks the values when you save or create; errors show under each field.

A string or list argument can be **linked** instead of typed:

- **A saved list** (a variable set with a list field): "Linked: edits to this list apply the next time the card runs". See [Variables and the Vault](Variables-and-the-Vault).
- **The project's assets**, e.g. "Hosts where smb_signing:false → Address". Each run uses the assets as they are then. See [Assets](Assets#assets-as-command-arguments).

**Unlink** turns either back into typed values.

If the command has variable slots (credentials, keys...), a variable picker below the arguments binds each slot to a variable set, or lets you **Enter manually…** a one-off value. Values never appear on the card's command line. See [Variables and the Vault](Variables-and-the-Vault).

## Running and cancelling

- **Run** (or **Re-run** after a failure) saves any edited command, image or timeout first, moves the card into the active column if the project has one, and queues a job. It refuses while a job for the card is already queued or running.
- Moving the card into the active column does the same when **Run when moved to In Progress** is on.
- **Cancel** (header, phone bottom bar, or the console's stop button) cancels the active job: it gets SIGTERM and five seconds to exit cleanly, then it's killed.

### Services: runs until stopped

Some commands keep running until someone stops them: a listener, a relay, a capture, a log tail. A library command says so with `service:` ([Commands](Commands#services-runs-until-stopped)); a typed command has **Runs until stopped** in its command form, with the stop signal and how long it gets to exit. A service has no timeout and uses the agent's service slots (`--max-services`), so it doesn't hold up other runs.

While it runs, the card shows its state (Starting, Running, **Ready** once its output says it's up, Stopping), how it stops, and lines from its output it was told to watch for (its people are notified of each new one, up to 50 a run). Its parsed results update every few seconds, so assets follow it live.

- **Stop** asks it to quit the way it's built to: its stop signal (SIGTERM, or e.g. SIGINT for tools that exit cleanly on Ctrl+C), then up to its stop time to close its ports and finish writing, and only then a kill. A service stopped this way counts as done, whatever it exits with, and the card moves on like any finished run.
- **Restart** stops it, then runs the card again.
- **Force quit** cancels it (SIGTERM, five seconds, then a kill) if it won't stop.

What happens next is on [Jobs and Output](Jobs-and-Output).

### Network route

**Network route** (under the agent) sends the card's runs through a [route](Routes): the project's default, **Direct**, or a route of the project. Under it, Castor says how the runs would go through it (the tool's proxy flag, proxy variables, proxychains, or everything in its container's network), or why they can't, before you run anything. Each run shows the route it took above its output.

### Asking before each run

Some runs change things outside Castor: posting to a customer's chat, opening tickets in their tracker, emailing someone. A definition that says `confirm: true` (see [Commands](Commands)), or a card with **Ask before each run** turned on, makes every run wait for a person first:

- The run shows **Needs approval** on the card, and Home lists it under needs-attention. People on the project are notified, and so are [alert channels](Alerts) that take approvals.
- On the card, someone who can change the project reads what will run and presses **Approve and run** (it's queued as usual) or **Reject** with a reason (it's cancelled, and the reason shows on the run). Assistants can do the same with `approve_job` and `reject_job` ([MCP Server](MCP-Server)).
- A run on several agents at once is approved or rejected as a whole. In a [playbook](Playbooks), the step waits; rejected, it ends cancelled.
- **Settings → General → Approvals** can require someone other than whoever started the run.
- **Who approves:** the project's **Approvers** (Edit project) or the card's own **Who approves its runs** (in the side panel of a card that asks) can leave it to groups. Then only people in those groups, and admins, can approve or reject its runs, and only they are asked; anyone else gets "only @group (or an admin) can…". The card's groups win over the project's. Changing who approves needs someone who may approve now. See [Groups](People-and-Notifications#groups).

A card can't stop asking when its definition asks; turning **Ask before each run** off only stops the card's own asking.

A command with a [dry run](Commands#a-dry-run-first-preview) asks this way too, after it: with **Check run first** on (or its definition's default), each run starts as a check run, and the real run waits for approval once it's done, with **Look at the check run** beside **Approve and run**. On the Output, the check run and any retry of what failed are labelled.

## Comments

The Comments tab has an editor at the top and the thread below it, newest first.

- **The editor** has **Write** and **Preview** (Ctrl+Shift+P switches; Preview shows mentions, hashtags, code and images as they'll look), and a toolbar: bold, italic, strikethrough, spoiler, inline code, code block, link, quote, bulleted, numbered and checklist, mention, and add images. On a phone the toolbar keeps the most used ones. Shortcuts: Ctrl+B bold, Ctrl+I italic, Ctrl+E code, Ctrl+Shift+8 / 7 lists, Ctrl+Shift+. quote (Cmd on a Mac). In a list, Enter starts the next item (the next number, an unticked box), and Enter on an empty item ends the list. **Markdown, @mentions and images** under the box lists all of this. The box grows as you write.
- **Reactions**: under a comment, the smiley button opens the emoji picker (the usual ones first, search by word, every group, and your instance's own emoji under **This instance's**). Each reaction shows its count, with yours highlighted; hover to see who, and click one to add yours or take it back. Timeline posts on Home take reactions the same way, and a comment moved to the timeline (or a post moved onto a card) keeps its reactions. Reactions update live for everyone and don't go in the activity feed. Over the API and MCP: `react_to_comment`, `remove_reaction`, `react_to_post`, `remove_post_reaction`, `list_emojis`.
- **Custom emoji** (admins): **Settings → Emoji** takes a name (2–32 lowercase letters, digits and underscores) and a PNG, GIF (animated is fine), WebP or JPEG up to 256 KB; drop the image on the box or click it, and the name comes from the file's name. It shows how it'll look as a reaction before you add it. Adding one under a name that exists replaces its picture; removing one removes every reaction made with it. People react with them as `:name:`, and `:name:` in anything written in markdown (comments, posts, notes, descriptions) shows the emoji's picture; inside code it stays text. Timeline exports (HTML and PDF) carry the pictures and each comment's reactions too.
- **Emoji while writing**: type `:` and a couple of letters (`:par`, `:rocket`) and the editor offers matching emoji, your instance's own first; ↑/↓ choose, Enter or Tab puts it in (the emoji itself, or `:name:` for a custom one).
- **Hearing about reactions**: when someone reacts to your comment or post you get a notification ("Sam and Ana reacted to your comment on “Kerberoast check”", with the emoji and their counts) that opens it. Reactions to the same thing fold into one notification while it's unread, your own reactions tell nobody, and taking one back sends nothing.
- **Drafts**: an unsent comment is kept in this browser per card, so closing the card or reloading doesn't lose it; it comes back with **Draft restored** and a **Discard** link.
- **Images**: paste them, drop them on the editor, or pick them with the image button; each is named, uploaded as a screenshot attachment and inserted where the caret is.

- **Spoilers:** wrap text in double pipes, `||like this||` (Discord's format), or select it and press the toolbar's spoiler button, and it shows as a bar until someone clicks it (or presses Enter on it). It works everywhere people write: card titles, descriptions, comments, timeline posts, pinned notes and asset descriptions. Clicking a spoiler on a board card shows it without opening the card, and reloading the page hides it again. A card title with a spoiler shows hidden in the card too; click the title (or its pencil) to edit it as written. Where text can't hide part of itself (notifications in Castor and on your desktop, chat alerts and webhooks, search results, dropdowns, snackbars), a spoiler is censored with asterisks. The pipes only show where you type them. Spoilers hide things from a glance, not from anyone determined: the API, exports and the AI see the text as written, so passwords and keys belong in a [variable set](Variables-and-the-Vault), not behind a spoiler. In a timeline export a spoiler is a bar (it shows on hover in the HTML file).
- **Markdown** is rendered (code, lists, links, images). Select text and type ` to make it code: one line becomes `inline code`, several lines a fenced code block, and typing ` again over inline code turns it back into plain text. This works in comments, card descriptions and pinned notes, and Ctrl+Z undoes it. Wherever markdown is shown, a code block has a copy button in its corner (on hover, always on touch screens), and clicking inline code copies it.
- **Ctrl+Enter** (Cmd+Enter) posts; the **Comment** button does too.
- **@mentions**: type `@` to get suggestions from the people who can see the project. Arrow keys move, Enter or Tab inserts `@username`, Esc closes the list. The server reads `@username` outside code, stores who was mentioned and notifies them (editing a comment notifies only people it adds). Mentions show as chips, yours highlighted; a comment that mentions you is marked **Mentions you**.
- You can **edit** and **delete** your own comments (admins can do it to anyone's). Editing uses the same editor; Ctrl+Enter saves and Esc cancels the edit without closing the card. The **move** button on your comment moves it to another card of the project, or out to the project's timeline as a post; it keeps its author, text and time. Edited comments show "· edited". Deleting a comment keeps the images it embedded in Attachments.

A notification about a comment opens the card on it (`?comment=<id>`) and flashes it.

## Attachments

**Upload** adds files; you can also paste a screenshot anywhere in the card. Images show as a grid (click to view full size, arrow keys between them), other files as a list with size and age. Artifacts a job uploaded are attachments too (and appear under "Files from this run" on the Output tab). Deleting asks first, and warns when a comment embeds that image. **In the project's Files** opens every file of the project, filtered to this card (see [Files](Files)).

## Custom fields

The Fields tab holds free key/value pairs such as CVSS, asset owner or ticket ID. Type a **Field** and **Value** and press **Add**; edit a value in place; remove one with its delete button. Search matches custom field values.

## Priority, assignees and tags

- **Priority**: None, Low, Medium or High. Shown on the card as signal bars; the list view sorts by it.
- **Assignees**: chosen from the people who can see the project (members and admins), with **Assign to me**, or [groups](People-and-Notifications#groups) (listed under the people; a group's people who can see the project share the card). Newly assigned people get a notification (not when you assign yourself). Cards show assignee avatars and a groups badge per group, and the board's **Assigned to me** filter counts both.
- **Tags**: type one and press **Enter**, **comma**, **space** or **Tab** to make it a pill. As you type, tags already used on cards are suggested, this project's first and then by how often they're used:
  - **Enter** takes the highlighted suggestion when it starts with what you typed; otherwise it adds what you typed.
  - **Space** and **comma** always add exactly what you typed, as a new tag if nobody has used it yet.
  - A tag that differs from an existing one only in case (`SMB` for `smb`) becomes the existing one, so tags don't drift apart.
  - **Backspace** in the empty box selects the last tag, and pressing it again removes it; the × on a pill removes it too.
  - Pasting `a, b c` adds three tags.

  Tags show on the card (first three), are matched by the board filter, and are searchable with `tag:` in Ctrl+K. Agents, SSH hosts and playbooks take tags the same way, with their own suggestions.

  **Renaming and merging tags.** The board menu's **Manage tags…** (for people who can edit the project) lists the project's tags with how many cards use each:
  - **Rename:** pick one, give it a new name, and every card in the project changes.
  - **Merge:** pick several and choose the name they become. Giving a name that's already a tag merges into it.
  - **Duplicates:** a card that would end up with the same tag twice keeps one.
  - Other projects' cards are left alone, and the change is recorded in the project's activity.

## Due dates

Set **Due** in the card dialog's side column, or when making a card. A date on its own means the end of that day (so a card due Friday isn't overdue on Friday morning); add a time when it matters. The × clears it.

- **On the board** the card shows it as a chip: **Overdue 2d** in red, **Today 17:00** or **Tomorrow** highlighted when it's due within a day, and a quiet **Thu** or **18 Nov** further out. In a Done or Reported column it stays quiet. The list view shows the same.
- **Reminders:** the card's assignees (or whoever made it, if nobody is assigned) get a notification once when it's due within a day, and once when it's overdue (that one stays on screen until dismissed). Changing the date reminds again. Finished, archived and playbook step cards aren't reminded.
- **On the desktop:** reminders are ordinary notifications, so they show on your desktop if you've allowed it (the bell's menu, or **Show them on my desktop** under a card's due date). See [People and Notifications](People-and-Notifications).

## Depends on

A card can wait on other cards of the same project: the design before the build, the scan before the report. In the card dialog's **Depends on**, **Add a card it waits on** picks one (start typing to find it).

- **Blocked:** until every card it waits on is done, reported or archived, the card is **Blocked**: a chip on the board (with how many, and their names on hover), and in the dialog the list of what it waits on, with where each one is (finished ones ticked and struck through). Once they're all finished it says **Ready**.
- **Starting a blocked card** (dragging it into In Progress, choosing In Progress in the dialog, or **Run** on a command card) asks first: *Start it anyway? It waits on …*. **Start anyway** goes ahead; **Cancel** leaves it where it was. Over the API and MCP that's a 409 unless you pass `force`.
- **Unblocked:** when the last card it waited on is finished, its assignees (or whoever made it) are told *“…” can start*, and boards update straight away.
- **Blocks:** a card that others wait on lists them under **Blocks**.
- A card can't wait on itself, on a card of another project, on a playbook step's card (wait on its run's card), or in a circle (A waits on B, which waits on A). Deleting a card takes it out of every list that named it; the × next to an entry removes it.

## Notifications when it finishes

**When it finishes** in the side column:

- **Notify me**: an in-app (and desktop, if allowed) notification when the card finishes: its run ends, its playbook run ends, or (a manual card) it's moved to Done. You aren't notified about what you finished yourself. The panel says how many others will be notified. **Groups told** does the same for everyone in the groups you choose who can see the project.
- **Chat alerts**: send the card's result to chat channels (Slack, Google Chat, ntfy...). See [Alerts](Alerts).

## Duplicating a card

**Duplicate…** in the card menu copies the card to the top of the project's To Do column (`services.duplicate_task`). The copy never runs by itself. You always get the blueprint: title, description, kind, command or library command with its arguments (list and asset references stay references), tool or image, container flags, agent, timeout, run-on-move, priority, tags, custom fields and variable bindings (one-off variable sets are copied, not shared). Switches add:

| Switch | Copies |
| --- | --- |
| Keep the assignees | The assignees, people and groups (on by default) |
| Comments | Comments as they were (authors and times kept, mentions not notified again) |
| Files and screenshots | Uploads; links to them in the description and comments are rewritten |
| Output | Finished runs with their logs, parsed results and artifacts |

The copy's history says where it came from. A playbook run card offers **Run again…** instead, and step cards can't be duplicated.

## Archiving cards

Archive a card you're finished with to clear it off the board without losing anything:

- **One card:** **Archive** in its menu. The card leaves the board and its dialog closes, with **Undo** for a few seconds.
- **A whole column:** the ⋮ in the column's header (Done, for example) → **Archive all N cards…**. It asks first, and running cards stay.
- **Finding them again:** **Archived cards…** in the board's project menu lists them, most recently archived first, each with the column it came from. Search titles, descriptions and tags. Click a card to open it, or **Restore** to put it back in the column it left.

An archived card keeps its comments, files, runs and history, and still opens from links, notifications and search, where it's marked "(archived)". It has a banner saying it's archived, with **Restore**. While archived it isn't counted on the project's Home or in anyone's open cards, and it can't be moved or run. A card that's running, or a playbook run that's still going, can't be archived until it finishes or you cancel it. A playbook's step cards go with their run card. A duplicate of an archived card starts on the board.

Archiving and restoring show in the activity feed. Over the API and MCP: `archive_card`, `restore_card`, `archive_column` and `list_archived_cards` (see [MCP Server](MCP-Server)).

## Cards with subtasks

A card can be an activity ("Update homelab LXCs", "Patch the DMZ hosts") holding smaller cards as its **subtasks**, so the board shows the activity once instead of every small task. Subtasks are ordinary cards (manual or command, with their own comments, files, assignees, due dates and runs), but they don't appear on the board.

- **On the board:** the activity shows a progress bar and its state in a word: *2/6 done*, *2/6 · 1 going*, *1 failed*, *Needs you* (a subtask waiting for approval) or *All 6 done*.
- **The Subtasks tab** in the card's dialog lists them in order with their column, latest run, due date and assignees. Drag a row to reorder them (or use its ⋮), and tick a manual subtask to move it to Done (untick: back to To Do). **Make it its own card** in the ⋮ puts one back on the board. When subtasks wait on each other, **List / Graph** shows them as a graph like a playbook run's.
- **Adding:** in **New card**, choose **Inside a card** to make the new card a subtask straight away; from a card's ⋮, **Move into a card…** makes it a subtask of the card you pick (and opens it on top of that card). In the Subtasks tab, type a title in **Add a subtask** and press Enter, or **Add more → Cards from the board…** to move existing cards in, or **Add more → One for each target…**: choose a library command, the argument the target goes into, and the targets (typed, a saved list, or the project's assets), and each target gets its own subtask running that command (up to 500; `{{ target }}` in the title). On the board, drag a card onto an activity card and drop it on **Drop here to make it a subtask** (the snackbar has Undo).
- **Running them:** **Run all N** starts every command subtask that isn't finished or running (ones that wait on unfinished cards are left out, and it says which). Its ▾ runs them **one after another** or **2, 3, 5 or 10 at a time**: the rest wait their turn and start as others end (a cancel or a rejected approval counts as an end). The tab shows how many are waiting, with **Stop starting more** (what's running carries on).
- **Opening a subtask** shows its own card on top of the activity (`?task=<activity>&step=<subtask>`), with a line saying which card it belongs to and **Make it its own card**. Links to a subtask open it there.
- **The activity follows its subtasks:** it moves to In Progress when one starts, and to Review (or Done) when every one is in Review, Done or Reported, or archived. A project can turn this off (`subtasks_move_card: false` in its settings).
- **Playbooks:** **Save as a playbook** opens the playbook editor with a draft of the subtasks that run library commands (waits-on become `depends_on`, variable sets are named; manual ones and hand-typed commands are left out, and it says which). The other way, **Start as a card with subtasks** in a playbook's Run dialog makes a card whose subtasks are its command steps, with the inputs filled in and nothing started; steps that need a run (transforms, `for_each`, ones fed by another step's output) are listed in the card's description.
- **On Home and elsewhere:** Home counts an activity once in its open cards. Needs attention, search and a person's page name a subtask's activity ("“Host 3” in “Update LXCs” failed"), and its own subtasks still count as yours. In the timeline, an entry about a subtask says which activity it's in, and several in a row about one activity's subtasks (runs that succeeded or failed, moves to the same column) roll up into one, listing the subtasks.
- **Grouping cards to tidy a board:** **Group cards into one…** in the board's project menu. Give the new card a title, tick the cards (filter by title or tag, or **Choose all** for a column), and **Group**. The new card goes in the column most of them were in. Over MCP, `consolidate_cards` does the same.

Subtasks go one level deep: a subtask can't have subtasks, and a card with subtasks can't become one. Playbook run cards and their steps take no part. Archiving an activity archives its subtasks too, and restoring it brings those back (not ones you archived separately before). Deleting an activity puts its subtasks back on the board. Duplicating it copies its subtasks as fresh cards, and duplicating a subtask keeps the copy in the same activity. Exports carry them.

## Run cards for playbooks

A playbook run is one card on the board, not a card per step. It is created in In Progress, shows a progress bar and its state (Running · done/total, Needs you, Done, Failed, Cancelled), and moves to Review once when the run ends (unless someone moved it). It opens on the **Run** tab: inputs, decisions waiting for you, the graph and the step list. A step opens as its own card on top of the run card (`?task=<run card>&step=<step card>`), with its console, results, files and comments; old links to a step card redirect there. Step cards never appear on the board.

Comments, attachments and history on the run card are about the run as a whole. See [Playbooks](Playbooks).

## History

The History tab lists the card's activity events newest first: created, edited, moved (including automatic moves), runs started, finished, cancelled, assignments, duplicates, AI edits. Actions done through an AI assistant over MCP say "via MCP". The project's whole timeline is on its Home ([Projects and Boards](Projects-and-Boards#the-projects-home)).

## See also

- [Projects and Boards](Projects-and-Boards)
- [Jobs and Output](Jobs-and-Output)
- [Commands](Commands)
- [Playbooks](Playbooks)
- [Variables and the Vault](Variables-and-the-Vault)
- [Alerts](Alerts)
