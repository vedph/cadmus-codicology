# Cod Contents Part

A set of content entries found in the manuscript. Each is a different work, with location in the manuscript, author, title, claimed author and title, citation, _incipit_, _explicit_, and optional annotations.

🔑 `it.vedph.codicology.contents`

- `contents`\* (🧱 [`CodContent[]`](cod-content.md)): the entries.

## Thesauri

🎭 This editor supports role-dependent thesauri.

- `contents.states`: 📚 `cod-content-states`
- `contents.tag`: 📚 `cod-content-tags`
- `contents.workId.scope`: 📚 `external-id-scopes`
- `contents.workId.tag`: 📚 `external-id-tags`
- `contents.workId.assertion.tag`: 📚 `assertion-tags`
- `contents.workId.assertion.references.type`: 📚 `doc-reference-types`
- `contents.workId.assertion.references.tag`: 📚 `doc-reference-tags`
- `contents.gaps.start.type`: 📚 `cod-content-gap-types`
- `contents.gaps.start.tag`: 📚 `cod-content-gap-tags`
- `contents.gaps.end.type`: 📚 `cod-content-gap-types`
- `contents.gaps.end.tag`: 📚 `cod-content-gap-tags`
- `contents.annotations.type`: 📚 `cod-content-annotation-types`
- `contents.annotations.features`: 📚 `cod-content-annotation-features`
- `contents.annotations.languages`: 📚 `cod-content-annotation-languages`

>⚠️ The editor requests these thesauri, but its UI does not use them yet for `workId`: `external-id-scopes`, `external-id-tags`, `assertion-tags`, `doc-reference-types`, `doc-reference-tags`.

## Settings

Optional editor settings, under key `it.vedph.codicology.contents` (or `it.vedph.codicology.contents_ROLE` for a part with role `ROLE`):

- `lookupProviderOptions`: options for the lookup providers.
- `idTagSettings` (`AssertedCompositeIdTagSettings`): settings for the `workId` editor, like the lookup providers and taxonomy trees to hide.
- `hideAuthor` (`boolean`): true to hide the `author` field in the content editor.
