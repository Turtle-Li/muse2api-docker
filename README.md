# muse2api-docker

Unofficial automated `linux/amd64` Docker image builder for [czg86389-hub/muse2api](https://github.com/czg86389-hub/muse2api) (MIT).

This repository contains **no modified upstream application code**. A scheduled GitHub Actions workflow checks upstream `main` every 15 minutes, builds the exact upstream `Dockerfile` when a new commit appears, runs a container startup/dependency smoke check (`import app`, `ffmpeg`, `chromium`, `admin.html`, `version.json`), and publishes immutable images to GitHub Container Registry (GHCR).

## Pull Image

```bash
docker pull ghcr.io/turtle-li/muse2api:latest
```

Published tags:
- `latest` — latest verified build from upstream `main`
- `sha-<12hex>` — pinned upstream commit SHA
- `v<version>` — upstream `version.json` version (e.g. `v1.6.15`)

## Example `docker-compose.yml`

```yaml
services:
  muse2api:
    image: ghcr.io/turtle-li/muse2api:latest
    container_name: muse2api
    init: true
    restart: unless-stopped
    ports:
      - "127.0.0.1:18610:18610"
    environment:
      MUSE2API_KEY: "${MUSE2API_KEY}"
    volumes:
      - ./data:/app/data
    shm_size: "128m"
```

## License

Upstream `muse2api` and this automated build workflow are licensed under the [MIT License](LICENSE). All credit for the application belongs to the [czg86389-hub/muse2api](https://github.com/czg86389-hub/muse2api) authors and contributors.
