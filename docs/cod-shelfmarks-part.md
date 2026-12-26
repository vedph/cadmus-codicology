# Cod Shelfmarks Part

Manuscript's shelfmark(s). Usually there is just one, unless you are also adding some historical shelfmarks; in this case, assign a tag to all of them except the current (default) one.

🔑 `it.vedph.codicology.shelfmarks`

- `shelfmarks`\* (🧱 [`CodShelfmark[]`](cod-shelfmark.md)): the shelfmarks.

## Thesauri

- `shelfmarks.tag`: 📚 `cod-shelfmark-tags`
- `shelfmarks.city`: 📚 `cod-shelfmark-cities`
- `shelfmarks.library`: 📚 `cod-shelfmark-libraries`

## Settings

Optional editor settings, under key `it.vedph.codicology.shelfmarks` (or `it.vedph.codicology.shelfmarks_ROLE` for a part with role `ROLE`):

- `cityFromLibPattern` (`string`): the regular expression used to extract the city from the name of the library picked from `cod-shelfmark-libraries`, using its first capturing group. When set, the city is filled automatically. For instance, `\(([^)]+)\)$` extracts `Venice` from `Marciana (Venice)`.
