# Cadmus Codicology

- [bindings](docs/cod-bindings.md)
- [contents](docs/cod-contents.md)
- [decorations](docs/cod-decorations.md)
- [edits](docs/cod-edits.md)
- [hands](docs/cod-hands.md)
- [layouts](docs/cod-layouts.md)
- [location ranges](docs/cod-location-ranges.md)
- [material](docs/cod-material-dsc.md)
- [sheet labels](docs/cod-sheet-labels.md)
- [shelfmarks](docs/cod-shelfmarks.md)
- [watermarks](docs/cod-watermarks.md)

This solution contains a number of Cadmus parts related to codicology, originally stemming from the *Itinera* project, but designed to be generic enough to be useful in other projects.

🐋 Before creating Docker images, ensure you have a buildx builder instance running that supports multi-arch and that you have run `buildnpub.ps1` publishing NuGet packages:

```sh
docker buildx create --use --name multi-arch-builder || docker buildx use multi-arch-builder
docker buildx inspect --bootstrap
```

Also, be sure to have run `buildnpub.ps1` for both local and remote NuGet feeds, so that the .NET CLI can restore all dependencies.

```sh
docker buildx build --platform linux/amd64,linux/arm64 -t vedph2020/cadmus-codicology-api:8.0.12 -t vedph2020/cadmus-codicology-api:latest --push .
```
