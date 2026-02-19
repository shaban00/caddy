# Caddy Custom Build

A custom Caddy Docker image with the following plugins:
- [caddy-l4](https://github.com/mholt/caddy-l4) - Layer 4 proxy support
- [caddy-ratelimit](https://github.com/mholt/caddy-ratelimit) - Rate limiting

## Usage
```bash
docker pull shaban00/caddy:latest
```

## Build
```bash
docker build -t shaban00/caddy:latest .
```