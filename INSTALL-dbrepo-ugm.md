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

## Deployment gotcha: default ports collide with an existing InvenioRDM deployment on the same VPS

DBRepo's conventional default ports (`3306` MariaDB, `6379` Redis/Valkey, `5672` RabbitMQ AMQP, `9200`
OpenSearch) are industry-standard defaults that InvenioRDM's own stack *also* uses by default, and both are
deployed on the same shared VPS. `docker compose up -d` did not fail loudly for this -- the conflicting
containers silently sat in `Created` state forever (never transitioning to `Up`) while everything else started
normally, since they have no `depends_on` relationships to make their absence obviously break the chain until a
downstream service (here, `data-service`, which depends on `cache-db`) tried to resolve their hostname and
threw a DNS failure. Diagnosed via `docker inspect <container> --format '{{.State.Error}}'`, which surfaces the
real "address already in use" error that `docker compose ps` hides.

Additionally, port `3306` was occupied by a **host-native** `mariadbd` (a pre-existing system service on this
VPS unrelated to either DBRepo or InvenioRDM, running since before this deployment) -- not another container.
`ss -tlnp` distinguishes this (`mariadbd` vs `docker-proxy` as the listening process), which is the giveaway
that a port conflict is a host process rather than another compose stack.

Fixed by remapping the four colliding host ports in `.env` (via the `*_PORT` variables already wired up in
`docker-compose.yml`) to unused ports: `METADATA_DB_PORT=13306`, `CACHE_DB_PORT=16379`,
`BROKER_AMQP_PORT=15680`, `SEARCH_DB_PORT=19200`. Lesson for future redeployments on a shared host: before
`docker compose up -d`, run `ss -tlnp | grep 127.0.0.1` and cross-check against every `*_PORT` default in
`.env.example` -- don't assume "default port" means "free port" once more than one stack lives on a box.

## Deployment gotcha: `data-service`'s embedded Spark needs more heap than our default cap

`dbrepo-data-service` embeds a local Apache Spark context (`COMPUTE_SERVICE_ENDPOINT=local[*]`) for subset
computation. Our conservative `-Xmx384m` heap cap (sized for the other, Spark-free Spring services) made Spark
refuse to start: `SparkIllegalArgumentException: [INVALID_DRIVER_MEMORY] System memory 402653184 must be at
least 471859200` -- Spark enforces its own minimum driver memory floor independent of what the actual
workload needs. Fixed by raising `DATA_SERVICE_JAVA_OPTS` to `-Xmx1024m` specifically (the one Java service in
the stack that shouldn't get the same small cap as the others).

## Two bugs that made login fail after the "deployed and healthy" milestone

`docker compose ps` all-healthy and `GET /` returning 200 said nothing about whether *login* actually worked --
found by driving the real browser flow with Playwright (`scripts/` in scratchpad, not committed). Clicking
Login initially sent the browser to `http://localhost:8080/realms/...` (unreachable from outside the VPS) and,
after fixing that, completing a registration/login landed on a Nuxt 403 error page. Two independent, unrelated
bugs, found one after the other:

**Bug 1 -- OIDC provider config is baked into the server bundle at build time, not read from `environment:` at
runtime.** Despite `nuxt-oidc-auth`'s own docs stating `NUXT_OIDC_PROVIDERS_<name>_*` env vars override provider
config at runtime (true for other modules' `runtimeConfig.public.*` values, e.g. `NUXT_PUBLIC_TITLE` worked
fine), the `keycloak` provider's `baseUrl`/`clientId`/`clientSecret`/`redirectUri`/`logoutRedirectUri` in this
module version get resolved once when `nuxt.config.ts` is evaluated during `bun run build`, then permanently
inlined into `.output/server/chunks/runtime.mjs` -- confirmed by grepping the literal `localhost:8080` string
out of the built file inside the running container, and by testing that `docker exec dbrepo-ui env` showed the
*correct* value while the browser still redirected to the *wrong* one. Fixed by making `nuxt.config.ts` read
`process.env.NUXT_OIDC_PROVIDERS_KEYCLOAK_*` (falling back to the old hardcoded defaults) and passing those as
Docker build ARGs from `docker-compose.yml`'s `build.args`, sourced from the same `.env` values already used
for the (now redundant but harmless) runtime `environment:` block. **Any time `BASE_URL` or
`AUTH_SERVICE_CLIENT*` changes, `dbrepo-ui` must be rebuilt (`docker compose build dbrepo-ui`), not just
restarted** -- same class of "config baked into the image" gotcha as InvenioRDM's `invenio.cfg`.

**Bug 2 -- the host nginx vhost's "deny dotfiles" security rule also blocked `/.well-known/` paths.** After
fixing Bug 1, the OIDC callback (`/auth/keycloak/callback`) started returning a genuine HTTP 403 from nginx.
`docker logs dbrepo-ui` showed the real cause: the app's own server-side fetch of
`https://dbrepo.komunitech.id/realms/dbrepo/.well-known/openid-configuration` (OIDC discovery) was getting
403'd. Traced by testing the same URL at each hop -- direct to Keycloak (200), through the Docker gateway on
`127.0.0.1:8040` (200), through the public domain (403) -- which isolated the fault to the **host** nginx vhost,
not the containerized one. The vhost's boilerplate `location ~ /\. { deny all; }` rule (copied from the
`rdm.komunitech.id` vhost, a common "block dotfiles like `.git`/`.env`" pattern) matches *any* path containing
a literal `.` after a slash -- including the perfectly legitimate `/.well-known/...` prefix used by OIDC
discovery, ACME, WebFinger, etc. Fixed by changing the regex to `~ /\.(?!well-known)` (negative lookahead) on
the `dbrepo` vhost. **Worth checking the `rdm` vhost for the same latent bug** if InvenioRDM ever needs a
`/.well-known/` path (e.g. for its own OAI-PMH or a future DataCite integration) -- not fixed there since
nothing currently depends on it.

