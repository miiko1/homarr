# Architecture

How the homarr stack fits together. Verified against production on
2026-12-27.

## Container

| Container | Image | Health | Notes |
|---|---|---|---|
| `homarr` | `ghcr.io/homarr-labs/homarr:latest` (app version **2.17.1** from `/app/package.json`; image built 2026-12-19) | `wget -qO- http://127.0.0.1:7575/api/health/live`, 30s/5s/5, 30s start — reports `healthy` with `database` + `redis` sub-checks | Name pinned (`container_name: homarr`). Publishes `7575→7575`. Network `homarr` (fixed name, `name: homarr` in compose — not project-prefixed). |

Single container; no sidecars, no compose-managed databases. The health
endpoint's `database`/`redis` sub-checks are Homarr's **embedded**
services (they live under `/appdata`), not separate containers.

## Hardening (all verified in the running container config)

- `security_opt: no-new-privileges:true`
- `cap_add: CHOWN, FOWNER, SETGID, SETUID` — the entrypoint chowns
  `/appdata` to the app uid at boot; nothing else needs root.
- Docker socket mounted **read-only** — container widgets can list/inspect
  but the socket's write surface stays behind the ro mount... (ro on a
  unix socket still permits API calls Homarr's client makes; the ro flag
  is mount-level, the API is what it is. Treat the socket as
  read-ish-and-scary: it's the reason this container's compromise blast
  radius is the whole daemon.)
- Log rotation: json-file, 10 MB × 3.
- `stop_grace_period: 30s` — the app flushes its embedded stores on exit.

## Storage

One bind, everything:

```
<stack dir>/homarr/appdata/  (8.1 MB live)  ->  /appdata
  ├── dashboard layout + user config
  ├── integration configs (Docker, media, uptime, …)
  ├── embedded database (SQLite-class) — users, sessions, integration records
  ├── embedded redis data
  └── encryption key material references
```

`SECRET_ENCRYPTION_KEY` (Dockhand env store) encrypts the integration
secrets inside. Bind, not a named volume: `docker compose down -v` does
**not** delete it (it's not a volume), but `rm -rf` of the stack dir does.

## Network + exposure (verified 2026-12-27)

- Compose network `homarr` (fixed name). Homarr talks to other stacks'
  widgets only via their published LAN ports — it is not attached to any
  other stack's network.
- **Caddy vhost is `home.miikonet.net`.** Consequences, all verified
  2026-12-28:
  - `https://home.miikonet.net` → **200**, the working URL
    (`/api/health/live` healthy through the proxy).
  - `http://192.168.1.50:7575` → origin, same thing.
  - `http://homarr.miikonet.net:7575` → 200, works but non-canonical.
  - `https://homarr.miikonet.net` → empty 200; DNS exists, no meaningful
    vhost behind it — use `home.` until one is added.

## Env → runtime flow

```
Dockhand env store (Prod/homarr)
        │ materialized at deploy
        v
.env.dockhand   (SECRET_ENCRYPTION_KEY)
        │ compose interpolation ${SECRET_ENCRYPTION_KEY:?...}
        v
homarr container env  ->  encrypts integration secrets at rest in appdata
```

The `:?` makes a missing key a hard compose failure — deliberate.

## What touches this stack from outside

- Proxied by the Caddy vhost `home.miikonet.net` → `192.168.1.50:7575`
  (see above). LAN/tailnet clients can also hit `:7575` directly.
- The Docker socket is the only inward reach: container discovery across
  the whole daemon.

## Verified inventory (2026-12-27)

- Homarr 2.17.1; container Up (healthy), 3+ days.
- `/api/health/live` → 200, `database` + `redis` healthy.
- appdata bind 8.1 MB; compose md5-identical repo ↔ live stack dir.
- Caddy vhost `home.miikonet.net` → 200 with healthy API through the proxy; `homarr.miikonet.net` hostname wart documented above.