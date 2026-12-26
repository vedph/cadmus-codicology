# Cod Content

A single content unit in a manuscript.

- `eid` (`string`): an arbitrary ID assigned to this content to uniquely identify it.
- `workId` (🧱 [`AssertedCompositeId`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/asserted-composite-id.md)): the identifier of the work from some authority list.
- `ranges`\* (🧱 [`CodLocationRange[]`](cod-location-range.md)): the range(s) covered by this content in the manuscript.
- `states`\* (`string[]`): various features related to the unit's preservation state, like headless, crippled, etc.
- `author` (`string`): the author's conventional name. Usually this is specified when not setting `workId`.
- `title` (`string`): the work's conventional title. Usually this is specified when not setting `workId`.
- `location` (`string`): the location in the work, e.g. 12,34-78 for Iliad book 12 line 34-78.
- `claimedAuthor` (`string`): the author name as claimed in the unit.
- `claimedAuthorRanges` (🧱 [`CodLocationRange[]`](cod-location-range.md)): the location(s) of the author's name claim.
- `claimedTitle` (`string`): the work's title as claimed in the unit.
- `claimedTitleRanges` (🧱 [`CodLocationRange[]`](cod-location-range.md)): the location(s) of the work's title claim.
- `gaps` (🧱 [`CodContentGap[]`](cod-content-gap.md)): a set of optional gaps in this content.
- `tag` (`string`): a generic tag used to group or classify a content.
- `note` (`string`): a generic note.
- `incipit` (`string`): the incipit.
- `explicit` (`string`): the explicit.
- `annotations` (🧱 [`CodContentAnnotation[]`](cod-content-annotation.md)): annotations in this content.
