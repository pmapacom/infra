# Gateway image: Caddy with the PMapa gateway config baked in, so prod needs no
# host bind mounts (which are fragile under Portainer git stacks).
#   docker build -t ghcr.io/pmapacom/gateway:latest env/gateway
#
# Default entrypoint is the PROD config (HTTPS, domain from GATEWAY_DOMAIN).
# Local stack / test contour run Caddyfile.local (plain HTTP on :8080) instead.
# Certificates live in /data: mount a persistent volume there in prod.
FROM caddy:2.11-alpine
COPY Caddyfile Caddyfile.local routes.caddy /etc/caddy/
EXPOSE 80 443 443/udp 8080
