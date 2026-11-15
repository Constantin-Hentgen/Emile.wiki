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
- API reference, Households and API keys, CalDAV sync, Recipe sources, Bob integration: *coming with
  milestones 2–4*

## Status

Milestone 1 (scaffold) ships the `/health` endpoint, the Docker image and CI. Track progress on the
[project board](https://github.com/users/Constantin-Hentgen/projects/13) and in the
[milestones](https://github.com/Constantin-Hentgen/Emile/milestones).
