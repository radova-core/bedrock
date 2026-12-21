---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "Traefik Docker image banner"
  capt: "Traefik container image"
meta:
  file: ""
  desc: "Traefik Docker image documentation"
  capt: "Run Traefik with Docker"
draft: false
title: "Traefik"
terms: "Reverse Proxy"
owner: "Traefik Labs"
description: "Traefik is a modern cloud-native HTTP reverse proxy and load balancer with automatic service discovery."
image: "traefik"
pull_command: "docker pull traefik:latest"
registry: "hub.docker.com"
tags:
  - "latest"
  - "v3.2"
  - "v3.2-alpine"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "MIT"
official: true
verified: true
size: "~55 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/traefik/traefik-library-image"
docs: "https://doc.traefik.io/traefik/"
---

## Overview

Traefik is a modern cloud-native HTTP reverse proxy and load balancer with automatic service discovery.

## Quick Start

Pull the image:

```bash
docker pull traefik:latest
```

Run the container:

```bash
docker run -d --name traefik -p 80:80 -p 8080:8080 -v /var/run/docker.sock:/var/run/docker.sock:ro traefik:v3.2 --api.insecure=true --providers.docker
```

## Docker Compose

```yaml
services:
  traefik:
    image: traefik:latest
    container_name: traefik
    restart: unless-stopped
    ports:
      - "80:80"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
```

## Volumes & Ports

- **Ports:** 80 (HTTP), 443 (HTTPS), 8080 (Dashboard)
- **Volumes:** /var/run/docker.sock — Docker service discovery

## Supported Tags

- `latest`
- `v3.2`
- `v3.2-alpine`

## License & Source

- **License:** MIT
- **Source:** [github.com/traefik/traefik-library-image](https://github.com/traefik/traefik-library-image)
- **Documentation:** [doc.traefik.io/traefik/](https://doc.traefik.io/traefik/)
