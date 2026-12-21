---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "MariaDB Docker image banner"
  capt: "MariaDB container image"
meta:
  file: ""
  desc: "MariaDB Docker image documentation"
  capt: "Run MariaDB with Docker"
draft: false
title: "MariaDB"
terms: "Database"
owner: "MariaDB Foundation"
description: "MariaDB is a community-developed, commercially supported fork of the MySQL relational database management system."
image: "mariadb"
pull_command: "docker pull mariadb:latest"
registry: "hub.docker.com"
tags:
  - "latest"
  - "11.4"
  - "10.11"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "GPL-2.0"
official: true
verified: true
size: "~120 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/MariaDB/mariadb-docker"
docs: "https://mariadb.com/kb/en/"
---

## Overview

MariaDB is a community-developed, commercially supported fork of the MySQL relational database management system.

## Quick Start

Pull the image:

```bash
docker pull mariadb:latest
```

Run the container:

```bash
docker run -d --name mariadb -p 3306:3306 -e MARIADB_ROOT_PASSWORD=change-me -v mariadb_data:/var/lib/mysql mariadb:latest
```

## Docker Compose

```yaml
services:
  mariadb:
    image: mariadb:latest
    container_name: mariadb
    restart: unless-stopped
    ports:
      - "3306:3306"
    environment:
      - MARIADB_ROOT_PASSWORD=change-me
      - MARIADB_DATABASE=change-me
      - MARIADB_USER=change-me
      - MARIADB_PASSWORD=change-me
    volumes:
      - mariadb_data:/var/lib/mysql

volumes:
  mariadb_data:
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `MARIADB_ROOT_PASSWORD` | Root user password | `—` |
| `MARIADB_DATABASE` | Database to create on startup | `—` |
| `MARIADB_USER` | Application user | `—` |
| `MARIADB_PASSWORD` | Application user password | `—` |

## Volumes & Ports

- **Ports:** 3306 (MySQL/MariaDB protocol)
- **Volumes:** /var/lib/mysql — Database files

## Supported Tags

- `latest`
- `11.4`
- `10.11`

## License & Source

- **License:** GPL-2.0
- **Source:** [github.com/MariaDB/mariadb-docker](https://github.com/MariaDB/mariadb-docker)
- **Documentation:** [mariadb.com/kb/en/](https://mariadb.com/kb/en/)
