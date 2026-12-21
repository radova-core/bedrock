---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "PostgreSQL Docker image banner"
  capt: "PostgreSQL container image"
meta:
  file: ""
  desc: "PostgreSQL Docker image documentation"
  capt: "Run PostgreSQL with Docker"
draft: false
title: "PostgreSQL"
terms: "Database"
owner: "PostgreSQL Global Development Group"
description: "PostgreSQL is a powerful, open-source object-relational database system known for reliability and standards compliance."
image: "postgres"
pull_command: "docker pull postgres:latest"
registry: "hub.docker.com"
tags:
  - "latest"
  - "17"
  - "16-alpine"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "PostgreSQL"
official: true
verified: true
size: "~95 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/docker-library/postgres"
docs: "https://www.postgresql.org/docs/"
---

## Overview

PostgreSQL is a powerful, open-source object-relational database system known for reliability and standards compliance.

## Quick Start

Pull the image:

```bash
docker pull postgres:latest
```

Run the container:

```bash
docker run -d --name postgres -p 5432:5432 -e POSTGRES_PASSWORD=change-me -v postgres_data:/var/lib/postgresql/data postgres:16-alpine
```

## Docker Compose

```yaml
services:
  postgres:
    image: postgres:latest
    container_name: postgres
    restart: unless-stopped
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_PASSWORD=change-me
      - POSTGRES_USER=postgres
      - POSTGRES_DB=postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `POSTGRES_PASSWORD` | Superuser password | `—` |
| `POSTGRES_USER` | Superuser name | `postgres` |
| `POSTGRES_DB` | Default database name | `postgres` |

## Volumes & Ports

- **Ports:** 5432 (PostgreSQL protocol)
- **Volumes:** /var/lib/postgresql/data — Database cluster storage

## Supported Tags

- `latest`
- `17`
- `16-alpine`

## License & Source

- **License:** PostgreSQL
- **Source:** [github.com/docker-library/postgres](https://github.com/docker-library/postgres)
- **Documentation:** [www.postgresql.org/docs/](https://www.postgresql.org/docs/)
