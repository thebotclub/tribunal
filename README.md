<div align="center">

# Tribunal

**One audit log. One policy engine. One spend ledger. For every coding agent on your team.**

[![PyPI](https://img.shields.io/pypi/v/tribunal.svg?logo=python&logoColor=white)](https://pypi.org/project/tribunal/)
[![npm](https://img.shields.io/npm/v/tribunal.svg?logo=npm&logoColor=white)](https://www.npmjs.com/package/tribunal)
[![CI](https://github.com/thebotclub/tribunal/actions/workflows/ci.yml/badge.svg)](https://github.com/thebotclub/tribunal/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.11%2B-blue)](https://pypi.org/project/tribunal/)

**Tribunal is an open-source governance layer for AI coding agents: it
records what Claude Code, Cursor, Copilot CLI and Codex CLI do, enforces
policy across all of them, and tracks what they cost.**

[Website](https://tribunal.dev) · [Docs](https://tribunal.dev/docs) ·
[Event spec](https://tribunal.dev/spec) · [Pricing](https://tribunal.dev/pricing)

</div>

Claude Code, Cursor, Copilot CLI, Codex CLI -- each has its own logs, its
own caps, and its own admin surface. **Tribunal sits underneath all of
them**, normalises every tool call into a unified event schema, enforces
cross-agent policy, tracks cost, and produces an audit trail your security
and compliance team can actually use.

The CLI, daemon, adapters, policy engine, and event schema are
**open source (MIT)** -- this repo. The hosted dashboard at
[app.tribunal.dev](https://app.tribunal.dev) (team dashboard, SSO,
retention, audit exports to support SOC 2 reviews) is the paid tier.
See [tribunal.dev/pricing](https://tribunal.dev/pricing).

Tribunal is built by [The Bot Club Pty Ltd](https://thebot.club), Melbourne, Australia.

## Install

```bash
# Python (recommended)
pipx install tribunal

# Or via npm (thin launcher; pulls the Python package on first run)
npm install -g tribunal
```

## 60-second quickstart

```bash
tribunal init        # detect installed agents, wire hooks, start the local daemon
tribunal status      # show what is connected
tribunal audit       # show recent entries from the audit log
```

Power-user subcommands:

```bash
tribunal ci .                # quality gates (TDD, secrets, lint; --format sarif)
tribunal scan FILE           # prompt-injection scan on a file or stdin
tribunal policy lint FILE    # validate a policy YAML file
tribunal cost --last 7d      # cross-agent spend over the last 7 days
tribunal pack list           # list available rule packs (soc2, startup, ...)
```

Full reference: [`tribunal/README.md`](tribunal/README.md).
Event schema: [`tribunal/spec/event-schema-v1.json`](tribunal/spec/event-schema-v1.json).

## What it looks like

```text
$ tribunal status

  [T]  Tribunal v3.0.1

  [ok] daemon running on http://localhost:8088
  [ok] 3 adapters wired (claude-code, cursor, copilot)
  [ok] 247 events in the local log (last 24h)
  [!]  1 policy block in the last hour -- see: tribunal audit
```

```text
$ tribunal cost --by agent --last 7d

  Agent           Sessions   Events    Cost (USD)
  claude-code           14     1240        $38.21
  cursor                 9      672        $12.04
  copilot-cli            6      318         $4.91
  ---
  Total                 29     2230        $55.16
```

## Repository layout

```
tribunal/                Python package (PyPI: tribunal)
  src/tribunal/          CLI, daemon, adapters, policy engine
  spec/                  Open event schema (v1) -- versioned, MIT
  cloud/                 Reference Cloudflare worker code (self-host)
  tests/                 Test suite (pytest)
npm-package/             Thin npm launcher (delegates to the Python pkg)
vscode-tribunal/         VS Code extension (preview)
docs/                    MkDocs site
```

## What is open vs paid

| Open source (this repo)        | Paid (tribunal.dev cloud)                    |
|--------------------------------|----------------------------------------------|
| CLI + local daemon             | Hosted dashboard at app.tribunal.dev         |
| All agent adapters             | GitHub sign-in; SAML/OIDC SSO on Compliance |
| Policy engine + YAML rule DSL  | Hosted audit log with retention controls     |
| Event schema (v1, MIT, stable) | Audit exports to support SOC 2 / ISO 27001   |
| Cost tracking + caps           | Multi-org, role-based access control         |
| Reference cloud workers        | Stripe billing, seat management, DPA         |
| MIT licensed, fork freely      | Hosted SLA, dedicated support                |

Self-hosting the cloud workers is fully supported -- see
[`tribunal/cloud/README.md`](tribunal/cloud/README.md).

## Adapters

Tribunal ships with adapters for:

- **Claude Code** -- via hooks in `~/.claude/settings.json`
- **Cursor** -- via the editor extension and proxy
- **GitHub Copilot CLI** -- via shell wrappers
- **OpenAI Codex CLI** -- via process wrappers

New adapters are ~150 lines. If your agent is not on the list,
[open an issue](https://github.com/thebotclub/tribunal/issues/new) and we
will walk you through it.

## Event schema

Every event the daemon sees is normalised to the schema in
[`tribunal/spec/event-schema-v1.json`](tribunal/spec/event-schema-v1.json).
This schema is **versioned and stable** -- v1 will remain backwards
compatible. Build your own dashboards on top of it; it is just JSONL.

## Contributing

We welcome PRs. The fastest impact areas:

- **New agent adapters** -- see [`tribunal/src/tribunal/adapters/`](tribunal/src/tribunal/adapters/)
- **Policy rules library** -- YAML snippets that solve real problems
- **Docs and examples**
- **Bug reports** with a minimal repro

See [CONTRIBUTING.md](CONTRIBUTING.md) for setup and conventions.
See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for community expectations.
Security issues: please follow [SECURITY.md](SECURITY.md).

## License

MIT. See [LICENSE](LICENSE). This repo is the entire open layer; the
hosted service at app.tribunal.dev is a commercial product of
The Bot Club Pty Ltd.

## About

[The Bot Club Pty Ltd](https://thebot.club) · ABN 99 695 980 226 ·
Melbourne, Australia.
Contact: [hello@tribunal.dev](mailto:hello@tribunal.dev) ·
Security: [security@tribunal.dev](mailto:security@tribunal.dev) ·
Privacy: [PRIVACY.md](PRIVACY.md)
