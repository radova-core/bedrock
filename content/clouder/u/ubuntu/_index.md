---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "Ubuntu Docker image banner"
  capt: "Ubuntu container image"
meta:
  file: ""
  desc: "Ubuntu Docker image documentation"
  capt: "Run Ubuntu with Docker"
draft: false
title: "Ubuntu"
terms: "Operating System"
owner: "Canonical"
description: "Ubuntu is a Debian-based Linux operating system providing a familiar base image for containers and development."
image: "ubuntu"
pull_command: "docker pull ubuntu:latest"
registry: "hub.docker.com"
tags:
  - "latest"
  - "24.04"
  - "22.04"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "Ubuntu License"
official: true
verified: true
size: "~30 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/tianon/docker-brew-ubuntu-core"
docs: "https://documentation.ubuntu.com/"
---

## Overview

Ubuntu is a Debian-based Linux operating system providing a familiar base image for containers and development.

## Quick Start

Pull the image:

```bash
docker pull ubuntu:latest
```

Run the container:

```bash
docker run -it --rm ubuntu:24.04 bash
```

## Docker Compose

```yaml
services:
  ubuntu:
    image: ubuntu:latest
    container_name: ubuntu
    restart: unless-stopped
    environment:
      - DEBIAN_FRONTEND=change-me
    command: ["bash", "-c", "sleep infinity"]
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `DEBIAN_FRONTEND` | Set to noninteractive in builds | `—` |

## Supported Tags

- `latest`
- `24.04`
- `22.04`

## License & Source

- **License:** Ubuntu License
- **Source:** [github.com/tianon/docker-brew-ubuntu-core](https://github.com/tianon/docker-brew-ubuntu-core)
- **Documentation:** [documentation.ubuntu.com/](https://documentation.ubuntu.com/)
