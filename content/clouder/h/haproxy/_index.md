---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "HAProxy Docker image banner"
  capt: "HAProxy container image"
meta:
  file: ""
  desc: "HAProxy Docker image documentation"
  capt: "Run HAProxy with Docker"
draft: false
title: "HAProxy"
terms: "Load Balancer"
owner: "HAProxy"
description: "HAProxy is a high-performance, reliable TCP/HTTP load balancer and reverse proxy server."
image: "haproxy"
pull_command: "docker pull haproxy:latest"
registry: "hub.docker.com"
tags:
  - "latest"
  - "3.0"
  - "3.0-alpine"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "GPL-2.0"
official: true
verified: true
size: "~35 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/docker-library/haproxy"
docs: "https://docs.haproxy.org/"
---

## Overview

HAProxy is a high-performance, reliable TCP/HTTP load balancer and reverse proxy server.

## Quick Start

Pull the image:

```bash
docker pull haproxy:latest
```

Run the container:

```bash
docker run -d --name haproxy -p 80:80 -v ./haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:ro haproxy:latest
```

## Docker Compose

```yaml
services:
  haproxy:
    image: haproxy:latest
    container_name: haproxy
    restart: unless-stopped
    ports:
      - "80:80"
    volumes:
      - ./haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:ro
```

## Volumes & Ports

- **Ports:** 80 (HTTP), 443 (HTTPS)
- **Volumes:** /usr/local/etc/haproxy/haproxy.cfg — Main configuration

## Supported Tags

- `latest`
- `3.0`
- `3.0-alpine`

## License & Source

- **License:** GPL-2.0
- **Source:** [github.com/docker-library/haproxy](https://github.com/docker-library/haproxy)
- **Documentation:** [docs.haproxy.org/](https://docs.haproxy.org/)
