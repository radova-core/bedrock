---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "Alpine Linux Docker image banner"
  capt: "Alpine Linux container image"
meta:
  file: ""
  desc: "Alpine Linux Docker image documentation"
  capt: "Run Alpine Linux with Docker"
draft: false
title: "Alpine Linux"
terms: "Operating System"
owner: "Alpine Linux"
description: "A minimal Docker image based on Alpine Linux with a complete package index and only ~5 MB in size."
image: "alpine"
pull_command: "docker pull alpine:latest"
registry: "hub.docker.com"
tags:
  - "latest"
  - "3.21"
  - "3.20"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "MIT"
official: true
verified: true
size: "~3.5 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/alpinelinux/docker-alpine"
docs: "https://wiki.alpinelinux.org/"
---

## Overview

A minimal Docker image based on Alpine Linux with a complete package index and only ~5 MB in size.

## Quick Start

Pull the image:

```bash
docker pull alpine:latest
```

Run the container:

```bash
docker run -it --rm alpine:latest sh
```

## Docker Compose

```yaml
services:
  alpine:
    image: alpine:latest
    container_name: alpine
    restart: unless-stopped
    command: ["sh", "-c", "sleep infinity"]
```

## Supported Tags

- `latest`
- `3.21`
- `3.20`

## License & Source

- **License:** MIT
- **Source:** [github.com/alpinelinux/docker-alpine](https://github.com/alpinelinux/docker-alpine)
- **Documentation:** [wiki.alpinelinux.org/](https://wiki.alpinelinux.org/)
