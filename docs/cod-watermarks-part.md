# Cod Watermarks Part

Manuscript's watermarks part.

🔑 `it.vedph.codicology.watermarks`

- `watermarks`\* (🧱 [`CodWatermark[]`](cod-watermark.md)): the watermarks.

## Thesauri

🎭 This editor supports role-dependent thesauri.

- `watermarks.ids.scope`: 📚 `asserted-id-scopes`
- `watermarks.ids.tag`: 📚 `asserted-id-tags`
- `watermarks.ids.assertion.tag`: 📚 `assertion-tags`
- `watermarks.ids.assertion.references.type`: 📚 `doc-reference-types`
- `watermarks.ids.assertion.references.tag`: 📚 `doc-reference-tags`
- `watermarks.size.tag`: 📚 `physical-size-tags`
- `watermarks.size.w.unit`: 📚 `physical-size-units`
- `watermarks.size.w.tag`: 📚 `physical-size-dim-tags`
- `watermarks.size.h.unit`: 📚 `physical-size-units`
- `watermarks.size.h.tag`: 📚 `physical-size-dim-tags`
- `watermarks.size.d.unit`: 📚 `physical-size-units`
- `watermarks.size.d.tag`: 📚 `physical-size-dim-tags`
- `watermarks.chronotopes.place.tag`: 📚 `chronotope-tags`
- `watermarks.chronotopes.place.assertion.tag`: 📚 `assertion-tags`
- `watermarks.chronotopes.place.assertion.references.type`: 📚 `doc-reference-types`
- `watermarks.chronotopes.place.assertion.references.tag`: 📚 `doc-reference-tags`
- `watermarks.chronotopes.date.tag`: 📚 `chronotope-tags`
- `watermarks.chronotopes.date.assertion.tag`: 📚 `assertion-tags`
- `watermarks.chronotopes.date.assertion.references.type`: 📚 `doc-reference-types`
- `watermarks.chronotopes.date.assertion.references.tag`: 📚 `doc-reference-tags`

## Settings

Optional editor settings, under key `it.vedph.codicology.watermarks` (or `it.vedph.codicology.watermarks_ROLE` for a part with role `ROLE`):

- `lookupProviderOptions`: options for the lookup providers.

>⚠️ `ids` was of type `AssertedId[]` before version 5.
