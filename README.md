# ExtYomi URL Module

Optional URL resolver extension for
[ExtYomi Preview](https://github.com/PepeTheCarton17/ExtYomi_Extension_Player-Preview).

[Add repository](https://intradeus.github.io/http-protocol-redirector/?r=aniyomi://add-repo?url=https://raw.githubusercontent.com/PepeTheCarton17/Module_Extension/main) ·
[Download APK](https://github.com/PepeTheCarton17/Module_Extension/raw/main/apk/url-module-14.2.0.apk) ·
[Source](https://github.com/PepeTheCarton17/ExtYomi_Extension_Player-Preview/tree/main/resolver)

## What is this?

`URL Module` is the optional GPL-3.0 extension behind ExtYomi's generic URL playback. It
resolves page links with **yt-dlp** and **gallery-dl** and returns either a playable media URL or
an image gallery (with optional music) to ExtYomi. It is not a site-specific extractor and
contains no per-site rules.

- Package: `com.pepethecarton17.extyomi.resolver`
- Version: `14.2.0` (extension lib 14)
- Runtime: yt-dlp + gallery-dl + Python (no FFmpeg binary bundled)
- ExtYomi stays Apache-2.0; this extension is GPL-3.0.

## Add the repository

In ExtYomi: **Browse → Extensions → Repositories → Add** and paste:

```text
https://raw.githubusercontent.com/PepeTheCarton17/Module_Extension/main
```

Then install **URL Module** from the Extensions list. ExtYomi uses the normal extension
installer, so the Android package installer asks for confirmation. Version 14.2.0 keeps the
signature of 14.1.6, so it updates in place. yt-dlp updates itself from the extension service
when the installed binary is missing or older than 30 days.

## Manual download

The universal APK is available at
[`apk/url-module-14.2.0.apk`](./apk/url-module-14.2.0.apk). It is signed with the ExtYomi
Preview key; the matching fingerprint is in [`repo.json`](./repo.json).

## Source

The source lives in the ExtYomi Preview repository:
[`resolver/`](https://github.com/PepeTheCarton17/ExtYomi_Extension_Player-Preview/tree/main/resolver).

## License

This extension is licensed under the **GNU General Public License v3.0**. See
[`LICENSE`](./LICENSE) and [`NOTICE`](./NOTICE).

It uses:

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) (Unlicense)
- [gallery-dl](https://github.com/mikf/gallery-dl) (GPL-2.0)
- [youtubedl-android](https://github.com/yausername/youtubedl-android) (GPL-3.0)
- [Python](https://www.python.org/) (PSF-2.0)

No FFmpeg binary is bundled; yt-dlp continues without it.

## Disclaimer

This project is not affiliated with any content provider. Only use it with content you have
the right to access. ExtYomi does not host or distribute media.
