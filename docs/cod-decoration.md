# Cod Decoration

A single decoration in a manuscript.

- `eid` (`string`): an identifier which can be arbitrarily assigned to this decoration.
- `name`\* (`string`): the human-friendly name of this decoration.
- `flags` (`string[]`): the features of the decoration which may or may not be present in it, like "original", "unitary", "complete", "has tips", etc.
- `chronotopes` (🧱 [`AssertedChronotope[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/asserted-chronotope.md)): the date/place indication(s) for this decoration.
- `artists` (🧱 [`CodDecorationArtist[]`](cod-decoration-artist.md)): the decoration's artist(s).
- `note` (`string`): an optional note.
- `references` (🧱 [`DocReference[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/doc-reference.md)): the optional references for this decoration.
- `elements` (🧱 [`CodDecorationElement[]`](cod-decoration-element.md)): the elements this decoration consists of.
