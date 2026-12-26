# Cod Decoration Element

An element of a [`CodDecoration`](cod-decoration.md).

- `key` (`string`): the element's key, used when the element is also the parent of other elements. Its scope is limited to the part.
- `parentKey` (`string`): the parent element's key, used to group sub-elements under an element. Its scope is limited to the part.
- `type`\* (`string`): the element's type, like "pagina incipitaria", "pagina decorata", "illustrazione", "ornamentazione", "iniziali", etc.
- `tag` (`string`): a general-purpose tag.
- `flags`\* (`string[]`): the features of the element which may or may not be present in it, like "original", "unitary", "complete", "has tips", etc.
- `ranges`\* (🧱 [`CodLocationRange[]`](cod-location-range.md)): the ranges of locations this element spans for.
- `links` (🧱 [`AssertedCompositeId[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/asserted-composite-id.md)): links towards other entities like iconographies.
- `instanceCount` (`int`): the count of other instances of the same element which is described just once about its parent decoration, but occurs several times in other decorations of the same manuscript. When not used this is just 0.
- `typologies` (`string[]`): the typologies assigned to this element. These can be organized in sub-sets according to the element's `type`; for instance, for type "ornamentation" you would have typologies like "fregi", "cornici", "grottesche", "stemmi", etc.
- `subject` (`string`): the decoration subject, when applicable. For letters, it might be the letter itself.
- `colors` (`string[]`): the colors.
- `gildings` (`string[]`): the gilding types.
- `techniques` (`string[]`): the techniques.
- `tools` (`string[]`): the tools used for the element.
- `positions` (`string[]`): the position of the element relative to the page.
- `refSign` (`string`): the optional reference sign from some script, e.g. the letter corresponding to a decorated initial.
- `lineHeight` (`short`): the height of the element, measured in lines.
- `textRelation` (`string`): the relation of this element with the text.
- `description` (`string`): the element's description. Usually this is a rich text (Markdown).
- `images` (🧱 [`CodImage[]`](cod-image.md)): the list of images depicting this element.
- `references` (🧱 [`DocReference[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/doc-reference.md)): the list of document references for this element.
- `note` (`string`): an optional note.
