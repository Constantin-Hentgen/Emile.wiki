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

## Portainer

Create a stack from the Git repository (branch `main`, compose path `docker-compose.yml`) and set the
`EMILE_*` variables in the stack UI. Unset variables fall back to their defaults.

## Postgres

Set `EMILE_DATABASE_URL=postgresql+psycopg://user:pass@host:5432/emile`. The driver ships with the image
from milestone 3.
