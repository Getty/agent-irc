# Troubleshooting

## The first start

Both harnesses give an MCP server about 30 seconds to start. On the very first
start, the server's own start includes downloading and checking Bun (about
50 MB). That start fits into the 30 s on a fast line (from a local mirror it
took about 1.7 s) and may not on a slow one, but even when it fits, **the first
session is not guaranteed to mirror**: it mirrors only if the server is up
before the session's first prompt. On a slow line it most likely is not; on a
fast one it may be:

- **Claude Code** waits 30 s for the server (measured with 2.1.332), and a
  hook waits only 5 s for a server that is still starting before it skips its
  event. The server opens its IRC connection with the session's first
  delivered event, so a session whose first prompt comes before the server is
  up was not mirrored at all in the measurement -- even where the install
  itself took only 15 s. If the start takes longer than 30 s, Claude Code gives
  up for this session (it does not retry), and for about the next 15 minutes
  new sessions do not even try to start the server. Claude Code kills the
  starter before it can clean up; the starter's watchdog then stops the
  download within about a second, and the next start resumes it from the
  partial file in `~/.getty/runtimes/bun/.downloads/`. The next install also
  removes what a killed one left in `~/.getty/runtimes/bun/.staging/1.4.5/`.
  (This is what the starter does by its source; the measurement was made with
  an older starter, whose download carried on by itself and left the whole
  archive, about 51 MB, in `~/.getty/runtimes/bun/.staging/<id>/`. A
  `.staging/<id>/` directory from an older starter is not removed by a later
  install and is safe to delete.)
- **Codex** waits 30 s for the handshake (measured with 0.148.0); the next
  session simply tries again. Here too a prompt that comes before the server
  is up is not mirrored: with Codex 0.153.4 and no Bun installed yet, the
  session's first prompt was missing from the channel.

Once Bun is in the slot, the server starts in about a tenth of a second and
every session after that mirrors normally. To get past the first start
without losing a session, any one of these works:

- install Bun ahead of time with the starter itself, then start the harness:

  ```
  for f in ~/.claude/plugins/cache/*/agent-irc/*/bootstrap/getty-bun.sh \
           ~/.codex/plugins/cache/*/agent-irc/*/bootstrap/getty-bun.sh; do
      [ -f "$f" ] && sh "$f" ensure
  done
  ```

- Claude Code: give the first session a longer start, in milliseconds:
  `MCP_TIMEOUT=120000 claude`.
- Codex: `startup_timeout_sec` can only be set on a user-level server entry,
  not on a plugin's server, and the entry needs the command as well
  (`-c mcp_servers.irc.startup_timeout_sec=…` alone is rejected). Copy
  `command` and `args` from the plugin's `.mcp.codex.json` into
  `~/.codex/config.toml`:

  ```toml
  [mcp_servers.irc]
  command = "sh"
  args = ["-c", "…the string from .mcp.codex.json…"]
  startup_timeout_sec = 120
  ```

The download comes from `https://github.com/oven-sh/bun/releases`.
`GETTY_BUN_MIRROR` points the starter at a mirror of the same layout instead,
but only where the harness passes it on: Codex passes neither it nor
`GETTY_HOME` to the server it starts (measured with 0.148.0).

## A tool is missing

The tools the first download needs are listed in
[What it needs](install.md#tools-the-first-download-needs). When one is
missing, the install stops before any download with one line beginning
`getty-bun: ` that names it. That line lands in the harness's MCP server log;
to see it in your terminal, run the `ensure` command from
[The first start](#the-first-start). Install what it names, then start a new
session.

## The ircd cannot be reached

If the ircd is unreachable the connection retries with a growing backoff (5,
10, 20, 40, then 60 seconds) while the session runs on; nothing the plugin
does can block, slow or fail a turn.

## Debug logging

Set `AGENT_IRC_DEBUG=1` in the environment the harness starts the server with
to log every raw event, and any transcript read that fails unexpectedly;
stderr lands in the harness's MCP log.
