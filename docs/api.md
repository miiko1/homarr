# API reference

Homarr 2.17.1 serves a REST API under `/api/` on the same origin as the
UI (`https://home.miikonet.net` in production — verified 200 with healthy
`/api/health/live` through the Caddy proxy; see
[architecture.md](architecture.md)).

## Auth style

Login through the UI issues a session/JWT; API clients replay it as a
bearer token. There is no API-key mechanism — integration credentials are
the *outbound* secrets Homarr stores (encrypted with
`SECRET_ENCRYPTION_KEY`), not inbound API auth.

## Verified unauthenticated endpoint

```sh
curl -s http://192.168.1.50:7575/api/health/live
```

Real response (2026-12-27):

```json
{
  "status": "healthy",
  "healthChecks": {
    "database": {"status": "healthy", "latency": 1.0805869698524475},
    "redis": {"status": "healthy", "latency": 3.2482630014419556}
  }
}
```

`database` and `redis` are Homarr's embedded stores under `/appdata` —
their sub-checks make this a genuine end-to-end probe (app process + both
embedded services), which is also what the container's Docker healthcheck
uses.

## Authenticated surface (what the SPA uses)

After login, the dashboard's data lives under the same origin. The
categories/integrations/widgets/board layout are all API-backed; the
practical way to learn the exact routes on a given version is the
browser's network tab while the dashboard loads, or the app's bundled
server code (`/app/apps/...` inside the container). Expectations for
2.17.x:

```sh
# Session-authenticated examples (token from the login flow):
curl -s -H "Authorization: Bearer $HOMARR_TOKEN" \
  http://192.168.1.50:7575/api/integrations        # configured integrations
curl -s -H "Authorization: Bearer $HOMARR_TOKEN" \
  http://192.168.1.50:7575/api/widgets             # widget instances
```

Integration secrets (media server API keys, etc.) are stored encrypted;
the API returns them masked after creation.

## Docker integration

The container mounts `/var/run/docker.sock` read-only and talks the Docker
Engine API directly for the container-status widget — that traffic never
touches Homarr's HTTP surface. If the socket mount is missing, the
dashboard runs but Docker widgets error (see troubleshooting).

## Health for monitoring

Two layers, both cheap:

1. Docker: `docker ps --filter name=homarr` → `Up (healthy)` (the
   healthcheck polls `/api/health/live` every 30s).
2. External: `curl -sf http://192.168.1.50:7575/api/health/live`.

No Prometheus format endpoint; if you want metrics, scrape the health
JSON or use the healthcheck state via the Docker events API.

## Rate limits

None configured.