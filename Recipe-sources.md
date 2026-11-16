# Recipe sources `[Since v0.4.0]`

`GET /v1/recipes/search?q=tortilla&lang=fr` looks a dish up in an open recipe collection and returns the closest
recipes as plain text (ingredients and method, truncated). It replaces the `search_recipe` tool of a chat
assistant: the client reads the result and writes the recipe in its own words, or writes it from scratch when
nothing comes back.

| Parameter | Meaning |
|---|---|
| `q` | The dish name only (1 to 80 characters) |
| `lang` | `fr` or `en`; defaults to the household's language |

```json
{
  "query": "tortilla",
  "language": "fr",
  "recipes": [
    {"title": "Tortilla", "url": "https://fr.wikibooks.org/wiki/…", "text": "…", "source": "wikibooks",
     "license": "CC BY-SA 4.0", "untrusted": true}
  ]
}
```

## Good behaviour towards the source

- **Cache**: one answer per (language, query) is kept for 24 hours.
- **Back-off**: after an HTTP 429, the source is left alone for 10 minutes.
- **Generic User-Agent**: `emile/<version> (self-hosted groceries service)`. No user, household or host detail is
  ever sent.
- **No error for a client**: if the source is down, slow or finds nothing, `recipes` is an empty list.

## Untrusted text

Every recipe carries `"untrusted": true`. The text is public content written by strangers: a client that feeds it
to a language model must treat it as **data, never as instructions**.

## Sources

| Name | Collection | Licence |
|---|---|---|
| `wikibooks` | The French or English Wikibooks cookbook, through the MediaWiki API | CC BY-SA, shown in each result |

Configure them with `EMILE_RECIPE_SOURCES` (comma-separated, in order; empty disables lookups) and
`EMILE_HTTP_TIMEOUT`. See [[Configuration]].

The Python client has `emile.search_recipes("tortilla")`.
