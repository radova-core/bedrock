---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "Caddy Docker image banner"
  capt: "Caddy container image"
meta:
  file: ""
  desc: "Caddy Docker image documentation"
  capt: "Run Caddy with Docker"
draft: false
title: "Caddy"
terms: "Web Server"
owner: "Caddy"
description: "Caddy is an extensible, enterprise-ready, open-source web server with automatic HTTPS written in Go."
image: "caddy"
pull_command: "docker pull caddy:latest"
registry: "hub.docker.com"
tags:
  - "latest"
  - "2"
  - "2-alpine"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "Apache-2.0"
official: true
verified: true
size: "~20 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/caddyserver/caddy-docker"
docs: "https://caddyserver.com/docs/"
---

## Overview

Caddy is an extensible, enterprise-ready, open-source web server with automatic HTTPS written in Go.

## Quick Start

Pull the image:

```bash
docker pull caddy:latest
```

Run the container:

```bash
docker run -d --name caddy -p 80:80 -p 443:443 -v caddy_data:/data caddy:latest
```

## Docker Compose

```yaml
services:
  caddy:
    image: caddy:latest
    container_name: caddy
    restart: unless-stopped
    ports:
      - "80:80"
    environment:
      - CADDY_ADMIN=:2019
    volumes:
      - caddy_data:/data

volumes:
  caddy_data:
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `CADDY_ADMIN` | Admin API listen address | `:2019` |

## Volumes & Ports

- **Ports:** 80 (HTTP), 443 (HTTPS)
- **Volumes:** /data — Certificates and persistent state

## Supported Tags

- `latest`
- `2`
- `2-alpine`

## License & Source

- **License:** Apache-2.0
- **Source:** [github.com/caddyserver/caddy-docker](https://github.com/caddyserver/caddy-docker)
- **Documentation:** [caddyserver.com/docs/](https://caddyserver.com/docs/)
