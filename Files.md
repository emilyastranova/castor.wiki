**Files** (in the navigation after Assets) is every file in the current project in one place: attachments and screenshots on cards, pictures pasted into pinned notes and timeline posts, snapshots, and artifacts collected from jobs, including those of every playbook step.

## Finding a file

- **Gallery** shows pictures as thumbnails and other files as their type with the extension. **List** is a table you can sort by name, size or when it was added. Each file says where it came from: its card, or the run and step (`Recon › Find hosts`), or *Notes and posts*.
- **Group** by the day files were added (Today, Yesterday, the weekday, then the date), by card, or not at all. **Order** is newest or oldest first, largest or smallest first, or by name.
- **Search** matches file names, cards, runs, steps and agents.
- **Filters**: the type chips (*Images*, *Text and logs*, *Data*, *Documents*, *Archives and captures*, *Other*), **Card**, **Playbook run**, **Agent**, **From** (added by people, collected from jobs, snapshots, in notes and posts) and **Added** (today, the last 7 or 30 days, or dates of your choice). Every choice shows how many files it would leave with the other filters as they are. **Clear filters** shows everything again.
- The filters, order and view are kept in the page's address, so a link or bookmark opens the same view.
- On a phone, everything but search folds behind **Filters** (its badge counts the filters in use).

A card's Attachments tab links to Files filtered to that card. The page updates by itself as files are added and deleted.

## Looking at a file

Click a file to open it beside where it came from: card (a link), run, step, agent, who added it, when, size and type.

- **Pictures**: click for full screen.
- **PDFs** are shown as they are.
- **Text, logs and data**: the first 256 KB, with a switch for wrapping lines and **Snapshot of this text** (see [Snapshots](Snapshots)).
- Anything else: download it to open it.

← and → (or the arrows in the header) go to the files around it, in the order of the page. **Download**, **Open the card** and **Delete** (operators) are under the details.

## Choosing files

Tick a file's box (it shows when you point at a file), or Ctrl-click (Cmd-click) it; Shift-click chooses everything between that file and the last one you chose. While anything is chosen, a click chooses rather than opens, and **Esc** clears the choice. A bar at the bottom says how many and how big, and has:

- **View**: look through just the chosen files.
- **Download**: one file as it is, more as a zip.
- **Delete** (operators): asks first.
- **All**: every file shown so far (the page loads more as you scroll; **Choose all** above the files does the same).

**Download all as zip** (or **Download these as zip**, while filtered) gets every file the filters match without choosing them. A zip has a folder per card, a run's steps in folders inside its card, and *Notes and posts* for the rest; artifacts keep the folders they were collected from, and two files of the same name become `notes.txt` and `notes (2).txt`. A zip holds at most 5,000 files.

## For scripts and assistants

- `GET /api/projects/{id}/files` lists them with the same filters (`category`, `source`, `card` (`none` for notes and posts), `run`, `agent`, `since`, `until`, `q`, `sort`, `limit`, `offset`) and the counts for each filter.
- `POST /api/projects/{id}/files/zip` with `{"ids": [...]}` or `{"filter": {...}}` answers with the zip.
- `GET /api/attachments/{id}/thumbnail?size=160|360|720` is a WebP thumbnail, made once and kept.

Tokens need `projects:read` for all three. The MCP tool is `list_project_files`. See [API and Tokens](API-and-Tokens) and [MCP Server](MCP-Server).

## See also

- [Cards](Cards): attachments
- [Jobs and Output](Jobs-and-Output): artifacts
- [Snapshots](Snapshots)
