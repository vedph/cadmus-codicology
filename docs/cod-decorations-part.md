# Cod Decorations Part

Essential description of the decorations found in a manuscript. This is a relatively synthetic, yet highly granular description, thus included in a single part rather than being an item.

Each decoration has some generic metadata (ID, name and features), date and/or place, artist(s), references, and any number of elements.

Each element has a more detailed set of descriptive metadata, and can also be positioned in an elements hierarchy shaped like a tree, where each element can have one parent and any number of children. An element has type, features, range(s) covered by it in the manuscript, typologies, subject, colors, gildings, techniques and tools, positions in the page, reference sign, height, relation with text, free text description, and zero or more images.

🔑 `it.vedph.codicology.decorations`

- `decorations`\* (🧱 [`CodDecoration[]`](cod-decoration.md)): the decorations.

## Thesauri

🎭 This editor supports role-dependent thesauri.

- `decorations.flags`: 📚 `cod-decoration-flags`
- `decorations.chronotopes.place.tag`: 📚 `chronotope-tags`
- `decorations.chronotopes.place.assertion.tag`: 📚 `assertion-tags`
- `decorations.chronotopes.place.assertion.references.type`: 📚 `doc-reference-types`
- `decorations.chronotopes.place.assertion.references.tag`: 📚 `doc-reference-tags`
- `decorations.chronotopes.date.tag`: 📚 `chronotope-tags`
- `decorations.chronotopes.date.assertion.tag`: 📚 `assertion-tags`
- `decorations.chronotopes.date.assertion.references.type`: 📚 `doc-reference-types`
- `decorations.chronotopes.date.assertion.references.tag`: 📚 `doc-reference-tags`
- `decorations.references.type`: 📚 `doc-reference-types`
- `decorations.references.tag`: 📚 `doc-reference-tags`
- `decorations.artists.type`: 📚 `cod-decoration-artist-types`
- `decorations.artists.ids.scope`: 📚 `external-id-scopes`
- `decorations.artists.ids.tag`: 📚 `external-id-tags`
- `decorations.artists.ids.assertion.tag`: 📚 `assertion-tags`
- `decorations.artists.ids.assertion.references.type`: 📚 `doc-reference-types`
- `decorations.artists.ids.assertion.references.tag`: 📚 `doc-reference-tags`
- `decorations.artists.styles.name`: 📚 `cod-decoration-artist-style-names`
- `decorations.artists.styles.chronotope.place.tag`: 📚 `chronotope-tags`
- `decorations.artists.styles.chronotope.place.assertion.tag`: 📚 `assertion-tags`
- `decorations.artists.styles.chronotope.place.assertion.references.type`: 📚 `doc-reference-types`
- `decorations.artists.styles.chronotope.place.assertion.references.tag`: 📚 `doc-reference-tags`
- `decorations.artists.styles.chronotope.date.tag`: 📚 `chronotope-tags`
- `decorations.artists.styles.chronotope.date.assertion.tag`: 📚 `assertion-tags`
- `decorations.artists.styles.chronotope.date.assertion.references.type`: 📚 `doc-reference-types`
- `decorations.artists.styles.chronotope.date.assertion.references.tag`: 📚 `doc-reference-tags`
- `decorations.artists.styles.assertion.tag`: 📚 `assertion-tags`
- `decorations.artists.styles.assertion.references.type`: 📚 `doc-reference-types`
- `decorations.artists.styles.assertion.references.tag`: 📚 `doc-reference-tags`
- `decorations.elements.type`: 📚 `cod-decoration-element-types`
- `decorations.elements.tag`: 📚 `cod-decoration-element-tags`
- `decorations.elements.flags`: 📚 `cod-decoration-element-flags`
- `decorations.elements.typologies`: 📚 `cod-decoration-element-typologies`
- `decorations.elements.colors`: 📚 `cod-decoration-element-colors`
- `decorations.elements.gildings`: 📚 `cod-decoration-element-gildings`
- `decorations.elements.techniques`: 📚 `cod-decoration-element-techniques`
- `decorations.elements.tools`: 📚 `cod-decoration-element-tools`
- `decorations.elements.positions`: 📚 `cod-decoration-element-positions`
- `decorations.elements.links.scope`: 📚 `external-id-scopes`
- `decorations.elements.links.tag`: 📚 `external-id-tags`
- `decorations.elements.links.assertion.tag`: 📚 `assertion-tags`
- `decorations.elements.links.assertion.references.type`: 📚 `doc-reference-types`
- `decorations.elements.links.assertion.references.tag`: 📚 `doc-reference-tags`
- `decorations.elements.images.type`: 📚 `cod-image-types`
- `decorations.elements.references.type`: 📚 `doc-reference-types`
- `decorations.elements.references.tag`: 📚 `doc-reference-tags`
- 📚 `cod-decoration-type-hidden`: settings for the editor UI: the portions of the UI to hide for each element type (see below).

## Settings

Optional editor settings, under key `it.vedph.codicology.decorations` (or `it.vedph.codicology.decorations_ROLE` for a part with role `ROLE`):

- `hideArtists` (`boolean`): true to hide the artists.

## UI

The decorations part uses some thesauri to dynamically update its UI according to data being entered. The core thesaurus here is 📚 `cod-decoration-element-types`, required, which defines the types of decoration elements, such as initial pages, illustrations, headletters, paragraphematic signs, etc.

The UI structure is hierarchical:

- list of decorations:
  - edited decoration:
    - ID, name, features (📚 `cod-decoration-flags`), note, chronotopes, references, artists, list of elements:
      - edited element

In the edited elements, when the edited element type is selected from the list of element types:

- all the thesauri entries (except for `cod-decoration-type-hidden`, which is a settings thesaurus) are filtered according to the selected type. To this end, the IDs of these thesauri follow the syntax of hierarchical thesauri, e.g. `par.rubrication` is the entry for "rubrication" which must be displayed only when the element type is `par`.
- some areas of the UI are hidden according to the selected type. To this end, the 📚 `cod-decoration-type-hidden` thesaurus contains a list of identifiers from `cod-decoration-element-types`, each having as value a space-delimited list of tokens. In this thesaurus, each token represents a portion of the UI which should be hidden when that element type is selected. For instance, the paragraphematic type has ID `par` in the types thesaurus; in the hidden thesaurus, an entry has `par` as its ID, and `subject textRelation lineHeight` as its value. The value contains 3 UI portions to hide, each identified by a name.

The portions which can be hidden are:

- flags
- typologies
- subject
- colors
- gildings
- techniques
- tools
- positions
- lineHeight
- textRelation
- refSign

>⚠️ `artists.ids` was of type `AssertedId[]` before version 5.
