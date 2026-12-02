# ✦ Lumen — AI Image Upscaler

Upscayl-style image upscaling that runs **entirely in your browser**, powered by [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) and [ONNX Runtime Web](https://onnxruntime.ai/). Your images are never uploaded to any server.

## Features

- Real AI super-resolution (Real-ESRGAN), not simple pixel interpolation
- Three models: photo (best quality), general (fast), anime / illustration
- 2×, 3× and 4× scale (the 4× model runs first, then the result is downsampled for 2× / 3×, same approach as Upscayl)
- Export as PNG, JPG or WebP
- Before / after comparison slider
- WebGPU acceleration with automatic CPU (WASM) fallback
- Tiled processing to keep memory usage low on large images
- Models are cached in the browser after the first download
- Single static `index.html`, no build step, no backend

## Models

| Model | File | Size | Best for |
|-------|------|------|----------|
| Real-ESRGAN x4+ | `RealESRGAN_x4plus.onnx` | ~64 MB | Photos, best quality |
| General v3 | `realesr-general-x4v3.onnx` | ~5 MB | Everyday images, fast |
| Anime 6B | `RealESRGAN_x4plus_anime_6B.onnx` | see model repo | Anime, illustrations |

By default the site loads models from the Hugging Face repo [`relax123666/clearpic-models`](https://huggingface.co/relax123666/clearpic-models).

### Recommended: host the models yourself

A third-party download link can disappear, so it's safer to ship the models with your own repo. Download the `.onnx` files and place them in a `models/` folder:

```
.
├── index.html
├── README.md
└── models/
    ├── RealESRGAN_x4plus.onnx
    ├── realesr-general-x4v3.onnx
    └── RealESRGAN_x4plus_anime_6B.onnx
```

The site checks `/models/<file>` first and only falls back to Hugging Face if the file isn't found. Each file is under GitHub's 100 MB limit, so regular `git push` works.

## Deploy to Vercel

1. Push this repo to GitHub.
2. In [Vercel](https://vercel.com), click **Add New → Project** and import the repo.
3. Set **Framework Preset** to **Other**. Leave the build command and output directory empty.
4. Click **Deploy**.

That's it, no environment variables or server code required.

## Run locally

Any static file server works. For example:

```bash
npx serve .
# or
python3 -m http.server 8000
```

Then open the printed address in your browser. (Opening `index.html` directly with `file://` won't work because of browser fetch restrictions.)

## Browser support & performance

- **Best:** recent Chrome or Edge with WebGPU. Upscaling is fast on a decent GPU.
- **Fallback:** other browsers run on CPU (WASM). It works, but the x4+ model can be very slow on large images. Use the **General v3 (Fast)** model there.
- Output is capped at about 36 megapixels. Larger inputs are automatically reduced to fit browser memory.

## Troubleshooting

- **"Could not download the model":** add the `.onnx` files to the `models/` folder as described above.
- **Out of memory / tab crashes:** use a smaller image, a lower scale, or the Fast model.
- **Very slow:** your browser is probably using the CPU. Try Chrome or Edge and check that hardware acceleration is enabled.

## Tech stack

- Plain HTML, CSS and JavaScript
- [onnxruntime-web](https://www.npmjs.com/package/onnxruntime-web) (WebGPU + WASM)
- Real-ESRGAN ONNX exports

## Credits & licenses

- [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) by Xintao Wang et al., BSD-3-Clause
- ONNX exports of the Real-ESRGAN weights from [`relax123666/clearpic-models`](https://huggingface.co/relax123666/clearpic-models), BSD-3-Clause (format conversion only)
- [ONNX Runtime](https://github.com/microsoft/onnxruntime), MIT
- Inspired by [Upscayl](https://github.com/upscayl/upscayl)

```bibtex
@InProceedings{wang2021realesrgan,
  author    = {Xintao Wang and Liangbin Xie and Chao Dong and Ying Shan},
  title     = {Real-ESRGAN: Training Real-World Blind Super-Resolution with Pure Synthetic Data},
  booktitle = {International Conference on Computer Vision Workshops (ICCVW)},
  date      = {2021}
}
```
