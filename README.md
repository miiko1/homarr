# homarr

[Homarr](https://homarr.dev) — the homelab dashboard: a single page that tiles links, apps, and
live widgets (download progress, media requests, uptime, Docker container status) into a launchpad
for the whole stack. Served at **home.miikonet.net** (Caddy → `192.168.1.50:7575`). Deployed as a
Dockhand git stack on the Docker host (192.168.1.50).

## Stack

| Service | Image | Notes |
| --- | --- | --- |
| `homarr` | `ghcr.io/homarr-labs/homarr:latest` | single container; mounts the Docker socket read-only for the container-integration apps |

## Architecture

```
Caddy (home.miikonet.net) ──> 192.168.1.50:7575 ──> homarr:7575
                                                     ├── /appdata (bind ./homarr/appdata)
                                                     └── /var/run/docker.sock (ro)
```

Homarr is stateless apart from `./homarr/appdata` (dashboard layout, integrations, encryption key
material). The read-only Docker socket powers its container-integration apps (live container
status, start/stop from the dashboard). It runs on a private `homarr` bridge network.

### Ports

- `7575:7575` — web UI

### Volumes

| Mount | Notes |
| --- | --- |
| `./homarr/appdata:/appdata` | bind into the stack dir — apps config, integrations, encryption key material |
| `/var/run/docker.sock:/var/run/docker.sock:ro` | read-only Docker integration (container discovery/status) |

### Environment

- `SECRET_ENCRYPTION_KEY` (**required**, fails fast via `:?`) — encrypts stored integration
  secrets; generate with `openssl rand -hex 32`. Lives in Dockhand's encrypted env store.
- `TZ` — optional (commented in compose) for consistent scheduling/logs.

### Hardening

- `no-new-privileges:true`, `stop_grace_period: 30s`
- capabilities: `CHOWN`, `FOWNER`, `SETGID`, `SETUID` (needed to chown `/appdata` at boot)
- Healthcheck: `wget -qO- http://127.0.0.1:7575/api/health` (interval 30s, start 30s)
- Log rotation: json-file 10m × 3
- Network: private `homarr` bridge network

## Prerequisites

- Docker Engine + Compose v2 on the host.
- The Docker socket is mounted read-only — Homarr's container widgets need it; without it the
  dashboard still runs but Docker integrations are dead.
- Optional: reverse proxy + DNS (`home.<your-domain>`) for access beyond the LAN.

## Setup from scratch

### 1. Directory layout

```
homarr/
├── compose.yaml        # the stack (committed)
├── .env                # SECRET_ENCRYPTION_KEY (+ optional TZ) — not committed
├── .env.example
└── homarr/appdata/     # created on first start — the entire Homarr state
```

### 2. Configure `.env`

```bash
cp .env.example .env
# generate the encryption key:
echo "SECRET_ENCRYPTION_KEY=$(openssl rand -hex 32)" >> .env
```

| Variable | Required | Purpose | Example | Generate with |
| --- | --- | --- | --- | --- |
| `SECRET_ENCRYPTION_KEY` | yes | encrypts stored integration secrets | 64 hex chars | `openssl rand -hex 32` |
| `TZ` | no | timezone for scheduling/logs | `Australia/Perth` | — |

### 3. compose.yaml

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
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1:7575/api/health"]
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

### 4. Validate and start

```bash
docker compose config
docker compose up -d
docker compose logs -f homarr
```

## Usage

- **Web UI**: `https://home.miikonet.net`. First run creates the admin account. Then add apps
  (tiles) and integrations (Docker, Sonarr/Radarr, download clients, etc.) from the dashboard
  editor.
- **API**: Homarr exposes a REST API under `/api`, authenticated with the web UI's session cookie
  (log in once in a browser, then reuse the cookie). Unauthenticated liveness works out of the box:

```bash
BASE=https://home.miikonet.net
curl -s "$BASE/api/health/live"     # liveness (200 when up)
curl -s "$BASE/api/health"          # readiness (404 on current builds — see below)
```
- **Day-2 ops**:

```bash
docker compose stop && docker compose start
docker compose pull && docker compose up -d   # upgrade
docker compose logs -f homarr
```

## Healthchecks & troubleshooting

- **Healthcheck fix (2026-12-20)**: the committed probe uses `/api/health`, which 404s on current
  Homarr builds — the live stack was fixed to `/api/health/live`. Use that path if you replicate
  the stack. (Verified against the live instance: `/api/health` → 404, `/api/health/live` → 200.)
- **Container marked unhealthy despite working UI**: that's the `/api/health` 404 above — update
  the probe to `/api/health/live`.
- **Integration secrets gone after restore**: they're encrypted with `SECRET_ENCRYPTION_KEY`; if
  you restore `appdata` without the same key, stored secrets are unrecoverable. Keep the key with
  the backup.
- **Docker widgets empty**: confirm the socket mount is present and the Homarr user can read it.
- **Permission errors on `/appdata`**: the `CHOWN/FOWNER/SETGID/SETUID` caps let the container fix
  ownership at boot; don't drop them.

## Operations

- **Backups**: `./homarr/appdata` is the whole state (dashboard layout, integrations, encrypted
  secrets material) — back it up before upgrades; without `SECRET_ENCRYPTION_KEY` the stored
  secrets are unrecoverable:

```bash
docker run --rm -v "$PWD/homarr/appdata:/data" -v $PWD:/backup alpine \
  tar czf /backup/homarr-appdata.tgz -C /data .
```

- **Restore**: stop the stack, wipe `homarr/appdata`, untar the backup, ensure the same
  `SECRET_ENCRYPTION_KEY` is set, start.
- **Docker socket**: read-only mount is enough for Homarr's integrations; don't widen it.
- **Deploy here**: Dockhand git stack; `SECRET_ENCRYPTION_KEY` lives in the Dockhand encrypted env
  store.