---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "Fluentd Docker image banner"
  capt: "Fluentd container image"
meta:
  file: ""
  desc: "Fluentd Docker image documentation"
  capt: "Run Fluentd with Docker"
draft: false
title: "Fluentd"
terms: "Logging"
owner: "CNCF / Fluentd"
description: "Fluentd is an open-source data collector for unified logging layers across distributed systems."
image: "fluent/fluentd"
pull_command: "docker pull fluent/fluentd:latest"
registry: "hub.docker.com"
tags:
  - "latest"
  - "v1.17-1"
  - "edge"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "Apache-2.0"
official: false
verified: true
size: "~60 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/fluent/fluentd-docker-image"
docs: "https://docs.fluentd.org/"
---

## Overview

Fluentd is an open-source data collector for unified logging layers across distributed systems.

## Quick Start

Pull the image:

```bash
docker pull fluent/fluentd:latest
```

Run the container:

```bash
docker run -d --name fluentd -p 24224:24224 -v ./fluentd:/fluentd/etc fluent/fluentd:latest
```

## Docker Compose

```yaml
services:
  fluentd:
    image: fluent/fluentd:latest
    container_name: fluentd
    restart: unless-stopped
    ports:
      - "24224:24224"
    environment:
      - FLUENTD_CONF=fluent.conf
      - FLUENTD_OPT=change-me
    volumes:
      - ./fluentd:/fluentd/etc
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `FLUENTD_CONF` | Configuration filename | `fluent.conf` |
| `FLUENTD_OPT` | Extra CLI options | `—` |

## Volumes & Ports

- **Ports:** 24224 (Forward protocol TCP/UDP)
- **Volumes:** /fluentd/etc — Configuration files

## Supported Tags

- `latest`
- `v1.17-1`
- `edge`

## License & Source

- **License:** Apache-2.0
- **Source:** [github.com/fluent/fluentd-docker-image](https://github.com/fluent/fluentd-docker-image)
- **Documentation:** [docs.fluentd.org/](https://docs.fluentd.org/)
