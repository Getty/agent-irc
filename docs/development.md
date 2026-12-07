# How it works, and developing it

## How it works

The plugin bundles one MCP server, `irc`, which the harness starts with the
session and stops with it: `bin/agent-irc` (Claude Code) or the `sh -c`
command in `.mcp.codex.json` (Codex) hands over to the getty-bun starter,
which runs the committed bundle `dist/server.js` on the pinned Bun. Every hook
is an `mcp_tool` hook that hands the event to that server, which formats a
line and delivers it over the IRC connections it keeps open. Token counts
come from the session transcript. Details in
[the design](superpowers/specs/2026-09-05-agent-irc-design.md).

## Development

With Bun 1.4.5 on `PATH`:

```
bun install           # the dev dependencies: TypeScript and Bun's types
bun run typecheck
bun test
bun run build         # after any change under src/: rebuilds dist/server.js
bun run check         # dist/server.js is byte-equal to a fresh build
```

`dist/server.js` is committed, because a user's machine runs it and never
installs anything. Tests use an in-process fake IRC server
(`tests/fakeirc.ts`; `bun tests/run_fakeirc.ts` runs it standalone) and never
touch the network beyond `127.0.0.1`. See [CLAUDE.md](../CLAUDE.md) for the
two-harness traps.

For debug logging see [Troubleshooting](troubleshooting.md#debug-logging).
