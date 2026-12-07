# Codex: what differs from Claude Code

agent-irc runs in Codex from the same code as in Claude Code, with the
differences below.

## The session's closing line

Codex does not deliver `SessionEnd` to MCP tool hooks, but the server still
ends the session with the same closing `QUIT` summary line as Claude Code:
both harnesses end the server process with a signal rather than a
`SessionEnd` event, and the server catches that signal to send it. See
[CLAUDE.md](../CLAUDE.md) for details.

## Limitations

In Codex 0.153, and unchanged in the 0.154 alpha: no `⇢`/`⇠` subagent
start/stop lines at any level (Codex never delivers the hooks for them); a
Codex subagent's own tool calls appear as, and count toward, the main turn
instead of the subagent; `PermissionRequest`/`PostCompact` carry less detail
than on Claude Code; and a custom `CODEX_HOME` does not work, because Codex
does not pass that variable to the MCP server it starts, so the plugin looks
for itself -- and for your settings -- in `~/.codex` regardless. Claude
Code's `CLAUDE_CONFIG_DIR` is passed through and does work. Codex 0.148.0,
older than all of that, does not run the plugin's hooks at all
(`MCP invocation is not available yet`), so nothing reaches IRC from it; use
0.153 or later. See [CLAUDE.md](../CLAUDE.md) for the measurements.
