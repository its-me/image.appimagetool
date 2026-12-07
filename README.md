# appimagetool container images

[appimagetool](https://github.com/AppImage/appimagetool), the low-level tool to generate an AppImage from an existing AppDir, packaged as a multi-arch container image. Built on Alpine from the official release binaries, and rebuilt for every upstream release and continuous build.

## Usage

```
docker run --rm --device /dev/fuse --cap-add SYS_ADMIN -v "$PWD:/work" -w /work ghcr.io/its-me/appimagetool:latest appimagetool MyApp.AppDir MyApp.AppImage
```

## Tags

| Tag | Description |
|-----|-------------|
| `latest` | Latest appimagetool release |
| `<version>` | Specific appimagetool release (e.g. `1.9.1`) |
| `continuous` | Latest upstream [continuous build](https://github.com/AppImage/appimagetool/releases/tag/continuous) |
| `<commit>` | Continuous build of a specific upstream commit (e.g. `4919cc4`) |
| `YYMMDD` | Continuous build published on a given date (UTC, the day's last build, e.g. `261101`) |

## Platforms

`linux/amd64` · `linux/arm64` · `linux/arm/v7` · `linux/386`

## Registries

| Registry | Image |
|----------|-------|
| GitHub Container Registry | [`ghcr.io/its-me/appimagetool`](https://ghcr.io/its-me/appimagetool) |
| Docker Hub | [`1tsme/appimagetool`](https://hub.docker.com/r/1tsme/appimagetool) |
| Quay.io | [`quay.io/itsme/appimagetool`](https://quay.io/repository/itsme/appimagetool) |

## How it's built

- A daily check (00:00 UTC) dispatches the release workflow for every stable [appimagetool release](https://github.com/AppImage/appimagetool/releases) that has no tag in this repository yet, and for the upstream continuous build whenever its commit differs from the published `continuous` image
- The release workflow builds each platform, pushes it by digest to GHCR, assembles a multi-arch manifest, then copies it to Docker Hub and Quay.io
- The repository tag is created once the release is published everywhere, so a failed release is retried by the next check
- `latest` only moves when the built version is the newest upstream release

## License

[MIT](LICENSE)
