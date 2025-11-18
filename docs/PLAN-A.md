# Plan A: Docker Compose Setup for MkDocs with nginx

## Objective

Create a Docker Compose setup that:
1. Mounts MkDocs source files at runtime
2. Builds the MkDocs site
3. Serves the built site using nginx for fast, multi-threaded serving
4. Supports iterative development and testing

## Architecture Overview

### Services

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

### Key Components

1. **mkdocs-builder service**:
   - Purpose: build the MkDocs site
   - Base image: Python with MkDocs installed
   - Lifecycle: runs once, builds site, exits
   - Input: mounted source directory
   - Output: built site to shared volume

2. **nginx service**:
   - Purpose: serve static files
   - Base image: nginx:alpine
   - Lifecycle: persistent
   - Input: shared volume with built site
   - Output: HTTP server on port 8080
   - Depends on: mkdocs-builder completion

3. **Shared volume**:
   - Name: `site-output`
   - Purpose: transfer built site from builder to nginx
   - Type: named volume or bind mount

4. **Source mount**:
   - Purpose: provide MkDocs source to builder
   - Type: bind mount (read-only)
   - Location: configurable via environment variable

## Detailed Design

### File Structure

```
docker/
├── docker-compose.yml
├── mkdocs.Dockerfile
├── nginx.Dockerfile
├── nginx.conf
├── .env.example
└── README.md
```

### 1. docker-compose.yml

**Purpose**: Orchestrate the multi-container setup

**Key Features**:
- Define both services with proper dependencies
- Configure volumes and mounts
- Set up networking
- Allow environment variable configuration

**Design Considerations**:
- Use `depends_on` with health checks to ensure proper startup order
- Make source path configurable
- Expose nginx port (default 8080)
- Use named volume for site output
- Support both development and production modes

**Testing Strategy**:
- Verify services start in correct order
- Check volume mounting works correctly
- Test port binding
- Validate environment variable substitution

### 2. mkdocs.Dockerfile

**Purpose**: Create image for building MkDocs site

**Key Features**:
- Based on Python 3.12
- Install MkDocs and required plugins
- Install monorepo plugin if needed
- Set working directory
- Define build command as entrypoint

**Design Considerations**:
- Keep image minimal (use slim Python base)
- Cache pip installations for faster rebuilds
- Support installing custom plugins
- Make MkDocs version configurable
- Handle plugin dependencies explicitly

**Testing Strategy**:
- Build image in isolation
- Test with minimal MkDocs site
- Verify all required plugins install
- Check build command works correctly
- Test with monorepo structure

### 3. nginx.Dockerfile

**Purpose**: Create nginx image configured for static site serving

**Key Features**:
- Based on nginx:alpine for minimal size
- Copy custom nginx.conf
- Set up proper permissions
- Configure for serving MkDocs output

**Design Considerations**:
- Use alpine for smaller image size
- Override default nginx config
- Set appropriate cache headers
- Configure for SPA-like behaviour (404 handling)
- Enable gzip compression

**Testing Strategy**:
- Build image in isolation
- Verify nginx config is valid
- Test serving static files
- Check 404 handling
- Validate compression works

### 4. nginx.conf

**Purpose**: Configure nginx for optimal MkDocs serving

**Key Features**:
- Serve from `/usr/share/nginx/html`
- Handle trailing slashes (MkDocs convention)
- Set appropriate MIME types
- Enable compression
- Configure caching headers
- Handle 404s gracefully

**Design Considerations**:
- Support MkDocs URL structure (directories as pages)
- Set correct content types for all file types
- Balance caching vs development iteration
- Add CORS headers if needed for development
- Log access and errors appropriately

**Testing Strategy**:
- Validate syntax with `nginx -t`
- Test serving index.html files
- Verify directory handling
- Check MIME types for CSS, JS, images
- Test compression on various file types
- Verify error pages work

### 5. .env.example

**Purpose**: Document configurable environment variables

**Variables**:
- `DOCS_SOURCE_PATH`: path to MkDocs source
- `NGINX_PORT`: external port for nginx (default 8080)
- `MKDOCS_VERSION`: version to install (default latest)
- `BUILD_COMMAND`: override build command if needed

**Testing Strategy**:
- Test with various source paths
- Verify port changes work
- Test with different MkDocs versions

### 6. docker/README.md

**Purpose**: Usage documentation

**Content**:
- Quick start instructions
- Configuration options
- Troubleshooting
- Development workflow

## Implementation Phases

### Phase 1: Minimal nginx Setup ✓

**Status**: Complete (commit 263c349)

**Goal**: Get nginx serving a static site

**Steps**:

- [x] Create basic `nginx.Dockerfile`
- [x] Create minimal `nginx.conf`
- [x] Create `docker-compose.yml` with just nginx service
- [x] Add test HTML file to verify serving works

