# Cod Sheet Column Definition

Base class for sheet columns definitions.

- `id`\* (`string`): the identifier. This conventionally starts with a prefix defining the column's type: `q`=quires, `n`=numbering, `c`=catchwords, `s`=quire signatures, `r`=quire register signatures; this letter is typically followed by a name after a dot, unless the column is to be treated as the default for its type. For instance, `n.roman-endleaf` is a numbering system, while `q` is the (unique and thus default) quires description.
- `rank` (`short`): the rank. This is used to define the main column among columns of the same type, if any. For instance, we might have two different numbering systems, one treated as the main one and thus e.g. having rank=1, and another with rank=2. Should both systems have the same relevance, they would have the same rank.
- `links` (🧱 [`AssertedCompositeId[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/asserted-composite-id.md)): links to some other entities, e.g. a figurative element for decorated labels.
- `note` (`string`): a generic short note.
