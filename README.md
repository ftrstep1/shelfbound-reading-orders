# Shelfbound Reading Orders

Series and reading orders used by **Shelfbound**, a personal macOS app that converts audiobooks to `.m4b` and sets Plex's *Sort Album* tag so series appear in reading order.

Shelfbound downloads `catalog.json` from this repo every time it opens, so new or corrected orders take effect without an app update.

## Priority

1. Your own lists on the Mac (`~/Library/Application Support/Shelfbound/series.json`)
2. **This catalog**
3. Hardcover (automatic lookup)
4. Audible (automatic lookup)

## Format

```json
[
  {
    "name": "The Dark Tower",
    "author": "Stephen King",
    "note": "Reading order with tie-ins",
    "books": [
      { "number": "1",   "title": "The Gunslinger" },
      { "number": "4.5", "title": "The Wind Through the Keyhole" },
      { "number": "6.1", "title": "It", "aliases": ["It (Unabridged)"] }
    ],
    "tieIns": [ { "title": "Rose Madder" } ]
  }
]
```

- `number` can be a whole number, a decimal (to slot a book between two others), a letter suffix like `1a` (sorts right after `1`), or omitted for tie-ins (they become `T01`, `T02`… and sort after the series).
- `author` may be empty (`""`) to match any author, which helps when files are tagged with a narrator or co-author.
- `aliases` lists other titles the same book is tagged with.

Shelfbound writes Sort Album as `<Series without "The"> <NN> - <Title>`, e.g. `Dark Tower 04.5 - The Wind Through the Keyhole`.

## Story-order codes (Shelfbound 1.5+)
A series may add `"code"` (2–6 capital letters, e.g. `"ASM"`) and `"universe"` (a display name).
Shelfbound's Story Order tab then names books `CODE NN · Title` in Plex, in the list's number order.
Series without a code are left alone.
