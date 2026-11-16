# Bob integration `[Since v0.4.0]`

[Bob](https://github.com/Constantin-Hentgen/Bob) is the Telegram bot Emile was built for. Until now it kept the
shopping list, the stock and the batch-cooked boxes in its own `coach_state.json`. This page is the hand-off: what
to run so that Bob uses Emile instead, and the exact Emile call that replaces each Bob tool, command and button.

Emile **0.4.0 or later** is needed. Bob's own code is changed in Bob's repository; this page is what that change
follows.

> **Division of labour.** Emile stores and applies rules. Bob keeps the language model, the Telegram messages and
> the buttons. Every call below is one deterministic HTTP request, so Bob's tools become thin wrappers.

## 1. Run Emile next to Bob

Add an `emile` service to the **same stack** as Bob (same compose file, same Portainer stack). Both containers then
share a network and Bob reaches Emile at `http://emile:8000`, with nothing published on the host.

```yaml
services:
  bob:
    # …everything Bob already has, plus:
    environment:
      EMILE_URL: ${EMILE_URL:-http://emile:8000}
      EMILE_API_KEY: ${EMILE_API_KEY:-}
    depends_on:
      - emile

  emile:
    image: ghcr.io/constantin-hentgen/emile:0.4
    container_name: emile
    restart: unless-stopped
    environment:
      EMILE_SECRET_KEY: ${EMILE_SECRET_KEY:-}                 # only for CalDAV sync, see below
      EMILE_DEFAULT_TIMEZONE: ${COACH_TZ:-Europe/Paris}
      EMILE_DEFAULT_LANGUAGE: ${BOT_LANGUAGE:-fr}
    volumes:
      - emile-data:/data

volumes:
  emile-data:
```

- `EMILE_URL` and `EMILE_API_KEY` are the two settings **Bob** reads. They are not Emile server settings.
- `emile-data` holds the database. Back it up like Bob's `coach-data`.
- Every other `EMILE_*` variable is optional: see [[Configuration]]. Pin `0.4` to receive fixes without surprises,
  or use `latest`.
- Port 8000 is not published. To reach the API from your machine, add `ports: ["18010:8000"]`.

## 2. Create the household and Bob's API key

```sh
docker exec emile emile setup bob --household Home --timezone Europe/Paris --language fr --boxes 3
```

This creates the user `bob`, a household and **one API key, shown once**. Put it in the stack as `EMILE_API_KEY`
and redeploy Bob. Use the same time zone as `COACH_TZ`, since it decides what "today" means for due dates, and the
number of boxes of Bob's `MEAL_BOXES`. A partner who shops too gets their own key in the same household: see
[[Households and API keys]].

## 3. Move Bob's data over (once)

Stop Bob first so nothing changes during the copy, then pipe the file from Bob's container into Emile:

```sh
docker stop bob
docker exec bob cat /data/coach_state.json | docker exec -i emile emile import bob - --household 1
docker start bob   # the new Bob, with EMILE_URL and EMILE_API_KEY set
```

The household id comes from `docker exec emile emile households list`. Only the shopping list, the stock and the id
counters are read: memories, history and settings are ignored and never stored. Ids are kept, so a Telegram button
Bob sent earlier still ticks the right item. Repeating the import changes nothing; an import that would overwrite
different data is refused unless you add `--replace`. Details: [[Import from Bob]].

**Roll back:** the import only reads Bob's file, which is left untouched. To go back, redeploy the previous Bob.

## 4. What replaces what

All calls take `Authorization: Bearer <EMILE_API_KEY>`. With the Python client (`pip install "emile[client]"`):

```python
from emile.client import Emile

emile = Emile(settings.emile_url, settings.emile_api_key)
```

### Language-model tools

| Bob tool | Emile call | Notes |
|---|---|---|
| `update_stock` `{add, remove}` | `POST /v1/stock` · `emile.update_stock(add, remove)` | Same shape. `add` items take `name`, `qty`, `keeps_days` (or `keeps`) and `boxes`; `remove` items take `name` and `qty_left`. Removals come first, an existing name is replaced, and the call is all or nothing. The answer has the same keys: `added`, `removed`, `updated`, `not_found`. |
| `edit_shopping_list` `{check, uncheck, remove, add}` | `PATCH /v1/lists/current` · `emile.edit_list(...)` | Same `summary` keys (`checked`, `unchecked`, `removed`, `added`, `not_found`). The list gets a **new id**, which is what invalidates old Telegram buttons. Ticked items enter the stock by themselves. |
| `save_shopping_list` `{items, days_covered, coverage, estimated_cost_min_eur, …, start_time, duration_minutes}` | `POST /v1/lists` · `emile.create_list(...)` | Bob's argument names are accepted as they are (`quantity`, `keeps_days`, `days_covered`, `estimated_cost_min_eur`, `estimated_cost_max_eur`). An empty list is refused with `invalid_input`. Bob no longer writes any calendar event: the optional `start_time` goes to Emile (§5). |
| `search_recipe` `{query}` | `GET /v1/recipes/search?q=…` · `emile.search_recipes(query)` | Cached for 24 h, polite to the source. The text is untrusted: keep telling the model it is data. See [[Recipe sources]]. |

What goes in the model's context also comes from Emile, as ready-made text in the household's language:

| Context block | Emile call |
|---|---|
| Current list for the prompt | `GET /v1/lists/current/text?style=prompt` |
| Stock for the prompt | `GET /v1/stock/text?style=prompt` |
| Box summary (`2/3 occupées (Chili ×2) → 1 libre(s)`) | `GET /v1/stock/text?style=boxes` |

### Commands

| Bob command | Emile call |
|---|---|
| `/shopping [days]` | Bob still asks the model to build the list from the stock and the calendar. Context: the two `…/text?style=prompt` calls. The model then calls `save_shopping_list` (above). |
| `/list` | `GET /v1/lists/current` gives the items (name, qty, aisle, ticked) and the **list id**. It answers `404 no_current_list` when there is no list. |
| `/stock` | `GET /v1/stock/text?style=compact` for the body of the reply, or `GET /v1/stock` for the structured entries and boxes. |
| `/recipes` | The list from `GET /v1/lists/current` carries `recipes` (text) and `recipe_meals` (Bob's meal ids). When absent, the model writes them and Bob stores them with `PUT /v1/lists/{id}/recipes` `{text, meals}` · `emile.set_recipes(...)`. `/recipes new` writes new ones the same way. |

### Telegram buttons

Bob's callback data keeps its format, so no message already sent breaks.

| Button (callback data) | Emile call | If it fails |
|---|---|---|
| Tick an item `s:t:{list_id}:{index}` | `POST /v1/lists/{list_id}/items/{index}/toggle` · `emile.toggle(list_id, index)` | `409 stale_list`: show the "this list was replaced, `/list` shows the current one" alert |
| Untick all `s:r:{list_id}` | `POST /v1/lists/{list_id}/reset` · `emile.reset(list_id)` | same as above |
| Aisle title `s:n` | none | |
| "Still there?" yes `k:y:{id}` | `POST /v1/stock/{id}/answer` `{still_there: true}` · `emile.answer(id, True)` | `None` / 404: "already removed from the stock" |
| "Still there?" done `k:n:{id}` | `POST /v1/stock/{id}/answer` `{still_there: false}` · `emile.answer(id, False)` | same as above |

The list returned by a toggle or a reset is the new state: Bob redraws the message from it, with no second request.
Ticking an item (= bought) puts it in the stock in the same call, and unticking takes it out.

The "cooked" button of a meal proposal does what Bob already does with its `uses`, in one call:
`emile.update_stock(add=[{"name": dish, "qty": "3", "boxes": True}], remove=[…the ingredients…])`.

### The daily "still there?" job

`check_pantry` is three calls, in this order:

1. `POST /v1/stock/expire` · `emile.expire()`: removes what stayed unanswered for `EMILE_ASK_GRACE_DAYS` (3 by
   default, like Bob) and returns it, for the "removed from the stock" line.
2. `GET /v1/stock/to-check` · `emile.to_check()`: perishables whose date has come and that were not asked about yet.
   One button per entry, built from its `id`.
3. After sending the message: `POST /v1/stock/asked` `{ids}` · `emile.mark_asked(ids)`. Without this call the same
   entries would be asked again tomorrow.

Dates default to today in the household's time zone, so Bob passes none.

## 5. The shopping calendar: let Emile do it

Bob used `CALDAV_SHOPPING_URL` to write the shopping event itself and rewrote its description after each tick.
That code goes away: configure the calendar **once** and Emile keeps it up to date, including when someone ticks
an item.

1. Set `EMILE_SECRET_KEY` on the `emile` service (24 characters or more, e.g. `openssl rand -hex 32`).
2. Register the calendar, with Bob's key. Use the URL, user and password Bob had in `CALDAV_SHOPPING_URL`,
   `CALDAV_USER` and `CALDAV_PASS`:

   ```sh
   curl -X PUT -H "Authorization: Bearer $EMILE_API_KEY" -H "Content-Type: application/json" \
        -d '{"url": "https://dav.example.org/me/shopping/", "username": "me", "password": "…"}' \
        http://emile:8000/v1/calendar
   ```

3. `save_shopping_list` keeps its `start_time` and `duration_minutes`; Emile writes the event at that time. To move
   the trip afterwards: `PUT /v1/lists/{id}/slot`.

Emile recognises Bob's old shopping events (suffix `@running-coach-shopping`) and takes them over: when the list was
imported, the existing event is updated in place instead of duplicated. Bob's training events (suffix
`@running-coach`) are never touched, and Bob keeps `CALDAV_URL` for those. To get one task per item that can be
ticked from a phone, see the tasks mode in [[CalDAV sync]].

Calendar problems never block the list: they show in `last_error` of `GET /v1/calendar`, and `POST /v1/sync` syncs
right away.

## 6. Handling errors

Every error is `{"error": "<code>", "detail": "<text>"}` (see [[API]]). What Bob should do:

| Code | In Bob |
|---|---|
| `stale_list` (409) | the "list replaced" alert on a button; for a tool, tell the model to re-read the list |
| `no_current_list` (404) | "no list yet, run /shopping" |
| `limit_exceeded`, `invalid_input` (422) | return the `detail` to the model as the tool error. Nothing was changed |
| `not_found` (404) | `answer` on an entry that is already gone |
| `busy` (503) | retry once or twice |
| `unauthorized`, `forbidden` (401, 403) | wrong or revoked `EMILE_API_KEY`: log loudly |
| connection refused or timeout | Emile is down: tell the person and do not pretend a change was saved |

## Checklist

- [ ] `emile` service added to Bob's stack, `EMILE_URL` and `EMILE_API_KEY` passed to `bob`
- [ ] `emile setup bob …` run, key copied into the stack
- [ ] Bob stopped, `emile import bob` run, result checked (`list_items`, `stock_entries`)
- [ ] Bob redeployed on the Emile-backed version
- [ ] Calendar registered with `PUT /v1/calendar`, `POST /v1/sync` returns `synced`
- [ ] `/list`, a tick, `/stock` and the next "still there?" message checked in Telegram
