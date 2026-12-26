# Cod Location

Location in a manuscript's sheet.

- `endleaf` (`CodLocationEndleaf`): the endleaf type: 0=no endleaf, 1=front cover endleaf, 2=front endleaf, 3=back endleaf, 4=back cover endleaf.
- `s` (`string`): the reference system. This starts with a-z or A-Z and then contains only letters a-z or A-Z, underscores, or digits 0-9. If not specified, the default reference system is assumed, which is determined by the convention adopted in the project.
- `n` (`int`): the ordinal sheet number (1-N).
- `rmn` (`boolean`): true if `n` is to be displayed as a Roman number.
- `sfx` (`string`): an optional suffix after `n` (e.g. "bis").
- `v` (`boolean`): true for verso, false for recto; when missing, the location refers to both sides, or the side is not specified.
- `c` (`string`): the column letter(s).
- `l` (`int`): the line number (1-N, 0 if not specified).
- `word` (`string`): the word we refer to. By scholarly convention, this is a word picked from the line so that it cannot be ambiguous, i.e. confused with other instances of the same word in its line.
