---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "XWiki Docker image banner"
  capt: "XWiki container image"
meta:
  file: ""
  desc: "XWiki Docker image documentation"
  capt: "Run XWiki with Docker"
draft: false
title: "XWiki"
terms: "Knowledge Base"
owner: "XWiki"
description: "XWiki is a free, open-source enterprise wiki software platform written in Java for collaborative documentation."
image: "xwiki"
pull_command: "docker pull xwiki:lts-postgres-tomcat"
registry: "hub.docker.com"
tags:
  - "lts-postgres-tomcat"
  - "stable-mysql-tomcat"
  - "latest"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "LGPL-2.1"
official: true
verified: true
size: "~520 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/xwiki/xwiki-docker"
docs: "https://www.xwiki.org/xwiki/bin/view/Documentation/"
---

## Overview

XWiki is a free, open-source enterprise wiki software platform written in Java for collaborative documentation.

## Quick Start

Pull the image:

```bash
docker pull xwiki:lts-postgres-tomcat
```

Run the container:

```bash
docker run -d --name xwiki -p 8080:8080 -v xwiki_data:/usr/local/xwiki xwiki:lts-postgres-tomcat
```

## Docker Compose

```yaml
services:
  xwiki:
    image: xwiki:lts-postgres-tomcat
    container_name: xwiki
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      - DB_USER=xwiki
      - DB_PASSWORD=change-me
      - DB_HOST=db
    volumes:
      - xwiki_data:/usr/local/xwiki

volumes:
  xwiki_data:
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `DB_USER` | Database username | `xwiki` |
| `DB_PASSWORD` | Database password | `—` |
| `DB_HOST` | Database hostname | `db` |

## Volumes & Ports

- **Ports:** 8080 (HTTP Web UI)
- **Volumes:** /usr/local/xwiki — Attachments, extensions, and config

## Supported Tags

- `lts-postgres-tomcat`
- `stable-mysql-tomcat`
- `latest`

## License & Source

- **License:** LGPL-2.1
- **Source:** [github.com/xwiki/xwiki-docker](https://github.com/xwiki/xwiki-docker)
- **Documentation:** [www.xwiki.org/xwiki/bin/view/Documentation/](https://www.xwiki.org/xwiki/bin/view/Documentation/)
