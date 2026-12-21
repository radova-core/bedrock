---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "Debian Docker image banner"
  capt: "Debian container image"
meta:
  file: ""
  desc: "Debian Docker image documentation"
  capt: "Run Debian with Docker"
draft: false
title: "Debian"
terms: "Operating System"
owner: "Debian"
description: "Debian is a free, stable Linux distribution widely used as a base image for production containers."
image: "debian"
pull_command: "docker pull debian:latest"
registry: "hub.docker.com"
tags:
  - "latest"
  - "bookworm"
  - "bookworm-slim"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "DFSG"
official: true
verified: true
size: "~48 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/debuerreotype/docker-debian-artifacts"
docs: "https://www.debian.org/doc/"
---

## Overview

Debian is a free, stable Linux distribution widely used as a base image for production containers.

## Quick Start

Pull the image:

```bash
docker pull debian:latest
```

Run the container:

```bash
docker run -it --rm debian:bookworm-slim bash
```

## Docker Compose

```yaml
services:
  debian:
    image: debian:latest
    container_name: debian
    restart: unless-stopped
    environment:
      - DEBIAN_FRONTEND=change-me
    command: ["bash", "-c", "sleep infinity"]
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `DEBIAN_FRONTEND` | Set to noninteractive in builds | `—` |

## Supported Tags

- `latest`
- `bookworm`
- `bookworm-slim`

## License & Source

- **License:** DFSG
- **Source:** [github.com/debuerreotype/docker-debian-artifacts](https://github.com/debuerreotype/docker-debian-artifacts)
- **Documentation:** [www.debian.org/doc/](https://www.debian.org/doc/)
