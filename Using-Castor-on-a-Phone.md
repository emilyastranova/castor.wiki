Castor works in a phone's browser, and the layout changes for it: a bottom navigation bar, one board column at a time, full-screen cards and buttons within thumb's reach. The aim is that a phone is enough to check a run and answer a decision.

![Castor on a phone](https://raw.githubusercontent.com/emilyastranova/castor/main/.github/assets/screenshots/phone.png)

The phone layout applies below the `md` width (768 px); some parts change further at `sm` (640 px). Touch-specific behaviour (arranging cards, bigger hit areas) follows the pointer type, so it also applies to a tablet.

## Navigation

The navigation rail is replaced by a bar at the bottom ([PhoneNav.svelte](https://github.com/emilyastranova/castor/blob/main/web/src/lib/components/PhoneNav.svelte)):

| Item | Opens |
| --- | --- |
| Home | The current project's dashboard |
| Board | The current project's board |
| Search | The search palette ([Search and Shortcuts](Search-and-Shortcuts)) |
| Inbox | Your notifications, with the unread count as a badge |
| More | A sheet with everything else |

**More** opens a sheet from the bottom with your name and role, then Assets, Playbooks, Library, Variables, Parsers, Agents, People (and Settings for admins), then **Account and password**, **Switch project**, **API tokens**, **Light theme** / **Dark theme** and **Sign out**. Tap outside the sheet to close it. A red dot on **More** means live updates are offline (the sheet says "Offline"); the page reloads what it shows once the connection is back.

Floating buttons and snackbars sit above the bar.

## The board

- **One column at a time.** Columns are nearly the screen's width and snap into place as you swipe sideways.
- **Opens where the work is**: on the first column that has cards (after filters), or the active column when the board is empty, rather than on an empty Backlog.
- **New card** is a round **+** button at the bottom right.
- The header keeps the project title (tap it to switch projects), the Board/List switch and the project menu. **Only cards assigned to me** is in the project menu; while it's on, a **Mine** chip under the header says so (tap it to turn it off). The card filter box, Activity panel and status chips are hidden on narrow screens.
- Viewers see a **View only** chip.

### Arranging cards: hold to move

On a touch screen a swipe over the cards scrolls; it never drags a card by accident ([arrange.svelte.ts](https://github.com/emilyastranova/castor/blob/main/web/src/lib/arrange.svelte.ts)).

1. **Hold a card** still for about half a second (450 ms; moving your finger more than 10 px first counts as a scroll). The phone vibrates briefly if it can, and the board enters arrange mode: every card wiggles (with reduced motion, they get an outline instead).
2. **Drag cards** to other places or columns. The tap that ends the hold doesn't open the card, and taps on cards don't open them while arranging.
3. **Finish** with **Done** in the "Drag cards to move them" bar at the bottom (it replaces the **+** button), a tap on an empty part of the board, or Esc.

Column snapping is off while arranging, so it doesn't fight the drag's auto-scroll. Leaving the board, switching project or switching to the list view also ends arrange mode. The long-press menu (copy, share…) is suppressed on cards. With a mouse, cards drag as they always did.

Moving a command card into In Progress runs it, as on the desktop ([Projects and Boards](Projects-and-Boards#the-active-column-runs-command-cards)).

### The list view

The list view suits a phone well: every card is a row with its title, command line and status under it, grouped by column. Tap a group's header to fold it, tap a row to open the card, and use a row's ⋮ (**Move to**) to move it without dragging. See [Projects and Boards](Projects-and-Boards#list-view).

## Cards

The card dialog is full screen on a phone and fits down to 320 px wide without sideways scrolling.

- Under the title, one row of chips shows the **column** (tap it for a menu that moves the card), priority and how many assignees it has.
- The tab row (Output, Comments, Attachments...) scrolls sideways by itself.
- A command card that has already run opens with its command form **folded** to one line (the command's name and command line), so the output is in view. Tap **Edit** (or **Show** for viewers) to unfold it.
- **Run** / **Re-run** / **Cancel run** sit in a bar at the bottom of the screen, always in reach.
- The side controls (priority, assignees, tags, Notify me) come after the tabs.

## Answering a step decision

When a playbook step waits for a person, you get a notification in the Inbox. Tapping it opens the run's card on the step.

- A waiting decision is pinned at the top of the **Run** tab.
- The choices are a list: **Retry**, **Continue**, **Skip branch** and **Fail**, each with its explanation visible. Pick one, add a **Note (optional)** for the run's history, and tap **Apply decision**. **Skip branch** and **Fail** ask you to confirm first.
- On a phone the step list comes first; the graph is behind **Show the graph**.

See [Playbooks](Playbooks) for what each decision does.

## Settings and Playbooks

- **Settings** (admins): `/settings` is a list of the sections (General, Users, API tokens, Alerts, AI, Activity log, Import and export); each section has a "← Settings" link back. On a desktop `/settings` opens General.
- **Playbooks**: both tabs are list then detail: tap a playbook or a run to open it, and the back button (**Playbooks** / **Runs**) returns to the list. A run opened from **Open in Playbooks** lands on its detail. The three create buttons are one **New ▾** menu.

## Other phone touches

- Controls get a 44 px touch target under a coarse pointer, without changing how they look (icon buttons, buttons, chips, the assignee picker, "Assign to me", feed chips…).
- Home's timeline filter chips are one row that scrolls sideways; stat labels wrap instead of being cut off.
- The search palette hides its keyboard hints on touch screens.
- On the API tokens page, API reference and Revoke become icon buttons.

## What works best on a phone

Good on a phone:

- checking Home: what's running, what needs you, what happened,
- following a run: the run card's progress, the step list, a job's console and results,
- answering a decision, and acting on Inbox notifications,
- commenting (with @mentions and pasted screenshots), assigning, moving cards (list view or arrange mode), and starting or cancelling a run.

Better on a larger screen: editing playbooks in the visual editor, writing commands, tools and parsers as YAML, working in an interactive terminal, and reading the playbook graph, whose labels are still small at phone size.

Castor's phone layout has been tested in emulated Chromium at 375 and 320 px wide; real phones and iOS Safari haven't been checked as thoroughly.

## See also

- [Projects and Boards](Projects-and-Boards)
- [Cards](Cards)
- [People and Notifications](People-and-Notifications)
- [Search and Shortcuts](Search-and-Shortcuts)
- [Playbooks](Playbooks)
