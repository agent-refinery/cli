# Agent Refinery CLI

The `refinery` command-line tool for [Agent Refinery](https://github.com/agent-refinery) —
it mines your Claude Code sessions for recurring friction (corrections, repeated
instructions, permission denials) and submits distilled suggestions to your team's
Agent Refinery server for review.

This repository hosts the **release binaries only**. The CLI is a standalone executable —
no Node, Bun, or other runtime required to run it.

## Install

```sh
curl -fsSL https://github.com/agent-refinery/cli/releases/latest/download/install.sh | bash
```

This picks the right binary for your platform (macOS/Linux, arm64/x64), verifies its
checksum, and installs to `~/.local/bin/refinery`. If that directory isn't on your
`PATH`, the installer tells you the line to add.

Prefer to do it by hand? Grab the binary for your platform from the
[latest release](https://github.com/agent-refinery/cli/releases/latest), `chmod +x` it,
and move it onto your `PATH`.

## Use

```sh
cd <your repo>
refinery init     # one-time per repo; first run asks for your server URL + device token
refinery push     # extract new sessions from this repo and submit them
```

- `refinery init` auto-detects the repo and its git identity — no flags, no paths to type.
  On the first run it asks once for the server URL and the device token you create in the
  web app under **Devices → Enroll device**.
- `refinery push` extracts and submits. Add `--dry-run` to classify locally without
  sending anything, or `--digests-only` to see what would be sent with no model call.

Your full transcripts never leave your machine — classification runs locally via your own
`claude` CLI. Only distilled candidates are uploaded: a summary, a generalized rule, and
(when your org allows it) 1–3 short verbatim quotes drawn **only from your own typed
messages** — never code, file contents, or Claude's output. Quotes are secret-scrubbed,
capped at three, and visible only within your org. An org admin can turn quote sharing
off, in which case the collector strips them before they ever leave your machine.

## Update

```sh
refinery upgrade
```

Self-replaces with the latest release. The CLI also reminds you, at most once a day, when
a new version is available.
