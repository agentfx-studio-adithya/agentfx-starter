# Credits and third-party licences

Agent FX Studio's own code, effect designs, presets, Studio app and guides are by Off Plan by Adithya and are
covered by [LICENSE.md](LICENSE.md). It is built on the open-source work below, with thanks. Each part keeps
its own licence; nothing in our licence limits your rights under these.

## Software installed by setup

Setup downloads these from their official source (PyPI) into your own `~/.agentfx/venv`. They are not
bundled in the Agent FX download.

| Component | What it does here | Licence |
|---|---|---|
| [MediaPipe](https://github.com/google-ai-edge/mediapipe) (Google) | finds the face and cuts the speaker out | Apache-2.0 |
| [OpenCV](https://opencv.org) (`opencv-python-headless`, plus `opencv-contrib-python` pulled in by MediaPipe) | image processing | Apache-2.0 |
| [NumPy](https://numpy.org) | maths on video frames | BSD-3-Clause |
| [Pillow](https://python-pillow.github.io) | drawing text and graphics | MIT-CMU (HPND) |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) (SYSTRAN) | word timings | MIT |
| [CTranslate2](https://github.com/OpenNMT/CTranslate2) | runs the speech model | MIT |
| [imageio-ffmpeg](https://github.com/imageio/imageio-ffmpeg) | supplies FFmpeg | BSD-2-Clause |
| [FFmpeg](https://ffmpeg.org) | reads and writes video and audio | LGPL-2.1+ / GPL-2.0+ (see below) |

They bring their own dependencies (for example ONNX Runtime, MIT; PyAV, BSD-3-Clause; Hugging Face Hub and
Tokenizers, Apache-2.0; Matplotlib, PSF-based; sounddevice, MIT), each under its own licence. To see the
licence of anything installed: `~/.agentfx/venv/bin/python -m pip show <name>` (Windows:
`%USERPROFILE%\.agentfx\venv\Scripts\python.exe -m pip show <name>`).

**FFmpeg.** We don't ship FFmpeg. The `imageio-ffmpeg` package that setup downloads from PyPI contains a
ready-made FFmpeg program, built by the imageio project; that build may include GPL components. FFmpeg's
licence and legal notes: https://ffmpeg.org/legal.html. Build details and sources:
https://github.com/imageio/imageio-ffmpeg and https://github.com/imageio/imageio-binaries.

## Models downloaded on first run

Downloaded once into `~/.agentfx/models`; not bundled in the Agent FX download.

| Model | Source | Licence |
|---|---|---|
| BlazeFace short-range face detector | Google MediaPipe models (storage.googleapis.com/mediapipe-models) | Apache-2.0 |
| Selfie segmenter | Google MediaPipe models | Apache-2.0 |
| Whisper "small" speech model, CTranslate2 version (`Systran/faster-whisper-small`) | Hugging Face | MIT (Whisper weights by OpenAI, MIT) |

## Fonts (in `library/fonts`)

All under the [SIL Open Font License 1.1](https://openfontlicense.org). The full licence text for each family
sits next to the font files (`OFL-*.txt`). The fonts may be used in your videos, including commercially.

| Font | Copyright | Licence file |
|---|---|---|
| Anton | The Anton Project Authors | `OFL-Anton.txt` |
| Bebas Neue | Dharma Type | `OFL-BebasNeue.txt` |
| DM Serif Display | Adobe; Google LLC (see licence file) | `OFL-DMSerifDisplay.txt` |
| Poppins | The Poppins Project Authors (Indian Type Foundry) | `OFL-Poppins.txt` |

## Sound effects (in `library/sfx`)

Our own sound effects, generated with [earshot](https://github.com/Leonxlnx/earshot) (MIT licence), whose
sound models are built from public-domain (CC0) recordings. The finished sounds are part of Agent FX and covered by [LICENSE.md](LICENSE.md):
use them in your videos, don't redistribute the files.

## Map data (map effects)

- Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, available under the
  Open Database License (ODbL 1.0). The map pictures are our own rendering of that data.
  **When you publish a video that uses a map effect, credit "© OpenStreetMap contributors"** in the video or
  in its caption.
- Country and emirate outlines from [Natural Earth](https://www.naturalearthdata.com) (public domain).

No real map tiles, satellite imagery, developer logos or stock footage are included.
