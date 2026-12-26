# Cod Edits Part

Specialized events related to any kind of text editing on the manuscript.

🔑 `it.vedph.codicology.edits`

- `edits`\* (🧱 [`CodEdit[]`](cod-edit.md)): the entries.

## Thesauri

🎭 This editor supports role-dependent thesauri.

- `edits.type`: 📚 `cod-edit-types`
- `edits.tag`: 📚 `cod-edit-tags`
- `edits.techniques`: 📚 `cod-edit-techniques`
- `edits.language`: 📚 `cod-edit-languages`
- `edits.colors`: 📚 `cod-edit-colors`
- `edits.position`: 📚 `cod-edit-positions`
- `edits.authorIds.scope`: 📚 `external-id-scopes`
- `edits.authorIds.tag`: 📚 `external-id-tags`
- `edits.authorIds.assertion.tag`: 📚 `assertion-tags`
- `edits.authorIds.assertion.references.type`: 📚 `doc-reference-types`
- `edits.authorIds.assertion.references.tag`: 📚 `doc-reference-tags`
- `edits.references.type`: 📚 `doc-reference-types`
- `edits.references.tag`: 📚 `doc-reference-tags`

## Settings

Optional editor settings, under key `it.vedph.codicology.edits` (or `it.vedph.codicology.edits_ROLE` for a part with role `ROLE`):

- `lookupProviderOptions`: options for the lookup providers.
