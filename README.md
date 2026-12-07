# Copyparty for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Copyparty](https://github.com/9001/copyparty) — a file-sharing server: browse, download and
upload files from any browser, with thumbnails for images, audio
and video — for TerraMaster NAS devices running TOS 7.0+.

Single container, no database server of its own. Packaged from the
official Copyparty Docker image on Docker Hub, `ac` edition
(Pillow + FFmpeg: image/audio/video thumbnails, audio transcoding,
better media tags), the edition the upstream Docker README
recommends (MIT License). By default the shared folder is served
read-write to anyone with no login (upstream default, disclosed in
the listing text); accounts can be added with a `copyparty.conf`
in the cfg folder.

## Package contents

The submitted package (`copyparty-fe2131art.tar.gz`, attached to this
repository's Releases) follows the TOS 7 Application Development
Guide, Chapter 9 (Docker Development) and contains exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `copyparty-fe2131art.lang` | Multilingual listing text (26 languages) |
| `copyparty-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`copyparty/ac:1.20.29` (multi-architecture: `linux/amd64` +
`linux/arm64`), pinned to a fixed version tag. The image ships no
healthcheck of its own, so the compose adds one: a `wget` probe of
`/` (the image is Alpine-based, so busybox `wget` is available).

Web UI port: **18108** (host) → 3923 (container). The package mounts
two folders: the TOS data folder as the shared folder (`/w`, where
uploads land) and a cfg folder (`/cfg`, for an optional
`copyparty.conf` and the sessions database). The compose sets
`user: "1000:1000"` (the upstream Docker README documents
`docker run -u 1000`). The compose command `-v .::rw` is required:
without it the image's Docker failsafe disables all read access
and every request answers 500.

## Rebuilding

`build_packages.py` rebuilds the dual-architecture packages from
`src/copyparty/` (same builder the upstream packaging used):

```sh
python3 build_packages.py [--publisher "Developer Name"]
```

The build is deterministic: rebuilding the same sources reproduces
the same sha256 for both archives.
