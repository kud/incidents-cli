<div align="center">

<img src="assets/icon.svg" width="128" alt="incidents-cli icon" />

# Incidents CLI

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![npm](https://img.shields.io/npm/v/%40kud%2Fincidents-cli?style=flat-square&color=CB3837)
![MIT](https://img.shields.io/badge/licence-MIT-22C55E?style=flat-square)

**Which of the services you depend on are declaring trouble right now: vendor status pages in one terminal view**

<a href="https://kud.io/projects/incidents-cli">Website</a> · <a href="https://kud.io/projects/incidents-cli/docs">Documentation</a>

</div>

## Features

It reads each vendor's own status page, worst first, and tells you what they have **declared**. A green row is not proof your calls work; a page it cannot read is shown as `? unreadable` and counts as not green, never as fine.

- **One view of every vendor** — a list worst first, or a board with a card per service in trouble and the healthy ones in a grid
- **Honest about gaps** — an unreadable page is never shown as fine, and fails the exit code
- **Watch mode** — polls every few minutes and prints a line, or runs a command, only when a status changes
- **Scriptable** — `--json` on every form, meaningful exit codes, static output whenever there is no TTY
- **Configurable** — 21 built-in services, plus any Statuspage, RSS feed or plain link you add

![The board: a filter column that doubles as the tally, a card per service in trouble, the healthy ones a line each](assets/board.png)

![The list (v): every service, worst first, with a preview of the selected one](assets/list.png)

![One service in detail: open incidents, affected components, earlier ones](assets/detail.png)

▶ [Watch the 54-second demo](assets/demo.mp4), recorded from the real CLI on invented services. Music: "[Nightfall](https://freemusicarchive.org/music/beat-mekanik/euphoria/nightfall-4/)" by Beat Mekanik, CC BY 4.0.

## Install

```sh
npm install -g @kud/incidents-cli
```

Node 22.12 or later.

## Use

| Command                    | What it does                                                             |
| -------------------------- | ------------------------------------------------------------------------ |
| `incidents`                | Interactive view: live list, worst first, rows fill in as they answer    |
| `incidents <service>`      | Interactive view opened on that service's detail                         |
| `incidents list [service]` | One-shot static output: the overview, or one service's detail            |
| `incidents services`       | One service per line: id, name, aliases (comma-separated), tab-separated |
| `incidents watch`          | Polls every few minutes and prints one line per status change            |

In the interactive view the arrows mean depth: `←` and `→` move between the filters, the services and a service's page, and `↑↓` (or `j k`) move within the one that has the keys. On the board `←→` also move between cards. `?` shows every key.

| Key                    | Action                                                  |
| ---------------------- | ------------------------------------------------------- |
| `↑↓`, `j k`            | Move within the pane that has the keys                  |
| `←` `→`                | Between the filters, the services and a service's page  |
| `⏎`                    | Open the service, or the filter                         |
| `/`                    | Search names and aliases; `esc` clears it               |
| `v`                    | Switch between the list and the board, remembered       |
| `o`                    | Open in the browser: the incident, else the status page |
| `z`                    | Hide or show the ok services                            |
| `p`                    | Pin or unpin the selected service                       |
| `s`                    | Sort by status (worst first) or by name                 |
| `g` `G`, `PgUp` `PgDn` | First, last, a page at a time                           |
| `r`                    | Refresh                                                 |
| `?`                    | Every key                                               |
| `q`                    | Quit                                                    |

`tab` also switches between the filters and the services. The view and the sort are independent, and the service name leads every row. Whenever a filter, `z` or a search hides services, a line under the list says how many and which key brings them back.

Add `--json` to any form for JSON records. With no TTY on stdin or stdout, or `CI` set, every form falls back to the static output (or JSON), so pipes, `$(...)` and cron never hang.

### Exit codes

| Code | Meaning                                                     |
| ---- | ----------------------------------------------------------- |
| 0    | All clear (maintenance and manual-link rows count as clear) |
| 1    | Something is degraded, or a page could not be read          |
| 2    | Usage: an unknown service, flag or value, or a bad config   |

The interactive view exits 0 on quit.

### Watch mode

`incidents watch` polls every service every five minutes (`--interval <minutes>` to change it) and prints a line only when something changes: clear to trouble, trouble to clear, a change of severity (`minor`, `major`, `critical`), or a page becoming unreadable or readable again. An unreadable page counts as trouble. The first poll sets the baseline: as text, one line on stderr (`watching 21 services every 5m · 2 in trouble now`); with `--json` and for `--exec`, each service already in trouble is reported with `from` set to `null`. Text lines are padded into columns and read `old → new`. It never opens the interactive view; `ctrl-c` stops it and exits 0.

```sh
incidents watch
incidents watch --interval 2 --json
```

With `--json`, each change is one JSON object per line:

```json
{
  "service": "github",
  "name": "GitHub",
  "from": "clear",
  "to": "minor",
  "headline": "Elevated API errors",
  "url": "https://stspg.io/abc",
  "at": "2026-01-01T10:00:00.000Z"
}
```

`--exec "<command>"` runs a command through your shell once per change, with that JSON on stdin and the same facts in `INCIDENTS_SERVICE`, `INCIDENTS_FROM`, `INCIDENTS_TO`, `INCIDENTS_HEADLINE` and `INCIDENTS_URL`. Its output goes to stderr, so a `--json` stream stays clean. A command that fails, or runs past 30 seconds and is stopped, is reported on stderr and the watch carries on. On macOS, a desktop notification:

```sh
incidents watch --exec 'osascript -e "display notification \"$INCIDENTS_HEADLINE\" with title \"$INCIDENTS_SERVICE: $INCIDENTS_TO\""'
```

`incidents watch --mock` replays a scenario in which services flip between polls, to try a command without waiting for a real outage.

## Configuration

`${XDG_CONFIG_HOME:-~/.config}/incidents/config.yml`, then every `config.d/*.yml` merged over it by service id, in lexical order. `INCIDENTS_CONFIG=<file>` replaces both.

```yaml
timeout: 4000 # milliseconds per request, default 4000
view: list # the view to open on: list (default) or board
sort: status # the order to open on: status, worst first (default), or name
services:
  github: {} # take the built-in entry as it is
  claude:
    pinned: true # always at the top of the overview, always a card
  aws:
    regions: [us-east-1, us-west-2] # override fields of a built-in entry
  npm:
    enabled: false # drop one
  acme:
    name: Acme # a full entry defines a new service
    kind: statuspage
    url: https://status.acme.example
    aliases: [ac]
```

The view you last chose with `v` is remembered in `${XDG_STATE_HOME:-~/.local/state}/incidents/state.json` and wins over `view` until you delete that file.

With no config file the defaults are `github`, `npm`, `cloudflare` and `claude`, and one muted line names the config path.

`list`, `services`, `watch` and `help` are reserved words and cannot be a service id or alias; loading fails with exit 2 and a message naming the file and the id. Any other configuration error also exits 2.

### Built-in services

`github`, `claude`, `openai`, `vercel`, `cloudflare`, `npm`, `docker`, `figma`, `linear`, `notion`, `gandi`, `todoist`, `bluesky`, `jira`, `confluence`, `bitbucket`, `sentry`, `harness`, `datadog`, `slack`, `aws`.

### Kinds

| Kind         | Reads                                                                                                    |
| ------------ | -------------------------------------------------------------------------------------------------------- |
| `statuspage` | Atlassian Statuspage v2: `<url>/api/v2/summary.json`, history from `<url>/history.rss`                   |
| `rss`        | An incident feed only. Current state comes from how recent the last post is (`window`, hours, default 6) |
| `slack`      | Slack's status API                                                                                       |
| `aws`        | AWS Health's public event list; `regions` narrows it, global events always count                         |
| `link`       | No machine-readable page: the row points at `url` and claims nothing                                     |

Other fields: `aliases`, `note` (printed under the detail), `timeout` (per service, milliseconds), `pinned` (`true` keeps the service at the top of the interactive view, in a Pinned group, always as a card; `p` pins or unpins in the view, and that choice overrides the config until it is changed again).

## JSON records

`incidents list --json` prints an array, worst first. `incidents list <service> --json` prints one record, with its history loaded.

```json
{
  "id": "github",
  "name": "GitHub",
  "url": "https://www.githubstatus.com",
  "kind": "statuspage",
  "fetched": "ok",
  "indicator": "minor",
  "description": "Partially Degraded Service",
  "components": [{ "name": "API", "status": "degraded_performance" }],
  "active": [
    {
      "title": "Elevated API errors",
      "link": "https://stspg.io/abc",
      "date": "2026-01-01T10:00:00Z",
      "impact": "minor"
    }
  ],
  "recent": [{ "title": "Earlier incident", "link": "https://…", "date": "…" }],
  "historyLoaded": true,
  "historyFailed": false,
  "note": ""
}
```

| Field           | Meaning                                                                                                   |
| --------------- | --------------------------------------------------------------------------------------------------------- |
| `fetched`       | `ok`, or `failed` when the page could not be read                                                         |
| `indicator`     | `critical`, `major`, `unknown`, `minor`, `maintenance`, `none` or `link`, worst first in that order       |
| `components`    | Components with their raw vendor status; `operational` ones are included                                  |
| `active`        | Incidents open now                                                                                        |
| `recent`        | Past incidents, newest first; empty until history is loaded                                               |
| `historyLoaded` | `true` once history was requested for this record                                                         |
| `historyFailed` | `true` when the history feed could not be read, so an empty `recent` is not a claim that nothing happened |

`unknown` is the JSON name for what the screen shows as `? unreadable`: the page could not be read. It sorts above every healthy row and fails the exit code.

## Environment

| Variable           | Effect                                             |
| ------------------ | -------------------------------------------------- |
| `INCIDENTS_CONFIG` | A single config file, replacing the default lookup |
| `XDG_STATE_HOME`   | Moves the file that remembers the last view        |
| `NO_COLOR`         | Plain output                                       |
| `CI`               | Forces the static output                           |

Requests identify themselves as `incidents-cli/<version>`.

## Development

```sh
npm install
npm run dev -- --mock
npm test
```

`--mock` swaps every data source for fixtures; `--screen <name>` opens straight on a screen (`--screen list` prints the names).

`scripts/shots.yml` describes the images above: each one is the same fixtures, captured with [vhs](https://github.com/charmbracelet/vhs) at 160 columns, nothing typed or prompted in frame.

`npm run demo:build` writes the web demo to `demo/`: one recording per screen (`--screen list`), from the same fixtures, replayed in the browser by [cli-shot](https://github.com/kud/cli-shot). `vercel.json` serves it under `/projects/incidents-cli/demo`.

## Licence

MIT

📚 **Full documentation → [incidents-cli/docs](https://kud.io/projects/incidents-cli/docs)**
