# Docker Images
Some Dockerfile

## PHP 8.2 ~ 8.5
Default build version: 8.5
DockerHub: https://hub.docker.com/r/baijunyao/php

### Local
Feature
- Extends Base
- Install xdebug extensions
- Add `post_max_size=20M` and `upload_max_filesize=20M` to php.ini

Pull PHP FPM image, e.g.
```bash
docker pull baijunyao/php:8.2-fpm-local
```

Pull PHP CLI image, e.g.
```bash
docker pull baijunyao/php:8.2-cli-local
```

### Production
Feature
- Extends Base
- Install opcache extensions
- Add `post_max_size=20M` and `upload_max_filesize=20M` to php.ini

Pull PHP FPM image, e.g.
```bash
docker pull baijunyao/php:8.2-fpm-production
```

Pull PHP CLI image, e.g.
```bash
docker pull baijunyao/php:8.2-cli-production
```

## pnpm 10
Base image: Node.js 24 (Alpine)
DockerHub: https://hub.docker.com/r/baijunyao/pnpm

Feature
- Use npmmirror

Pull image
```bash
docker pull baijunyao/pnpm:10
```

## Ubuntu 24.04
DockerHub: https://hub.docker.com/r/baijunyao/ubuntu

Feature
- Install ca-certificates and tzdata
- Set both TZ and the system timezone to Asia/Shanghai

Pull image
```bash
docker pull baijunyao/ubuntu:24.04
```

## GoBackup v3.1.1 with MySQL 8.0 client

Pull image
```bash
docker pull baijunyao/gobackup:v3.1.1-mysql8.0
```
