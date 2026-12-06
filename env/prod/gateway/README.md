# env/prod/gateway: cloud front door (Caddy)

The **only published** service. Terminates HTTPS for `GATEWAY_DOMAIN`
(Let's Encrypt, issued and renewed automatically), redirects HTTP->HTTPS and
`www.<domain>` -> `<domain>`, authenticates every request
(`forward_auth` -> auth `/internal/verify`), injects a trusted `X-User-Id` and
routes by proto domain to the back-ends over the shared `pmapa` network. Uses
the same routes as local and the test contour ([env/gateway](../../gateway)).

## Configuration

- **Domain**: `GATEWAY_DOMAIN` env var, default `pmapa.com`. Set it in the
  Portainer stack env or a local `.env` (see `.env.example`).
- **Routes**: baked into the image `ghcr.io/pmapacom/gateway`, built from
  [env/gateway](../../gateway) by the `gateway` CI workflow. Edit
  `env/gateway/routes.caddy` and push, then `docker compose pull` + redeploy.
- **Certificates**: stored in the `caddy-data` volume. Don't delete it, or
  certificates are re-issued on every recreate (Let's Encrypt rate limits).

## Requirements

- DNS A (and AAAA, if any) records for `pmapa.com` and `www.pmapa.com` point
  at this host.
- Ports 80/tcp, 443/tcp and 443/udp open. Port 80 is needed for the ACME
  challenge and the redirect.
- The shared external `pmapa` network with the back-end services on it.

## Deploy: bring this up **last**, after the services

```bash
docker network create pmapa            # once per host
docker compose pull && docker compose up -d
docker compose logs -f gateway         # watch "certificate obtained successfully"
```
