# Households and API keys `[Since v0.3.0]`

- A **household** owns one shopping list and one stock. It has a name, an IANA **time zone** (which decides what
  "today" means for due dates and "still there?" checks), a **language** (`fr` or `en`) for the texts Emile writes,
  a **currency** symbol and a number of **meal-prep boxes**.
- **Users** belong to one or more households: you and your partner shop for the same fridge.
- Each user has one or more **API keys** (one per client: the bot, a phone, a script). A key is shown once, only
  its SHA-256 hash is stored, and it can be revoked.

## With the CLI

In Docker, run each command as `docker compose exec emile emile …` (or `docker exec emile emile …`).

```sh
emile setup bob --household Home --timezone Europe/Paris --boxes 4   # user + household + key, in one go
emile users create partner
emile households add-member 1 partner
emile keys create partner --label phone
emile keys list                     # never shows secrets
emile keys revoke 3
emile households list
```

## With the admin API

Set `EMILE_ADMIN_KEY` to at least 24 characters, e.g. the output of `openssl rand -hex 32`. Then call the endpoints
with `Authorization: Bearer <admin key>`:

| Call | Body |
|---|---|
| `POST /v1/admin/users` | `{name}` |
| `POST /v1/admin/users/{id}/keys` | `{label}` → `{key}`, shown once |
| `POST /v1/admin/keys/{id}/revoke` | none |
| `POST /v1/admin/households` | `{name, timezone?, language?, currency?, meal_boxes?, members: [user ids]}` |
| `POST /v1/admin/households/{id}/members` | `{user_id}` |
| `GET /v1/admin/users`, `GET /v1/admin/households` | none |

When `EMILE_ADMIN_KEY` is unset, the admin API answers 403.
