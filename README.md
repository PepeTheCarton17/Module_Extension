# ExtYomi URL Module

Optional URL resolver extension for
[ExtYomi Preview](https://github.com/PepeTheCarton17/ExtYomi_Extension_Player-Preview).

[Add repository](https://intradeus.github.io/http-protocol-redirector/?r=aniyomi://add-repo?url=https://raw.githubusercontent.com/PepeTheCarton17/Module_Extension/main) ·
[Source](https://github.com/PepeTheCarton17/ExtYomi_Extension_Player-Preview/tree/main/resolver)

## What is this?

`URL Module` is the optional GPL-3.0 extension behind ExtYomi's generic URL playback. It
resolves page links with **yt-dlp** and **gallery-dl**, returns a playable media URL, a playlist
of videos or a gallery with images, videos and optional music to ExtYomi, and downloads resolved
videos with its own bundled **FFmpeg**.

- Package: `com.pepethecarton17.extyomi.resolver`
- Version: `14.8.0` (extension lib 14)
- Runtime: yt-dlp + gallery-dl + FFmpeg + Python
- Normal anime extension: no launcher icon or standalone screen
- ExtYomi stays Apache-2.0; this extension is GPL-3.0.

## Add the repository

In ExtYomi: **Browse > Extensions > Anime extensions > Repositories > Add** and paste
(Anime repositories, not manga or novel ones). You can also open **More > Play URL**, paste any
URL and press **Abrir Extensiones**: ExtYomi adds this repository automatically and opens the
Anime extensions list, where **URL Module** appears under the **All** language.

```text
https://raw.githubusercontent.com/PepeTheCarton17/Module_Extension/main
```

Then install **URL Module** from the Extensions list. ExtYomi uses the normal extension
installer, so it installs and updates like any other anime extension. Version 14.8.0 is signed
with the ExtYomi Preview key (0.4.1+); if you come from an older Preview with a differently
signed URL Module installed, uninstall that old build once before installing 14.8.0. yt-dlp
updates itself from the extension service when the installed binary is missing or older than
30 days.

## Manual download

The universal APK is attached to the
[resolver-v14.8.0 release](https://github.com/PepeTheCarton17/ExtYomi_Extension_Player-Preview/releases/download/resolver-v14.8.0/extyomi-resolver-universal-release.apk)
(the APK is larger than GitHub's 100 MB per-file limit for repository contents). It is signed
with the ExtYomi Preview key; the matching fingerprint is in [`repo.json`](./repo.json).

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
- [FFmpeg](https://ffmpeg.org/) (GPL-3.0, via youtubedl-android ffmpeg package)
- [Python](https://www.python.org/) (PSF-2.0)

## Disclaimer

This project is not affiliated with any content provider. Only use it with content you have
the right to access. ExtYomi does not host or distribute media.
