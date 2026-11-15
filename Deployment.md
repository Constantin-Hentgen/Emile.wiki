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

## Postgres

Set `EMILE_DATABASE_URL=postgresql+psycopg://user:pass@host:5432/emile`. The driver ships with the image, and CI
runs the test suite against Postgres 17. `[Changed in v0.3.0]`
