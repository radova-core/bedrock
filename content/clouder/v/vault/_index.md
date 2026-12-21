---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "HashiCorp Vault Docker image banner"
  capt: "HashiCorp Vault container image"
meta:
  file: ""
  desc: "HashiCorp Vault Docker image documentation"
  capt: "Run HashiCorp Vault with Docker"
draft: false
title: "HashiCorp Vault"
terms: "Security & Secrets"
owner: "HashiCorp"
description: "Vault is a tool for securely accessing secrets, managing encryption keys, and controlling access to sensitive data."
image: "hashicorp/vault"
pull_command: "docker pull hashicorp/vault:latest"
registry: "hub.docker.com"
tags:
  - "latest"
  - "1.18"
  - "1.17"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "BUSL-1.1"
official: false
verified: true
size: "~130 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/hashicorp/vault"
docs: "https://developer.hashicorp.com/vault/docs"
---

## Overview

Vault is a tool for securely accessing secrets, managing encryption keys, and controlling access to sensitive data.

## Quick Start

Pull the image:

```bash
docker pull hashicorp/vault:latest
```

Run the container:

```bash
docker run -d --name vault --cap-add=IPC_LOCK -p 8200:8200 -e VAULT_DEV_ROOT_TOKEN_ID=root hashicorp/vault:latest
```

## Docker Compose

```yaml
services:
  vault:
    image: hashicorp/vault:latest
    container_name: vault
    restart: unless-stopped
    ports:
      - "8200:8200"
    environment:
      - VAULT_DEV_ROOT_TOKEN_ID=change-me
      - VAULT_DEV_LISTEN_ADDRESS=0.0.0.0:8200
    volumes:
      - vault_data:/vault/file

volumes:
  vault_data:
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `VAULT_DEV_ROOT_TOKEN_ID` | Root token in dev mode | `—` |
| `VAULT_DEV_LISTEN_ADDRESS` | Dev listen address | `0.0.0.0:8200` |

## Volumes & Ports

- **Ports:** 8200 (HTTP API & Web UI)
- **Volumes:** /vault/file — Storage backend data

## Supported Tags

- `latest`
- `1.18`
- `1.17`

## License & Source

- **License:** BUSL-1.1
- **Source:** [github.com/hashicorp/vault](https://github.com/hashicorp/vault)
- **Documentation:** [developer.hashicorp.com/vault/docs](https://developer.hashicorp.com/vault/docs)
