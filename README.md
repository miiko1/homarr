# homarr

Homarr is the homelab dashboard — a single launchpad page that tiles links,
apps, and live widgets (Docker container status, media requests, uptime,
download progress) into one start page for the whole stack. It runs
[Homarr 2.17.1](https://homarr.dev) (verified from the container's
`/app/package.json`) as a single hardened container with a read-only
Docker socket for its container-integration widgets.

- **Working URL:** `https://home.miikonet.net` (Caddy vhost → `192.168.1.50:7575`, verified 200 with healthy `/api/health/live` through the proxy, 2026-12-28).
- **Deployment:** Dockhand **git stack** `homarr` (environment `Prod`) on
  the Docker host; the stack dir is a checkout of this repo plus a
  host-local `homarr/appdata` bind.
- **State:** one bind directory (`./homarr/appdata`, 8.1 MB live) + the
  `SECRET_ENCRYPTION_KEY` in the Dockhand env store. No databases — Homarr
  embeds its own (SQLite/Redis-inside-container under appdata; the health
  endpoint reports both as healthy).

Everything below was verified against the live stack on 2026-12-27.

## Stack

| Service | Image pin | Notes |
|---|---|---|
| `homarr` | `ghcr.io/homarr-labs/homarr:latest` | Single container, name pinned to `homarr`. App on 7575, published as `192.168.1.50:7575`. Built-in healthcheck (`wget /api/health/live`, 30s/5s/5, 30s start). Hardening: `no-new-privileges`, capped caps (CHOWN/FOWNER/SETGID/SETUID), log rotation 10m×3. Image built 2026-12-19 (latest tag, unpinned digest). |

## Architecture

```
     browser (LAN / tailnet)
           |
           v
   Caddy vhost: home.miikonet.net -> http://192.168.1.50:7575 (TLS via 1.1.1.1 resolver)
   (https://home.miikonet.net verified 200; direct origin http://192.168.1.50:7575 also works)
           |
           v
   homarr:7575  (single container, network "homarr")
     ├── /appdata            <- bind ./homarr/appdata (stack dir, 8.1 MB)
     │     dashboard layout, integrations, embedded db + redis data
     └── /var/run/docker.sock (ro)   <- container-discovery widgets
```

- **URL reality (verified 2026-12-28):** the Caddy vhost is
  **`home.miikonet.net`** (`reverse_proxy 192.168.1.50:7575`, TLS via
  `1.1.1.1` resolver) — `https://home.miikonet.net` serves the dashboard
  (200, `/api/health/live` healthy through the proxy).
  `homarr.miikonet.net` resolves and 308-redirects to https but serves an
  empty 200 — no meaningful vhost behind it; use `home.miikonet.net` or the
  origin directly (`http://192.168.1.50:7575`).
  The live Docker host is canonically `192.168.1.21`; this repo uses the
  house scrub address `192.168.1.50` everywhere.
- **Ports:** `7575:7575` only.
- **Storage:**

| Mount | Purpose | Size (2026-12-27) |
|---|---|---|
| `./homarr/appdata` (bind, stack dir) → `/appdata` | Everything persistent: dashboard layout, integration configs, embedded database + redis data, encryption key material references. | 8.1 MB |
| `/var/run/docker.sock` (ro) | Docker API for container widgets/status. | — |

- **Configuration:** one required env var, `SECRET_ENCRYPTION_KEY`
  (compose fails fast with `:?` if unset). Real value lives in the
  Dockhand env store (stack `homarr`, env `Prod`), materialized next to
  `compose.yaml`. Template: [`.env.example`](.env.example). `TZ` is
  optional (commented out in compose).

## Prerequisites

- Docker Engine + Compose v2; Dockhand for the production deploy.
- The Docker socket (mounted read-only). Without it the dashboard still
  runs — Docker widgets just stay dead.
- Optional: reverse proxy + DNS for access beyond the LAN (today that's
  the `home.miikonet.net` Caddy vhost — see URL reality above).
- `openssl` for the encryption key (`openssl rand -hex 32`).

## Setup from scratch

### Directory layout

The deploy directory (live:
`/var/lib/docker/volumes/miko_dockhand_data/_data/stacks/Prod/homarr/`)
contains this repo's files plus the host-local appdata:

