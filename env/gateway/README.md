# env/gateway: cluster gateway (Caddy)

Terminates HTTPS (prod), authenticates every request and routes to the domain
services. One set of routes, two entrypoints:

| File | Used by | What it does |
|---|---|---|
| `routes.caddy` | both | All routing and security rules |
| `Caddyfile` | prod image (default) | HTTPS for `GATEWAY_DOMAIN`, HTTP->HTTPS, `www` -> apex, HSTS, HTTP/2 + HTTP/3 |
| `Caddyfile.local` | root compose, test contour | Plain HTTP on `:8080`, no certificates |

## What it does

- **Public auth RPCs** (`Register`/`Login`/`LoginWithOidc`/`Refresh`/`Logout`/
  reset/`WhoAmI`) pass straight through with any client `X-User-Id` stripped.
  Brute-force protection lives in auth (login guard keyed on `X-Real-IP`).
- **Authenticated RPCs** go through `forward_auth -> auth /internal/verify`; the
  verified `X-User-Id` is copied from the verify response.
- **Domain services** (`/pmapa.<user|travel|post|message|store|stay>.vN.*`) use
  one generic authenticated route; the upstream host is taken from the path
  regex. Adding a service = add its name to `@domain`. Any other `/pmapa.*` is
  404 (fail-closed), including `pmapa.api.*` s2s contracts and stats.
- **Public reads**: geo dictionary, `StoreService/GetGood|ListGoods`,
  `StayService/GetStay|ListStays`, `/media/*`, `/.well-known/jwks.json`.
- **Body limits**: 1 MiB everywhere, 8 MiB for `pmapa.media.*` uploads.
  `forward_auth` never sends the body to auth, so uploads can't break verify.
- **Streams** (`MessageService/Subscribe`) flush immediately (`flush_interval -1`).
- **Dev CORS**: only `http(s)://localhost:<port>` / `127.0.0.1:<port>` origins
  get CORS headers; preflight is answered before auth.
- Everything else goes to the Next.js `front` (same origin, compressed).

## Security invariants

1. **Never trust client `X-User-Id`**: deleted from every request first, set
   only from auth's verify response.
2. **Back-ends reachable only via this gateway** (network isolation), otherwise
   invariant 1 is bypassable.
3. **DPoP htm/htu**: `X-Original-Method`/`X-Original-URI` plus
   `X-Forwarded-Proto`/`Host` go to verify. No `trusted_proxies` is set, so
   Caddy discards client-supplied `X-Forwarded-*` and uses the real connection.
   If a CDN/LB is ever put in front, configure `trusted_proxies`.
4. `X-Real-IP` is always the TCP peer address (auth's login guard reads it).
5. **Fail closed after verify**: authenticated routes require auth to return a
   UUID `X-User-Id`; a 2xx without one (or with a malformed one) is a 401 at the
   gateway. Verify is always called as exactly `/internal/verify` (client query
   dropped). Public routes never call verify: empty `X-User-Id` = anonymous.

## Domain

The prod domain comes from the `GATEWAY_DOMAIN` env var (see
`env/prod/gateway`), so the same image works for any domain or a staging host.

## Validate

```bash
docker run --rm -e GATEWAY_DOMAIN=pmapa.com -v "$PWD":/etc/caddy:ro caddy:2.11-alpine \
  caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
docker run --rm -v "$PWD":/etc/caddy:ro caddy:2.11-alpine \
  caddy validate --config /etc/caddy/Caddyfile.local --adapter caddyfile
```

The gateway CI workflow runs both before building the image.
