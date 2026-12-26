# Cod Image

Generic metadata about an image depicting any relevant portion of a manuscript.

- `id`\* (`string`): the image identifier.
- `type`\* (`string`): the image type.
- `sourceId` (`string`): the image's source ID. This depends on the image source; e.g. in a file system it could just be the image's file path, or just a numeric value if image files are progressively numbered in a folder, etc.; for a web image it could be a URL; etc.
- `label` (`string`): the label.
- `copyright` (`string`): the copyright note.
