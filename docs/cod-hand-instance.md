# Cod Hand Instance

The description of a manuscript's hand instance.

- `scripts`\* (`string[]`): the script(s) types.
- `typologies`\* (`string[]`): the typologies.
- `colors` (`string[]`): the colors.
- `ranges`\* (🧱 [`CodLocationRange[]`](cod-location-range.md)): the ranges covered by this instance.
- `rank` (`short`): the confidence rank for this instance identification.
- `descriptionKey` (`string`): the description key. This is a link to a [`CodHandDescription`](cod-hand-description.md) in the scope of the same part.
- `chronotope` (🧱 [`AssertedChronotope`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/asserted-chronotope.md)): the place/time of this instance.
- `images` (🧱 [`CodImage[]`](cod-image.md)): the images.
- `note` (`string`): a generic note.
