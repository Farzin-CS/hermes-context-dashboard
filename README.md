<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/logo-dark.svg">
  <img alt="Context Dashboard" src="docs/logo-light.svg" width="420">
</picture>

A context dashboard plugin for [Hermes Agent](https://github.com/NousResearch/hermes-agent). It shows what fills the model's context window, how it grows, and what the agent did with it.

[![Release](https://img.shields.io/github/v/release/Farzin-CS/hermes-context-dashboard)](https://github.com/Farzin-CS/hermes-context-dashboard/releases)
[![License: MIT](https://img.shields.io/github/license/Farzin-CS/hermes-context-dashboard)](LICENSE)

<img src="docs/dashboard.png" alt="Context Dashboard: KPI cards, daily token usage, context composition, activity heatmap, skill, tool and command ledgers, and recent sessions" width="900">

</div>

Context Dashboard adds a **Context Lens** tab to the Hermes dashboard, a `/lens` chat command and a `hermes context-lens` terminal command. All three read the session database Hermes already writes (`state.db`), in read-only mode. Every recorded session is available at once, including the current one. Nothing is sent over the network.

## Features

- **Context composition.** The share of the window taken by the system prompt, tool schemas, skills index, user messages, injected context, assistant replies, reasoning, tool calls and tool results.
- **Trend.** Which assistant step made the prompt grow, and when.
- **Activity.** Skills loaded, tools and commands run with counts and exit codes, and files read, written or edited.
- **Fleet.** Parent and child sessions and async delegations, with each child's tokens and context use.
- **Context events.** Resets, parent continuation, compaction and model changes, in order.
- **Usage overview.** KPI cards, daily token usage and an 8-week activity heatmap across sessions.
- **English and Persian.** The tab follows the dashboard's language picker and switches to a right-to-left layout in Persian.

The current-context number uses the provider's own `prompt_tokens` value when Hermes recorded one. When it did not, the dashboard shows an estimate and labels it as one.

<img src="docs/session.png" alt="Context Lens session detail: context window, composition, trend, file activity, commands, fleet and context events" width="900">

## Installation

```bash
hermes plugins install Farzin-CS/hermes-context-dashboard --enable
```

Manual install:

```bash
git clone https://github.com/Farzin-CS/hermes-context-dashboard \
  ~/.hermes/plugins/context-lens
hermes plugins enable context-lens
```

On Windows the plugin folder is `%LOCALAPPDATA%\hermes\plugins\context-lens`.

Requires Hermes Agent 0.22.0 or newer (tested on 0.22.5 and 0.23.0) and Python 3.10 or newer.

## Usage

Dashboard: run `hermes dashboard` and open **Context Lens** in the sidebar.

Chat, in any Hermes client (CLI, TUI, Desktop, Telegram, Discord and the other gateways):

```text
/lens                  current session, compact
/lens full             full session view
/lens overview 30      last 30 days
/lens session <id>     another session
```

Terminal:

```bash
hermes context-lens                    # last 30 days
hermes context-lens overview --days 7
hermes context-lens overview --days 0  # all time
hermes context-lens session <id>       # one session
hermes context-lens session --json     # machine-readable
```

The terminal output is plain text, so it works over SSH:

```text
Context Lens - last 7 days
================================

Sessions 12 · Turns 84 · Tool calls 431 · Active 3h 18m
Billed 48.2M tokens · est. $1.84 · cache hit 94.1%
In 6.1M · Out 712k · Cache 41.4M

Current context composition (estimated)
  Tool results       ██████           41.2%  183k
  Reasoning          ███              21.8%  97k
  Tool definitions   ██               14.9%  66k
  ...
```

## Configuration

| Option | Effect |
|---|---|
| `--db PATH` | Read another profile's database or a copy of one. |
| `CONTEXT_LENS_DB=PATH` | The same override for the dashboard backend. |
| `--days N` | Window in days. `0` means all time. |
| `--source NAME` | Filter by platform: `cli`, `telegram`, `discord` and so on. |
| `--all` | Include archived sessions. They are excluded by default. |
| `--json` | Print the report as JSON. |

## Updating

```bash
hermes context-lens update           # install the latest release
hermes context-lens update --check   # only check
```

This calls `hermes plugins update context-lens`, so a git install stays a git install.

## How it works

```text
state.db (read-only)
├── sessions / messages / system prompts / tool schemas
├── session_model_usage / async_delegations
└── Hermes' own indexes
          │
          ▼
      lens_core
      ├── /lens ─────────────── chat
      ├── hermes context-lens ─ terminal and JSON
      └── dashboard API ─────── Context Lens tab
```

`lens_core` is a standard-library Python module. It opens the database with `mode=ro`, aggregates the fields Hermes stores, and estimates token sizes with the same byte-aware method as Hermes' `/context` command. The dashboard backend is a FastAPI router with an 8-second cache. The frontend is plain JavaScript on the dashboard SDK, with no build step.

## Performance

Measured on a synthetic Hermes-format database of 500 sessions, 100,000 messages and 260 MB, with Hermes' indexes applied, on Python 3.14 with a warm cache:

| Operation | Time |
|---|---|
| `overview(days=30)` over 100,000 messages | about 1.2 s |
| One session detail, 200 messages | 1 to 2 ms |
| SQL-only scan of all message content | about 0.53 s |
| 30,000 tool-call JSON parses | about 0.24 s |

Most of the overview time is SQLite reading message content for token estimates.

## Accuracy

- Composition and trend are estimates. Hermes does not store a per-request token count for past sessions.
- Daily usage is approximate. A session's total is spread across its assistant-step timestamps.
- Command exit codes are read from the stored tool result. A tool that never reports one shows as unknown.
- Hermes does not store injected memory in the transcript, so it is counted only when it appears in a stored message or system prompt.

## Optional dashboard patches

[`patches/`](patches/README.md) holds two optional patches for the Hermes 0.23 dashboard. The plugin works without them; pick one, because they overlap.

- `hermes-0.23-dashboard-fa.patch` adds the global Persian locale and terminal contrast fixes.
- `hermes-0.23-dashboard-full.patch` adds the same, plus a chat attachment bar and a desktop-style session workspace: session tabs, resizable panes, a session rail with search and pinning, chat bubbles, per-block right-to-left text and a Messages view in Chat.

See [`patches/README.md`](patches/README.md) for install steps.

## Privacy

The plugin makes no network calls and sends no telemetry. JSON exports and the dashboard contain session titles, working-directory paths and command lines, so treat exports with care.

## Development

The Python code uses only the standard library. PyYAML is used when present, to read Hermes' model-length cache and config. The dashboard bundle is plain JavaScript, and React comes from the dashboard SDK.

```bash
python -m unittest discover -s tests -v
hermes plugins doctor . --ci
hermes plugins validate .
```

Run the dashboard against another database:

```bash
CONTEXT_LENS_DB=/path/to/state.db hermes dashboard --port 9123
```

Issues and pull requests are welcome. Run the three checks above before opening a pull request. Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## Credits

Inspired by [bowenliang123/dsh-context](https://github.com/bowenliang123/dsh-context) (Apache-2.0), a context dashboard for DeepSeek Harness. This plugin is a separate implementation for Hermes, not a port of its code.

## License

MIT. See [LICENSE](LICENSE).
