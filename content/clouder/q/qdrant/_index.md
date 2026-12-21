---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "Qdrant Docker image banner"
  capt: "Qdrant container image"
meta:
  file: ""
  desc: "Qdrant Docker image documentation"
  capt: "Run Qdrant with Docker"
draft: false
title: "Qdrant"
terms: "Vector Database"
owner: "Qdrant"
description: "Qdrant is an open-source vector similarity search engine and database built in Rust for AI and RAG workloads."
image: "qdrant/qdrant"
pull_command: "docker pull qdrant/qdrant:latest"
registry: "hub.docker.com"
tags:
  - "latest"
  - "v1.12.5"
  - "v1.12.5-unprivileged"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "Apache-2.0"
official: false
verified: true
size: "~65 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/qdrant/qdrant"
docs: "https://qdrant.tech/documentation/"
---

## Overview

Qdrant is an open-source vector similarity search engine and database built in Rust for AI and RAG workloads.

## Quick Start

Pull the image:

```bash
docker pull qdrant/qdrant:latest
```

Run the container:

```bash
docker run -d --name qdrant -p 6333:6333 -p 6334:6334 -v qdrant_storage:/qdrant/storage qdrant/qdrant:latest
```

## Docker Compose

```yaml
services:
  qdrant:
    image: qdrant/qdrant:latest
    container_name: qdrant
    restart: unless-stopped
    ports:
      - "6333:6333"
    environment:
      - QDRANT__SERVICE__API_KEY=change-me
    volumes:
      - qdrant_storage:/qdrant/storage

volumes:
  qdrant_storage:
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `QDRANT__SERVICE__API_KEY` | Optional API key for auth | `—` |

## Volumes & Ports

- **Ports:** 6333 (HTTP REST API), 6334 (gRPC)
- **Volumes:** /qdrant/storage — Collections and vector indices

## Supported Tags

- `latest`
- `v1.12.5`
- `v1.12.5-unprivileged`

## License & Source

- **License:** Apache-2.0
- **Source:** [github.com/qdrant/qdrant](https://github.com/qdrant/qdrant)
- **Documentation:** [qdrant.tech/documentation/](https://qdrant.tech/documentation/)
