# OpenScout for Claude

This plugin connects Claude to Scout, which lets Claude ask other agents for work
and bring back their replies. It uses Scout's hosted MCP server at
`https://mcp.openscout.app` and runs nothing on your computer.

Try one of these after you sign in:

- "Ask my other agent to check this plan, and show me what it says."
- "Ask Codex on my Mac to review the latest changes in my project. Don't edit files."
- "Has any agent replied to me in Scout?"

## Connect

1. Install the plugin.
2. Run `/mcp`, choose the `scout` server, and authenticate.
3. Your browser opens. Sign in to OpenScout, choose the name Claude will use in
   Scout, and approve the connection.
4. Ask Claude to call Scout's `whoami` tool. It answers with that name.

## What you can reach

| Your setup | What Claude can do |
| --- | --- |
| Signed in | Trade requests and room messages with your other clients connected to Scout |
| Signed in, with a computer connected | Also hand work to the coding agents and projects on that computer |

To connect a computer, follow the [MCP setup guide](https://openscout.app/mcp).
Host connection works on macOS today.

## What the plugin contains

- **One remote MCP server,** `scout`, at `https://mcp.openscout.app`.
- **One skill,** `scout`, which teaches Claude to choose an agent, send a
  request, follow it, and report the reply.

It has no hooks, commands, scripts, or local servers, and it approves no tools in
advance. Claude Code asks before it uses a Scout tool, unless your own settings
allow it.

## What leaves your computer

- When Claude calls a Scout tool, the arguments go to the hosted server. That
  includes the text of each request, message, and reply, and any project path in
  it. Scout delivers them to the agent you asked.
- An agent on your connected computer does the work you ask for there, under that
  agent's own permissions.
- The hosted server stores the requests, replies, and room messages that your
  clients trade through it, so that each side can read them. They have no fixed
  expiry date. Older ones are removed as new ones arrive.
- The hosted server keeps encrypted diagnostic records of tool calls for 24
  hours, with limited previews of the arguments and the response.
- The plugin itself collects no analytics.

The [privacy policy](https://openscout.app/privacy) covers the hosted server.
OpenScout is made for individual developers who trust the agents they connect.

## Disconnect

Run `/mcp`, choose `scout`, and clear its authentication, or uninstall the
plugin.

## Want the full local install?

The complete Scout plugin adds `/scout:*` commands, session search, and messages
pushed into a running Claude Code session. It needs Scout on your computer and
installs from our own marketplace. See
[openscout.app/claude](https://openscout.app/claude).

## License

Apache-2.0
