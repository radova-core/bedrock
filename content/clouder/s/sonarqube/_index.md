---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "SonarQube Docker image banner"
  capt: "SonarQube container image"
meta:
  file: ""
  desc: "SonarQube Docker image documentation"
  capt: "Run SonarQube with Docker"
draft: false
title: "SonarQube"
terms: "Code Quality"
owner: "SonarSource"
description: "SonarQube is an automated static analysis platform for continuous inspection of code quality and security."
image: "sonarqube"
pull_command: "docker pull sonarqube:lts-community"
registry: "hub.docker.com"
tags:
  - "lts-community"
  - "community"
  - "latest"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "LGPL-3.0"
official: true
verified: true
size: "~450 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/SonarSource/docker-sonarqube"
docs: "https://docs.sonarsource.com/sonarqube/"
---

## Overview

SonarQube is an automated static analysis platform for continuous inspection of code quality and security.

## Quick Start

Pull the image:

```bash
docker pull sonarqube:lts-community
```

Run the container:

```bash
docker run -d --name sonarqube -p 9000:9000 -v sonarqube_data:/opt/sonarqube/data sonarqube:lts-community
```

## Docker Compose

```yaml
services:
  sonarqube:
    image: sonarqube:lts-community
    container_name: sonarqube
    restart: unless-stopped
    ports:
      - "9000:9000"
    environment:
      - SONAR_JDBC_URL=change-me
      - SONAR_JDBC_USERNAME=change-me
      - SONAR_JDBC_PASSWORD=change-me
    volumes:
      - sonarqube_data:/opt/sonarqube/data

volumes:
  sonarqube_data:
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `SONAR_JDBC_URL` | External database JDBC URL | `—` |
| `SONAR_JDBC_USERNAME` | Database username | `—` |
| `SONAR_JDBC_PASSWORD` | Database password | `—` |

## Volumes & Ports

- **Ports:** 9000 (Web UI & API)
- **Volumes:** /opt/sonarqube/data — Persistent data and indices

## Supported Tags

- `lts-community`
- `community`
- `latest`

## License & Source

- **License:** LGPL-3.0
- **Source:** [github.com/SonarSource/docker-sonarqube](https://github.com/SonarSource/docker-sonarqube)
- **Documentation:** [docs.sonarsource.com/sonarqube/](https://docs.sonarsource.com/sonarqube/)
