Castor is a Kanban board that runs your automation. Cards on a project board are either
**manual tasks** for people or **command tasks** for agents. Drag a command card into the
project's active column (*In Progress* by default) and Castor sends it to an agent, which runs it
in a container or the host shell and streams the output back into the card. Parsers turn that
output into typed results (hosts, services, URLs), and what they find becomes the project's
**assets**. **Playbooks** chain commands into a graph that runs as one card.

This wiki is the manual. The [README](https://github.com/emilyastranova/castor#readme) is the
short tour; [docs/](https://github.com/emilyastranova/castor/tree/main/docs) holds the
architecture and the playbook authoring spec.

![A project board](https://raw.githubusercontent.com/emilyastranova/castor/main/.github/assets/screenshots/board.png)

## Start here

1. [Installation](Installation): run the server and web UI with Docker or Podman compose, sign
   in, and change the default admin password.
2. [Agents](Agents): connect an agent so command cards have somewhere to run.
3. [Projects and Boards](Projects-and-Boards) and [Cards](Cards): make a project, add a card
   from the library and drag it into the active column.
4. [Jobs and Output](Jobs-and-Output): watch it run, then read the parsed results.

## How it fits together

![Architecture](https://raw.githubusercontent.com/emilyastranova/castor/main/.github/assets/architecture.svg)

- The **server** (FastAPI) holds projects, cards, the library and jobs, and serves the REST API
  and a WebSocket that keeps every open board live.
- The **web UI** (SvelteKit) is what you use day to day.
- **Agents** are small Python processes on the machines that should run your tools. They connect
  out to the server, take jobs that match them, run each in its own work directory, and stream
  logs and files back.

## The manual

**Running Castor**
- [Installation](Installation): compose, first login, SQLite or Postgres, upgrades, recovery
- [Agents](Agents): installing, tokens, tags, runtimes, host jobs
- [Configuration](Configuration): every setting, environment and in-app
- [Security](Security): roles, the vault, what never leaves the server, hardening
- [Branding](Branding): your company's name and logos on the sign-in page, the rail, tabs and exports
- [Troubleshooting](Troubleshooting): symptoms, causes and fixes

**Using Castor**
- [Projects and Boards](Projects-and-Boards): projects, Home, columns, board and list views
- [Cards](Cards): manual and command cards, comments, fields, duplicates
- [Jobs and Output](Jobs-and-Output): the console, interactive terminals, artifacts, results
- [People and Notifications](People-and-Notifications): roles, mentions, the inbox
- [Assets](Assets): what your tools found, merged per host, service and URL; triggers
- [Files](Files): every file and screenshot of a project, filtered, previewed and zipped
- [Search and Shortcuts](Search-and-Shortcuts): Ctrl/Cmd+K and the keyboard
- [Using Castor on a Phone](Using-Castor-on-a-Phone)

**The library**
- [Commands](Commands): YAML command definitions and the shipped tooling
- [Tools](Tools): how tools reach agents (images, build recipes, host installs)
- [Parsers](Parsers): turning output into results, in YAML or sandboxed JavaScript
- [Variables and the Vault](Variables-and-the-Vault): credentials, settings and target lists

**Automation and integration**
- [Playbooks](Playbooks): multi-step runs with transforms, branches and decisions
- [AI](AI): providers, the failure resolver and drafting
- [Alerts](Alerts): chat and webhook alerts
- [API and Tokens](API-and-Tokens): the REST API with scoped tokens
- [MCP Server](MCP-Server): let AI assistants work with Castor
- [Import and Export](Import-and-Export): move projects and library items between instances
