ARG GOBACKUP_VERSION=v3.1.1
ARG UBUNTU_VERSION=24.04

FROM huacnlee/gobackup:${GOBACKUP_VERSION} AS gobackup

FROM baijunyao/ubuntu:${UBUNTU_VERSION}

RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        mysql-client \
    && rm -rf /var/lib/apt/lists/*

COPY --from=gobackup /usr/local/bin/gobackup /usr/local/bin/gobackup

RUN mysqldump --version && gobackup --version

WORKDIR /tmp

CMD ["/usr/local/bin/gobackup", "run"]
