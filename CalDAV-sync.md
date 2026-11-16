# CalDAV sync `[Since v0.4.0]`

Emile can keep the household's shopping list in any CalDAV calendar (Radicale, Nextcloud, Baïkal, iCloud…), as
**one event** at the time of the shopping trip. Its description is the checklist: the people who shop open the
event on their phone, and what was ticked in Emile shows as ✅.

## What the event looks like

```
🛒 Courses (12 articles, 7 jours · 55–70 € estimés)

Couvre : 7 jours, petits-déjeuners, dîners
Coût estimé : 55–70 €

🥬 Fruits
☐ Bananes — 7
✅ Pommes

🛒 Divers
☐ Sel

🍳 RECETTES
…
```

Text is in the household's language (`fr` or `en`) and currency.

## Set it up

1. **Set `EMILE_SECRET_KEY`** (24 characters or more, e.g. `openssl rand -hex 32`). It encrypts the calendar
   password stored in the database. Keep it: if it changes, stored passwords can no longer be read and the
   calendar must be set again. Without it, calendar sync is off (`503 calendar_unavailable`).
2. **Create a calendar for shopping** in your CalDAV server and copy its URL.
3. Tell Emile (with the household's API key):

```sh
curl -X PUT -H "Authorization: Bearer <key>" -H "Content-Type: application/json" \
     -d '{"url": "https://dav.example.org/me/shopping/", "username": "me", "password": "…"}' \
     http://localhost:18010/v1/calendar
```

The connection is tried first: a wrong URL or password is refused with `502 calendar_error`. The password is
never returned. `GET /v1/calendar` shows the settings and the state of the last sync (`last_sync_at`,
`last_error`); `DELETE /v1/calendar` stops syncing and leaves the existing events as they are.

Python: `emile.set_calendar(url, username, password)`, `emile.calendar()`, `emile.remove_calendar()`.

## Give the list a time

An event needs a time. Pass `start_time` (and optionally `duration_minutes`, default 60) when creating the list:

```json
{"items": [{"name": "Bananes", "qty": "7"}], "days": 7, "start_time": "2026-11-14T10:30:00", "duration_minutes": 90}
```

A time without a zone is in the household's time zone. A slot in the past is refused. Replacing the list without
a new `start_time` keeps the previous slot if it is still ahead. To move the trip:
`PUT /v1/lists/{id}/slot` with `{start_time, duration_minutes}` (`emile.set_slot(...)`). A list with no slot has
nothing to put in a calendar: the sync reports `skipped`.

## When it syncs

- **Every `EMILE_SYNC_INTERVAL` seconds** (default 60; `0` turns the loop off). A pass only writes when the event
  would change, so an idle household costs one local comparison.
- **`POST /v1/sync`** syncs now and re-checks the calendar even if nothing changed, which repairs an event someone
  deleted there. It returns `{status: synced|unchanged|skipped, detail, event_uid, removed}`.

Ticking items or editing the list by name updates the **same event** in place. A **new** list gets a new event.

## What Emile will and will not touch

- A new event is written and **read back** before anything is removed; if the server did not keep it, nothing is
  lost and `last_error` says why.
- Replacing a list removes the previous **upcoming** shopping event. Past events stay: they are the history.
- Emile recognises its events by the **UID suffix** `@emile-shopping`, never by title. Your own events, even in
  the same calendar, are never edited or deleted. A dedicated calendar keeps them out of reach altogether.
- Events written by Bob (suffix `@running-coach-shopping`) are taken over: when the list was imported with
  [[Import from Bob]], the existing event is updated in place; otherwise the first sync replaces it. Bob's
  workout events (`@running-coach`) are left alone.
- If the server is down, the list keeps working; the error is recorded and the next pass retries.

## Notes

- The calendar URL is fetched by the server Emile runs on, so anyone with a household API key can make it
  connect to an address of their choosing. Fine for a household; do not hand out keys to people you do not trust.
- Plain `http://` URLs are accepted (calendars on a home network); prefer `https://` across networks.
- Emile runs as one process; the sync uses an in-process lock per household.
