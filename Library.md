# Library (`emile.core`) `[Since v0.2.0]`

`emile.core` holds the rules on their own: plain functions over a `Kitchen` object, with no database, web framework
or network import. The HTTP service is built on it, and you can embed it directly.

```sh
pip install emile          # the core only; `emile[service]` adds the HTTP service
```

## The model

| Object | What it holds |
|---|---|
| `Kitchen` | `current_list`, `stock`, and the id counters (ids are never reused) |
| `ShoppingList` | `id`, `items`, `days`, `coverage`, `cost_min`/`cost_max`, `recipes`, `recipe_meals`, `event_uid`/`event_start`/`event_end`, `created` |
| `ListItem` | `name`, `qty`, `aisle`, `keeps` (days), `done` (= bought) |
| `StockEntry` | `id`, `name`, `qty`, `added`, `source` (`list`/`manual`/`import`), `list_id`/`list_index`, `keeps`, `due`, `asked`, `boxes` |

`Kitchen` is a pydantic model, so `kitchen.model_dump_json()` and `Kitchen.model_validate_json(...)` are enough to
persist it.

**Dates are always passed in.** Each function takes `today` (a `date`) or `now` (an aware `datetime`) in the
household's time zone. Computing them is the caller's job, which keeps the rules deterministic and testable.

## Rules

```python
from emile.core import Kitchen, NewItem, StockAdd, StockRemove, render, shopping, stock

kitchen = Kitchen()
lst = shopping.new_list(kitchen, [NewItem(name="Bananas", qty="7", aisle="🥦 Fruit", keeps=6),
                                  NewItem(name="Rice", qty="1 kg")], now=now, days=7, cost_min=20, cost_max=25)
shopping.toggle(kitchen, lst.id, 0, today=today)        # ticked = bought → in the stock, due in 6 days
lst, summary = shopping.edit(kitchen, check=["rice"], add=[NewItem(name="Bread")], today=today)
stock.update(kitchen, remove=[StockRemove(name="Bananas", qty_left="2")], today=today)
```

- **One current list.** `new_list` replaces it.
  - `toggle(list_id, index)` and `reset(list_id)` address the list by id.
  - `edit` (by name, case-insensitive, applied in the order remove → add → check → uncheck) gives the list a **new
    id**, so a client still showing old positions gets `StaleList` instead of ticking the wrong item. Stock entries
    of ticked items follow their item to its new position and keep their purchase date.
- **Ticked = bought.** A ticked item enters the stock and an unticked one leaves it. An item that was ticked, then
  eaten (removed from the stock), is not put back by a later edit.
- **Stock names are unique** (case-insensitive): adding an existing name replaces the entry.
  - `update(add, remove)` processes removals first.
  - `qty_left` means some is left; `qty_used` `[Since v0.5.0]` says how much was used and is subtracted.
  - `boxes=True` marks a batch-cooked dish whose `qty` counts boxes.
- **"Still there?"**:
  - `to_check(today)` lists perishables that reached their `due` date. Call `mark_asked` once you have asked.
  - `answer(still_there=True)` pushes the date back by half the keeping time (at least a day); `False` removes the
    entry.
  - `expire(today)` removes entries left unanswered for `Limits.ask_grace_days`.
- **Limits** (`Limits(max_list_items=60, max_stock_items=120, max_keeps_days=60, ask_grace_days=3)`): exceeding one
  raises `LimitExceeded` and changes nothing.

## Quantities (`emile.core.quantity`) `[Since v0.5.0]`

```python
from emile.core import quantity

q = quantity.parse("2 boîtes de 400 g")      # 800 g
quantity.format_quantity(quantity.parse("1500 g"), "fr")             # "1,5 kg"
quantity.subtract(quantity.parse("1 kg"), quantity.parse("200 g"))   # 800 g; None when nothing is left
```

- **Strict reading.** `500 g`, `1,5 kg`, `75 cl`, `½ L`, `1/2`, `7`, `une douzaine`, `3 boîtes`, `2 x 400 g`,
  `3 packs of 250 g`. Anything else (`un peu`, `1 botte`) gives `None`: nothing is guessed, because a wrong guess
  would corrupt the stock when quantities are subtracted.
- **Base units:** grams, millilitres, pieces, and containers counted on their own (box, pack, bag, bottle, slice).
  `subtract` across kinds raises `IncompatibleQuantity`.
- **Writing back** keeps one decimal of the base unit, so nothing used is lost to rounding, and keeps the language of
  a word read from the text (`2 boxes` stays English).
- `stock.update(..., lang="fr"|"en")` writes the quantity left after a `qty_used` in that language.

## Text (`render`) in French and English

| Function | Example (`fr` / `en`) |
|---|---|
| `summary_line(lst, lang)` | `7 jours · 55–70 € estimés` / `7 days · €55–70 estimated` |
| `checklist(items, lang)` | aisle-grouped `✅`/`☐` lines (calendar descriptions, plain-text messages) |
| `stock_text(stock, today, lang, compact=…)` | `- Cabillaud (600 g) · il y a 3 j — se garde jusqu'au lun. 16/11` |
| `list_text(lst, lang, tz)` | the list in one block for a language model's context |
| `boxes_text(stock, total, lang)` | `2/3 occupées (Chili ×2) → 1 libre(s)` |

## Errors

All inherit from `EmileError`:
- `NoCurrentList` and `StaleList`: these are `LookupError`s.
- `ItemNotFound`: a `LookupError`.
- `LimitExceeded`: a `ValueError`.
