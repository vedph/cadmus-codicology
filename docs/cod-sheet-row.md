# Cod Sheet Row

A row in the table model of the sheet labels part.

- `id`\* (`string`): the row's identifier. This is the physical sheet number + `r`ecto or `v`erso. Endleaves are in brackets e.g. (...) for front endleaves and (/...) for back endleaves. An endleaf with N=0 is the endleaf internally attached to the book's cover (controguardia).
- `columns`\* (🧱 [`CodSheetColumn[]`](cod-sheet-column.md)): the columns in this row.
