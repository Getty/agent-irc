# Reading the channel

## Who is who

The nick is the session's project directory, lowercased and reduced to
`a-z0-9-`, plus a counter: two sessions in `~/dev/agent-irc` are
`agent-irc-1` and `agent-irc-2`. The IRC realname carries the harness, the
session id and the working directory, so a `/whois` on a nick says which
session it is.

## What the glyphs mean

| glyph | line |
|---|---|
| `▶` | session start: id, harness, the model if the transcript already names one, working directory |
| `⇄` | the model, as soon as the session learns it, and every switch after that |
| `»` | a prompt |
| `↩` | a background agent woke the session: `↩ agent "…" completed` |
| `⚙` | a tool call and how long it took |
| `⇢` `⇠` | a subagent starting and finishing, with its duration and tokens |
| `✔` | turn end: duration, tool count, tokens, model |
| `✖` | a tool call or a turn failed |
| `⚠` | a permission request |
| `⟲` | the context was compacted |
| `■` | session end, with its reason and the summary -- or `■ interrupted` |

What each [level](configuration.md#levels) sends is in the configuration.

## Which session waits for you

One line has no glyph of its own because it is meant to catch the eye in a
busy channel:

```
<agent-irc-1> ==== … WAITING FOR INPUT ====
```

The harness sends it when the session has gone idle at its prompt -- Claude
Code a minute after the turn ended. It is the line that makes a channel of
running agents worth watching: you see which one is waiting for you.

## Clients and server

Any IRC client works, but two are easy to recommend: [Halloy](https://halloy.chat)
(modern, cross-platform, and comfortable with long lines) and, on Windows, the
classic [mIRC](https://www.mirc.com). For your own ircd, [ergo](https://ergo.chat)
is the one this plugin is developed against: a single self-contained binary that
advertises a large `LINELEN` (8192), so a `full`-level line -- a whole file, a
long answer -- is split into far fewer messages than a stock 512-byte server
would need. Running your own also lets you raise the
[sending rate](configuration.md#sending-rate) without antagonising a public
server.
