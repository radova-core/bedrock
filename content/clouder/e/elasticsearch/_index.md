---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "Elasticsearch Docker image banner"
  capt: "Elasticsearch container image"
meta:
  file: ""
  desc: "Elasticsearch Docker image documentation"
  capt: "Run Elasticsearch with Docker"
draft: false
title: "Elasticsearch"
terms: "Search Engine"
owner: "Elastic"
description: "Elasticsearch is a distributed, RESTful search and analytics engine for logs, metrics, and full-text search."
image: "docker.elastic.co/elasticsearch/elasticsearch"
pull_command: "docker pull docker.elastic.co/elasticsearch/elasticsearch:8.17.0"
registry: "docker.elastic.co"
tags:
  - "8.17.0"
  - "8.16.0"
  - "latest"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "Elastic-2.0 / AGPL-3.0"
official: false
verified: true
size: "~700 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/elastic/elasticsearch"
docs: "https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html"
---

## Overview

Elasticsearch is a distributed, RESTful search and analytics engine for logs, metrics, and full-text search.

## Quick Start

Pull the image:

```bash
docker pull docker.elastic.co/elasticsearch/elasticsearch:8.17.0
```

Run the container:

```bash
docker run -d --name elasticsearch -p 9200:9200 -e discovery.type=single-node -v es_data:/usr/share/elasticsearch/data docker.elastic.co/elasticsearch/elasticsearch:8.17.0
```

## Docker Compose

```yaml
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.17.0
    container_name: elasticsearch
    restart: unless-stopped
    ports:
      - "9200:9200"
    environment:
      - discovery.type=change-me
      - xpack.security.enabled=true
    volumes:
      - es_data:/usr/share/elasticsearch/data

volumes:
  es_data:
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `discovery.type` | Set to single-node for local dev | `—` |
| `xpack.security.enabled` | Enable built-in security features | `true` |

## Volumes & Ports

- **Ports:** 9200 (HTTP API), 9300 (Transport)
- **Volumes:** /usr/share/elasticsearch/data — Cluster indices and data

## Supported Tags

- `8.17.0`
- `8.16.0`
- `latest`

## License & Source

- **License:** Elastic-2.0 / AGPL-3.0
- **Source:** [github.com/elastic/elasticsearch](https://github.com/elastic/elasticsearch)
- **Documentation:** [www.elastic.co/guide/en/elasticsearch/reference/current/index.html](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)
