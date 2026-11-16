# Deployment

## docker compose `[Since v0.1.0]`

```sh
git clone https://github.com/Constantin-Hentgen/Emile.git && cd emile
cp .env.example .env   # optional
docker compose up -d
curl http://localhost:18010/health   # {"status":"ok","version":"…"}
```

The SQLite database lives in the named volume `emile-data` (mounted at `/data`). The container runs as a
non-root user, and Docker's healthcheck calls `/health` every minute.

## First account `[Since v0.3.0]`

```sh
docker compose exec emile emile setup me --household Home
```

This prints an API key: copy it, because it is not shown again. See [[Households and API keys]].

## Prebuilt image `[Since v0.3.0]`

Each release is published as `ghcr.io/constantin-hentgen/emile:<version>`, `:<major>.<minor>` and `:latest`. To use
it instead of building from source, replace `build: .` with `image: ghcr.io/constantin-hentgen/emile:0.3` in the
compose file.

## Portainer

Create a stack from the Git repository (branch `main`, compose path `docker-compose.yml`) and set the
`EMILE_*` variables in the stack UI. Unset variables fall back to their defaults.

## HTTPS with Traefik `[Since v0.5.0]`

Emile speaks plain HTTP and keeps no certificates: put it behind a reverse proxy. Behind Traefik, join the proxy's
network and add labels. Replace `traefik`, `websecure`, `letsencrypt` and the host with the names your Traefik uses.

```yaml
services:
  emile:
    image: ghcr.io/constantin-hentgen/emile:0.5
    restart: unless-stopped
    volumes:
      - emile-data:/data
    networks: [traefik]
    labels:
      traefik.enable: "true"
      traefik.docker.network: traefik
      traefik.http.routers.emile.rule: Host(`emile.example.org`)
      traefik.http.routers.emile.entrypoints: websecure
      traefik.http.routers.emile.tls.certresolver: letsencrypt
      traefik.http.services.emile.loadbalancer.server.port: "8000"

networks:
  traefik:
    external: true

volumes:
  emile-data:
```

- No `ports:` entry is needed: Traefik reaches the container on port 8000 through the shared network.
- A client in the **same stack** (Bob) keeps using `http://emile:8000` and does not go through Traefik.
- The **shop page** and any client outside your network use `https://emile.example.org`. `/health` can serve as
  Traefik's health check.
- Emile has no rate limiting of its own: if it is reachable from the internet, restrict `/v1/admin` (and ideally
  everything but `/shop` and `/v1/shop`) with a Traefik middleware, for example an IP allow-list, or keep the API
  on the private network and expose only the shop page.

## Backup

All data is in the database: the `emile-data` volume for SQLite (copy `emile.db` while Emile is stopped, or use
`sqlite3 emile.db ".backup backup.db"`), or a normal `pg_dump` for Postgres. Keep `EMILE_SECRET_KEY` with the
backup: without it the stored CalDAV password cannot be read.

## Postgres

Set `EMILE_DATABASE_URL=postgresql+psycopg://user:pass@host:5432/emile`. The driver ships with the image, and CI
runs the test suite against Postgres 17. `[Changed in v0.3.0]`
