# poly-take-ffmpeg-kit

Source mirror for the LGPL-licensed parts of **ffmpeg-kit 8.1.7** as used by
[POLY TAKE Android](https://github.com/taliove/poly-take-android).

POLY TAKE Android is licensed under GPL-3.0-only and links ffmpeg-kit under
LGPL-3.0-or-later. This repository keeps our own copy of the corresponding
source so the download links in our releases do not depend on a third party
staying online.

## What belongs here

- The ffmpeg and ffmpeg-kit source releases corresponding to the 8.1.7 build
  we ship, unmodified, under `sources/`.
- The `configure` invocation and the enabled/disabled components we use, so the
  build can be reproduced.
- A short note per source archive: upstream origin URL, version, and the
  checksum of the archive as published upstream.

## What does not belong here

- Any POLY TAKE application code, artwork, fonts or recordings.
- Built binaries, AARs or APKs.
- Keys, passwords or signing material.

## Layout

```
sources/        upstream source archives, unmodified
build/          the configure line and component list we build with
NOTES.md        version, origin URL and checksum per archive
LICENSE         the license text that applies to the sources in this repo
```

This repository is maintained by the POLY TAKE release process.
