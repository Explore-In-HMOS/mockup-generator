# Huawei Watch Mockup Generator

Static web tool that frames an app screenshot in a Huawei Watch device image. The user picks Smart (Huawei Watch 5 frame) or Lite (Watch Ultimate frame, a SportWatch (Lite Wearable) device), uploads a PNG or JPEG, sees the result on a canvas and downloads it as `framed.png`. Everything runs in the browser; nothing is uploaded. It is served with GitHub Pages at <https://explore-in-hmos.github.io/mockup-generator/>. This is not a DevEco project: there is no HarmonyOS code, SDK or build step. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Web page on GitHub Pages (`main` branch, repository root) |
| Language | One HTML file with inline CSS and vanilla JavaScript (Canvas 2D API); no framework, no dependencies, no build |
| Hosting | `https://explore-in-hmos.github.io/mockup-generator/` |
| Network | None; frames load from the same folder and the screenshot through `URL.createObjectURL` |

## Layout

| Path | Role |
|---|---|
| `index.html` | Whole app: device radios, file input, download button, canvas and the `render` logic |
| `watch.png` | Smart frame (`SMART_FRAME`) |
| `lite-watch.png` | Lite frame (`LITE_FRAME`) |
| `screenshots/smart.png`, `screenshots/lite.png` | README examples |

## How the framing works

- The canvas takes the frame's pixel size; the screenshot is clipped to a circle of diameter `min(width - 160, height - 160)`, centered and shifted left by `IMAGE_LEFT_PAD` (4 px).
- Both frames use the same circle math. A new frame image must have its round screen centered with an 80 px margin to the shorter edge, or the constants need a per-device value.
- Square screenshots fit best; others are stretched into the square.

## Run locally

- `python3 -m http.server` in the repository root, then open `http://127.0.0.1:8000/`. Use a server rather than opening the file: frames load with `crossOrigin`, which browsers can refuse on `file://`.
- Publishing is a push to `main`; Pages serves the root as is.

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS". Outside `sportwatch-*` repos refer to Lite devices as "SportWatch (Lite Wearable)".
- The first line of `README.md` is the catalog index note; keep it first.
- Keep it a single static page with relative asset paths so it works under the `/mockup-generator/` subpath.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
