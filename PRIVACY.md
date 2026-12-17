# Privacy & Network Transparency

This document explains every outbound network connection the open-source
Tribunal package makes, why, and how to keep it fully offline.

> **TL;DR** -- Tribunal sends **no telemetry**. By default it makes no
> outbound connections at all: events stay in a local SQLite database on
> your machine. Data leaves your machine only if you turn on one of the
> two opt-in features below.

---

## What runs locally

- The CLI, the policy engine and the prompt-injection scanner run in-process.
- The daemon listens on `127.0.0.1:8088` (localhost only, unless you change
  `--host`) and stores events in SQLite.
- `tribunal policy reload` talks to that local daemon only.

There is no phone-home, no usage analytics, no crash reporting and no
update check.

## Opt-in outbound connections

| Feature | Turned on by | Destination | What is sent |
|---|---|---|---|
| Cloud streaming | `TRIBUNAL_CLOUD_URL` and `TRIBUNAL_TOKEN` | The URL you set (for example the hosted Tribunal ingest API, or your own self-hosted workers in `tribunal/cloud/`) | Batches of unified events (see [`tribunal/spec/event-schema-v1.json`](tribunal/spec/event-schema-v1.json)) |
| Slack alerts | `TRIBUNAL_SLACK_WEBHOOK` | Your Slack incoming webhook | Short alert messages for policy blocks, cost-cap breaches and injection warnings |

The npm launcher (`npm install -g tribunal`) is the one exception at
install time: on first run it installs the Python package from PyPI with
`pipx` or `pip`.

If neither variable is set, Tribunal makes no network requests. Unset them to turn
the features off again.

Events can include prompt text, tool inputs, file paths and commands,
depending on what the agent emits. Review your policy and daemon
configuration before you enable cloud streaming.

## Your coding agents

Claude Code, Cursor, GitHub Copilot CLI and OpenAI Codex CLI make their
own network connections to their vendors. Tribunal does not add to,
proxy or change that traffic. See each vendor's documentation for its
telemetry settings.

## Hosted service

If you send events to the hosted service at app.tribunal.dev, the
[Tribunal Privacy Policy](https://tribunal.dev/privacy) explains how
The Bot Club Pty Ltd handles that data.

## Verification

You can check Tribunal's network behaviour yourself:

```bash
# Linux: list connect() calls made while the daemon runs
strace -f -e trace=connect tribunal serve 2>&1 | grep -E 'connect\('

# macOS: watch the daemon's sockets
sudo nettop -p $(pgrep -f "tribunal serve")
```

With `TRIBUNAL_CLOUD_URL` and `TRIBUNAL_SLACK_WEBHOOK` unset, you should
see no outbound connections.

## Questions?

Email [hello@tribunal.dev](mailto:hello@tribunal.dev) or open an issue at
[github.com/thebotclub/tribunal](https://github.com/thebotclub/tribunal/issues).
Report security issues privately as described in [SECURITY.md](SECURITY.md).
