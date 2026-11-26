# Third-party components

The Stars Clique license applies to the proprietary application and its
documentation. The components below retain the rights in their own licenses.

| Component | Where to find its license and source |
| --- | --- |
| Python 3.14.5 | [CPython release and source](https://www.python.org/downloads/release/python-3145/). License text is installed at `runtime/LICENSE.txt`. |
| yt-dlp and yt-dlp-ejs | [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [yt-dlp-ejs](https://github.com/yt-dlp/ejs). Package notices are installed with their metadata. |
| Mutagen 1.48.1 | [PyPI source distribution](https://pypi.org/project/mutagen/1.48.1/#files) under GPL-2.0-or-later. The exact source archive is installed in `third-party-source` and attached to the release. |
| CustomTkinter, Pillow, tkinterdnd2 and other runtime packages | License files are installed in the corresponding packages and distribution metadata under `runtime/Lib/site-packages`. |
| FFmpeg 9.1 | The installer fetches the [Gyan essentials build](https://github.com/GyanD/codexffmpeg/releases/tag/9.1) separately. The upstream archive carries its own license and notices. |
| Deno 2.9.8 | The installer fetches the Windows x64 executable from the [official Deno release](https://github.com/denoland/deno/releases/tag/v2.9.8) separately. |

Stars Clique uses FFmpeg as a separate command-line process. The compiled VK
extractor is adapted from an [yt-dlp contribution](https://github.com/yt-dlp/yt-dlp/pull/17312)
and carries the Unlicense in its installed plugin directory.
