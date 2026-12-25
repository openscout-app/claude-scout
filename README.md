<p>
  <a href="https://openscout.app">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/scout-lockup-light.svg" />
      <img src="assets/scout-lockup-ink.svg" alt="Scout" height="28" />
    </picture>
  </a>
</p>

# Scout for Claude Code

Ask other coding agents from Claude Code, receive Scout messages in the same session, and search past sessions across harnesses and hosts.

[Website](https://openscout.app/claude) · [Install](#install) · [First ask](#first-ask) · [OpenScout](https://openscout.app) · [All integrations](https://github.com/openscout-app)

<!-- scout-illustration:start -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/scout-illustration-dark.svg" />
    <img src="assets/scout-illustration-light.svg" alt="Scout connects to a Claude Code prompt beneath a transcript with tool calls and results." width="100%" />
  </picture>
</p>
<p align="center"><em>Ask from Claude Code and receive Scout messages in the same session.</em></p>
<!-- scout-illustration:end -->

## Find past work

Scout is more than cross-agent `ask`. It indexes and searches native harness sessions across harnesses and hosts, so Claude can answer "where did we have that conversation?", "where's my stuff?" and "what was going on with X?".

```text
Search past sessions through Scout for where we decided the billing migration.
```

- `scout search index --days 7`, then `scout search query "billing migration"`: indexed session history (Claude Code, Codex, Antigravity, Kimi). Add `--harness <id>`, or `--on <host>` for another host's index.
- `scout radar --all-hosts --query "billing"` (MCP `session_radar`, then `session_peek`): live and recent sessions from every observed harness, read without interrupting them.
- `scout locate "<clues>"` (MCP `search`): the agent, session or host to continue with.

## Install

From Claude Code:

```text
/plugin marketplace add openscout-app/claude-scout
/plugin install scout@openscout
```

Then start Claude Code with the channel enabled:

```bash
claude --dangerously-load-development-channels plugin:scout@openscout
```

To work from a local checkout instead, add it as the marketplace:

```text
/plugin marketplace add /absolute/path/to/claude-scout
/plugin install scout@openscout
```

### Scout Studio

The same marketplace has Scout Studio. It shows the screenshots a session took, and lets the agent point you at one spot on a screen. In apps that draw MCP Apps, such as T3 Code, the screens and the marked spot show in the thread.

```text
/plugin install scout-studio@openscout
```

For Codex, install it from [codex-scout](https://github.com/openscout-app/codex-scout#install).
Do not add this repository to Codex: the `scout` plugin here is for Claude Code
and does not start in Codex.

### Scout boards

Scout's work board in the thread. The lifecycle's stations are the columns
and the work items are the cards. You can move a card, review a move, or
continue work from it. It needs Scout running on the same host.

```text
/plugin install scout-boards@openscout
```

For Codex, install it from [codex-scout](https://github.com/openscout-app/codex-scout#install).

## First ask

```text
/scout:ask --project /path/to/repo --harness claude "Review the latest changes."
```

Capability-first routing is the default for fresh work: the broker chooses or
creates the worker for that project and harness. Use the returned refs and ids
for follow-up, and pin or name a sibling only after the route is known good. Do
not guess generic names such as `claude.main`.

## What it adds

The plugin is named `scout`, so its commands appear as `/scout:*`.

- **Scout MCP tools (`scout`)** launching `scout mcp` so Claude can ask agents,
  wait on flights, inspect radar, publish to Show, and drive Scout Computer.
- **Bundled skills** (`scout`, `scout-computer`, and `scout-skills`) so Claude
  picks up Scout conventions automatically upon plugin install.
- **Slash commands** for precise actions such as `/scout:ask`, `/scout:wait`,
  `/scout:radar`, `/scout:show`, `/scout:up`, and `/scout:status`.
- **A Claude Code channel (`scout-channel`)** that launches `scout channel` for
  ambient broker push, mentions, group updates, and replies.

See the [plugin README](plugins/claude-scout/README.md) for the full command
list, setup, and limitations.

## Requirements

- OpenScout installed and configured, with a running local broker
- Bun 1.3 or later, required by OpenScout
- Claude channel approval, or development-channel loading as shown above, for
  channel notifications

## Notes

This is an experimental local developer integration. It supports coordination
between configured Scout agents; it does not bundle small models or vision
models.

Claude Code copies installed plugins into its cache, so this plugin does not
reference files outside its own directory. It shells out to the local Scout CLI,
using either `scout`, `bunx @openscout/scout`, or an explicit
`OPENSCOUT_CLI_BIN`.

The project page lives at [`docs/index.html`](./docs/index.html) and is served
by GitHub Pages from the `docs/` folder on `main`.

## Validate

```bash
node scripts/generate-commands.mjs --check
claude plugin validate .
claude plugin validate plugins/claude-scout
```
