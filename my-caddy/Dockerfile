# renovate: datasource=docker depName=caddy
ARG CADDY_VERSION=2.11.9

# renovate-git: depName=https://github.com/monobilisim/caddy-ip-list branch=main
ARG CADDY_IP_LIST_COMMIT=99b5136d338f391185d2d67070d9657eb67262f5

# renovate-git: depName=https://github.com/hilmoo/caddy-dynamic-remoteip branch=main
ARG CADDY_DYNAMIC_REMOTEIP_COMMIT=3d86cc03a3ffff0b01aba0954ae2065ddc4ee8d5

FROM caddy:${CADDY_VERSION}-builder-alpine AS builder

ARG CADDY_IP_LIST_COMMIT
ARG CADDY_DYNAMIC_REMOTEIP_COMMIT

RUN xcaddy build \
    --with github.com/monobilisim/caddy-ip-list@${CADDY_IP_LIST_COMMIT} \
    --with github.com/hilmoo/caddy-dynamic-remoteip@${CADDY_DYNAMIC_REMOTEIP_COMMIT}

FROM caddy:${CADDY_VERSION}-alpine

ARG CADDY_VERSION
ARG CADDY_IP_LIST_COMMIT
ARG CADDY_DYNAMIC_REMOTEIP_COMMIT

LABEL caddy.version=${CADDY_VERSION} \
    caddy-ip-list.commit=${CADDY_IP_LIST_COMMIT} \
    caddy-dynamic-remoteip.commit=${CADDY_DYNAMIC_REMOTEIP_COMMIT} \
    org.opencontainers.image.description="Caddy ${CADDY_VERSION} with caddy-ip-list and caddy-dynamic-remoteip"

COPY --from=builder /usr/bin/caddy /usr/bin/caddy
