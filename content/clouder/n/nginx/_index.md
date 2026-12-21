---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "NGINX Docker image banner"
  capt: "NGINX container image"
meta:
  file: ""
  desc: "NGINX Docker image documentation"
  capt: "Run NGINX with Docker"
draft: false
title: "NGINX"
terms: "Web Server"
owner: "NGINX"
description: "NGINX is an open-source HTTP server, reverse proxy, mail proxy, and generic TCP/UDP proxy server."
image: "nginx"
pull_command: "docker pull nginx:latest"
registry: "hub.docker.com"
tags:
  - "latest"
  - "stable"
  - "alpine"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "BSD-2-Clause"
official: true
verified: true
size: "~20 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/nginxinc/docker-nginx"
docs: "https://nginx.org/en/docs/"
---

## Overview

NGINX is an open-source HTTP server, reverse proxy, mail proxy, and generic TCP/UDP proxy server.

## Quick Start

Pull the image:

```bash
docker pull nginx:latest
```

Run the container:

```bash
docker run -d --name nginx -p 8080:80 -v ./html:/usr/share/nginx/html:ro nginx:alpine
```

## Docker Compose

```yaml
services:
  nginx:
    image: nginx:latest
    container_name: nginx
    restart: unless-stopped
    ports:
      - "8080:80"
    environment:
      - NGINX_ENTRYPOINT_QUIET_LOGS=change-me
    volumes:
      - ./html:/usr/share/nginx/html:ro
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `NGINX_ENTRYPOINT_QUIET_LOGS` | Suppress entrypoint startup logs | `—` |

## Volumes & Ports

- **Ports:** 80 (HTTP), 443 (HTTPS)
- **Volumes:** /usr/share/nginx/html — Static web assets

## Supported Tags

- `latest`
- `stable`
- `alpine`

## License & Source

- **License:** BSD-2-Clause
- **Source:** [github.com/nginxinc/docker-nginx](https://github.com/nginxinc/docker-nginx)
- **Documentation:** [nginx.org/en/docs/](https://nginx.org/en/docs/)
