# ControlAltAI Nodes

[简体中文](README.md) · English

## About

Prepare resolutions, masks, and sampling controls for FLUX and HiDream. Guide a FLUX composition with ControlNet and tune attention or noise blending.

**Features**

- Custom aspect ratios with dimension rounding via `divisible_by`
- Union ControlNet strength and scheduling controls
- Configurable attention settings for FLUX

<details>
<summary>Supported options for common parameters</summary>

- [Flux Resolution Calc](docs-en/ports-01.md#node-1) · `aspect_ratio`  
  `1:1 (Perfect Square)` · `2:3 (Classic Portrait)` · `3:4 (Golden Ratio)` · `3:5 (Elegant Vertical)` · `4:5 (Artistic Frame)` · `5:7 (Balanced Portrait)` · `5:8 (Tall Portrait)` · `7:9 (Modern Portrait)` · `9:16 (Slim Vertical)` · `9:19 (Tall Slim)` · `9:21 (Ultra Tall)` · `9:32 (Skyline)` · `3:2 (Golden Landscape)` · `4:3 (Classic Landscape)` · `5:3 (Wide Horizon)` · `5:4 (Balanced Frame)` · `7:5 (Elegant Landscape)` · `8:5 (Cinematic View)` · `9:7 (Artful Horizon)` · `16:9 (Panorama)` · `19:9 (Cinematic Ultrawide)` · `21:9 (Epic Ultrawide)` · `32:9 (Extreme Ultrawide)`

</details>

<a name="catalog"></a>

[Browse all 22 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Guide composition with a control image</summary>

1. Choose dimensions for the target aspect ratio.
2. Prepare a structural control image.
3. Apply the structural guidance.
4. Sample and check subject placement.

Nodes · [Flux Resolution Calc](docs-en/ports-01.md#node-1) · [Flux Union ControlNet Apply](docs-en/ports-01.md#node-3)

![Guide composition with a control image (Chinese diagram)](docs-cn/art/workflow.svg)

![Flux Resolution Calc wiring diagram](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Simplify an aspect ratio</summary>

The aspect ratio of a `96 × 64` image is reduced to its lowest terms.

Example node · [Get Image Size Ratio](docs-en/ports-02.md#node-12)

![Simplify an aspect ratio](docs-cn/art/node-012.svg)

</details>

## ComfyUI workflow

[Simplify an aspect ratio · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/119-aspect-ratio.json)

The preview should contain `3:2`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install controlaltai-nodes-offline@1.1.8 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Flux Union ControlNet Apply`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
