# Operations

Day-2 procedures for the live homarr stack. Names verified on
2026-12-27.

## Names you will type

| Thing | Live name |
|---|---|
| Compose project | `homarr-stack` (Dockhand stack `Prod/homarr`; `name: homarr-stack` in compose) |
| Container | `homarr` (pinned by `container_name`) |
| Network | `homarr` (fixed name, not project-prefixed) |
| State | bind `./homarr/appdata` in the stack dir → `/appdata` (8.1 MB) |
| Stack dir | `/var/lib/docker/volumes/miko_dockhand_data/_data/stacks/Prod/homarr/` |
| Docker host | `192.168.1.50` (canonical live host IP named in README) |
| Working URL | `https://home.miikonet.net` (Caddy → `192.168.1.50:7575`) |

## Backup

Everything is the bind directory plus one env value:

```sh
tar czf homarr-appdata.tgz -C \
  /var/lib/docker/volumes/miko_dockhand_data/_data/stacks/Prod/homarr \
  homarr/appdata

# AND record the SECRET_ENCRYPTION_KEY (Dockhand env store, stack homarr).
# The tarball without the key = integration secrets unrecoverable.
```

8.1 MB — back it up with the same weekly cadence as the bigger stacks;
it's the cheapest backup in the fleet.

## Restore

```sh
docker stop homarr
rm -rf /var/lib/docker/volumes/miko_dockhand_data/_data/stacks/Prod/homarr/homarr/appdata
tar xzf homarr-appdata.tgz -C \
  /var/lib/docker/volumes/miko_dockhand_data/_data/stacks/Prod/homarr
docker start homarr
curl -sf http://127.0.0.1:7575/api/health/live   # {"status":"healthy",...}
```

The `SECRET_ENCRYPTION_KEY` must be the **same value** as when the
appdata was taken, or the integration secrets inside won't decrypt.

## Upgrade procedure

`ghcr.io/homarr-labs/homarr:latest` — unpinned (live image was built
2026-12-19; app version 2.17.1). Every pull is a real upgrade:

1. Tar the appdata (above).
2. `docker compose pull && docker compose up -d` in the stack dir, or let
   Dockhand redeploy on push.
3. Watch: `docker logs -f homarr` for migration lines; healthcheck allows
   a 30s start.
4. Verify: `docker ps` healthy; `/api/health/live` JSON; log in; spot-check
   a Docker widget and one media widget.
5. Rollback: restore the appdata tar + re-pull the previous image (resolve
   the older digest from GHCR if the tag moved — pin a digest in
   compose.yaml if you need reliable rollbacks).

## Key rotation (the dangerous one)

`SECRET_ENCRYPTION_KEY` encrypts stored integration secrets at rest.

- **Rotate together:** new key in the env store → redeploy → immediately
  re-enter every integration's secret in the UI. The old ciphertext does
  not migrate itself.
- **Never rotate the key alone** and never restore appdata from a
  different key era without re-entering secrets.

## Env store

- `SECRET_ENCRYPTION_KEY` (required, `:?`-guarded) and optional `TZ` live
  in the Dockhand env store (stack `homarr`, env `Prod`), materialized as
  `.env.dockhand`. Edit in the store.
- Compose fails fast at `config` time if the key is missing — that's the
  design; don't paper over it with a default.

## Health and monitoring

```sh
docker ps --filter name=homarr        # Up (healthy)
curl -sf http://192.168.1.50:7575/api/health/live
# {"status":"healthy","healthChecks":{"database":...,"redis":...}}
```

The Docker healthcheck already polls that endpoint every 30s, so
`docker ps` state is your alerting surface if something watches container
health. Logs are rotated json-file 10 MB × 3.

## The homarr.miikonet.net hostname (known wart)

The real Caddy vhost is **home.miikonet.net** (`reverse_proxy
192.168.1.50:7575`, TLS via `1.1.1.1`), verified 2026-12-28: https works,
`/api/health/live` healthy through the proxy. `homarr.miikonet.net` has
DNS but no meaningful vhost — it 308s to an empty https 200. Working
access is `https://home.miikonet.net` or the origin
`http://192.168.1.50:7575`. To make `homarr.` work too: add a
`homarr.miikonet.net` vhost in the caddy stack reverse-proxying to
`192.168.1.50:7575`.