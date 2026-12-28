# CutoutBox

**Remove image backgrounds in your browser — free, private, no uploads.**

CutoutBox is a single-page web app that cuts the subject out of a photo using
an AI model that runs entirely on your device. Your images never leave your
computer: there is no server, no account, and no upload.

> **Live demo:** _coming soon — a public demo link will be added here._
>
> **Screenshot:** _a screenshot of the editor will be added here. Contributions
> welcome (see [ISSUES.md](ISSUES.md))._

## Features

- One-click AI background removal (people, products, animals)
- Upload by file picker, drag & drop, paste (Ctrl+V), or image URL
- Built-in sample photos to try instantly
- Editor: replace the background with transparency, solid colors, gradients,
  or your own uploaded background image
- Erase/restore brush with undo/redo for touch-ups
- Download as PNG, JPG, or WebP
- Works on desktop and mobile browsers
- Switch between English, Turkish and Arabic, including right-to-left layout
- Private by design: processing happens locally in the browser

## How it works

CutoutBox is plain HTML/CSS/JavaScript in `index.html`, with translations
in `locales.js`. No build step or framework is needed. Background removal uses the
[`@imgly/background-removal`](https://github.com/imgly/background-removal-js)
library, which runs an ISNet segmentation model in the browser via ONNX
Runtime Web (WebAssembly).

The model and wasm files are about **65 MB**, so they are **not committed to
this repository**. On first use they are downloaded from the library's CDN
and cached by the browser (Cache Storage), so later visits load them from
the device. If the AI model cannot load at all, CutoutBox falls back to a
basic border flood-fill remover so you still get a result on simple photos.

### Self-hosting the model (optional, for offline use)

1. Download the `@imgly/background-removal` data files (`resources.json`,
   model chunks, wasm) from the upstream project / npm package.
2. Place them under `assets/ai/`, with the bundled library at
   `assets/ai/imgly.bundle.js`.
3. Set `USE_LOCAL_MODEL = true` in `index.html`.

## Run it locally

Any static file server works:

```bash
git clone https://github.com/harryadler/cutoutbox.git
cd cutoutbox
python3 -m http.server 8000
# open http://localhost:8000
```

Opening `index.html` directly from disk (`file://`) may not work in every
browser because of module/CORS restrictions — use a local server.

## Tech

- Vanilla HTML, CSS, JavaScript (no build step)
- `@imgly/background-removal` 1.5.5 (ISNet quint8 model, ONNX Runtime Web)
- Canvas API for the editor, brush, and export

## Roadmap

- Batch processing for multiple images
- PWA support for installable, offline use
- WebGPU acceleration where available
- Automated tests

See [ISSUES.md](ISSUES.md) for ready-made starter issues.

## Contributing

Contributions are welcome — translations, bug fixes, accessibility
improvements, and features. Please read [CONTRIBUTING.md](CONTRIBUTING.md)
first. Good first issues are listed in [ISSUES.md](ISSUES.md).

## License

The CutoutBox code in this repository is released under the
[MIT License](LICENSE) © Talha Anwar.

**Important:** the background-removal library it uses,
`@imgly/background-removal`, is licensed separately under the
**GNU AGPL v3.0** by IMG.LY, and the AI model files are distributed under
that project's terms. The MIT license above covers only the CutoutBox code
in this repo, not the library or model. If you redistribute or build a
commercial service on this, review the AGPL obligations or obtain a
commercial license from IMG.LY. See
[imgly/background-removal-js](https://github.com/imgly/background-removal-js).
