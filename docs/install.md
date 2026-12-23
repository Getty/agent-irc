# What agent-irc needs

The install lines are in the [README](../README.md#install). This page says
what the plugin needs on the machine and on which platforms it runs.

## Bun, installed for you

The server is TypeScript and runs on [Bun](https://bun.sh) 1.4.5, which you do
not install yourself: the plugin starts through the getty-bun starter
(`bootstrap/getty-bun.sh`), and on first use that starter downloads Bun 1.4.5
from Bun's GitHub releases, checks it against the SHA-256 pinned in the
starter, and puts it in a per-user slot that every getty-bun plugin shares:
`~/.getty/runtimes/bun/1.4.5/<target>/` (`GETTY_HOME` moves `~/.getty`). If
another getty-bun plugin already put 1.4.5 there, nothing is downloaded. No
Node, no `npm install`.

That download happens while the first session starts, and that session may
not be mirrored: see [The first start](troubleshooting.md#the-first-start).

## Tools the first download needs

That first download needs `curl` or `wget`, `flock` (on macOS the system's
`perl` instead), `mktemp`, `sha256sum` or `shasum`, and one program that
unpacks a zip archive: Info-ZIP `unzip`, `bsdtar` or `python3` (a full one:
Debian's `python3-minimal` alone does not do). A Debian or Ubuntu desktop has
`python3`; on a minimal system install `unzip` (and `curl` if it is missing):

```
sudo apt-get update && sudo apt-get install -y unzip curl
```

The starter installs nothing into the system itself. When a tool is missing,
the install stops before any download: see
[A tool is missing](troubleshooting.md#a-tool-is-missing).

## Platforms

| platform | state |
|---|---|
| Linux, x64 (with or without AVX2) and aarch64, glibc | supported |
| Linux with musl libc (Alpine) | not supported: the starter refuses, the server does not start |
| macOS, x64 and Apple silicon | should work, not tested: the starter installs Bun there and the server has nothing Linux-specific, but agent-irc has not been run on a Mac yet |
| Windows | off, see below |

**Windows** is not supported: there the plugin installs and stays off. Under
Claude Code it stays off quietly: Claude Code starts `bin/agent-irc.exe` in
place of the server, which connects and does nothing, so the hooks report no
missing server and nothing reaches IRC (see
[winlaunch/README.md](../winlaunch/README.md)). Under Codex the server is
started as `sh -c …`, which a Windows machine without a POSIX `sh` cannot
run: the server does not start, and nothing reaches IRC either. The
Claude Code half was seen on a Windows 11 machine; the Codex half has not been
tried on one.
