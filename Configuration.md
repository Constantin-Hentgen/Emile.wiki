# Configuration

All settings are environment variables prefixed `EMILE_`. The prefix lets Emile share a Portainer stack
(one variable namespace) with other services without clashing on names like `LOG_LEVEL` or `DATABASE_URL`.
[`.env.example`](https://github.com/Constantin-Hentgen/Emile/blob/main/.env.example) is the reference; CI fails
if a setting is missing from it.

| Variable | Default | Meaning |
|---|---|---|
| `EMILE_DATABASE_URL` | `sqlite:///./data/emile.db` (image: `sqlite:////data/emile.db`) | Any SQLAlchemy URL; Postgres: `postgresql+psycopg://user:pass@host/db` `[Since v0.1.0]` |
| `EMILE_LOG_LEVEL` | `INFO` | `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL` `[Since v0.1.0]` |
| `EMILE_HOST` | `127.0.0.1` (image: `0.0.0.0`) | Bind address `[Since v0.1.0]` |
| `EMILE_PORT` | `8000` | Port inside the container/process `[Since v0.1.0]` |
| `EMILE_PUBLISHED_PORT` | `18010` | docker compose only: host port `[Since v0.1.0]` |