**Testing**:
- Build nginx image
- Start nginx service
- Access http://localhost:8080
- Verify HTML file loads
- Check nginx logs

**Success Criteria**:
- nginx starts without errors
- Static HTML file accessible
- Logs show successful requests

**Implementation Notes**:

- nginx.conf includes gzip compression, security headers, and optimised caching
- Configurable port via NGINX_PORT environment variable
- Comprehensive testing documentation in docker/TESTING.md

### Phase 2: Add Shared Volume

**Goal**: Enable data sharing between services

**Steps**:
1. Add named volume `site-output` to compose file
2. Mount volume in nginx service at `/usr/share/nginx/html`
3. Create test script to manually populate volume
4. Verify nginx serves content from volume

**Testing**:
- Create volume manually
- Copy test files to volume
- Start nginx
- Verify files accessible
- Inspect volume contents

**Success Criteria**:
- Volume persists between container restarts
- nginx correctly serves files from volume
- Volume can be inspected and modified

### Phase 3: Basic MkDocs Builder

**Goal**: Create service that builds MkDocs site

**Steps**:
1. Create `mkdocs.Dockerfile`
2. Add minimal MkDocs installation
3. Create entrypoint script for building
4. Add mkdocs-builder service to compose file
5. Mount shared volume for output

**Testing**:
- Build mkdocs image
- Run builder with minimal test site
- Verify build completes successfully
- Check output appears in shared volume
- Inspect built site structure

**Success Criteria**:
- MkDocs installs successfully
- Build command executes
- Site output written to volume
- Builder exits cleanly after build

### Phase 4: Source Mounting

**Goal**: Mount host source files into builder

**Steps**:
1. Add bind mount configuration for source
2. Make source path configurable via environment
3. Update builder entrypoint to use mounted source
4. Create example source directory structure

**Testing**:
- Mount real MkDocs source
- Run builder
- Verify source files read correctly
- Test with various source structures
- Check read-only mount works

**Success Criteria**:
- Host files accessible in container
- Changes to host files reflected (rebuild)
- Read-only mount prevents accidental modification
- Paths resolve correctly

### Phase 5: Service Dependencies

**Goal**: Ensure proper startup order

**Steps**:
1. Add `depends_on` configuration
2. Implement health check for builder
3. Configure nginx to wait for builder
4. Add startup verification

**Testing**:
- Start compose stack from scratch
- Verify builder runs first
- Check nginx starts after builder completes
- Test failure scenarios (builder fails)
- Verify restart behaviour

**Success Criteria**:
- Services start in correct order
- nginx waits for build completion
- Failed builds prevent nginx starting
- Restart rebuilds and re-serves

### Phase 6: Configuration and Optimisation

**Goal**: Make setup production-ready

**Steps**:
1. Add `.env.example` with all variables
2. Optimise Dockerfiles for caching
3. Add health checks to nginx
4. Implement proper logging
5. Add development vs production modes

**Testing**:
- Test with various configurations
- Verify environment variables work
- Check build caching speeds up rebuilds
- Test health checks
- Validate logging output

**Success Criteria**:
- All configuration works via environment
- Rebuilds are fast (caching effective)
- Health checks accurately reflect service state
- Logs provide useful debugging information

### Phase 7: Real-World Testing

**Goal**: Validate with actual documentation

**Steps**:
1. Test with small MkDocs site
2. Test with monorepo structure
3. Test with large documentation set
4. Measure build and serve performance
5. Identify and fix edge cases

**Testing**:
- Use dyalog-docs if available
- Test all monorepo cross-links work
- Benchmark build time
- Benchmark serve performance
- Test with various MkDocs plugins

**Success Criteria**:
- Successfully builds and serves real docs
- Monorepo links resolve correctly
- Build time acceptable (under 5 minutes)
- nginx serves pages quickly (under 100ms)
- No broken functionality vs mkdocs serve

## Testing Strategy per Component

### Unit Testing (Individual Components)

**nginx.conf**:
```bash
# Syntax validation
docker run --rm -v $(pwd)/nginx.conf:/etc/nginx/nginx.conf:ro nginx:alpine nginx -t

# Test with static files
docker run --rm -p 8080:80 -v $(pwd)/test-site:/usr/share/nginx/html:ro -v $(pwd)/nginx.conf:/etc/nginx/nginx.conf:ro nginx:alpine
```

**mkdocs.Dockerfile**:
```bash
# Build image
docker build -f mkdocs.Dockerfile -t test-mkdocs-builder .

# Test build with minimal site
docker run --rm -v $(pwd)/test-docs:/docs:ro -v $(pwd)/output:/site test-mkdocs-builder
```

