---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "Keycloak Docker image banner"
  capt: "Keycloak container image"
meta:
  file: ""
  desc: "Keycloak Docker image documentation"
  capt: "Run Keycloak with Docker"
draft: false
title: "Keycloak"
terms: "Identity & Access"
owner: "Keycloak"
description: "Keycloak is an open-source Identity and Access Management solution with OpenID Connect, OAuth 2.0, and SAML support."
image: "quay.io/keycloak/keycloak"
pull_command: "docker pull quay.io/keycloak/keycloak:latest"
registry: "quay.io"
tags:
  - "latest"
  - "26.0"
  - "25.0"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "Apache-2.0"
official: false
verified: true
size: "~450 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/keycloak/keycloak"
docs: "https://www.keycloak.org/documentation"
---

## Overview

Keycloak is an open-source Identity and Access Management solution with OpenID Connect, OAuth 2.0, and SAML support.

## Quick Start

Pull the image:

```bash
docker pull quay.io/keycloak/keycloak:latest
```

Run the container:

```bash
docker run -d --name keycloak -p 8080:8080 -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:latest start-dev
```

## Docker Compose

```yaml
services:
  keycloak:
    image: quay.io/keycloak/keycloak:latest
    container_name: keycloak
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      - KC_BOOTSTRAP_ADMIN_USERNAME=change-me
      - KC_BOOTSTRAP_ADMIN_PASSWORD=change-me
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `KC_BOOTSTRAP_ADMIN_USERNAME` | Bootstrap admin username | `—` |
| `KC_BOOTSTRAP_ADMIN_PASSWORD` | Bootstrap admin password | `—` |

## Volumes & Ports

- **Ports:** 8080 (HTTP), 8443 (HTTPS)

## Supported Tags

- `latest`
- `26.0`
- `25.0`

## License & Source

- **License:** Apache-2.0
- **Source:** [github.com/keycloak/keycloak](https://github.com/keycloak/keycloak)
- **Documentation:** [www.keycloak.org/documentation](https://www.keycloak.org/documentation)
