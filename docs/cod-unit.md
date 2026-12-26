# Cod Unit

A manuscript's codicological unit ("a sample of folios or queries whose production can be regarded a unic operation, realised in the same conditions (place, time, technics)", Muzerelle 1985).

- `eid` (`string`): an arbitrary entity ID optionally assigned to this unit.
- `tag` (`string`): the optional tag used to classify or groups units.
- `material`\* (`string`): the unit's material.
- `format` (`string`): the format of this unit.
- `state` (`string`): the material state of this unit.
- `ranges`\* (🧱 [`CodLocationRange[]`](cod-location-range.md)): the range(s) covered by this unit in the manuscript.
- `chronotopes` (🧱 [`AssertedChronotope[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/asserted-chronotope.md)): places/dates assigned to this unit.
- `noGregory` (`boolean`): true if this unit does not follow Gregory's law (which determines that during the creation of the parchment quires the pages with the same side -hair/flesh- always touch).
- `note` (`string`): an optional note.
