# infrastructure

Two mutually exclusive Docker Compose stacks for self-hosted infrastructure.
Both run the same data services (Portainer, DBgate, PostgreSQL, MongoDB, Redis,
RustFS); only the server stack includes Traefik.

| Stack  | Compose file         | Project          | Access                                |
|--------|----------------------|------------------|---------------------------------------|
| Server | `compose.yaml`       | `infrastructure` | Traefik + HTTPS at `<name>.${DOMAIN}` |
| Local  | `compose.local.yaml` | `infrastructure` | localhost ports, no TLS/Traefik       |

Run only one stack at a time — they share the project name, container names,
network and host ports. Every image is pinned to an exact version; update the
pins deliberately.

## Layout

```
.
├── compose.yaml         # server stack (Traefik + infra)
├── compose.local.yaml   # local stack (host ports + infra)
└── .env.example         # template for .env
```

## Quickstart

Docker Compose reads `.env` automatically for `${VAR}` interpolation.

```bash
cp .env.example .env && chmod 600 .env   # fill in your values

# Local
docker compose -f compose.local.yaml up -d
docker compose -f compose.local.yaml ps

# Server — create the DNS records below first
docker compose up -d
```

Containers receive variables through the explicit `environment:` blocks in both
compose files — Compose passes nothing to a container unless it is listed there.

## Services

| Service    | Image                           | Server                              | Local                 | Volume           |
|------------|---------------------------------|-------------------------------------|-----------------------|------------------|
| Traefik    | `traefik:v3.7.17`               | `traefik.${DOMAIN}` (basic auth)    | —                     | `traefik_certs`  |
| Portainer  | `portainer/portainer-ce:2.45.3` | `portainer.${DOMAIN}`               | `localhost:9443`      | `portainer_data` |
| DBgate     | `dbgate/dbgate:7.3.4`           | `dbgate.${DOMAIN}`                  | `localhost:5433`      | `dbgate_config`  |
| PostgreSQL | `postgres:18.6`                 | internal (`postgres:5432`)          | `localhost:5432`      | `postgres_data`  |
| MongoDB    | `mongo:9.0.4`                   | internal (`mongodb:27017`)          | `localhost:27017`     | `mongodb_data`   |
| Redis      | `redis:8.8.4`                   | internal (`redis:6379`)             | `localhost:6379`      | `redis_data`     |
| RustFS     | `rustfs/rustfs:1.0.4`           | `s3.${DOMAIN}`, `storage.${DOMAIN}` | `localhost:9000/9001` | `rustfs_data`    |

On the server, Traefik is the only service with host `ports:` (80 and 443).
Everything else is reached through it by Docker labels. All services share the
`infrastructure` bridge network, so DBgate reaches the databases by container
name.

## Server deployment

1. **Environment** — set `DOMAIN`, `ACME_EMAIL`, the database credentials, and
   `TRAEFIK_DASHBOARD_USERS` in `.env`. Generate the dashboard hash with
   `docker run --rm httpd:alpine htpasswd -nbB admin 'yourpassword'` and escape
   each `$` as `$$` in `.env` so Docker Compose does not treat it as variable
   interpolation. Verify with `docker compose config | grep basicauth`.
2. **DNS** — create A records for all hostnames, pointing at the server IP:

   ```
   traefik.${DOMAIN}   portainer.${DOMAIN}   dbgate.${DOMAIN}
   storage.${DOMAIN}   s3.${DOMAIN}
   ```

3. **Host** — install Docker and open ports 22, 80, and 443 in the firewall.
4. **Deploy** — `docker compose up -d`. Traefik obtains Let's Encrypt
   certificates once DNS and ports 80/443 are reachable. To manage the stack
   from Portainer, add a Git-backed stack pointing at this repo
   (**Stacks → Add stack**).

# Integrating an app

An app is a separate Compose project on the same host. Do not edit this repo;
join its network and publish through Traefik.

## Network

```yaml
# in the app's compose.yaml
networks:
  infrastructure:
    external: true        # reuse the running network, do not redefine it
```

Attach every app service with `networks: [infrastructure]`. The databases are
reachable only on this network, by container name — Traefik also only routes
backends it finds there.

## Data access (plaintext, internal)

| Service    | Host and port   | Notes                         |
|------------|-----------------|-------------------------------|
| PostgreSQL | `postgres:5432` | `sslmode=disable`             |
| MongoDB    | `mongodb:27017` | no `tls=true`                 |
| Redis      | `redis:6379`    | password required             |
| RustFS     | `rustfs:9000`   | S3 API, path-style addressing |

```bash
postgres://USER:PASSWORD@postgres:5432/DBNAME?sslmode=disable
mongodb://USER:PASSWORD@mongodb:27017/DBNAME?authSource=admin
redis://:PASSWORD@redis:6379/0
```

Put the app's own credentials in its `.env` via `${VAR}`. Prefer a dedicated,
least-privilege database user. There is no cross-project `depends_on`, so retry
database connections on boot.

## Publish through Traefik

The app must not bind host ports. Required labels: `traefik.enable=true`, a
`Host(...)` router on `websecure` with `tls.certresolver=le`, and
`loadbalancer.server.port` set to the app's internal port.

```yaml
# myapp/compose.yaml
name: myapp

services:
  api:
    image: your/api:1.0.0
    restart: unless-stopped
    environment:
      DATABASE_URL: "postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@postgres:5432/${APP_DB}?sslmode=disable"
      REDIS_URL: "redis://:${REDIS_PASSWORD}@redis:6379/0"
    networks: [infrastructure]
    labels:
      traefik.enable: "true"
      traefik.http.routers.api.rule: "Host(`api.${DOMAIN}`)"
      traefik.http.routers.api.entrypoints: websecure
      traefik.http.routers.api.tls.certresolver: le
      traefik.http.services.api.loadbalancer.server.port: "8080"

networks:
  infrastructure:
    external: true
```

Add an A record for `api.<DOMAIN>`, then deploy with `docker compose up -d`.
Router ids must be unique; existing routers are `dashboard`, `portainer`,
`dbgate`, `rustfs-console` and `rustfs-s3`.

- **Path routing (optional):** add a `PathPrefix(...)` rule and a
  `stripprefix` middleware.
- **Raw TCP (only if not HTTP):** add a new Traefik entrypoint in
  `compose.yaml` plus a firewall rule.

## Checklist

- [ ] App is on the external `infrastructure` network.
- [ ] Database URLs use container names, plaintext, with no `ports:`.
- [ ] Secrets are set in the app's `.env` (mode `600`), not committed to git.
- [ ] Traefik labels and the app's DNS record are in place.
- [ ] The app retries its database connection on boot.

# Maintenance

All state is in named volumes. Back up with a volume tarball or logical dumps
(`pg_dumpall`, `mongodump`) before changing pinned image versions. Both stacks
use the project name `infrastructure`, so volumes use the `infrastructure_*`
prefix everywhere.
