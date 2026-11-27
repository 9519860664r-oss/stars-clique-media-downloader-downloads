<p align="center"><img src="images/bolt.png" width="76" alt="Stars Clique bolt"></p>

# Stars Clique Media Downloader

Save audio and video from YouTube, SoundCloud, TikTok, Instagram and VK. Drop a
local file into the same window to convert it. Free for personal use on Windows.

[Download EN installer](https://github.com/9519860664r-oss/stars-clique-media-downloader-downloads/releases/download/v3.0.0-preview.14/Stars-Clique-Media-Downloader-3.0.0-preview.14-EN-Setup.exe) · [Illustrated guide (PDF)](https://github.com/9519860664r-oss/stars-clique-media-downloader-downloads/releases/download/v3.0.0-preview.14/Stars-Clique-User-Guide-EN.pdf) · [Русский](README.ru.md)

![Stars Clique in link download mode](images/download-en.png)

## Download or convert

| Format | Output |
| --- | --- |
| **MP3** | 128–320 kbps from the best available audio. Title, artist and embedded cover art when supplied. |
| **WAV** | Audio with available tags and a separate JPG cover. |
| **MP4** | Video with audio, verified with ffprobe. |

Paste a link, choose the format and select **Download**. The main window also
has playlist and cover toggles, a folder picker, progress, an activity log
and cancellation. **Accounts** opens a dedicated Edge profile for posts your
account can access.

Right-click a format or select the gear to open its settings. WAV offers PCM
bit depth, 32-bit float and sample rate. MP3 offers bitrate, and MP4 offers a
resolution limit and H.264/AAC compatibility mode. The app remembers your
choices for downloads and desktop conversions.

![WAV bit depth and sample rate in the format settings panel](images/settings-en.png)

For a file from your PC, drag it onto the input or select **File**. In the
example below, an MP4 becomes a WAV and the MP4 option is dimmed.

![Stars Clique converting a local MP4 to WAV](images/convert-en.png)

## Install

Windows 10 or 11 (x64). Setup downloads FFmpeg and Deno from their official
sources and verifies their SHA-256 hashes, so an internet connection is
required during installation. The installer creates a Start menu shortcut.
The binaries are unsigned. See the [release and checksums](https://github.com/9519860664r-oss/stars-clique-media-downloader-downloads/releases/tag/v3.0.0-preview.14).

Download only media you are authorized to save. The app is available for
personal, noncommercial use under the [Stars Clique license](LICENSE.txt).
See [third-party notices](THIRD_PARTY_NOTICES.md) for the components' licenses.
