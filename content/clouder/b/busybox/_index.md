---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "BusyBox Docker image banner"
  capt: "BusyBox container image"
meta:
  file: ""
  desc: "BusyBox Docker image documentation"
  capt: "Run BusyBox with Docker"
draft: false
title: "BusyBox"
terms: "Utilities"
owner: "BusyBox"
description: "BusyBox combines tiny versions of many common UNIX utilities into a single small executable."
image: "busybox"
pull_command: "docker pull busybox:latest"
registry: "hub.docker.com"
tags:
  - "latest"
  - "musl"
  - "glibc"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "GPL-2.0"
official: true
verified: true
size: "~2 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/docker-library/busybox"
docs: "https://busybox.net/documentation.html"
---

## Overview

BusyBox combines tiny versions of many common UNIX utilities into a single small executable.

## Quick Start

Pull the image:

```bash
docker pull busybox:latest
```

Run the container:

```bash
docker run -it --rm busybox:latest sh
```

## Docker Compose

```yaml
services:
  busybox:
    image: busybox:latest
    container_name: busybox
    restart: unless-stopped
    command: ["sh", "-c", "sleep infinity"]
```

## Supported Tags

- `latest`
- `musl`
- `glibc`

## License & Source

- **License:** GPL-2.0
- **Source:** [github.com/docker-library/busybox](https://github.com/docker-library/busybox)
- **Documentation:** [busybox.net/documentation.html](https://busybox.net/documentation.html)
