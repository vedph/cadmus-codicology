# Cod Sheet N Column Definition

Numbering on sheets in the table model of the sheet labels part.

Inherits all the properties of 🧱 [`CodSheetColumnDefinition`](cod-sheet-column-definition.md), and adds:

- `isPagination` (`boolean`): true if this numbering is a pagination, i.e. both sides of each sheet get a label.
- `isByScribe` (`boolean`): true if this numbering was provided by the scribe.
- `system`\* (`string`): the numbering system (e.g. Arabic, Roman, Latin alphabetic, etc.).
- `technique`\* (`string`): the technique.
- `position`\* (`string`): the position of labels in the page.
- `colors` (`string[]`): the color(s).
- `date` (🧱 [`HistoricalDate`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/historical-date.md)): the date.
- `canonicalRanges` (🧱 [`CodLocationRange[]`](cod-location-range.md)): the numbering ranges for which this column should be used as the canonical system to reference the pages in them. All the ranges not covered by canonical ranges of any of the N-columns will be assumed to be referenced via the default "natural" N-column.
