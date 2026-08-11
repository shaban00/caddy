# Caddy Custom Build

Custom Caddy image with Layer 4 proxying, rate limiting, compression support, and CrowdSec/AppSec integration.

## Included Plugins

- [caddy-l4](https://github.com/mholt/caddy-l4)
- [caddy-ratelimit](https://github.com/mholt/caddy-ratelimit)
- [transform-encoder](https://github.com/caddyserver/transform-encoder)
- [caddy-crowdsec-bouncer](https://github.com/hslatman/caddy-crowdsec-bouncer)
  - HTTP bouncer
  - AppSec
  - Layer 4 bouncer

## Pull

```bash
docker pull shaban00/caddy:latest
```

## Docker Compose

```yaml
services:
  caddy:
    image: shaban00/caddy:latest
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    environment:
      DASHBOARD_CROWDSEC_API_KEY: ${DASHBOARD_CROWDSEC_API_KEY}
```

## CrowdSec

Example global configuration:

```caddyfile
{
    crowdsec {
        api_url http://crowdsec:8080
        api_key {$DASHBOARD_CROWDSEC_API_KEY}
        ticker_interval 15s
        appsec_url http://crowdsec:7422
    }
}
```

Protect a site with CrowdSec and AppSec:

```caddyfile
example.com {
    route {
        crowdsec
        appsec
        reverse_proxy app:8080
    }
}
```

## Build

```bash
docker build -t shaban00/caddy:latest .
```

## Run the container

```bash
docker run -d \
  --name caddy \
  --restart unless-stopped \
  -p 80:80 \
  -p 443:443 \
  -e DASHBOARD_CROWDSEC_API_KEY="${DASHBOARD_CROWDSEC_API_KEY}" \
  -v "$PWD/Caddyfile:/etc/caddy/Caddyfile:ro" \
  -v caddy_data:/data \
  shaban00/caddy:latest
```

## Source

- [GitHub Repository](https://github.com/shaban00/caddy)
- Base image: [caddy:2-alpine](https://hub.docker.com/_/caddy)