---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "Apache ZooKeeper Docker image banner"
  capt: "Apache ZooKeeper container image"
meta:
  file: ""
  desc: "Apache ZooKeeper Docker image documentation"
  capt: "Run Apache ZooKeeper with Docker"
draft: false
title: "Apache ZooKeeper"
terms: "Coordination Service"
owner: "Apache Software Foundation"
description: "Apache ZooKeeper is a centralized service for maintaining configuration, naming, and distributed synchronization."
image: "zookeeper"
pull_command: "docker pull zookeeper:latest"
registry: "hub.docker.com"
tags:
  - "latest"
  - "3.9"
  - "3.8"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "Apache-2.0"
official: true
verified: true
size: "~110 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/31z4/zookeeper-docker"
docs: "https://zookeeper.apache.org/doc/current/"
---

## Overview

Apache ZooKeeper is a centralized service for maintaining configuration, naming, and distributed synchronization.

## Quick Start

Pull the image:

```bash
docker pull zookeeper:latest
```

Run the container:

```bash
docker run -d --name zookeeper -p 2181:2181 -v zk_data:/data zookeeper:latest
```

## Docker Compose

```yaml
services:
  zookeeper:
    image: zookeeper:latest
    container_name: zookeeper
    restart: unless-stopped
    ports:
      - "2181:2181"
    environment:
      - ZOO_MY_ID=1
      - ZOO_SERVERS=change-me
    volumes:
      - zk_data:/data

volumes:
  zk_data:
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `ZOO_MY_ID` | Unique node ID in ensemble | `1` |
| `ZOO_SERVERS` | Ensemble server list | `—` |

## Volumes & Ports

- **Ports:** 2181 (Client port)
- **Volumes:** /data — ZooKeeper snapshot data

## Supported Tags

- `latest`
- `3.9`
- `3.8`

## License & Source

- **License:** Apache-2.0
- **Source:** [github.com/31z4/zookeeper-docker](https://github.com/31z4/zookeeper-docker)
- **Documentation:** [zookeeper.apache.org/doc/current/](https://zookeeper.apache.org/doc/current/)
