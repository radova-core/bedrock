---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "Redis Docker image banner"
  capt: "Redis container image"
meta:
  file: ""
  desc: "Redis Docker image documentation"
  capt: "Run Redis with Docker"
draft: false
title: "Redis"
terms: "Cache & Data Store"
owner: "Redis"
description: "Redis is an open-source, in-memory data structure store used as a database, cache, and message broker."
image: "redis"
pull_command: "docker pull redis:latest"
registry: "hub.docker.com"
tags:
  - "latest"
  - "7"
  - "7-alpine"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "RSALv2 / SSPLv1"
official: true
verified: true
size: "~16 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/docker-library/redis"
docs: "https://redis.io/docs/"
---

## Overview

Redis is an open-source, in-memory data structure store used as a database, cache, and message broker.

## Quick Start

Pull the image:

```bash
docker pull redis:latest
```

Run the container:

```bash
docker run -d --name redis -p 6379:6379 -v redis_data:/data redis:7-alpine
```

## Docker Compose

```yaml
services:
  redis:
    image: redis:latest
    container_name: redis
    restart: unless-stopped
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

volumes:
  redis_data:
```

## Volumes & Ports

- **Ports:** 6379 (Redis protocol)
- **Volumes:** /data — RDB snapshots and AOF files

## Supported Tags

- `latest`
- `7`
- `7-alpine`

## License & Source

- **License:** RSALv2 / SSPLv1
- **Source:** [github.com/docker-library/redis](https://github.com/docker-library/redis)
- **Documentation:** [redis.io/docs/](https://redis.io/docs/)
