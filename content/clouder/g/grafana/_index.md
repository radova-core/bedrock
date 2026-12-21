---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "Grafana Docker image banner"
  capt: "Grafana container image"
meta:
  file: ""
  desc: "Grafana Docker image documentation"
  capt: "Run Grafana with Docker"
draft: false
title: "Grafana"
terms: "Observability"
owner: "Grafana Labs"
description: "Grafana is an open-source analytics and interactive visualization platform for metrics, logs, and traces."
image: "grafana/grafana"
pull_command: "docker pull grafana/grafana:latest"
registry: "hub.docker.com"
tags:
  - "latest"
  - "11.4.0"
  - "11.4.0-ubuntu"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "AGPL-3.0"
official: false
verified: true
size: "~180 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/grafana/grafana"
docs: "https://grafana.com/docs/grafana/latest/"
---

## Overview

Grafana is an open-source analytics and interactive visualization platform for metrics, logs, and traces.

## Quick Start

Pull the image:

```bash
docker pull grafana/grafana:latest
```

Run the container:

```bash
docker run -d --name grafana -p 3000:3000 -v grafana_data:/var/lib/grafana grafana/grafana:latest
```

## Docker Compose

```yaml
services:
  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana_data:/var/lib/grafana

volumes:
  grafana_data:
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `GF_SECURITY_ADMIN_USER` | Initial admin username | `admin` |
| `GF_SECURITY_ADMIN_PASSWORD` | Initial admin password | `admin` |

## Volumes & Ports

- **Ports:** 3000 (Web UI)
- **Volumes:** /var/lib/grafana — Dashboards, plugins, and SQLite DB

## Supported Tags

- `latest`
- `11.4.0`
- `11.4.0-ubuntu`

## License & Source

- **License:** AGPL-3.0
- **Source:** [github.com/grafana/grafana](https://github.com/grafana/grafana)
- **Documentation:** [grafana.com/docs/grafana/latest/](https://grafana.com/docs/grafana/latest/)
