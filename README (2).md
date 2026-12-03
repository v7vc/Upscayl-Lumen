# ✦ Lumen — AI Image Upscaler

Upscayl-style image upscaling that runs **entirely in your browser**, powered by [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) and [ONNX Runtime Web](https://onnxruntime.ai/). Images are never uploaded to a server.

## Features

- Real AI super-resolution (Real-ESRGAN), not plain interpolation
- Three models: detailed photo, fast & clean photo (with light / medium / strong denoise), anime / illustration
- 2×, 3× and 4× output (the 4× network runs on every tile, then each tile is downsampled to the chosen scale, as Upscayl does)
- Batch queue: add many images, upscale them in one go, download one by one or all at once
- Before / after slider with scroll-wheel zoom and drag-to-pan for pixel-level inspection
- PNG, JPG or WebP export with a quality slider; transparency is preserved for PNG / WebP
- WebGPU acceleration with automatic CPU (WASM) fallback
- Tiled processing with adjustable tile size to control memory use
- Models are cached in the browser after the first download
- One static `index.html`: no build step, no backend

## Models

| Option in the UI | File | Size | Notes |
|---|---|---|---|
| Photo · Detailed | `realesrgan_x4plus_w16.onnx` | ~34 MB | Real-ESRGAN x4+ |
| Photo · Fast & clean (Light) | `realesr_general_wdn_x4v3.onnx` | ~5 MB | General v3, light denoise |
| Photo · Fast & clean (Medium) | `realesr_general_x4v3_dn50.onnx` | ~5 MB | General v3, medium denoise |
| Photo · Fast & clean (Strong) | `realesr_general_x4v3.onnx` | ~5 MB | General v3, strong denoise |
| Illustration · Anime | `realesrgan_x4plus_anime_6b_w16.onnx` | ~9 MB | Real-ESRGAN anime 6B |

These are browser-ready ONNX exports published by OpenPixels at [`openpixels-app/browser-models`](https://huggingface.co/openpixels-app/browser-models) (files there are never replaced). The `_w16` files store weights as float16 and compute in float32, which halves the download.

### Host the models yourself (recommended)

Copy the `.onnx` files you need into a `models/` folder. The site checks `/models/<file>` first and falls back to Hugging Face only if it isn't found.

```
.
├── index.html
├── README.md
└── models/
    ├── realesrgan_x4plus_w16.onnx
    ├── realesr_general_x4v3_dn50.onnx
    └── ...
```

Every file is far below GitHub's 100 MB limit.

## Deploy to Vercel

1. Push this repo to GitHub.
2. In Vercel: **Add New → Project**, import the repo.
3. Framework Preset: **Other**. Leave build command and output directory empty.
4. **Deploy**.

## Run locally

```bash
npx serve .
# or
python3 -m http.server 8000
```

Open the printed address (opening `index.html` via `file://` won't work).

## Performance

- Best on recent Chrome or Edge with WebGPU.
- Without WebGPU it runs on CPU (WASM): use **Photo · Fast & clean** and smaller images.
- Output is capped at about 64 megapixels; larger inputs are reduced automatically.

## Troubleshooting

- **"Could not download the model"**: add the `.onnx` file to `models/`.
- **Out of memory or a crashed tab**: lower the tile size under *Advanced*, pick a lower scale, or use the Fast model.
- **Very slow**: the browser is probably using the CPU; try Chrome / Edge with hardware acceleration on.

## Credits & licenses

- [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) — Xintao Wang et al., BSD-3-Clause
- ONNX conversions by [OpenPixels](https://huggingface.co/openpixels-app/browser-models) (each file keeps its upstream license)
- [ONNX Runtime](https://github.com/microsoft/onnxruntime) — MIT
- Inspired by [Upscayl](https://github.com/upscayl/upscayl) (AGPL-3.0). No Upscayl code is used in this project.

```bibtex
@InProceedings{wang2021realesrgan,
  author    = {Xintao Wang and Liangbin Xie and Chao Dong and Ying Shan},
  title     = {Real-ESRGAN: Training Real-World Blind Super-Resolution with Pure Synthetic Data},
  booktitle = {International Conference on Computer Vision Workshops (ICCVW)},
  date      = {2021}
}
```
