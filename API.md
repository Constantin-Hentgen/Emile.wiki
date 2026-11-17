# HTTP API (v1) `[Since v0.3.0]`

The interactive OpenAPI docs are served at `/docs`, and the schema at `/openapi.json`.

**Authentication:** send `Authorization: Bearer <API key>` (see [[Households and API keys]]). A user who belongs to
several households picks one with the `Emile-Household: <id>` header.

**Errors:** every error has the form `{"error": "<code>", "detail": "<text>"}`.

| Code | HTTP | When |
|---|---|---|
| `stale_list` | 409 | a toggle, reset or recipes call names a list id that is no longer current (the list was edited or replaced) |
| `no_current_list` | 404 | the household has no list yet |
| `not_found` | 404 | no item at that position, or the stock entry is already gone |
| `limit_exceeded` | 422 | too many list items or stock entries (see [[Configuration]]); nothing was changed |
| `invalid_input` | 422 | e.g. a list without a single named item |
| `validation_error` | 422 | malformed body or parameters |
| `unauthorized` / `forbidden` | 401 / 403 | missing, invalid or revoked key; admin API disabled |
| `busy` | 503 | the household kept changing during 5 attempts; retry |

Dates default to **today in the household's time zone**.

## Shopping list

| Call | What it does |
|---|---|
| `POST /v1/lists` | New current list (replaces the previous one). Body: `items[] {name, qty, aisle, keeps}`, `shop` `[Since v0.7.0]`, `days`, `coverage`, `cost_min`, `cost_max`. Bob's tool names work too: `quantity`, `keeps_days`, `days_covered`, `estimated_cost_min_eur`, `estimated_cost_max_eur` |
| `GET /v1/lists/current` | The current list |
| `PATCH /v1/lists/current` | `{check, uncheck, remove, add}` by name, case-insensitive → `{list, summary: {checked, unchecked, removed, added, not_found}}`. **The list gets a new id.** |
| `POST /v1/lists/{id}/items/{index}/toggle` | Tick or untick by position (0-based). Ticked = bought, so the item enters the stock. 409 if `{id}` is stale |
| `POST /v1/lists/{id}/reset` | Untick everything and take those items back out of the stock |
| `PUT /v1/lists/{id}/slot` | `{start_time, duration_minutes}`: move the shopping trip `[Since v0.4.0]` |
| `PUT /v1/lists/{id}/recipes` | `{text, meals}`: recipes for this list and the client's meal ids |
| `GET /v1/lists/current/text?style=checklist\|prompt\|summary&lang=fr\|en` | Plain text: an aisle-grouped ✅/☐ checklist, a block for an LLM context, or "7 days · €55–70 estimated" |

## Stock

| Call | What it does |
|---|---|
| `GET /v1/stock` | `{entries[], boxes: {total, used, free, dishes[]}}` |
| `POST /v1/stock` | `{add: [{name, qty, keeps, boxes, merge}], remove: [{name, qty_left, qty_used}]}`. `qty_used` `[Since v0.5.0]` subtracts what was used (see [[Library]]). Removals come first; adding an existing name replaces the entry, unless `merge: true` `[Since v0.6.0]` adds the quantities (`500 g` + `250 g` = `750 g`; quantities that cannot be added replace as usual); all or nothing. Returns `{added, removed, updated, not_found}` |
| `GET /v1/stock/text?style=compact\|prompt\|boxes&lang=` | Plain text for a chat reply, an LLM context or the box summary |
| `GET /v1/stock/to-check?date=` | Perishables that reached their date and were not asked about yet |
| `POST /v1/stock/asked` | `{ids, date?}`: "still there?" was asked; the grace period starts |
| `POST /v1/stock/{id}/answer` | `{still_there}`: true pushes the date back by half the keeping time; false removes the entry. 404 if it is already gone |
| `POST /v1/stock/expire` | `{date?}`: removes entries left unanswered past the grace period and returns them |

A daily "still there?" job is three calls: `expire`, then `to-check`, then ask the person and call `asked`. The
answers come back later through `answer`.

## Shop page `[Since v0.5.0]`

`POST/GET /v1/shop-links` and `DELETE /v1/shop-links/{id}` manage the links that open the mobile page. The page uses
`/v1/shop` with a link as its credential: see [[Shop page]].

## Quantities `[Since v0.5.0]`

`qty` stays the text the client sent. List items and stock entries also carry a read-only `measure`
(`{"amount": 1500.0, "unit": "g"}`, or `null` when the text is not a known form), so a client can compare or sum
without parsing. Units: `g`, `ml`, `piece`, and the counted containers `box`, `pack`, `bag`, `bottle`, `slice`.

`POST /v1/stock` with `remove: [{"name": "Flour", "qty_used": "200 g"}]` on an entry holding `1 kg` leaves `800 g`.
Using all of it or more removes the entry. The call is refused with `422 invalid_input`, and nothing changes, when
the quantity in stock or the quantity used cannot be read, when their kinds differ (`200 g` from `3 boîtes`), or
when `qty_left` is also given. The quantity left is written in the household's language.

## Aisle order per shop `[Since v0.7.0]`

Give a list a `shop` (`"Lidl"`, case-insensitive) and Emile learns how that shop is laid out. Each time an item is
ticked and its aisle had no ticked item yet, the aisle's position in the trip (0 = first, 1 = last) is blended into
a smoothed score for that shop (the last 10 trips count; a score is used once an aisle has been seen on 2 trips).
The shop page, the plain-text checklist and the calendar description then list that shop's known aisles in its
order; other aisles follow in the order the client gave. Lists without a `shop` learn nothing.

| Call | What it does |
| --- | --- |
| `GET /v1/aisle-order?shop=` | The aisles learned for this shop, in order (names are case-folded) |
| `DELETE /v1/aisle-order?shop=` | Forget what was learned for this shop |

Python client: `aisle_order(shop)`, `forget_aisle_order(shop)`. If one edit ticks several aisles at once, they are
counted in list order, since the real order is unknown; ticking one at a time (the shop page) is exact.

## Account

`GET /v1/me` returns the user and their households. `GET /v1/household` and `PATCH /v1/household` read and change
`name`, `timezone`, `language`, `currency` and `meal_boxes`.

`GET /v1/export` `[Since v0.6.0]` returns the household's data as JSON: `{format: "emile-export", version: 1, exported_at, household, kitchen}` with the settings, the current list, the stock and the id counters. It holds no secrets (no API keys, shop links or calendar settings). Python client: `export_data()`. Restoring from an export is not available yet.

## Calendar, recipes and import `[Since v0.4.0]`

| Call | What it does |
|---|---|
| `PUT /v1/calendar` / `GET` / `DELETE` | The household's CalDAV calendar: see [[CalDAV sync]] |
| `POST /v1/sync` | Sync the list to the calendar now |
| `GET /v1/recipes/search?q=&lang=` | See [[Recipe sources]] |
| `POST /v1/import/bob?replace=` | See [[Import from Bob]] |

`POST /v1/lists` also takes `start_time` and `duration_minutes`. New error codes: `calendar_error` (502),
`calendar_unavailable` (503), `would_overwrite` (409).

## Python client

```python
from emile.client import Emile          # pip install "emile[client]"

with Emile("http://emile:8000", api_key) as emile:
    lst = emile.create_list([{"name": "Bananas", "qty": "7", "keeps": 6}], days=7)
    emile.toggle(lst.id, 0)
    lst, summary = emile.edit_list(check=["rice"])
    print(emile.stock_text("prompt"))
```

There is one method per endpoint, and each returns the same models as the API. Errors raise `ApiError`, which has
`status`, `error` and `detail`.
