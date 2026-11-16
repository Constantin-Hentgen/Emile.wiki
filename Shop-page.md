# Shop page `[Since v0.5.0]`

A mobile page to tick the shopping list in the shop, as an alternative to Telegram and CalDAV. It opens from a
**link** that can read the current list and tick items, and nothing else.

## Open it on a phone

1. Create a link with an API key (the CLI works too: `docker exec emile emile shop-link create <household id> --label "Anna's phone"`):

   ```sh
   curl -X POST -H "Authorization: Bearer <API key>" -H "Content-Type: application/json" \
        -d '{"label": "Anna'"'"'s phone"}' https://emile.example.org/v1/shop-links
   ```

   The answer holds `token` (shown **once**) and `path`, which is `/shop#<token>`.
2. Open `https://emile.example.org/shop#<token>` on the phone, for example by sending yourself the link.
3. Add the page to the home screen. The phone remembers the link, so the icon opens the list directly.

Python: `emile.create_shop_link("Anna's phone")`, `emile.shop_links()`, `emile.revoke_shop_link(id)`.

## What the page does

- Items grouped by aisle, big tap targets, ticked items struck through. A tap ticks at once and the server confirms.
  Ticked means bought, so the item enters the stock (and leaves it when unticked), exactly like the API.
- It refreshes every 10 seconds and when the page comes back to the foreground, so the other person's ticks appear.
- "Untick everything" asks for confirmation, then puts the items back out of the stock.
- If the list was replaced meanwhile, a banner says so and the page reloads it. If the connection drops, a banner
  says it is retrying.
- French or English according to the household's language, light or dark according to the phone.

## Why it is safe to keep on a phone

- **The secret is in the URL fragment** (after `#`), which browsers never send to a server. It stays out of access
  logs and reverse-proxy logs, and the page removes it from the address bar after storing it.
- **The link has a small power.** It can read the list and tick, untick or reset items. Every other endpoint
  answers `401` to it, and an API key is refused on the shop endpoints: the two never mix.
- **Revoke it** with `DELETE /v1/shop-links/{id}` (`emile shop-link revoke <id>`) when a phone is lost. Only a
  hash of the link is stored, like API keys.
- The page is static and holds no data. It is served with `Cache-Control: no-store`, `Referrer-Policy: no-referrer`,
  a strict Content-Security-Policy and a ban on framing, and item names are only inserted as text.

Use HTTPS (see [[Deployment]]): the link travels in a header on every request.

## Endpoints

| Call | Credential | What |
|---|---|---|
| `GET /shop` | none | The page itself |
| `GET /v1/shop` | shop link | The current list grouped by aisle (`404 no_current_list` if none) |
| `POST /v1/shop/lists/{id}/items/{index}/toggle` | shop link | Tick or untick; `409 stale_list` if the list was replaced |
| `POST /v1/shop/lists/{id}/reset` | shop link | Untick everything |
| `POST /v1/shop-links`, `GET /v1/shop-links`, `DELETE /v1/shop-links/{id}` | API key | Manage links |

`EMILE_SHOP_PAGE=false` turns the page and `/v1/shop` off; managing links keeps working.
