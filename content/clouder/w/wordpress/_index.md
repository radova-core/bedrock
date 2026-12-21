---
date: 2026-12-21T13:13:41Z
feat:
  file: ""
  desc: "WordPress Docker image banner"
  capt: "WordPress container image"
meta:
  file: ""
  desc: "WordPress Docker image documentation"
  capt: "Run WordPress with Docker"
draft: false
title: "WordPress"
terms: "CMS"
owner: "WordPress"
description: "WordPress is a widely used open-source content management system for building websites, blogs, and applications."
image: "wordpress"
pull_command: "docker pull wordpress:latest"
registry: "hub.docker.com"
tags:
  - "latest"
  - "php8.3-apache"
  - "fpm-alpine"
architectures:
  - "linux/amd64"
  - "linux/arm64"
license: "GPL-2.0"
official: true
verified: true
size: "~250 MB"
pulls: "TBD"
stars: 0
source: "https://github.com/docker-library/wordpress"
docs: "https://developer.wordpress.org/"
---

## Overview

WordPress is a widely used open-source content management system for building websites, blogs, and applications.

## Quick Start

Pull the image:

```bash
docker pull wordpress:latest
```

Run the container:

```bash
docker run -d --name wordpress -p 8080:80 -v wp_data:/var/www/html wordpress:latest
```

## Docker Compose

```yaml
services:
  wordpress:
    image: wordpress:latest
    container_name: wordpress
    restart: unless-stopped
    ports:
      - "8080:80"
    environment:
      - WORDPRESS_DB_HOST=db
      - WORDPRESS_DB_USER=change-me
      - WORDPRESS_DB_PASSWORD=change-me
      - WORDPRESS_DB_NAME=wordpress
    volumes:
      - wp_data:/var/www/html

volumes:
  wp_data:
```

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `WORDPRESS_DB_HOST` | Database hostname | `db` |
| `WORDPRESS_DB_USER` | Database user | `—` |
| `WORDPRESS_DB_PASSWORD` | Database password | `—` |
| `WORDPRESS_DB_NAME` | Database name | `wordpress` |

## Volumes & Ports

- **Ports:** 80 (HTTP)
- **Volumes:** /var/www/html — Core files, themes, and uploads

## Supported Tags

- `latest`
- `php8.3-apache`
- `fpm-alpine`

## License & Source

- **License:** GPL-2.0
- **Source:** [github.com/docker-library/wordpress](https://github.com/docker-library/wordpress)
- **Documentation:** [developer.wordpress.org/](https://developer.wordpress.org/)
