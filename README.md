# eksi-suzgec-lists

Curated ban lists for the [Ekşi Süzgeç](https://github.com/ulascim) browser extension.

## Structure

- `lists.json` — manifest listing all available lists
- `lists/` — individual list JSON files

## List format

Each list is a JSON file:

```json
{
  "name": "Liste Adı",
  "description": "Açıklama",
  "authors": ["kullanici1", "kullanici2"],
  "format": "eksi-suzgec-v1"
}
```

## Adding a new list

1. Create a JSON file in `lists/`
2. Add an entry to `lists.json` with `id`, `name`, `description`, and `url`
3. Push to main
