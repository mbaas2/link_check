# Testing Guide for Docker Setup

This document provides testing procedures for each phase of the Docker infrastructure.

## Prerequisites

- Docker Desktop installed and running
- Docker Compose available (included with Docker Desktop)

## Phase 1: Minimal nginx Setup

### Build and Start

```bash
cd docker
docker compose up -d
```

### Verify nginx is Running

```bash
# Check container status
docker compose ps

# Should show:
# NAME            IMAGE              STATUS
# mkdocs-nginx    docker-nginx       Up
```

### Test HTTP Access

```bash
# Test with curl
curl http://localhost:8080

# Should return the HTML content from test-site/index.html
```

Or open http://localhost:8080 in a web browser and verify:
- Page loads successfully
- Styling is applied
- Success message is visible

### Check Logs

```bash
# View nginx logs
docker compose logs nginx

# Should show:
# - nginx started successfully
# - No error messages
# - Access logs for requests
```

### Verify nginx Configuration

```bash
# Test nginx config syntax
docker compose exec nginx nginx -t

# Should output:
# nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
# nginx: configuration file /etc/nginx/nginx.conf test is successful
```

### Test Compression

```bash
# Check gzip compression works
curl -H "Accept-Encoding: gzip" -I http://localhost:8080

# Should include header:
# Content-Encoding: gzip
```

### Test Directory Handling

```bash
# Create a subdirectory with index
mkdir -p docker/test-site/subdir
echo '<h1>Subdir Index</h1>' > docker/test-site/subdir/index.html

# Restart nginx to pick up changes
docker compose restart nginx

# Test directory index
curl http://localhost:8080/subdir/

# Should return the subdir index.html content
```

### Cleanup

```bash
# Stop and remove containers
docker compose down

# Remove images (optional)
docker compose down --rmi local
```

## Success Criteria for Phase 1

- [ ] nginx container builds without errors
- [ ] nginx starts and stays running
- [ ] Port 8080 is accessible
- [ ] index.html loads in browser
- [ ] nginx logs show successful requests
- [ ] nginx config syntax is valid
- [ ] Gzip compression is enabled
- [ ] Directory indexes work correctly

## Troubleshooting

### Port Already in Use

```bash
# Use different port
NGINX_PORT=8081 docker compose up -d
```

### Container Won't Start

```bash
# Check logs for errors
docker compose logs nginx

# Check nginx config
docker run --rm -v "$(pwd)/nginx.conf:/etc/nginx/nginx.conf:ro" nginx:alpine nginx -t
```

### Permission Issues

On Linux/macOS, you may need to adjust file permissions:

```bash
chmod -R 755 docker/test-site
```

### Can't Access from Browser

1. Verify container is running: `docker compose ps`
2. Check port mapping: `docker compose port nginx 80`
3. Test with curl: `curl -v http://localhost:8080`
4. Check firewall settings

## Next Phases

Once Phase 1 is validated:
- Phase 2: Add shared volume for site output
- Phase 3: Create MkDocs builder service
- Phase 4: Configure source mounting
- Phase 5: Set up service dependencies
- Phase 6: Add configuration and optimisation
- Phase 7: Real-world testing
