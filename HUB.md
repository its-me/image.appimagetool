<!-- appimagetool container images: tool to generate an AppImage from an existing AppDir -->

# appimagetool container images

[appimagetool](https://github.com/AppImage/appimagetool), the low-level tool to generate an AppImage from an existing AppDir, packaged as a multi-arch container image. Built on Alpine from the official release binaries, and rebuilt for every upstream release and continuous build.

Source: [github.com/its-me/image.appimagetool](https://github.com/its-me/image.appimagetool)

## Usage

```
docker run --rm --device /dev/fuse --cap-add SYS_ADMIN -v "$PWD:/work" -w /work 1tsme/appimagetool:latest appimagetool MyApp.AppDir MyApp.AppImage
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

## License

[MIT](https://github.com/its-me/image.appimagetool/blob/main/LICENSE)
