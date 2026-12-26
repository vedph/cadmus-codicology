# Cod Decoration Artist

Essential information about the artist of a [`CodDecoration`](cod-decoration.md).

- `eid` (`string`): the artist's entity ID.
- `type`\* (`string`): the type.
- `name`\* (`string`): the name.
- `ids` (🧱 [`AssertedCompositeId[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/asserted-composite-id.md)): the optional asserted IDs for this author.
- `styles` (🧱 [`CodDecorationArtistStyle[]`](cod-decoration-artist-style.md)): the styles.
- `elementKeys` (`string[]`): the element keys. These refer this artist to one or more specific elements of a decoration.
- `note` (`string`): an optional note.
