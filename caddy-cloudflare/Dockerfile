# renovate: datasource=docker depName=caddy
ARG CADDY_VERSION=2.11.9

# renovate: datasource=github-tags depName=caddy-dns/cloudflare
ARG CADDY_CLOUDFLARE_VERSION=v0.2.4

FROM caddy:${CADDY_VERSION}-builder-alpine AS builder

ARG CADDY_CLOUDFLARE_VERSION

RUN xcaddy build \
    --with github.com/caddy-dns/cloudflare@${CADDY_CLOUDFLARE_VERSION}

FROM caddy:${CADDY_VERSION}-alpine

ARG CADDY_VERSION
ARG CADDY_CLOUDFLARE_VERSION

LABEL caddy.version=${CADDY_VERSION} \
    caddy-cloudflare.version=${CADDY_CLOUDFLARE_VERSION} \
    org.opencontainers.image.description="Caddy ${CADDY_VERSION} with caddy-dns/cloudflare (${CADDY_CLOUDFLARE_VERSION})"

COPY --from=builder /usr/bin/caddy /usr/bin/caddy