**nginx.Dockerfile**:
```bash
# Build image
docker build -f nginx.Dockerfile -t test-nginx .

# Test serving
docker run --rm -p 8080:80 -v $(pwd)/test-site:/usr/share/nginx/html:ro test-nginx
```

### Integration Testing (Compose Stack)

**Basic stack startup**:
```bash
# Start stack
docker compose up -d

# Verify services running
docker compose ps

# Check logs
docker compose logs

# Test access
curl http://localhost:8080

# Cleanup
docker compose down -v
```

**Source mounting**:
```bash
# Set source path
export DOCS_SOURCE_PATH=/path/to/docs

# Build and serve
docker compose up -d

# Verify source mounted
docker compose exec mkdocs-builder ls /docs

# Check build output
docker compose exec nginx ls /usr/share/nginx/html
```

**Rebuild workflow**:
```bash
# Initial build
docker compose up -d

# Modify source file
echo "# Test" >> $DOCS_SOURCE_PATH/index.md

# Rebuild
docker compose restart mkdocs-builder

# Verify changes
curl http://localhost:8080/index.html | grep "Test"
```

### End-to-End Testing

**Complete workflow**:
1. Clone fresh repository
2. Set up environment variables
3. Point to test documentation
4. Run `docker compose up`
5. Verify site accessible
6. Test multiple pages load
7. Check navigation works
8. Verify assets (CSS, JS, images) load
9. Test search functionality
10. Clean up with `docker compose down -v`

**Performance testing**:
```bash
# Measure build time
time docker compose up mkdocs-builder

# Measure serve performance
ab -n 1000 -c 10 http://localhost:8080/

# Monitor resource usage
docker stats
```

## Edge Cases and Error Handling

### Scenarios to Test

1. **Missing source directory**:
   - Expected: clear error message
   - Action: validate source path before build

2. **Invalid MkDocs configuration**:
   - Expected: build fails with helpful error
   - Action: propagate mkdocs errors clearly

3. **Incomplete build**:
   - Expected: nginx doesn't serve partial site
   - Action: verify build success before serving

4. **Port already in use**:
   - Expected: clear error message
   - Action: check port availability or suggest alternative

5. **Permission issues**:
   - Expected: clear error message
   - Action: document required permissions

6. **Large site build**:
   - Expected: completes within reasonable time
   - Action: show progress, don't timeout

7. **Concurrent access during build**:
   - Expected: graceful handling
   - Action: implement atomic swap or use temp directory

## Configuration Examples

### Minimal Example

```yaml
# .env
DOCS_SOURCE_PATH=./test-docs
NGINX_PORT=8080
```

```bash
docker compose up -d
```

### Development Example

```yaml
# .env
DOCS_SOURCE_PATH=../dyalog-docs
NGINX_PORT=8080
MKDOCS_SITE_DIR=site
BUILD_COMMAND=mkdocs build --strict
```

```bash
# Watch for changes and rebuild
docker compose watch
```

### Production Example

```yaml
# .env
DOCS_SOURCE_PATH=/opt/docs
NGINX_PORT=80
MKDOCS_VERSION=1.5.3
ENABLE_COMPRESSION=true
CACHE_CONTROL=max-age=3600
```

## Success Criteria

### Functional Requirements
- Builds MkDocs site from mounted source
- Serves built site via nginx
- Services start in correct order
- Supports monorepo plugin
- Handles rebuilds cleanly

### Performance Requirements
- Build completes in under 5 minutes for large site
- nginx serves pages in under 100ms
- Low memory footprint (under 512MB total)
- Fast rebuilds with Docker layer caching

### Usability Requirements
- Single command to start (`docker compose up`)
- Clear error messages
- Documented configuration options
- Works on Linux, macOS, Windows with Docker

### Reliability Requirements
- Handles build failures gracefully
- Recovers from container crashes
- Validates configuration before building
- Provides useful logs for debugging

## Risks and Mitigations

### Risk: Build Failures
**Mitigation**: Implement comprehensive error handling, validate configs early, provide clear error messages

### Risk: Volume Permissions
**Mitigation**: Use appropriate user/group IDs, document permission requirements, test on multiple platforms

### Risk: Port Conflicts
**Mitigation**: Make port configurable, check availability, suggest alternatives

### Risk: Path Resolution Issues
**Mitigation**: Use absolute paths, validate source path exists, test with various directory structures

### Risk: Performance on Large Sites
**Mitigation**: Optimise Docker layer caching, consider incremental builds, monitor resource usage

## Next Steps After Implementation

1. Document usage in main README
2. Create example configurations
3. Add troubleshooting guide
4. Integrate with link checker tool
5. Add CI/CD examples
6. Create development workflow guide
7. Performance benchmarking
8. Security review
