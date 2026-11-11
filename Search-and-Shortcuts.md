One search box finds everything you can see, from any page: press **Ctrl+K** (**Cmd+K** on macOS), or the search button in the rail (**Search** in a phone's bottom bar). This page covers that palette and every keyboard shortcut in the web UI.

## The search palette

Type and results appear as you go, grouped by kind, each with a snippet of where it matched (highlighted) and the project it's in. **↑** / **↓** move, **Enter** opens, **Esc** closes (and Ctrl+K again toggles it). The keyboard hints are hidden on touch screens.

With nothing typed it shows **Recent** (the last eight things you opened from search) and **Go to**: Home, Board and Assets of the current project, Switch project, Playbooks, Library, Variables, Parsers, Agents, People, and for admins Settings, Users and Activity log. Typing a page's name (or a related word, such as "kanban" for Board or "secrets" for Variables) lists it under **Pages** above the search results.

Results open in the right place: a comment opens its card on that comment, a console line opens the run's console, a parsed result opens the run's Results view, a file opens the card's Attachments, a library item opens in the Library or Parsers page.

### What it finds

Search runs over the live tables ([search.py](https://github.com/emilyastranova/castor/blob/main/server/castor_server/search.py)), so nothing is ever out of date. Every word you type must appear in some field of a result, case-insensitively. The kinds of result (`type:` name in brackets):

| Group | Searches |
| --- | --- |
| Cards (`card`) | Title, description, command line, tags, custom fields |
| Comments (`comment`) | Comment text |
| Results (`output`) | Parsed outputs: output names and every value (hosts, services, URLs…) |
| Console output (`log`) | Job logs: one hit per run, with the matching line |
| Files and screenshots (`file`) | Attachment names |
| Playbook runs (`run`) | Runs and their inputs |
| Pinned notes (`note`) | Notes on project dashboards |
| Assets (`asset`) | The project's confirmed assets: their label, key, fields and description |
| Projects (`project`) | Codename, name, description, client |
| Playbooks, Commands, Tools, Parsers (`playbook`, `command`, `tool`, `parser`) | The libraries |
| Variables (`variable`) | Variable sets (name, description, non-secret values, kind) |
| People (`person`) | Users |
| Agents (`agent`) | Name, hostname, OS, tags |

Results come only from projects you can see, and secret values (variable secrets, credential secrets, passwords, tokens) are never searched.

### How results are ranked

Each result is scored by how closely its *name* matches what you typed, plus a little for the kind of thing, so the thing you named comes before the text that merely mentions it:

1. The whole query is its exact name or key: a domain or an address you typed exactly, a project's codename, a username, a command's or playbook's id.
2. Its name starts with the query (`portal.acme` finds `portal.acme.com`).
3. The query is one word of its name (`dc01` in `10.0.0.5 · dc01.corp.local`).
4. Its name holds every word, then some of them.
5. Only its text mentions it (a comment, a log line, a description).

Ties go to things over mentions of them (assets and projects, then cards and people, then library items, then notes, runs and posts, then comments, results and files, then console output), then to the most recent. The closest results of any kind (up to three, exact or starting with the query) lead in a **Best match** group, above the matching pages; the other groups follow in the order of their best result, each ranked the same way. Exact names are always fetched first, so a long list of mentions can't push the exact match out.

### Filters

Add these anywhere in the query. The chips under the box insert them, and on a project page an `in:CODENAME` chip limits the search to that project.

| Filter | Narrows to |
| --- | --- |
| `in:ACME-26-001` | One project, by codename |
| `type:comment` | One kind of thing; several with commas: `type:card,comment`. Plurals and aliases work (`logs`, `results`, `hosts`, `people`…) |
| `by:sam` | Made by someone (cards, comments, runs, notes) |
| `tag:smb` | With a tag (cards, commands, playbooks, agents) |
| `is:mine` | Yours: cards assigned to or opened by you, comments that mention you |
| `status:failed` | A run's status, or a card's latest run (`queued`, `running`, `succeeded`, `failed`, `cancelled`…) |

Examples:

```text
in:ACME-26-001 type:log "access denied"
smb signing type:output
tag:web status:failed
is:mine type:card
```

### Searchable pickers

Any dropdown with more than seven options gets a search box: just start typing while it's focused. Options can match on more than their label: the command picker matches a command's id, tags and tool, and the agent picker an agent's host, OS and tags. Shorter dropdowns jump to an option when you type its first letters.

## Keyboard shortcuts

### Everywhere

| Keys | What it does |
| --- | --- |
| Ctrl+K / Cmd+K | Open or close search |
| Esc | Close the open dialog, menu or notification panel |

### Search palette

| Keys | What it does |
| --- | --- |
| ↑ ↓ | Move through results |
| Enter | Open the selected result |
| Esc | Close search (without closing a card underneath) |

### Board and cards

| Keys | Where | What it does |
| --- | --- | --- |
| Enter or Space | A focused card (board or list row) | Open it |
| Esc | Board on a touch screen, while arranging | Leave arrange mode |
| Enter | Card title | Save the title |
| Ctrl+Enter | Comment box | Post the comment |
| Ctrl+Enter / Esc | Editing a comment | Save / cancel the edit (the card stays open) |
| ↑ ↓, Enter or Tab, Esc | @mention suggestions | Move, insert `@username`, close |
| Esc | Expanded console | Collapse it (while you're in control of a terminal, Esc goes to the program instead) |
| Esc | A results filter box | Clear the filter |

### Image viewer

| Keys | What it does |
| --- | --- |
| ← → | Previous / next image |
| + or =, - | Zoom in, zoom out |
| 0 | Back to 100% |
| Esc | Close |

### Home

| Keys | Where | What it does |
| --- | --- | --- |
| Ctrl+Enter | Editing a pinned note | Save |
| Esc | Editing a pinned note | Cancel |

### Library

Press **?** on the Library page for this list. The single-key shortcuts don't fire while you're typing in a field.

| Keys | What it does |
| --- | --- |
| / | Search; Enter opens the first command that matches |
| ↑ ↓ (or j and k) | Move through the list |
| Home / End | First / last row |
| ← → | Fold and unfold a tool |
| Enter | Open the details |
| Esc | Back to the list |
| n | New command, in the selected tool (operators) |
| ? | Show the shortcuts |
| Ctrl+S | In a YAML editor: save |
| Tab | In a YAML editor: insert two spaces |

### Playbook editor

Press **?** (or the keyboard button in the toolbar) in the visual editor for this list. Ctrl+S works everywhere, even while typing; the others are for the graph and don't fire while you're typing in a field.

| Keys | What it does |
| --- | --- |
| / | Search the steps to add |
| Enter | In the list: add after the selected step, connected |
| Shift+Enter | In the list: add on its own |
| ← → | Select what the step reads from, or what reads from it |
| ↑ ↓ | Select the step above or below |
| Esc | Deselect (the playbook's settings show) |
| Ctrl+D | Duplicate the selected step |
| Delete (or Backspace) | Delete the selected step |
| Ctrl+Z | Undo |
| Ctrl+Shift+Z (or Ctrl+Y) | Redo |
| Ctrl+S | Save |
| F | Fit the graph in view |
| [ | Show or hide the step list |
| ] | Show or hide the step's settings |
| ? | The shortcut list |

In the step list, Home and End jump to the first and last step; Esc returns to the search box (or clears it). Esc also leaves a playbook graph's full-screen view. See [Playbooks](Playbooks).

### Other dialogs

| Keys | Where | What it does |
| --- | --- | --- |
| Ctrl+Enter | AI "Generate" dialog | Send the request |

On macOS, Cmd works wherever Ctrl is listed.

## See also

- [Projects and Boards](Projects-and-Boards)
- [Cards](Cards)
- [Playbooks](Playbooks)
- [Using Castor on a Phone](Using-Castor-on-a-Phone)
