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
