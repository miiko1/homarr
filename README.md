# homarr

[Homarr](https://homarr.dev) — the homelab dashboard, served at **home.miikonet.net**
(Caddy → `192.168.1.50:7575`). Deployed as a Dockhand git stack on the Docker host
(192.168.1.50).

## Stack

| Service | Image | Notes |
| --- | --- | --- |
| `homarr` | `ghcr.io/homarr-labs/homarr:latest` | single container; mounts the Docker socket read-only for the container-integration apps |

## Ports

- `7575:7575` — web UI

## Volumes

| Mount | Notes |
| --- | --- |
| `./homarr/appdata:/appdata` | bind into the stack dir — apps config, integrations, encryption key material |
| `/var/run/docker.sock:/var/run/docker.sock:ro` | read-only Docker integration (container discovery/status) |

## Environment

- `SECRET_ENCRYPTION_KEY` (**required**, fails fast via `:?`) — encrypts stored integration
  secrets; generate with `openssl rand -hex 32`. Lives in Dockhand's encrypted env store.
- `TZ` — optional (commented in compose) for consistent scheduling/logs.

## Hardening

- `no-new-privileges:true`, `stop_grace_period: 30s`
- capabilities: `CHOWN`, `FOWNER`, `SETGID`, `SETUID` (needed to chown `/appdata` at boot)
- Healthcheck: `wget -qO- http://127.0.0.1:7575/api/health` (interval 30s, start 30s)
- Log rotation: json-file 10m × 3
- Network: private `homarr` bridge network

## Deploy

```bash
docker compose up -d
```

Or via Dockhand as a git stack; `SECRET_ENCRYPTION_KEY` lives in the Dockhand encrypted env store.

## Operations & gotchas

- **Healthcheck fix (2026-12-20)**: the committed probe uses `/api/health`, which 404s on current
  Homarr builds — the live stack was fixed to `/api/health/live`. Use that path if you replicate
  the stack.
- **Backups**: `./homarr/appdata` is the whole state (dashboard layout, integrations, encrypted
  secrets material) — back it up before upgrades; without `SECRET_ENCRYPTION_KEY` the stored
  secrets are unrecoverable.
- **Docker socket**: read-only mount is enough for Homarr's integrations; don't widen it.