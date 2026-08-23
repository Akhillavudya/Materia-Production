# Materia frontend image. Two stages:
#   1) "build"  — Node compiles the React app into static files (dist/).
#   2) final    — Caddy serves those files AND reverse-proxies /api to the backend,
#                 giving us one front door with automatic HTTPS in production.

# ── Stage 1: build the static site ───────────────────────────────────────────
FROM node:20-alpine AS build
WORKDIR /app

# Install deps first (cached unless package files change).
COPY package.json package-lock.json ./
RUN npm ci

# Vite inlines import.meta.env.VITE_* at BUILD time, so anything configurable
# has to arrive as a build arg — a runtime `environment:` entry is far too late.
# docker-compose passes these under `caddy.build.args`.
#
#   VITE_API_BASE_URL          empty → the app calls relative "/api", which Caddy
#                              proxies to the backend on the same origin.
#   VITE_DESKTOP_DOWNLOAD_ENABLED
#                              "false" hides every desktop-download entry point.
#                              Keep it false until the repo is public AND a `v*`
#                              tag has published a Release — before that the
#                              installer URLs 404 and the buttons are dead.
#   VITE_DESKTOP_REPO          owner/repo to build the release URLs from.
ARG VITE_API_BASE_URL=""
ARG VITE_DESKTOP_DOWNLOAD_ENABLED="false"
ARG VITE_DESKTOP_REPO=""
ENV VITE_API_BASE_URL=$VITE_API_BASE_URL \
    VITE_DESKTOP_DOWNLOAD_ENABLED=$VITE_DESKTOP_DOWNLOAD_ENABLED \
    VITE_DESKTOP_REPO=$VITE_DESKTOP_REPO

COPY . .
RUN npm run build

# ── Stage 2: serve with Caddy ────────────────────────────────────────────────
FROM caddy:2-alpine
# Static files Caddy will serve.
COPY --from=build /app/dist /srv
# Front-door config (static files + /api reverse proxy + optional HTTPS).
COPY Caddyfile /etc/caddy/Caddyfile

EXPOSE 80 443
