FROM alpine:3.24.4

# Upstream bouncer version. Keep in sync with the bundled
# crowdsec-nginx-bouncer-v<version>.tgz archive name.
ARG BOUNCER_VERSION=1.2.6

ADD crowdsec-nginx-bouncer-v${BOUNCER_VERSION}.tgz /tmp/

COPY install.sh /tmp/crowdsec-nginx-bouncer-v${BOUNCER_VERSION}/install.sh

RUN set -eu; \
    chmod 0755 /tmp/crowdsec-nginx-bouncer-v${BOUNCER_VERSION}/install.sh; \
    cd /tmp/crowdsec-nginx-bouncer-v${BOUNCER_VERSION}; \
    ./install.sh -y; \
    cd /; \
    rm -rf /tmp/crowdsec-nginx-bouncer-v${BOUNCER_VERSION} /root/.cache/luarocks; \
    ln -sf /dev/stdout /var/log/nginx/access.log; \
    ln -sf /dev/stderr /var/log/nginx/error.log; \
    nginx -t

COPY entrypoint.sh /entrypoint.sh

RUN chmod 0755 /entrypoint.sh

ENTRYPOINT ["/entrypoint.sh"]

CMD ["nginx", "-g", "daemon off;"]
