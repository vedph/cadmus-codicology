# Cod Sheet Column

A column in the table model of the sheet labels part.

- `id`\* (`string`): the column identifier.
- `value` (`string`): the value. This depends on the column type, and for quires it has a fixed syntax, like `N.S/T` where N=quire ordinal number, S=sheet number, T=total count of sheets in the quire. So, a quire sequence is like `1.1/4 1.1/4 1.2/4 1.2/4 1.3/4 1.3/4` etc. Also, it can stop before reaching the total when sheets are missing, or go beyond it when sheets were added (e.g. `2.3/4` or `2.5/4`).
- `features` (`string[]`): binary features attached to this column. The available features depend on the type of the column.
- `note` (`string`): the note.
