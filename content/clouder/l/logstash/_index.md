---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "Logstash Docker image banner"
  capt: "Logstash container image"
meta:
  file: ""
  desc: "Logstash Docker image documentation"
  capt: "Run Logstash with Docker"
draft: false
title: "Logstash"
terms: "Logging"
owner: "Elastic"
description: "Logstash is a server-side data processing pipeline that ingests, transforms, and ships logs and events."
image: "docker.elastic.co/logstash/logstash"
pull_command: "docker pull docker.elastic.co/logstash/logstash:8.17.0"
registry: "docker.elastic.co"
tags:
  - "8.17.0"
  - "8.16.0"
  - "latest"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "Elastic-2.0 / Apache-2.0"
official: false
verified: true
size: "~520 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/elastic/logstash"
docs: "https://www.elastic.co/guide/en/logstash/current/index.html"
---

## Overview

Logstash is a server-side data processing pipeline that ingests, transforms, and ships logs and events.

## Quick Start

Pull the image:

```bash
docker pull docker.elastic.co/logstash/logstash:8.17.0
```

Run the container:

```bash
docker run -d --name logstash -p 5044:5044 -v ./pipeline:/usr/share/logstash/pipeline docker.elastic.co/logstash/logstash:8.17.0
```

## Docker Compose

```yaml
services:
  logstash:
    image: docker.elastic.co/logstash/logstash:8.17.0
    container_name: logstash
    restart: unless-stopped
    ports:
      - "5044:5044"
    environment:
      - LS_JAVA_OPTS=change-me
    volumes:
      - ./pipeline:/usr/share/logstash/pipeline
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `LS_JAVA_OPTS` | JVM heap and options | `—` |

## Volumes & Ports

- **Ports:** 5044 (Beats input), 9600 (Monitoring API)
- **Volumes:** /usr/share/logstash/pipeline — Pipeline configs

## Supported Tags

- `8.17.0`
- `8.16.0`
- `latest`

## License & Source

- **License:** Elastic-2.0 / Apache-2.0
- **Source:** [github.com/elastic/logstash](https://github.com/elastic/logstash)
- **Documentation:** [www.elastic.co/guide/en/logstash/current/index.html](https://www.elastic.co/guide/en/logstash/current/index.html)
