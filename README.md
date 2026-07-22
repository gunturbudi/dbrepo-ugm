# DBRepo UGM

[DBRepo](https://www.ifs.tuwien.ac.at/infrastructures/dbrepo/) (Database Repository), branded and configured for
**Universitas Gadjah Mada**, based on TU Wien's open-source [DBRepo v1.13.4](https://gitlab.phaidra.org/fair-data-austria-db-repository/fda-services).

This repo packages the *official* Docker Compose distribution (pre-built images, no local Java builds) plus:

- UGM branding: crest/wordmark logo, favicon, and UGM blue/gold theme colors baked into a forked `dbrepo-ui`
  (see [`dbrepo-ui/`](./dbrepo-ui), a fork of upstream's Nuxt UI).
- A fully `.env`-driven identity (`REPOSITORY_NAME`, `PID_DEFAULT_PUBLISHER`, `BASE_URL`, `ADMIN_EMAIL`) so this
  same repo redeploys unmodified for any institution or environment.
- All service ports bound to `127.0.0.1` by default (the upstream defaults publish MariaDB, OpenSearch, RabbitMQ
  etc. directly to the internet -- not safe on a shared host). Put a reverse proxy in front of `DBREPO_HTTP_PORT`.
- JVM heap caps on every Java/OpenSearch service, tuned for small (4 vCPU / 16GB) VPS deployments. Raise them in
  `.env` if you have more headroom.
- A fixed `config/dbrepo.conf` path (the upstream `dist.tar.gz` references a `./dbrepo-gateway-service/` path
  that doesn't exist in the same archive).

## Quick start (local testing)

Requirements: Docker, min. ~6 vCPU / ~10GB free RAM for a reasonably responsive local instance (see
[INSTALL-dbrepo-ugm.md](./INSTALL-dbrepo-ugm.md) for the resource-tuning story on smaller hosts).

```bash
cp .env.example .env
# edit .env: at minimum set BASE_URL, and rotate every *_PASSWORD/*_SECRET before any public use
docker compose build ui          # builds the UGM-branded UI (only local build needed)
docker compose pull               # pulls all other pre-built images
docker compose up -d
```

Visit `http://localhost:8040` (or whatever `DBREPO_HTTP_PORT` you set).

## Redeploying for another institution

1. Fork this repo.
2. Replace the brand assets in `dbrepo-ui/public/` (`logo.png`, `favicon.ico`, `favicon.png`, `apple-touch-icon.png`).
3. Edit the color constants (`ugmBlue`, `ugmBlueDark`, `ugmGold`) in `dbrepo-ui/plugins/vuetify.ts`.
4. Set `REPOSITORY_NAME`, `PID_DEFAULT_PUBLISHER`, `BASE_URL`, `ADMIN_EMAIL` in `.env`.
5. `docker compose build ui && docker compose up -d --force-recreate`.

## What's NOT customized (yet)

- The realm import (`config/dbrepo-realm.json`, `config/master-realm.json`) and RabbitMQ definitions
  (`config/definitions.json`) still ship with upstream's default demo credentials baked in as *hashes* (e.g. the
  RabbitMQ admin password hash corresponds to the plaintext `admin`). Rotating these requires regenerating the
  hashes with the target passwords -- see "Rotating secrets" in INSTALL-dbrepo-ugm.md.
- DOI minting (DataCite) is not configured -- DBRepo mints PIDs as plain URIs by default; ask UGM's library/PDDI
  contact for a DataCite prefix if real DOIs are required later.

## Repository layout

| Path | Purpose |
|---|---|
| `docker-compose.yml` | Full DBRepo stack, pre-built images except `dbrepo-ui` |
| `dbrepo-ui/` | Forked UI source (UGM branding), built locally |
| `config/` | Nginx gateway config, Keycloak realm imports, RabbitMQ/Valkey/OpenSearch/Grafana config, DB seed SQL |
| `.env.example` | All environment variables, documented |
| `INSTALL-dbrepo-ugm.md` | Deployment log: what was deployed, where, gotchas found along the way |
