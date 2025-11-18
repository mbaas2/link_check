# Docker Compose Setup for MkDocs with nginx

This directory contains a Docker Compose setup for building and serving MkDocs documentation using nginx.

## Quick Start

```bash
cd docker
docker compose up -d
```

Then visit http://localhost:8080 in your browser.

## Current Status

### Phase 1: Minimal nginx Setup (Implemented)

Basic nginx service serving static files.

**Files:**
- `nginx.Dockerfile` - nginx image with custom configuration
- `nginx.conf` - nginx configuration for static site serving
- `docker-compose.yml` - orchestrates services
- `test-site/` - test HTML files for verification

**Testing:**
```bash
# Build and start nginx
docker compose up -d

# View logs
docker compose logs nginx

# Test access
curl http://localhost:8080

# Stop and clean up
docker compose down
```

### Upcoming Phases

- Phase 2: Add shared volume for site output
- Phase 3: Basic MkDocs builder service
- Phase 4: Source mounting with configurable paths
- Phase 5: Service dependencies and startup order
- Phase 6: Configuration and optimisation
- Phase 7: Real-world testing

## Configuration

Environment variables (create `.env` file):

```bash
NGINX_PORT=8080  # Port to expose nginx on
```

## Architecture

```
┌─────────────────────────────────────────────┐
│         Docker Compose Stack                │
│                                             │
│  ┌──────────────┐      ┌─────────────────┐ │
│  │   mkdocs     │─────▶│     nginx       │ │
│  │   builder    │      │   web server    │ │
│  └──────────────┘      └─────────────────┘ │
│         │                      │            │
│         ▼                      ▼            │
│   [shared volume: /site]                    │
│         ▲                                   │
│         │                                   │
│  [mounted: /docs (source)]                  │
└─────────────────────────────────────────────┘
         ▲
         │
    Host filesystem
```

## Troubleshooting

**Port already in use:**
```bash
# Change port in .env file or use environment variable
NGINX_PORT=8081 docker compose up -d
```

**View nginx configuration:**
```bash
docker compose exec nginx cat /etc/nginx/nginx.conf
```

**Check nginx logs:**
```bash
docker compose logs -f nginx
```

**Rebuild after configuration changes:**
```bash
docker compose down
docker compose build --no-cache
docker compose up -d
```

## Reference

See `docs/PLAN-A.md` for the complete implementation plan.
