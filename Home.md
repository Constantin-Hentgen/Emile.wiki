# Emile

Emile is a self-hosted, API-first service for **shopping lists**, the **kitchen stock**, **batch-cooked boxes**
and **recipes** linked to a list, with optional **CalDAV** sync. `[Since v0.1.0]`

## Division of labour: no LLM inside

Emile is deterministic. A client (a chat assistant's LLM, a person, a script) decides *what* to buy or
cook. Emile then:

- **stores** lists, stock entries and boxes;
- **edits** them with explicit rules (ticking an item means it was bought, so it enters the stock);
- **checks** perishables when their "keeps N days" date arrives ("still there?");
- **expires** entries whose check went unanswered;
- **syncs** the list to CalDAV.

The same input always gives the same result, and every rule is covered by tests.

## Two ways to use it

| | What | Install |
|---|---|---|
| Library | `emile.core`: pure rules, no web or database import | `pip install emile` |
| Service | FastAPI app + SQLite/Postgres, Docker image | `docker compose up` |

## Pages

- **[[Configuration]]**: environment variables (`EMILE_*`) `[Since v0.1.0]`
- **[[Deployment]]**: Docker, docker compose, Portainer `[Since v0.1.0]`
- **[[Library]]**: the pure rules (`emile.core`): lists, stock, "still there?", boxes, text in fr/en `[Since v0.2.0]`
- **[[API]]**: the `/v1` endpoints, error codes and the Python client `[Since v0.3.0]`
- **[[Households and API keys]]**: users, shared households, keys, CLI and admin API `[Since v0.3.0]`
- **[[Recipe sources]]**: `GET /v1/recipes/search`, cached and polite `[Since v0.4.0]`
- **[[Import from Bob]]**: one-shot import of a Bob `state.json` `[Since v0.4.0]`
- **[[Shop page]]**: tick the list on a phone in the shop, from a revocable link `[Since v0.5.0]`
- **[[CalDAV sync]]**: the list as one calendar event, kept up to date `[Since v0.4.0]`
- **[[Bob integration]]**: run Emile next to Bob, and the exact call that replaces each Bob tool, command and button `[Since v0.4.0]`

## Status

Milestone 1 (scaffold) shipped the `/health` endpoint, the Docker image and CI (v0.1.0); milestone 2 the core
library (v0.2.0); milestone 3 the HTTP API (v0.3.0); milestone 4 recipe sources, the Bob import and CalDAV sync (v0.4.0). Track progress on the
[project board](https://github.com/users/Constantin-Hentgen/projects/13) and in the
[milestones](https://github.com/Constantin-Hentgen/Emile/milestones).
