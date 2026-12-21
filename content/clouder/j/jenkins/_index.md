---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "Jenkins Docker image banner"
  capt: "Jenkins container image"
meta:
  file: ""
  desc: "Jenkins Docker image documentation"
  capt: "Run Jenkins with Docker"
draft: false
title: "Jenkins"
terms: "CI/CD"
owner: "Jenkins Project"
description: "Jenkins is an open-source automation server supporting building, deploying, and automating software projects."
image: "jenkins/jenkins"
pull_command: "docker pull jenkins/jenkins:lts"
registry: "hub.docker.com"
tags:
  - "lts"
  - "lts-jdk17"
  - "lts-alpine"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "MIT"
official: false
verified: true
size: "~470 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/jenkinsci/docker"
docs: "https://www.jenkins.io/doc/"
---

## Overview

Jenkins is an open-source automation server supporting building, deploying, and automating software projects.

## Quick Start

Pull the image:

```bash
docker pull jenkins/jenkins:lts
```

Run the container:

```bash
docker run -d --name jenkins -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts
```

## Docker Compose

```yaml
services:
  jenkins:
    image: jenkins/jenkins:lts
    container_name: jenkins
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      - JAVA_OPTS=change-me
    volumes:
      - jenkins_home:/var/jenkins_home

volumes:
  jenkins_home:
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `JAVA_OPTS` | JVM runtime options | `—` |

## Volumes & Ports

- **Ports:** 8080 (Web UI), 50000 (Agent JNLP)
- **Volumes:** /var/jenkins_home — Jobs, plugins, and credentials

## Supported Tags

- `lts`
- `lts-jdk17`
- `lts-alpine`

## License & Source

- **License:** MIT
- **Source:** [github.com/jenkinsci/docker](https://github.com/jenkinsci/docker)
- **Documentation:** [www.jenkins.io/doc/](https://www.jenkins.io/doc/)
