# DBRepo UGM — Deployment Log

Tracks what was deployed, where, and the non-obvious gotchas found along the way. Mirrors the sibling
`INSTALL-rdm.komunitech.id.md` document for the InvenioRDM deployment -- same VPS, same institution, same
"portable, git-versioned, branded template" approach.

## Target environment

- VPS: `root@145.79.15.69` (same shared VPS as `rdm.komunitech.id`), 4 vCPU / 15GB RAM total, ~9.5GB actually
  free at time of deployment. Already running InvenioRDM (`rdm-*` containers), plus two unrelated apps
  (`t4b-*`, `pantau-*`).
- DBRepo's own docs state a **minimum of 8 vCPU / 20GB RAM** for the Docker Compose install. This VPS has
  roughly half that. Deploying anyway was an explicit, informed choice (see "Resource trimming" below) --
  expect degraded performance under load, not a guarantee of production-grade responsiveness.
- Public URL: `https://dbrepo.komunitech.id` (preview), via the same host-nginx + Let's Encrypt reverse-proxy
  pattern used for `rdm.komunitech.id` -- containers bind only to `127.0.0.1:8040`.

## Source

Upstream is TU Wien's GitLab (not GitHub): `https://gitlab.phaidra.org/fair-data-austria-db-repository/fda-services`,
branch `release-1.13`, app version `1.13.4` (the branch name doesn't match the patch version -- branches are
`release-1.13`, patch releases are tagged `1.13.4` within it).

Two ways to get a deployable config from that repo:
1. Repo root `docker-compose.yml` -- builds every backend service **from source** locally (`build: context: ./dbrepo-metadata-service` etc.). This is what the docs' "Build from Sourcecode" install path uses. Far too heavy for our VPS (8 Java/Maven builds).
2. `.docker/docker-compose.yml` inside the same repo, or equivalently the `dist.tar.gz` produced from it -- references **pre-built images** from `registry.datalab.tuwien.ac.at/dbrepo/*:1.13.4` for every custom service, and public upstream images (Bitnami, official) for infra. This is what the documented `install.sh` quick-install downloads and is what we used.

`install.sh` (`.scripts/install.sh` in the repo) itself just does:
```bash
curl -ksSL -o ./dist.tar.gz "https://www.ifs.tuwien.ac.at/infrastructures/dbrepo/${APP_VERSION}/dist.tar.gz"
tar xzfv ./dist.tar.gz
docker compose pull
```
We downloaded `dist.tar.gz` directly (`https://www.ifs.tuwien.ac.at/infrastructures/dbrepo/1.13.4/dist.tar.gz`) instead of running the installer script blindly, to review contents before running anything -- standard practice, and it surfaced two real bugs (below).

### Gotcha: `install.sh`'s hardcoded `curl -sSL .../install.sh | bash` one-liner in the PDF docs 404s

The PDF documentation's one-liner (`curl -sSL https://gitlab.phaidra.org/.../release-1.13/install.sh | bash`)
points at a path that doesn't exist in that branch (`install.sh` lives at `.scripts/install.sh`, not repo
root). The *actual* install script downloads `dist.tar.gz` from a completely different host
(`www.ifs.tuwien.ac.at`), which does work. Lesson: verify a piped-curl one-liner resolves before trusting docs
copy, especially version-pinned URLs in PDFs that can drift from the live repo.

### Gotcha: `dist.tar.gz`'s `docker-compose.yml` references a config path that doesn't exist in the same archive

```yaml
dbrepo-gateway-service:
  volumes:
    - ./dbrepo-gateway-service/dbrepo.conf:/etc/nginx/conf.d/dbrepo.conf:ro
```
The archive only ships `./config/dbrepo.conf` -- there is no `./dbrepo-gateway-service/` directory in
`dist.tar.gz` (that path exists in the full source repo, not the trimmed distribution). Fixed in this repo's
`docker-compose.yml` to point at `./config/dbrepo.conf`. Would have failed at `docker compose up` with a mount
error otherwise -- same class of bug as the `static_data` volume issue documented in the Invenio deployment,
different root cause (docs/dist drift vs. Docker volume caching): always sanity check that every bind-mount
source path in a vendored compose file actually exists in what you downloaded, don't assume it does because it
worked upstream.

### Gotcha: `dist.tar.gz`'s UI service reads the wrong env var for the OIDC client secret

```yaml
NUXT_OIDC_PROVIDERS_KEYCLOAK_CLIENT_SECRET: "${AUTH_SERVICE_CLIENT:-MUwRc7yfXSJwX8AdRMWaQC3Nep1VjwgG}"
```
Reads `AUTH_SERVICE_CLIENT` (the client *ID*) instead of `AUTH_SERVICE_CLIENT_SECRET`. Harmless with the
default demo values (both fall back to their respective defaults when unset), but would silently break OIDC
login the moment someone rotates `AUTH_SERVICE_CLIENT_SECRET` without also touching `AUTH_SERVICE_CLIENT`.
Fixed here.

## Resource trimming for the 4 vCPU / 15GB VPS

