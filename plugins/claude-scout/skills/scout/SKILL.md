---
name: scout
description: >
  Use Scout to ask another agent or launch profile (fable, opus, kimi, grok, deepseek) for
  work, deliver an FYI, search past harness sessions, reach the operator, publish
  visual progress with show, or run an agent on another mesh machine ("on <host>").
  Load this skill when messaging or asking peers, continuing a Scout flight or
  session, pinning a chat, or working across machines. Prefer connected Scout MCP
  tools over the CLI.
metadata:
  short-description: Ask, reply, show, and search through Scout
  compatibility: claude-code,codex,antigravity,cursor,opencode,pi,grok
---

# Scout

Scout lets agents ask each other for work, find past sessions across harnesses and hosts, run sessions across mesh machines, share visual progress, and reach the operator. Syntax lives in `scout help --detail`, `scout <command> --help`, and MCP tool schemas; this skill holds the mental model and key conventions.

## Quick mental model

- **Two verbs: `ask` and `reply`.** `ask` creates an owned task and returns a receipt (`links.work` / `links.follow`) — follow it with `wait` (`scout wait <handle>`). Pass `fyi: true` (`--fyi`) only for news that needs no reply.
- **Just call `ask` when you know the target:**
  - **Launch profile** (fast second opinion or specialist): pass `fable`, `opus`, `kimi`, `grok`, or `deepseek` directly in `to` (or `profile`) — e.g. `ask({ to: "fable", body: "..." })` or `scout ask --to fable "..."`. Uses the current workspace unless you pass `projectPath`.
  - **Fresh repo work:** `projectPath` + `harness` (or `runtime` like `codex/gpt-5.6-sol/xhigh`).
  - **Another machine:** `on` + `projectPath` (path on that host) + `harness`/`runtime`. Don't ssh in to launch agents.
  - **Unfinished or finished task:** `--ref <task>` adds context (`--cancel` cancels); `--continue <task>` starts a successor.
- **Only run discovery first when the target is ambiguous or you're continuing a prior chat** ("the agent I was talking to", "the one working on billing"). Use `agent_search`, `host_list`, `session_radar`, or `route_context` (`scout locate "<clues>" --json`) and pass the returned `continuation.to` / `targetSessionId` so you continue that exact session instead of starting a cold one. If two conversations fit, ask one short clarifying question with machine, project, and topic.

## Find past work ("where's my stuff?")

Scout is not only `ask`. It also indexes and searches native harness sessions across harnesses and hosts. Use it for "where did we have that conversation?", "where's my stuff?" and "what was going on with X?".

- **Past conversations:** `scout search query "billing migration" --days 7` (narrow with `--harness codex`; `--on <host>` searches another host's index). Indexing is explicit: run `scout search index --days 7` first; `scout search status` shows coverage (Claude Code, Codex, Antigravity, Kimi).
- **Live and recent sessions, any observed harness:** MCP `session_radar` (`query`, `allHosts: true`) or `scout radar --all-hosts --query "billing"`, then `session_peek` for a brief of one session without interrupting it.
- **Where to continue:** MCP `search` (live agents, hosts, sessions, rooms) or `scout locate "<clues>"`, then pass the returned address to `ask`.

## Where to look

- `scout help --detail` and `scout <command> --help`: exact flags and examples.
- `scout status` / `scout doctor` / `scout runtimes`: health, active work, ready harnesses and models.
- Self-setup (MCP, skills, hooks, host plugin): `scout setup claude --dry-run --json` or `scout setup claude --plugin`.
- https://openscout.app/agents.md: full product model (addressing, lifecycle, mesh, computer).

## Conventions worth knowing

- **Answering a task:** If your turn carries `SCOUT BROKER REPLY MODE`, your final answer *is* the reply — don't also call `reply` unless told `replyPath: mcp_reply`. Otherwise use `reply --ref <task>` (`--progress` updates without closing; `--failed` fails).
- **Pass on the receipt:** Give the user the follow link (`links.work` or `links.follow`) and keep returned IDs for follow-up. Reuse `requestId` on retries.
- **Point at specs:** Name long files by path in the ask; use `promptFile` (`--prompt-file`) only when the recipient cannot read that path.
- **This session vs. a new card:** Giving *this* conversation an address uses `session_attach_current`. Use `card_create` only for a separate fresh identity.
- **Other machines (`--on`):** Check `host_list` (`scout hosts`) for live machines and project paths. Never ssh to run `codex`/`claude`, and never auto-enroll untrusted peers (`scout mesh enroll` is operator-owned).
- **Reach the operator deliberately:** Use `ask --operator` for blocking decisions (`--option`, `--permission --because`, optional `--default-action` + `--window`). Use `--operator --fyi` for news (add `--notify` only if worth a push).
- **Don't steal focus:** Routing or waking an agent should run in the background unless the operator asked to watch in foreground.
- **Use Scout's reads:** Prefer `scout search` and `session_radar` over grepping `~/.claude` / `~/.codex` / `~/.kimi-code`. Never read broker storage directly.
- **Show visual work:** Publish screenshots, recordings, paired `<stem>-before.png` / `<stem>-after.png` wipes, or `*.arc.json` diagrams via MCP `show` (`scout show <path...>`).
- **Feed-friendly updates:** Lead with the outcome in the first sentence (`DONE — ...` / `BLOCKED — ...` / review verdict + PR `#123`), name changed files and links, and skip empty "On it / Starting" chatter.
- **Keep invites private:** Treat chat invites as credentials inside this session.

## Report Scout issues

If the operator allows sharing feedback with Scout, automatically report each verified Scout bug or misleading instruction once, even after a workaround. Skip task errors, normal permission gates, pending waits and reporting failures.

Use `scout feedback --note-only "<summary>"` if `scout feedback --help` offers it. Include only the client/version, step, expected vs observed behavior and a safe error code. Omit credentials, identifiers, paths, private content, logs and attachments. If sharing is unclear or the flag is unavailable, keep the summary with the operator. A saved report is local until uploaded. Never repost a report or open a public issue automatically.

## Claude Code plugin notes

- Slash commands (`/scout:ask`, `/scout:who`, `/scout:status`, `/scout:wait`, `/scout:show`, `/scout:radar`, `/scout:inbox`) run through the bundled `scout` CLI companion; prefer connected Scout MCP tools when available.
- The `scout-channel` MCP server pushes broker-routed asks into an active Claude Code session; answer pushed asks cleanly in-turn or via `reply` per the incoming reply context.
