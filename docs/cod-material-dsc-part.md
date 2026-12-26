# Cod Material Dsc Part

Material description of the manuscript via its codicological units (defined as "a sample of folios or queries whose production can be regarded a unic operation, realised in the same conditions (place, time, technics)", Muzerelle 1985).

>Endleaves are described in [`CodSheetLabelsPart`](cod-sheet-labels-part.md).

🔑 `it.vedph.codicology.material-dsc`

- `units`\* (🧱 [`CodUnit[]`](cod-unit.md)): the codicological units in the manuscript.
- `palimpsests` (🧱 [`CodPalimpsest[]`](cod-palimpsest.md)): the palimpsest sheets in the manuscript.

## Thesauri

🎭 This editor supports role-dependent thesauri.

- `units.tag`: 📚 `cod-unit-tags`
- `units.material`: 📚 `cod-unit-materials`
- `units.format`: 📚 `cod-unit-formats`
- `units.state`: 📚 `cod-unit-states`
- `units.chronotopes.place.tag`: 📚 `chronotope-tags`
- `units.chronotopes.place.assertion.tag`: 📚 `assertion-tags`
- `units.chronotopes.place.assertion.references.type`: 📚 `doc-reference-types`
- `units.chronotopes.place.assertion.references.tag`: 📚 `doc-reference-tags`
- `units.chronotopes.date.tag`: 📚 `chronotope-tags`
- `units.chronotopes.date.assertion.tag`: 📚 `assertion-tags`
- `units.chronotopes.date.assertion.references.type`: 📚 `doc-reference-types`
- `units.chronotopes.date.assertion.references.tag`: 📚 `doc-reference-tags`
- `palimpsests.chronotope.place.tag`: 📚 `chronotope-tags`
- `palimpsests.chronotope.place.assertion.tag`: 📚 `assertion-tags`
- `palimpsests.chronotope.place.assertion.references.type`: 📚 `doc-reference-types`
- `palimpsests.chronotope.place.assertion.references.tag`: 📚 `doc-reference-tags`
- `palimpsests.chronotope.date.tag`: 📚 `chronotope-tags`
- `palimpsests.chronotope.date.assertion.tag`: 📚 `assertion-tags`
- `palimpsests.chronotope.date.assertion.references.type`: 📚 `doc-reference-types`
- `palimpsests.chronotope.date.assertion.references.tag`: 📚 `doc-reference-tags`

## Settings

Optional editor settings, under key `it.vedph.codicology.material-dsc` (or `it.vedph.codicology.material-dsc_ROLE` for a part with role `ROLE`):

- `lookupProviderOptions`: options for the lookup providers.
