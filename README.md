# Video Upscaler API

A modular ComfyUI workflow for AI-based upscaling of images, PNG sequences, and video files.

## Contents

- **`upscaler.json`** — The ComfyUI workflow file. Drag it into ComfyUI to load.
- **`upscaler_documentation.pdf`** — Full documentation explaining how the workflow is structured, what each node does, and how to swap between input/output modes (single image / PNG sequence / video).

## Quick Start

1. Open ComfyUI.
2. Drag `upscaler.json` onto the canvas.
3. Make sure the upscale model file (default: `4x-UltraSharp.pth`) is present in `ComfyUI/models/upscale_models/`.
4. By default the workflow is wired for single-image upscaling — load an image into the **LoadImage** node and queue the prompt.
5. To switch to PNG sequence or video input, see the documentation PDF for the rewiring steps.

## Requirements

- ComfyUI
- An upscale model (e.g. `4x-UltraSharp.pth`) in `models/upscale_models/`
- For video input/output: the [ComfyUI-VideoHelperSuite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite) custom nodes (VHS\_*)

## Models — Where to Download

The workflow defaults to **`4x-UltraSharp.pth`**, but any ESRGAN-style upscale model in `.pth` format will work. Drop the downloaded file into:

```
ComfyUI/models/upscale_models/
```

Then select it in the **UpscaleModelLoader** node (node #1 in the workflow).

### Recommended model (default)

- **4x-UltraSharp** — sharp, general-purpose 4× upscaler
  [https://huggingface.co/lokCX/4x-Ultrasharp/blob/main/4x-UltraSharp.pth](https://huggingface.co/lokCX/4x-Ultrasharp/blob/main/4x-UltraSharp.pth)

### Other good options

- **RealESRGAN x4plus** — official Real-ESRGAN, good for photos
  [https://github.com/xinntao/Real-ESRGAN/releases](https://github.com/xinntao/Real-ESRGAN/releases)
- **4x NMKD-Siax 200k** — strong on detail recovery
  [https://openmodeldb.info/models/4x-NMKD-Siax-CX](https://openmodeldb.info/models/4x-NMKD-Siax-CX)
- **4x foolhardy Remacri** — softer, good for skin/film
  [https://openmodeldb.info/models/4x-Remacri](https://openmodeldb.info/models/4x-Remacri)

### Browse more

[OpenModelDB](https://openmodeldb.info/) is the community hub for ESRGAN-style upscale models — searchable and rated. Most models there are drop-in compatible with this workflow.

### Tips on choosing a model

- The `4x` / `2x` prefix is the upscale factor (4× = quadruples resolution).
- **Photo-realistic content** → RealESRGAN, Remacri.
- **Sharp/detailed content (CG, illustration)** → UltraSharp, Siax.
- **Faces/skin** → softer models like Remacri to avoid over-sharpening artifacts.
