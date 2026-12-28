ARG CODENAME
FROM registry.drycc.dev/drycc/base:${CODENAME}

ENV PG_MAJOR=18 \
    PG_MINOR=7 \
    HOME=/opt/drycc/postgresql 
ENV PGDATA=$HOME/$PG_MAJOR/data \
    PGHOME=$HOME \
    MC_VERSION="2025.08.13.08.35.41"
# Install postgresql && mc
# The mc stack package is gone from OSS and dl.min.io no longer serves
# community binaries (410), so fetch the same pinned release from GitHub.
RUN . init-stack && install-stack postgresql $PG_MAJOR.$PG_MINOR \
    && install-packages pigz \
    && mkdir -p /opt/drycc/mc/bin \
    && mc_release=$(echo ${MC_VERSION} | awk -F "." '{print "RELEASE."$1"-"$2"-"$3"T"$4"-"$5"-"$6"Z"}') \
    && curl -fsSL --retry 3 -o /opt/drycc/mc/bin/mc \
       "https://github.com/minio/mc/releases/download/${mc_release}/mc.linux-$(dpkg --print-architecture).${mc_release}" \
    && chmod +x /opt/drycc/mc/bin/mc

RUN chmod g+rwX $PGHOME \
    && sed -i "s|/var/lib/postgresql.*|$PGHOME:/bin/bash|" /etc/passwd \
    # Set permissions for OpenShift
    && chmod 775 $PGHOME \
    && chmod 664 /etc/passwd \
    && mkdir -p /usr/share/man/man{1..8} \
    && mkdir -p $PGDATA  \
    && groupadd postgres && useradd -g postgres postgres \
    && chown -R postgres:postgres $HOME 

ENV LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8 EDITOR=/usr/bin/editor \
    PATH=$PATH:/opt/drycc/postgresql/$PG_MAJOR/bin/:/opt/drycc/mc/bin/
USER postgres
ENTRYPOINT ["init-stack"]
CMD [ "psql" ]