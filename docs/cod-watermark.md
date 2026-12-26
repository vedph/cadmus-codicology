# Cod Watermark

A manuscript's watermark.

- `name`\* (`string`): the name.
- `sampleRange` (🧱 [`CodLocationRange`](cod-location-range.md)): the range of sheets used as a sample for this watermark.
- `ranges` (🧱 [`CodLocationRange[]`](cod-location-range.md)): the ranges covered by this watermark.
- `rangesAsQuire` (`boolean`): true if ranges refer to quires rather than sheets.
- `ids` (🧱 [`AssertedCompositeId[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/asserted-composite-id.md)): the watermark IDs, usually from repertories like Briquet (https://briquet-online.at) or Piccard (https://www.piccard-online.de/struktur.php).
- `size` (🧱 [`PhysicalSize`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/physical-size.md)): the size.
- `chronotopes` (🧱 [`AssertedChronotope[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/asserted-chronotope.md)): the dates and/or places for this watermark.
- `description` (`string`): a short description of this watermark.