Verified past both fixes with a full Playwright round-trip: register a new account through Keycloak's
self-registration form, redirect back through `/auth/keycloak/callback`, land on the homepage with `DASHBOARD`/
`SETTINGS` nav items and a `Logout` option visible -- i.e. an actual authenticated session, not just a
non-erroring page load.

## Bug 3: authenticated API calls (create database, etc.) rejected with 401 -- `OAUTH_ISSUER_URI` missing

Login worked (Bug 1 + 2 fixed) but the Python client's `create_database()` still failed with 401. Misleadingly,
a plain `curl -u user:pass .../api/v1/database` (GET, listing) returned `200 []` for *both* correct and garbage
credentials -- that endpoint doesn't require auth at all for public listings, which sent the diagnosis in the
wrong direction at first. The real signal was in `docker logs dbrepo-metadata-service`:
`org.springframework.security.oauth2.jwt.JwtValidationException: ... The iss claim is not valid`.

`metadata-service` and `data-service` are Spring Security OAuth2 resource servers that validate a JWT's `iss`
claim against `OAUTH_ISSUER_URI` (found by grepping their `application.yml` in the upstream source --
`issuer-uri: "${OAUTH_ISSUER_URI:http://localhost:8080/realms/dbrepo}"`). **Neither the repo-root
`docker-compose.yml` nor the `.docker/`/`dist.tar.gz` version ever sets this variable** -- it silently falls
back to the Java default (`http://localhost:8080/realms/dbrepo`), which only happens to match reality for the
literal "everything on localhost" quick-test scenario. The **Helm chart** does wire it up
(`helm/dbrepo/templates/*-secret.yaml`, from `authservice.issuerUri`), confirming upstream knows it's needed
for real deployments -- the Compose distribution was just never updated to match. Fixed by adding
`OAUTH_ISSUER_URI: "${BASE_URL:-http://localhost}/realms/dbrepo"` to both services in `docker-compose.yml`.

Verified end-to-end with real data: registered a second demo account (`guntur-demo`), created a database via
the Python client (`pip install dbrepo==1.13.4`, later bumped to `1.13.8` after a pydantic schema mismatch in
the older client against this server's response shape), imported a 3,716-row CSV (a CoNLL-format NER dataset
converted from https://github.com/gunturbudi/ner-privacy-engineering) as a real queryable table, and confirmed
via the UI that the table, row count, and public visibility are all correct.

## Status

Deployed and verified on `145.79.15.69` on the date of this commit:

- All ~20 containers healthy (`docker compose ps -a`); the three `*-init` one-shot containers exit 0 as
  expected.
- Gateway responds on `127.0.0.1:8040`; `GET /` returns the UGM-branded UI (`<title>UGM Database Repository</title>`),
  `GET /health` returns `200`.
- Host nginx vhost (`/etc/nginx/sites-available/dbrepo`) created and enabled, proxying
  `dbrepo.komunitech.id` → `127.0.0.1:8040`. Initially verified HTTP-only via
  `curl -H "Host: dbrepo.komunitech.id" http://145.79.15.69/` before DNS existed.
- **DNS + TLS**: DNS now resolves (`dbrepo.komunitech.id` → `145.79.15.69`). Issued a Let's Encrypt cert via
  `certbot certonly --webroot -w /var/www/certbot -d dbrepo.komunitech.id --key-type ecdsa` (same webroot
  method as the existing `rdm.komunitech.id` cert -- checked `/etc/letsencrypt/renewal/rdm.komunitech.id.conf`
  first to match the method rather than guessing `--nginx` vs `--webroot`). Vhost updated to the standard
  HTTP→HTTPS redirect + TLS server block pattern (mirrors `/etc/nginx/sites-available/rdm`). Verified:
  `https://dbrepo.komunitech.id/` returns `200` with the UGM-branded title, HTTP redirects to HTTPS. Cert
  expires 2026-10-20, auto-renewal already scheduled by certbot (same mechanism as the `rdm` cert).

### Pending (not yet done)

- **Secret rotation**: still running on upstream's baked-in demo credentials (`admin`/`admin`,
  `dbrepo`/`dbrepo`, etc. -- see `.env.example`). Fine for a preview, not for handoff to UGM. See "Rotating
  secrets before real production use" above.
- **First admin account**: not yet created. DBRepo's account creation happens through its own Auth Service UI
  (Keycloak) once the site is reachable at its public URL, per the User Guide's Account Management section.
- **DOI/DataCite**: not configured (same open item as the InvenioRDM deployment -- pending a real DataCite
  prefix from UGM's library/PDDI contact).
