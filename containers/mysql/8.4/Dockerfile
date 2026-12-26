ARG CODENAME
FROM registry.drycc.dev/drycc/base:${CODENAME}

ENV HOME="/" \
    OS_NAME="linux" \
    MYSQL_VERSION="8.4.9"

COPY prebuildfs /
SHELL ["/bin/bash", "-o", "pipefail", "-c"]
# Install required system packages and dependencies

RUN install-packages ca-certificates curl gcc-12 libcom-err2 libgcc-s1 libgssapi-krb5-2 \
    libk5crypto3 libkeyutils1 libkrb5-3 libkrb5support0 libsasl2-2  libstdc++6 libtinfo6 libtirpc3t64 procps psmisc libjemalloc2

RUN JEMALLOC_PATH=$(find /usr/lib -name "libjemalloc.so.2" | head -n 1) && \
    mkdir -p /usr/local/lib && \
    ln -sf ${JEMALLOC_PATH} /usr/local/lib/libjemalloc.so && \
    ldconfig

RUN mkdir -p /tmp/drycc/pkg/cache/ && cd /tmp/drycc/pkg/cache/ && \
    install-stack mysql $MYSQL_VERSION && \
    mv /opt/drycc/mysql/mysql/* /opt/drycc/mysql/ && rm -rf /opt/drycc/mysql/mysql/

RUN install-stack ini-file 1.4.9

RUN apt-get autoremove --purge -y curl && \
    apt-get update && apt-get upgrade -y && \
    apt-get clean && rm -rf /var/lib/apt/lists /var/cache/apt/archives
RUN chmod g+rwX /opt/drycc

RUN mkdir /docker-entrypoint-initdb.d

COPY rootfs /
RUN /opt/drycc/scripts/mysql/postunpack.sh

ENV LD_PRELOAD="/usr/local/lib/libjemalloc.so" \
    APP_VERSION="8.4.9" \
    DRYCC_APP_NAME="mysql" \
    PATH="/opt/drycc/ini-file/bin:/opt/drycc/mysql/bin:/opt/drycc/mysql/sbin:$PATH"

EXPOSE 3306

USER 1001
ENTRYPOINT [ "/opt/drycc/scripts/mysql/entrypoint.sh" ]
CMD [ "/opt/drycc/scripts/mysql/run.sh" ]
