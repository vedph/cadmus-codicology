# Cod Content Gap

A gap in the content of a manuscript. The gap is described with its start and end references using the standard citation convention for the work covered by the content. In each reference, the type is the gap type, and tag can be used to further qualify the gap like e.g. partial vs. complete. For instance, if a content for Dante's Commedia has a gap ranging from If.I 30 to If.I 35 where the first portion of I 30 is not missing, then the gap ranges from If.I 30 partial to If.I 35. In most cases the gap type is the same for both start and end, but it might happen that they differ e.g. for the damage type (e.g. burn vs. water). In most cases, gap types and tags are fed by thesauri `cod-content-gap-types` and `cod-content-gap-tags`.

- `start`\* (🧱 [`DocReference`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/doc-reference.md)): the reference to the start of the gap.
- `end`\* (🧱 [`DocReference`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/doc-reference.md)): the reference to the end of the gap.
