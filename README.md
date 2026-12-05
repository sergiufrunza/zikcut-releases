# ZikCut

A desktop app that turns long videos into short vertical clips with subtitles, and sends the ones you choose to your TikTok drafts, your YouTube channel or a Telegram chat through your own bot.

The app speaks English, Romanian and Russian: pick the language from the language button on the right of the top bar. Its built-in guide is in all three.

Website: https://zikcut.sergiu-frunza-com.workers.dev/

## Download

Always the newest version:

| Computer | File |
|---|---|
| Mac with Apple Silicon (M1 and newer) | [ZikCut-mac-apple-silicon.dmg](https://github.com/sergiufrunza/zikcut-releases/releases/latest/download/ZikCut-mac-apple-silicon.dmg) |
| Mac with Intel | [ZikCut-mac-intel.dmg](https://github.com/sergiufrunza/zikcut-releases/releases/latest/download/ZikCut-mac-intel.dmg) |
| Windows 10 / 11 (64-bit) | [ZikCut-windows-setup.exe](https://github.com/sergiufrunza/zikcut-releases/releases/latest/download/ZikCut-windows-setup.exe) |

Older versions: [Releases](https://github.com/sergiufrunza/zikcut-releases/releases).

Not sure which Mac you have? Apple menu → About This Mac: "Chip Apple M…" means Apple Silicon, "Processor Intel" means Intel.

## First launch

- **Mac:** open the .dmg and drag ZikCut to Applications. The first time, macOS says it could not verify ZikCut (the app is not signed by Apple yet): click **Done**, then open **System Settings → Privacy & Security**, scroll down to “ZikCut was blocked” and click **Open Anyway**, then **Open Anyway** again and enter your password. After that it opens normally.
- **Windows:** run the installer. If SmartScreen shows "Windows protected your PC", click **More info** → **Run anyway**.

To uninstall: on Mac, Help → Uninstall ZikCut; on Windows, Settings → Apps → ZikCut → Uninstall.

## License

ZikCut is free to download and use. © 2026 Sergiu Frunză. All rights reserved, except for the third-party components listed below, which keep their own licenses.

Use of the app is governed by the [Terms of Service](https://zikcut.sergiu-frunza-com.workers.dev/terms) and the [Privacy Policy](https://zikcut.sergiu-frunza-com.workers.dev/privacy).

This repository holds only the release files; the source code of ZikCut itself is not public.

## Third-party components

The app bundles the following software. Each is the work of its authors and is distributed under its own license.

### FFmpeg (GPL v3)

ZikCut runs FFmpeg as a separate program (`bin/ffmpeg` inside the app) to cut, encode and probe video. The bundled builds are configured with `--enable-gpl --enable-version3` and are licensed under the [GNU General Public License v3](https://www.gnu.org/licenses/gpl-3.0.txt) or later.

| Build | Version | Built by | Source code |
|---|---|---|---|
| Mac Intel | 9.1 | [Martin Riedl](https://ffmpeg.martin-riedl.de/) | [ffmpeg-9.1.tar.xz](https://ffmpeg.org/releases/ffmpeg-9.1.tar.xz), build scripts at [ffmpeg.martin-riedl.de](https://ffmpeg.martin-riedl.de/) |
| Mac Apple Silicon | 9.1 | [Martin Riedl](https://ffmpeg.martin-riedl.de/) | [ffmpeg-9.1.tar.xz](https://ffmpeg.org/releases/ffmpeg-9.1.tar.xz), build scripts at [ffmpeg.martin-riedl.de](https://ffmpeg.martin-riedl.de/) |
| Windows | 9.1 (essentials) | [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) | [ffmpeg-9.1.tar.xz](https://ffmpeg.org/releases/ffmpeg-9.1.tar.xz), build at [GyanD/codexffmpeg 9.1](https://github.com/GyanD/codexffmpeg/releases/tag/9.1) |

Each build's exact configuration is printed by `ffmpeg -version`. FFmpeg is a trademark of Fabrice Bellard. If any of these links stop working, open an issue in this repository and the corresponding source will be provided.

### Other components

| Component | Used for | License |
|---|---|---|
| [Python](https://www.python.org/) 3.12 | runtime | PSF License |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp), [yt-dlp-ejs](https://github.com/yt-dlp/ejs) | downloading YouTube videos | Unlicense (yt-dlp-ejs: Unlicense, MIT, ISC) |
| [QuickJS-ng](https://github.com/quickjs-ng/quickjs) 0.18 | YouTube JavaScript challenges | MIT |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper), [CTranslate2](https://github.com/OpenNMT/CTranslate2) | speech to text (Windows, Intel Mac) | MIT |
| [pywhispercpp](https://github.com/absadiki/pywhispercpp), [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | speech to text (Apple Silicon) | MIT |
| [Whisper](https://github.com/openai/whisper) models (downloaded on first use) | speech to text | MIT |
| [Silero VAD](https://github.com/snakers4/silero-vad) | finding speech | MIT |
| [ONNX Runtime](https://github.com/microsoft/onnxruntime) | running the speech and face models | MIT |
| [OpenCV](https://opencv.org/) (opencv-python-headless) | following the face | Apache 2.0 |
| [YuNet](https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet) face model | following the face | MIT |
| [PyAV](https://github.com/PyAV-Org/PyAV) | reading video | BSD 3-Clause (bundled FFmpeg libraries: LGPL) |
| [NumPy](https://numpy.org/) | waveform and image math | BSD 3-Clause |
| [Pillow](https://python-pillow.org/) | drawing subtitles | MIT-CMU |
| [pywebview](https://github.com/r0x0r/pywebview), [bottle](https://bottlepy.org/), [PyObjC](https://github.com/ronaldoussoren/pyobjc) (Mac) | app window | BSD 3-Clause, MIT, MIT |
| [google-auth](https://github.com/googleapis/google-auth-library-python), [google-auth-oauthlib](https://github.com/googleapis/google-auth-library-python-oauthlib), [oauthlib](https://github.com/oauthlib/oauthlib), [requests-oauthlib](https://github.com/requests/requests-oauthlib) | YouTube sign-in | Apache 2.0, Apache 2.0, BSD 3-Clause, ISC |
| [anthropic](https://github.com/anthropics/anthropic-sdk-python) | optional AI titles and descriptions | Apache 2.0 |
| [requests](https://github.com/psf/requests), [urllib3](https://github.com/urllib3/urllib3), httpx2, [certifi](https://github.com/certifi/python-certifi) | network | Apache 2.0, MIT, BSD 3-Clause, MPL 2.0 |
| [cryptography](https://github.com/pyca/cryptography) | secure connections | Apache 2.0 or BSD 3-Clause |
| [mutagen](https://github.com/quodlibet/mutagen) (used by yt-dlp) | media tags | GPL v2 or later |
| [huggingface_hub](https://github.com/huggingface/huggingface_hub), [tokenizers](https://github.com/huggingface/tokenizers) | downloading the speech models | Apache 2.0 |

Smaller Python libraries pulled in by the ones above (pydantic, anyio, idna, protobuf, psutil, tqdm and others) are under MIT, BSD, Apache 2.0, ISC, PSF or MPL 2.0 licenses, as stated on their PyPI pages.
