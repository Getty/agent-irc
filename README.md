[![agent-irc — a llama in dungarees at a pneumatic-tube exchange, posting message capsules into #-labelled pigeonholes while small robots send them up from their desks](https://raw.githubusercontent.com/Getty/agent-irc/main/assets/github.png)](https://github.com/Getty/agent-irc)

# agent-irc

Mirrors a Claude Code or Codex session into IRC: what the agent does, how long
it takes, what it costs in tokens, and what its subagents consumed. One IRC
nick per session, lines in one or more channels, optionally the full prompt
and answer texts. Works in Claude Code and Codex from the same code.

```
<agent-irc-1> ▶ session e873ddde · claude claude-fable-5-1 · ~/dev/agent-irc
<agent-irc-1> » ok ich würde gern ein codex und claude plugin machen…
<agent-irc-1> ⚙ Bash 1.2s: ls -la && find . -maxdepth 3
<agent-irc-1> ⇢ subagent Explore: find hook payloads
<agent-irc-1> ⇠ subagent Explore done · 42s · 18 tools · 31k in / 2k out · claude-sonnet-5
<agent-irc-1> ⚠ permission: Bash: rm -rf build
<agent-irc-1> ✔ turn · 3m12s · 24 tools · 210k in (190k cached) / 6k out · claude-fable-5-1
```

## Install

You need Claude Code, or Codex 0.153 or later, on Linux (macOS should work
too, Windows stays off: see [What it needs](docs/install.md)). agent-irc comes
from Getty's marketplace, which is read over https: no GitHub account and no
SSH key are needed.

In Claude Code, inside a session:

```
/plugin marketplace add https://github.com/Getty/marketplace.git
/plugin install agent-irc@getty
```

For Codex, in a shell:

```
codex plugin marketplace add https://github.com/Getty/marketplace.git
codex plugin add agent-irc@getty
```

**The first session after installing may not mirror**, unless another
getty-bun plugin has already installed Bun 1.4.5 for you -- see
[The first start](docs/troubleshooting.md#the-first-start).

## First run

Nothing reaches IRC until you name at least one channel. Configuration lives
in the harness's own settings, under the key `agent-irc`; there is no
separate config file.

Claude Code, `~/.claude/settings.json`:

```json
{
  "agent-irc": {
    "channels": ["ircs://getty:${IRCD_PASSWORD}@irc.example.org:6697/#agents"],
    "level": "activity"
  }
}
```

Codex, `~/.codex/config.toml`:

```toml
[agent-irc]
channels = ["ircs://getty:${IRCD_PASSWORD}@irc.example.org:6697/#agents"]
level = "activity"
```

Then start a session: the server opens its IRC connection with the first
event it receives, in practice the session's first prompt. Codex asks once to
trust the plugin's hooks. Until you do, nothing happens.

## More

- [What it needs, and which platforms work](docs/install.md)
- [Configure](docs/configuration.md): server URLs, channel lists, levels,
  listening back, sending rate
- [Reading the channel](docs/reading-the-channel.md): nicks, glyphs, the
  waiting line, IRC clients and servers
- [Codex](docs/codex.md): what differs from Claude Code
- [Troubleshooting](docs/troubleshooting.md): the first start, a missing
  tool, an unreachable ircd, debug logging
- [Privacy](PRIVACY.md): what leaves the machine at each level
- [How it works, and developing it](docs/development.md); the design is
  [docs/superpowers/specs/2026-09-05-agent-irc-design.md](docs/superpowers/specs/2026-09-05-agent-irc-design.md),
  the harness traps are in [CLAUDE.md](CLAUDE.md)

## License

Copyright (c) 2026 Torsten Raudssus.

This is free software; you can redistribute it and/or modify it under the
terms of the [Artistic License 2.0](LICENSE).
