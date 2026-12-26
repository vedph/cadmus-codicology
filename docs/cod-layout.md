# Cod Layout

Manuscript's layout.

- `sample` (🧱 [`CodLocation`](cod-location.md)): the sheet used as a sample for this layout.
- `ranges`\* (🧱 [`CodLocationRange[]`](cod-location-range.md)): the ranges covered by this layout.
- `formula` (`string`): the optional [codicological layout formula](https://github.com/vedph/cod-layout-view). This is usually also reflected by `dimensions`.
- `dimensions` (🧱 [`PhysicalDimension[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/physical-dimension.md)): the dimensions.
- `rulingTechniques` (`string[]`): the ruling technique(s).
- `derolez` (`string`): the Derolez classification.
- `pricking` (`string`): the pricking type.
- `columnCount`\* (`int`): the columns count.
- `counts` (🧱 [`DecoratedCount[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/decorated-count.md)): the counts and/or description about any desired property, with different levels of precision: for instance, you might have rowMinCount, rowMaxCount, lineCount, approxLineCount, lineMinCount, lineMaxCount, prickCount, etc.; for descriptions, you might have columns, direction, blanks, ruling, execution, etc., eventually with a count (which might represent an average, or the most frequent value, etc.).
- `tag` (`string`): an optional tag.
- `note` (`string`): an optional note.
