# Cod Quire Description

Additional data about quires in [`CodSheetLabelsPart`](cod-sheet-labels-part.md). While you can add features and notes to each column's page (=cell) in the general table-like layout of the part, this class is meant to contain quire-specific data (thus valid for multiple pages), like features, notes for each quire, and a general note about all the quires.

- `features` (`string[]`): the features referred to all the quires.
- `note` (`string`): a note about all the quires.
- `scopedNotes` (`Dictionary<int, string>`): notes scoped to each single quire. The key is the 1-based index of the quire, while the value is the note text.
