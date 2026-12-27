# Troubleshooting

Symptom-first for the live homarr stack. Probes were run against
production on 2026-12-27.

## https://homarr.miikonet.net serves an empty page

**Symptom:** `https://homarr.miikonet.net` returns an empty 200 (or a
Caddy internal error on some paths); `http://homarr.miikonet.net`
308-redirects to that https URL.

**Cause (verified 2026-12-28):** the real vhost is **home.miikonet.net**
(`reverse_proxy 192.168.1.50:7575`, TLS via `1.1.1.1`). `homarr.miikonet.net`
has DNS but no meaningful vhost behind it. Homarr itself is fine.

**Use:** `https://home.miikonet.net` (verified 200, `/api/health/live`
healthy through the proxy) or the origin `http://192.168.1.50:7575`.

**If you want homarr.miikonet.net to work too,** add a vhost in the caddy
stack:

```
homarr.miikonet.net {
    reverse_proxy 192.168.1.50:7575
}
```

Homarr serves behind TLS fine; no app config changes needed (it builds
relative URLs).

## Container unhealthy

**Symptom:** `docker ps` shows `unhealthy` or `starting` past ~1 min.

The healthcheck is `wget http://127.0.0.1:7575/api/health/live` — it
covers the app **and** its embedded database + redis:

```sh
docker logs --tail 30 homarr
curl -s http://192.168.1.50:7575/api/health/live
```

- App dead → check logs for boot/migration errors (an upgrade gone wrong
  shows here; restore the appdata tar, see operations.md).
- `database` or `redis` sub-check failing → appdata corruption or disk
  pressure on the host; check `df` and the appdata dir permissions (the
  entrypoint chowns it via the added caps — if caps were stripped, chown
  fails and the app can't write).
- Port clash: something else grabbed 7575 on the host → container's port
  map fails at `up` time.

## Docker widgets dead / "failed to connect to docker"

**Symptom:** dashboard loads, container-status widget errors.

**Cause:** the socket mount is missing or the daemon is unreachable:

```sh
docker inspect homarr --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{"\n"}}{{end}}'
# must include /var/run/docker.sock -> /var/run/docker.sock
```

If the stack moved hosts, recreate with the compose as-is (the mount line
is in compose.yaml). Also verify the container still runs with the
`CHOWN/FOWNER/SETGID/SETUID` caps + `no-new-privileges` — a hardened
profile that dropped cap_add breaks the appdata chown at boot.

## Integration secrets gone / "decryption failed"

**Symptom:** integrations show errors after a restore or key change;
stored API keys won't decrypt.

**Cause:** `SECRET_ENCRYPTION_KEY` mismatch — the appdata was restored
from an era with a different key (see operations.md).

**Fix:** put the matching key back in the Dockhand env store, redeploy.
If the old key is gone: re-enter every integration's secret manually in
the UI.

## Login works but dashboard is empty after a move

**Symptom:** fresh-looking dashboard on a restored stack.

**Cause:** you restored appdata but booted with a **new** `homarr/`
appdata path, or the bind target didn't exist at `up` time and Docker
created an empty dir. Check the bind source actually contains the old
data: `ls <stack dir>/homarr/appdata` should show the embedded db files,
not nothing.

## SECRET_ENCRYPTION_KEY missing → compose fails

**Symptom:** `docker compose config` errors
`required variable SECRET_ENCRYPTION_KEY is missing a value`.

By design (`:?` guard). Materialize `.env.dockhand` from the Dockhand env
store (or a local `.env` for bare deploys) with
`SECRET_ENCRYPTION_KEY=$(openssl rand -hex 32)` — only on a genuinely
fresh install; on the live stack the key already exists and must not be
regenerated (see the decryption-failure entry above).

## Widget latency / dashboard slow

Homarr's Docker widget polls the socket for every container. On a busy
daemon (this host runs the whole fleet) first paint is slow-ish; that's
normal. If it's *badly* slow, check `docker stats` for a contended daemon
and the log rotation settings (10m×3 keeps the container's own logs from
eating disk).

## Origin fine but URL broken

```sh
curl -sf -o /dev/null -w '%{http_code}\n' http://192.168.1.50:7575/api/health/live
# 200 => homarr fine; the problem is DNS/Caddy/hostname config
```

Remember the standing fact: the Caddy vhost is **home.miikonet.net** —
anything served (or not) on `homarr.miikonet.net` is the proxy layer, not
Homarr.