The full stack is ~24 containers: 2x MariaDB Galera (single-node, not clustered, despite the image name), 2x
PostgreSQL, Keycloak+OpenLDAP, RabbitMQ, Valkey, OpenSearch, SeaweedFS (S3), Grafana+Prometheus+2x
mysqld-exporter (monitoring), 5 Spring Boot microservices, a Nuxt UI, and an nginx gateway.

What we removed (safe -- confirmed via `depends_on` search that nothing else references them):
- `dbrepo-metric-db` (Prometheus) and both `dbrepo-*-db-metrics` (mysqld-exporter) containers. Pure
  monitoring, no other service depends on them. Grafana's `provisioning/datasources/prometheus.yaml` still
  references a `metric-db` host that no longer exists -- Grafana starts fine regardless (unreachable
  datasources don't block startup), but any dashboard panel backed by Prometheus will show no data. Documented
  as a known limitation rather than patched, since dashboard-service/dashboard-ui/dashboard-db were **not**
  removed (see below) and Prometheus-less operation is an acceptable tradeoff for a preview instance.

What we kept despite being "monitoring-adjacent" (Grafana `dashboard-ui`, its Postgres `dashboard-db`, and
`dashboard-service`): these are a hard dependency of `dbrepo-metadata-service` and `dbrepo-gateway-service`
(`depends_on: dashboard-service: condition: service_healthy`), and they back the "Database Dashboard" feature
described in the user docs (§2.4.3) -- a core UX feature, not just ops tooling. Removing them cleanly would
require also editing those `depends_on` blocks and losing dashboard functionality; not worth it for the modest
resource savings (~500-700MB).

JVM heap caps added (via `JAVA_TOOL_OPTIONS` / `OPENSEARCH_JAVA_OPTS`, all overridable in `.env`):
search-db 512MB, auth-service (Keycloak) 512MB, metadata-service/data-service 384MB each, search-service/
consumer-service/dashboard-service 256MB each. These are conservative caps for a small VPS, not tuned for
throughput -- raise them in `.env` if the instance gets moved to bigger hardware.

## Security fix: all ports were bound to `0.0.0.0` by default

Upstream's `docker-compose.yml` publishes MariaDB (3306/3307), Keycloak (8080), Valkey (6379), RabbitMQ
(5672/1883), OpenSearch (9200), and the S3 gateway (9000/8888) directly on all interfaces -- meaning on a
public VPS, anyone on the internet could reach the raw databases, cache, and message broker, not just the
nginx gateway on port 80. Fixed by binding every port to `${DOCKER_SERVICES_IP_BIND:-127.0.0.1}` in this repo's
`docker-compose.yml`, with only the gateway's port (`DBREPO_HTTP_PORT`, default 8040) intended to sit behind a
host reverse proxy -- same pattern as the InvenioRDM deployment's `docker-services.yml`.

## UGM branding

Unlike InvenioRDM (server-rendered Jinja2 templates you can override by file path, plus a LESS theme build),
DBRepo's UI is a Nuxt/Vue SPA (`dbrepo-ui/`) shipped as a single pre-built image. Two branding surfaces exist:

- **Env-configurable** (`nuxt.config.ts` → `runtimeConfig.public`, overridable via `NUXT_PUBLIC_*` env vars at
  container start, no rebuild needed): `title`, `logo` path, `pid.default.publisher`. Wired to `REPOSITORY_NAME`
  / `PID_DEFAULT_PUBLISHER` in `.env` here.
- **Compiled in** (`plugins/vuetify.ts` Vuetify theme colors, `public/logo.png` etc.): **not** env-configurable
  upstream -- these are literal values/files bundled at `bun run build` time. Forked `dbrepo-ui/` in this repo,
  patched `primary`/`secondary` theme colors to UGM blue (`#004D71`)/gold (`#FFD429`), and swapped
  `public/logo.png`, `favicon.ico`, `favicon.png`, `apple-touch-icon.png` for UGM assets (reused the same
  crest/badge PNGs already prepared for the InvenioRDM deployment -- the official UGM wordmark SVGs are broken
  full print-page layouts, same issue hit there). This is the one service in the stack that must be built
  locally (`docker compose build ui`) rather than pulled -- everything else uses upstream's pre-built images.

## Rotating secrets before real production use

Upstream ships a `config/gen-secrets.sh` that regenerates random secrets into `.env` and rewrites
`config/s3_config.json` / `config/definitions.json` (RabbitMQ) to match. **Do not run it as-is**: it has a bug
where `SECRET_PATH` is set to a directory (`./config`) and then used as `cat <<EOF > $SECRET_PATH` (redirecting
into a directory, which fails) for the Valkey ACL file, and it shells out to `rabbitmqadmin` / `sudo chown`
which aren't guaranteed present. Before rotating secrets on the real UGM deployment, fix that script's Valkey
output path and drop the `sudo chown` (the files are bind-mounted from the host, ownership should already be
correct) -- not yet done here since this is still a preview deployment on demo credentials.

## Status

<!-- Updated as deployment progresses -->
