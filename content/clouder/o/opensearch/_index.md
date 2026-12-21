---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "OpenSearch Docker image banner"
  capt: "OpenSearch container image"
meta:
  file: ""
  desc: "OpenSearch Docker image documentation"
  capt: "Run OpenSearch with Docker"
draft: false
title: "OpenSearch"
terms: "Search Engine"
owner: "OpenSearch Project"
description: "OpenSearch is a scalable, flexible, open-source search and analytics suite derived from Elasticsearch."
image: "opensearchproject/opensearch"
pull_command: "docker pull opensearchproject/opensearch:latest"
registry: "hub.docker.com"
tags:
  - "latest"
  - "2.18.0"
  - "2.17.1"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "Apache-2.0"
official: false
verified: true
size: "~750 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/opensearch-project/OpenSearch"
docs: "https://opensearch.org/docs/latest/"
---

## Overview

OpenSearch is a scalable, flexible, open-source search and analytics suite derived from Elasticsearch.

## Quick Start

Pull the image:

```bash
docker pull opensearchproject/opensearch:latest
```

Run the container:

```bash
docker run -d --name opensearch -p 9200:9200 -e discovery.type=single-node -e OPENSEARCH_INITIAL_ADMIN_PASSWORD='ChangeMe123!' opensearchproject/opensearch:latest
```

## Docker Compose

```yaml
services:
  opensearch:
    image: opensearchproject/opensearch:latest
    container_name: opensearch
    restart: unless-stopped
    ports:
      - "9200:9200"
    environment:
      - discovery.type=change-me
      - OPENSEARCH_INITIAL_ADMIN_PASSWORD=change-me
    volumes:
      - opensearch_data:/usr/share/opensearch/data

volumes:
  opensearch_data:
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `discovery.type` | Set to single-node for local dev | `—` |
| `OPENSEARCH_INITIAL_ADMIN_PASSWORD` | Initial admin password | `—` |

## Volumes & Ports

- **Ports:** 9200 (REST API), 9600 (Performance Analyzer)
- **Volumes:** /usr/share/opensearch/data — Index data

## Supported Tags

- `latest`
- `2.18.0`
- `2.17.1`

## License & Source

- **License:** Apache-2.0
- **Source:** [github.com/opensearch-project/OpenSearch](https://github.com/opensearch-project/OpenSearch)
- **Documentation:** [opensearch.org/docs/latest/](https://opensearch.org/docs/latest/)
