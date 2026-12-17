# Tribunal -- self-hosted examples

## Docker Compose stack (planned, work in progress)

> **Status:** this stack is not ready to run yet. There is no published
> container image, and the daemon does not yet read the settings this file
> passes it. Today the daemon runs on each developer machine
> (`tribunal serve`) and stores events in a local SQLite file
> (`~/.tribunal/events.db`). A shared, self-hosted deployment is planned.

```bash
cd tribunal/examples
cp .env.example .env       # edit secrets
docker compose up -d
```

When finished, it is meant to start:

- `tribunal` daemon on `:8088`
- `caddy` reverse proxy on `:80`/`:443` (optional -- comment it out if you have your own ingress)

Each developer machine then runs the CLI against this daemon:

```bash
export TRIBUNAL_DAEMON_URL=http://tribunal.internal:8088
tribunal adapter claude-code
tribunal adapter cursor
```

## Policy packs

The `policies/` directory mounts read-only into the daemon at `/policies`. Two starter packs ship here:

- **`starter.yaml`** -- sensible defaults for any team. Deny `.env` writes, warn on `sudo`, ask before `git push` and `rm -rf`.
- **`strict.yaml`** -- for production-adjacent repos. Denies infra/prod writes, kubectl against prod contexts, and trips a $25/session kill switch.

Combine with shipped packs (`secrets-readonly`, `no-prod-writes`, `soc2-baseline`) for layered defence.

## Backups

The daemon's event store is a plain SQLite file, so back it up with your
usual tooling:

```bash
# nightly
sqlite3 ~/.tribunal/events.db ".backup /backup/events-$(date +%F).db"
```

Signed (tamper-evident) audit exports are planned, not yet built.

## Upgrades

```bash
docker compose pull tribunal
docker compose up -d
```

Migrations run automatically on daemon start.
