# Import from Bob `[Since v0.4.0]`

Bob, the Telegram bot Emile was built for, kept its shopping list and stock in a `state.json` file. A one-shot
import moves them into a household, so nothing is lost when Bob starts calling Emile.

## What is read

Only four keys: `shopping` (the current list), `pantry` (the stock), `next_shopping_id` and `next_pantry_id`.
Everything else in the file (memories, history, meals, settings) is **ignored and never stored**.

- **Ids are kept**: a Telegram button Bob sent before the switch still ticks the right item, and the next new
  list or stock entry continues from Bob's counters.
- **List references** such as `"liste 12:3"` become structured `list_id` / `list_index` values.
- **Bob's CalDAV event ids are kept** on the imported list, so the existing calendar event can be taken over
  instead of duplicated.

## How

Command line, next to the database (for Docker: `docker compose exec emile …`):

```sh
docker compose cp /path/to/state.json emile:/tmp/state.json
docker compose exec emile emile import bob /tmp/state.json --household 1
```

`-` reads standard input. The household id comes from `emile households list`.

HTTP, with the household's API key:

```sh
curl -X POST -H "Authorization: Bearer <key>" -H "Content-Type: application/json" \
     --data @state.json http://localhost:18010/v1/import/bob
```

Python: `emile.import_bob(state_dict)`.

Both return what the household now holds: `{changed, list_id, list_items, stock_entries, next_list_id, next_stock_id}`.

## Safe to repeat

- **Idempotent**: importing the same file twice changes nothing (`changed: false`).
- **No silent overwrite**: if the household already holds a list or stock that differs from the file, the import
  is refused (HTTP 409 `would_overwrite`, exit status 1 on the command line). Pass `replace=true`
  (`--replace`) to overwrite on purpose.
- Limits apply: a state larger than `EMILE_MAX_LIST_ITEMS` / `EMILE_MAX_STOCK_ITEMS` is refused (`limit_exceeded`)
  rather than truncated.
