# Configuration

All settings are environment variables prefixed `EMILE_`. The prefix lets Emile share a Portainer stack
(one variable namespace) with other services without clashing on names like `LOG_LEVEL` or `DATABASE_URL`.
[`.env.example`](https://github.com/Constantin-Hentgen/Emile/blob/main/.env.example) is the reference; CI fails
if a setting is missing from it.

| Variable | Default | Meaning |
|---|---|---|
| `EMILE_DATABASE_URL` | `sqlite:///./data/emile.db` (image: `sqlite:////data/emile.db`) | Any SQLAlchemy URL. Postgres: `postgresql+psycopg://user:pass@host/db` `[Since v0.1.0]` |
| `EMILE_AUTO_MIGRATE` | `true` | Apply migrations at startup; otherwise run `emile db upgrade` `[Since v0.3.0]` |
| `EMILE_ADMIN_KEY` | unset (admin API off) | Enables `/v1/admin`; at least 24 characters `[Since v0.3.0]` |
| `EMILE_SECRET_KEY` | unset (calendar sync off) | Encrypts stored CalDAV passwords; at least 24 characters. Keep it `[Since v0.4.0]` |
| `EMILE_SYNC_INTERVAL` | `60` | Seconds between background calendar syncs; `0` = off `[Since v0.4.0]` |
| `EMILE_DEFAULT_TIMEZONE` | `Europe/Paris` | Time zone of new households `[Since v0.3.0]` |
| `EMILE_DEFAULT_LANGUAGE` | `fr` | `fr` or `en`, for new households `[Since v0.3.0]` |
| `EMILE_DEFAULT_CURRENCY` | `€` | Currency symbol of new households `[Since v0.3.0]` |
| `EMILE_MAX_LIST_ITEMS` | `60` | Items in one list `[Since v0.3.0]` |
| `EMILE_MAX_STOCK_ITEMS` | `120` | Entries in a stock `[Since v0.3.0]` |
| `EMILE_MAX_KEEPS_DAYS` | `60` | Longer keeping times mean "keeps" (no due date) `[Since v0.3.0]` |
| `EMILE_ASK_GRACE_DAYS` | `3` | Days an unanswered "still there?" waits before the entry leaves the stock `[Since v0.3.0]` |
| `EMILE_SHOP_PAGE` | `true` | Serve the mobile shop page and `/v1/shop`; `false` turns them off `[Since v0.5.0]` |
| `EMILE_RECIPE_SOURCES` | `wikibooks` | Recipe sources for `/v1/recipes/search`, comma-separated; empty disables lookups `[Since v0.4.0]` |
| `EMILE_HTTP_TIMEOUT` | `8` | Seconds before an outgoing request to a recipe source gives up `[Since v0.4.0]` |
| `EMILE_LOG_LEVEL` | `INFO` | `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL` `[Since v0.1.0]` |
| `EMILE_HOST` | `127.0.0.1` (image: `0.0.0.0`) | Bind address `[Since v0.1.0]` |
| `EMILE_PORT` | `8000` | Port inside the container or process `[Since v0.1.0]` |
| `EMILE_PUBLISHED_PORT` | `18010` | docker compose only: host port `[Since v0.1.0]` |
