# Cod Content Annotation

An annotation in a [`CodContent`](cod-content.md).

- `type`\* (`string`): the annotation's type: rubric, preface, dedication, etc.
- `range`\* (🧱 [`CodLocationRange`](cod-location-range.md)): the range covered by this annotation.
- `features` (`string[]`): the features.
- `languages` (`string[]`): the language(s) used in the annotation's text. Usually these are codes from BCP 47, ISO 639, etc.
- `incipit`\* (`string`): the incipit.
- `explicit` (`string`): the optional explicit.
- `text` (`string`): the optional annotation's text.
- `note` (`string`): an optional note.
