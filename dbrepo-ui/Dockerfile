###### FIRST STAGE ######
FROM --platform=$BUILDPLATFORM oven/bun:1.2.21-alpine AS build

WORKDIR /app

COPY ./bun.lockb ./bun.lockb
COPY ./package.json ./package.json

RUN bun install

ENV NODE_ENV="production"

COPY ./assets ./assets
COPY ./components ./components
COPY ./composables ./composables
COPY ./dto ./dto
COPY ./layouts ./layouts
COPY ./locales ./locales
COPY ./modules ./modules
COPY ./pages ./pages
COPY ./plugins ./plugins
COPY ./public ./public
COPY ./server ./server
COPY ./stores ./stores
COPY ./utils ./utils
COPY ./nuxt.config.ts ./nuxt.config.ts

# The keycloak OIDC provider config in nuxt.config.ts is resolved and
# inlined into the server bundle at build time (NOT overridable via
# container-runtime env vars, despite nuxt-oidc-auth's docs suggesting
# otherwise -- see the comment in nuxt.config.ts). These must be correct
# here, at `bun run build` time.
ARG NUXT_OIDC_PROVIDERS_KEYCLOAK_BASE_URL
ARG NUXT_OIDC_PROVIDERS_KEYCLOAK_CLIENT_ID
ARG NUXT_OIDC_PROVIDERS_KEYCLOAK_CLIENT_SECRET
ARG NUXT_OIDC_PROVIDERS_KEYCLOAK_REDIRECT_URI
ARG NUXT_OIDC_PROVIDERS_KEYCLOAK_LOGOUT_REDIRECT_URI
ENV NUXT_OIDC_PROVIDERS_KEYCLOAK_BASE_URL=${NUXT_OIDC_PROVIDERS_KEYCLOAK_BASE_URL}
ENV NUXT_OIDC_PROVIDERS_KEYCLOAK_CLIENT_ID=${NUXT_OIDC_PROVIDERS_KEYCLOAK_CLIENT_ID}
ENV NUXT_OIDC_PROVIDERS_KEYCLOAK_CLIENT_SECRET=${NUXT_OIDC_PROVIDERS_KEYCLOAK_CLIENT_SECRET}
ENV NUXT_OIDC_PROVIDERS_KEYCLOAK_REDIRECT_URI=${NUXT_OIDC_PROVIDERS_KEYCLOAK_REDIRECT_URI}
ENV NUXT_OIDC_PROVIDERS_KEYCLOAK_LOGOUT_REDIRECT_URI=${NUXT_OIDC_PROVIDERS_KEYCLOAK_LOGOUT_REDIRECT_URI}

RUN bun run build

###### SECOND STAGE ######
FROM --platform=$BUILDPLATFORM node:24-alpine AS runtime

ARG APP_VERSION="latest"
ARG COMMIT=""

RUN apk add --no-cache curl bash

USER 1000

WORKDIR /app

COPY --from=build --chown=1000 /app/.output /app/.output

RUN chmod -R 755 /app/.output

ENV NUXT_PUBLIC_VERSION="${APP_VERSION:-}"
ENV NUXT_PUBLIC_COMMIT="${COMMIT:-}"

EXPOSE 3000

ENTRYPOINT [ "node", ".output/server/index.mjs" ]