```
homarr/
├── compose.yaml        # this repo, verbatim (md5-verified against live)
├── .env.example        # template (this repo)
├── .env.dockhand       # SECRET_ENCRYPTION_KEY — Dockhand env store, not committed
└── homarr/
    └── appdata/        # bind mount: ALL persistent state (created on first boot)
```

### Secrets (.env)

| Variable | Purpose | Generate with |
|---|---|---|
| `SECRET_ENCRYPTION_KEY` | **Required.** Encrypts stored integration secrets (API keys for the widget integrations). Losing it = stored secrets unrecoverable; keep it with the appdata backup. | `openssl rand -hex 32` |
| `TZ` | Optional; consistent scheduling/log times. | — |

### Compose file

Identical to [`compose.yaml`](compose.yaml) (md5
`b3b7f6e8ea6a4711f3a284b6477369f8`, verified byte-identical in the live
stack dir):

```yaml
name: homarr-stack

services:
  homarr:
    image: ghcr.io/homarr-labs/homarr:latest
    container_name: homarr
    restart: unless-stopped
    environment:
      SECRET_ENCRYPTION_KEY: ${SECRET_ENCRYPTION_KEY:?Set SECRET_ENCRYPTION_KEY in .env}
      # TZ: Europe/London   # optional: set timezone for consistent scheduling/logs
    volumes:
      - ./homarr/appdata:/appdata
      - /var/run/docker.sock:/var/run/docker.sock:ro  # docker integration (read-only)
    ports:
      - "7575:7575"
    cap_add:
      - CHOWN
      - FOWNER
      - SETGID
      - SETUID
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1:7575/api/health/live"]
      interval: 30s
      timeout: 5s
      retries: 5
      start_period: 30s
    security_opt:
      - no-new-privileges:true
    stop_grace_period: 30s
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
    networks:
      - homarr

networks:
  homarr:
    name: homarr
```

### Validate and start

```sh
mkdir -p homarr/appdata            # the bind target must exist
docker compose config -q
docker compose up -d
docker ps --filter name=homarr     # Up (healthy) after ~30s
curl -sf http://127.0.0.1:7575/api/health/live
```

First boot creates the admin account via the setup wizard at the web URL.

## Usage

### Web UI

Browse to `https://home.miikonet.net`, run the setup wizard, then
add integrations (Docker, the media stack, uptime services) and arrange
the dashboard. The Docker integration discovers containers through the
read-only socket — verified live: the health endpoint reports both
embedded services healthy:

```json
{
  "status": "healthy",
  "healthChecks": {
    "database": {"status": "healthy", "latency": 1.08},
    "redis": {"status": "healthy", "latency": 3.25}
  }
}
```

### API

Homarr serves a REST API under `/api/`. The unauthenticated health probe
is the canonical liveness check (verified):

```sh
curl -s http://192.168.1.50:7575/api/health/live
# {"status":"healthy","healthChecks":{"database":{...},"redis":{...}}}
```

Everything else needs the session/JWT from login. Endpoint notes:
[docs/api.md](docs/api.md).

## Healthchecks and troubleshooting

The container carries the only healthcheck in this stack, and it's a
real end-to-end probe (app + embedded database + redis):

```sh
docker ps --filter name=homarr     # Up (healthy)
curl -sf http://192.168.1.50:7575/api/health/live
```

Unhealthy container, missing widgets after a move, the broken-https
trap, appdata loss: [docs/troubleshooting.md](docs/troubleshooting.md).

## Operations

- **Backup:** tar `./homarr/appdata` (8.1 MB) **plus** the
  `SECRET_ENCRYPTION_KEY` value — the dump is useless without the key.
  Runbook: [docs/operations.md](docs/operations.md).
- **Upgrades:** `latest` tag, unpinned — treat pulls as real upgrades;
  appdata migrations run on start. Back up first.
- **Env/secrets:** Dockhand env store → `.env.dockhand`; the encryption
  key must never rotate alone (see operations).

## Docs

- [docs/architecture.md](docs/architecture.md) — container, appdata layout, socket, hardening
- [docs/api.md](docs/api.md) — health API, auth, integration API notes
- [docs/operations.md](docs/operations.md) — backup/restore, upgrades, key rotation
- [docs/troubleshooting.md](docs/troubleshooting.md) — unhealthy, broken https, widget failures