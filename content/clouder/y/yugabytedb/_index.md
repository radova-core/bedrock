---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "YugabyteDB Docker image banner"
  capt: "YugabyteDB container image"
meta:
  file: ""
  desc: "YugabyteDB Docker image documentation"
  capt: "Run YugabyteDB with Docker"
draft: false
title: "YugabyteDB"
terms: "Database"
owner: "Yugabyte"
description: "YugabyteDB is a high-performance, cloud-native distributed SQL database built for PostgreSQL compatibility."
image: "yugabytedb/yugabyte"
pull_command: "docker pull yugabytedb/yugabyte:latest"
registry: "hub.docker.com"
tags:
  - "latest"
  - "2024.2.0.0-b145"
  - "2.20"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "Apache-2.0"
official: false
verified: true
size: "~600 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/yugabyte/yugabyte-db"
docs: "https://docs.yugabyte.com/"
---

## Overview

YugabyteDB is a high-performance, cloud-native distributed SQL database built for PostgreSQL compatibility.

## Quick Start

Pull the image:

```bash
docker pull yugabytedb/yugabyte:latest
```

Run the container:

```bash
docker run -d --name yugabytedb -p 5433:5433 -p 7000:7000 -p 15433:15433 -v yugabyte_data:/home/yugabyte/yb_data yugabytedb/yugabyte:latest bin/yugabyted start --daemon=false
```

## Docker Compose

```yaml
services:
  yugabytedb:
    image: yugabytedb/yugabyte:latest
    container_name: yugabytedb
    restart: unless-stopped
    ports:
      - "5433:5433"
    volumes:
      - yugabyte_data:/home/yugabyte/yb_data

volumes:
  yugabyte_data:
```

## Volumes & Ports

- **Ports:** 5433 (YSQL/Postgres), 7000 (Master UI), 15433 (YugabyteDB UI)
- **Volumes:** /home/yugabyte/yb_data — Persistent DB data

## Supported Tags

- `latest`
- `2024.2.0.0-b145`
- `2.20`

## License & Source

- **License:** Apache-2.0
- **Source:** [github.com/yugabyte/yugabyte-db](https://github.com/yugabyte/yugabyte-db)
- **Documentation:** [docs.yugabyte.com/](https://docs.yugabyte.com/)
