# Cod Edit

A textual edit operation in a manuscript.

- `eid` (`string`): the optional entity ID for this edit event.
- `type`\* (`string`): the edit type.
- `tag` (`string`): the tag.
- `authorIds` (🧱 [`AssertedCompositeId[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/asserted-composite-id.md)): the IDs of the author(s) of the edit.
- `techniques` (`string[]`): the edit technique(s).
- `language` (`string`): the text's language.
- `colors` (`string[]`): the color(s).
- `ranges`\* (🧱 [`CodLocationRange[]`](cod-location-range.md)): the ranges of locations affected by this edit event.
- `position` (`string`): the position relative to the page (e.g. top margin, bottom margin, etc.).
- `date` (🧱 [`HistoricalDate`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/historical-date.md)): the date.
- `description` (`string`): the description.
- `text` (`string`): the text.
- `references` (🧱 [`DocReference[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/doc-reference.md)): the references.
