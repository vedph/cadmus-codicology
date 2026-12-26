# Cod Bindings Part

Essential data about a manuscript's binding(s), including materials, date and/or place, size, and narrative description.

🔑 `it.vedph.codicology.bindings`

- `bindings`\* (🧱 [`CodBinding[]`](cod-binding.md)): the entries.

## Thesauri

🎭 This editor supports role-dependent thesauri.

- `bindings.tag`: 📚 `cod-binding-tags`
- `bindings.coverMaterial`: 📚 `cod-binding-cover-materials`
- `bindings.boardMaterial`: 📚 `cod-binding-board-materials`
- `bindings.size.tag`: 📚 `physical-size-tags`
- `bindings.size.w.unit`: 📚 `physical-size-units`
- `bindings.size.w.tag`: 📚 `physical-size-dim-tags`
- `bindings.size.h.unit`: 📚 `physical-size-units`
- `bindings.size.h.tag`: 📚 `physical-size-dim-tags`
- `bindings.size.d.unit`: 📚 `physical-size-units`
- `bindings.size.d.tag`: 📚 `physical-size-dim-tags`
- `bindings.chronotope.place.tag`: 📚 `chronotope-tags`
- `bindings.chronotope.place.assertion.tag`: 📚 `assertion-tags`
- `bindings.chronotope.place.assertion.references.type`: 📚 `doc-reference-types`
- `bindings.chronotope.place.assertion.references.tag`: 📚 `doc-reference-tags`
- `bindings.chronotope.date.tag`: 📚 `chronotope-tags`
- `bindings.chronotope.date.assertion.tag`: 📚 `assertion-tags`
- `bindings.chronotope.date.assertion.references.type`: 📚 `doc-reference-types`
- `bindings.chronotope.date.assertion.references.tag`: 📚 `doc-reference-tags`

## Settings

Optional editor settings, under key `it.vedph.codicology.bindings` (or `it.vedph.codicology.bindings_ROLE` for a part with role `ROLE`):

- `lookupProviderOptions`: options for the lookup providers.
