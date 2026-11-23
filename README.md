# Homarr — Docker Compose Stack

A production-ready [Docker Compose](https://docs.docker.com/compose/) stack for **[Homarr](https://homarr.dev/)** — a sleek, modern dashboard that puts all of your apps and services in one place. Homarr integrates with your existing services (Docker, Plex, Sonarr/Radarr, Pi-hole, torrent clients, and many more) and displays them on a fully customizable board.

![Docker Compose](https://img.shields.io/badge/docker--compose-ready-2496ED?logo=docker&logoColor=white)
![Image](https://img.shields.io/badge/image-ghcr.io%2Fhomarr--labs%2Fhomarr-blue)
![Restart Policy](https://img.shields.io/badge/restart-unless--stopped-success)
![Security](https://img.shields.io/badge/hardened-no--new--privileges-important)

---

## Stack Highlights

- **Hardened container** — `no-new-privileges`, minimal `cap_add` set, read-only Docker socket
- **Built-in healthcheck** — polls `/api/health` every 30s with a generous startup grace period
- **Persistent appdata** — bind-mounted to `./homarr/appdata` for easy backup and migration
- **Log rotation** — JSON-file driver capped at 3 × 10 MB to keep disk usage in check
- **Required encryption key** — refuses to start without `SECRET_ENCRYPTION_KEY` set (fail-fast)
- **Dedicated network** — isolated `homarr` bridge network, ready to attach other stacks

## Prerequisites

- [Docker Engine](https://docs.docker.com/engine/install/) 20.10+
- [Docker Compose](https://docs.docker.com/compose/install/) v2 (`docker compose` plugin)

## Quick Start

1. **Clone / copy this stack** into a directory on your host:

```bash
   mkdir -p homarr-stack && cd homarr-stack
   # place docker-compose.yml here
```

2. **Create a `.env` file** with the required secret:

```bash
   echo "SECRET_ENCRYPTION_KEY=$(openssl rand -hex 32)" > .env
```

> **Important:** Homarr uses this key to encrypt integration credentials in its database.
> Keep it safe — if you lose it, stored secrets cannot be decrypted.

3. **Create the data directory:**

```bash
   mkdir -p homarr/appdata
```

4. **Launch the stack:**

```bash
   docker compose up -d
```

5. **Open the dashboard** at <http://localhost:7575> (or `http://<server-ip>:7575`) and complete the initial onboarding to create your admin account.

## Configuration

### Environment Variables

| Variable | Required | Default | Description |
| --- | :---: | --- | --- |
| `SECRET_ENCRYPTION_KEY` | Yes | — | 64-char hex key used to encrypt secrets. Generate via `openssl rand -hex 32`. |
| `TZ` | No | `Europe/London` (commented) | Container timezone for consistent scheduling and log timestamps. Uncomment to enable. |

### Ports

| Host | Container | Description |
| --- | --- | --- |
| 7575 | 7575 | Homarr web interface |

### Volumes

| Host Path | Container Path | Mode | Purpose |
| --- | --- | :---: | --- |
| `./homarr/appdata` | `/appdata` | rw | Homarr database, boards, and uploaded icons |
| `/var/run/docker.sock` | `/var/run/docker.sock` | ro | Docker integration — container status on the board |

> **Note:** The Docker socket is mounted **read-only**, so Homarr can inspect container status
> but cannot control your Docker daemon. Remove the volume entirely if you don't use
> the Docker integration for an even smaller attack surface.

### Container Capabilities

Only the minimum capabilities Homarr needs to manage file ownership inside its data directory are granted:

```yaml
cap_add:
  - CHOWN
  - FOWNER
  - SETGID
  - SETUID
```

Combined with `security_opt: no-new-privileges:true`, the container cannot escalate privileges at runtime.

## Full Compose File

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

## Maintenance

**Update to the latest image**

```bash
docker compose pull
docker compose up -d
```

**View logs**

```bash
docker compose logs -f homarr
```

**Check health status**

```bash
docker inspect --format='{{.State.Health.Status}}' homarr
```

**Back up your data**

```bash
docker compose stop homarr
tar -czvf homarr-backup-$(date +%F).tar.gz homarr/appdata .env
docker compose start homarr
```

Store the backup somewhere safe — `appdata` contains your boards, users, and integrations, and `.env` contains the key required to decrypt stored secrets.

**Graceful shutdown**

The stack waits up to 30 s (`stop_grace_period`) for Homarr to finish writing before forcing a stop:

```bash
docker compose down
```

## Reverse Proxy (Optional)

Homarr works great behind a reverse proxy. Point your proxy of choice
(Traefik, Nginx Proxy Manager, Caddy, SWAG) at `homarr:7575` on the `homarr` network,
and attach the proxy's network to this compose file. Example with Caddy:

```javascript
homarr.example.com {
    reverse_proxy homarr:7575
}
```

## Troubleshooting

| Symptom | Likely cause / fix |
| --- | --- |
| Container exits immediately | `SECRET_ENCRYPTION_KEY` is missing or empty — check your `.env` file. |
| Permission errors on startup | The container needs `CHOWN`/`SETUID`/`SETGID` caps to fix ownership of `/appdata`; don't remove them. |
| Docker integration shows nothing | Verify `/var/run/docker.sock` is mounted and your host user runs Docker with standard socket permissions. |
| Unhealthy status on first boot | Normal during onboarding — the healthcheck has a 30 s `start_period`. Recheck after a minute. |

## Resources

- [Homarr Documentation](https://homarr.dev/docs)
- [Homarr Discord Community](https://discord.com/invite/homarr)
- [Homarr on GitHub](https://github.com/homarr-labs/homarr)
- [Container image (ghcr.io)](https://github.com/homarr-labs/homarr/pkgs/container/homarr)

## License

This compose stack is provided as-is for personal use. Homarr itself is licensed under [Apache-2.0](https://github.com/homarr-labs/homarr/blob/dev/LICENSE).