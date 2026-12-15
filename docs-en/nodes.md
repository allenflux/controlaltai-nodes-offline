# ControlAltAI Nodes · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<details>
<summary>Jump to a menu</summary>

- [ControlAltAI Nodes/Flux](#group-1) (3)
- [ControlAltAI Nodes/Flux Region](#group-2) (7)
- [ControlAltAI Nodes/HiDream](#group-3) (1)
- [ControlAltAI Nodes/Image](#group-4) (3)
- [ControlAltAI Nodes/Logic](#group-5) (7)
- [ControlAltAI Nodes/Utility](#group-6) (1)

</details>

<a name="group-1"></a>

### ControlAltAI Nodes/Flux

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Flux Resolution Calc](ports-01.md#node-1) | `FluxResolutionNode` | 4 / 1 | `INT` · `STRING` · `IMAGE` |
| [Flux Sampler](ports-01.md#node-2) | `FluxSampler` | 8 / 0 | `LATENT` |
| [Flux Union ControlNet Apply](ports-01.md#node-3) | `FluxUnionControlNetApply` | 8 / 0 | `CONDITIONING` · `VAE` |

<a name="group-2"></a>

### ControlAltAI Nodes/Flux Region

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Flux Attention Cleanup](ports-01.md#node-4) | `FluxAttentionCleanup` | 1 / 0 | `STRING` |
| [Flux Attention Control](ports-01.md#node-5) | `FluxAttentionControl` | 7 / 4 | `MODEL` · `CONDITIONING` |
| [Region Mask Conditioning](ports-01.md#node-6) | `RegionMaskConditioning` | 5 / 8 | `REGION` · `INT` · `IMAGE` |
| [Region Mask Generator](ports-01.md#node-7) | `RegionMaskGenerator` | 15 / 0 | `IMAGE` · `MASK` · `INT` … |
| [Region Mask Processor](ports-01.md#node-8) | `RegionMaskProcessor` | 6 / 4 | `MASK` · `BBOX` · `IMAGE` … |
| [Region Mask Validator](ports-01.md#node-9) | `RegionMaskValidator` | 5 / 4 | `MASK` · `BBOX` · `INT` … |
| [Region Overlay Visualizer](ports-01.md#node-10) | `RegionOverlayVisualizer` | 3 / 0 | `IMAGE` |

<a name="group-3"></a>

### ControlAltAI Nodes/HiDream

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [HiDream Resolution](ports-02.md#node-11) | `HiDreamResolutionNode` | 1 / 0 | `INT` · `STRING` · `IMAGE` |

<a name="group-4"></a>

### ControlAltAI Nodes/Image

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Get Image Size Ratio](ports-02.md#node-12) | `GetImageSizeRatio` | 1 / 0 | `INT` · `STRING` |
| [Noise Plus Blend](ports-02.md#node-13) | `NoisePlusBlend` | 3 / 1 | `IMAGE` |
| [Perturbation Texture](ports-02.md#node-14) | `PerturbationTexture` | 7 / 2 | `IMAGE` |

<a name="group-5"></a>

### ControlAltAI Nodes/Logic

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Boolean Basic](ports-02.md#node-15) | `BooleanBasic` | 1 / 0 | `BOOLEAN` |
| [Boolean Reverse](ports-02.md#node-16) | `BooleanReverse` | 1 / 0 | `BOOLEAN` |
| [Choose Upscale Model](ports-02.md#node-17) | `ChooseUpscaleModel` | 3 / 0 | `UPSCALE_MODEL` |
| [Integer Settings](ports-02.md#node-18) | `IntegerSettings` | 1 / 0 | `INT` |
| [Integer Settings Advanced](ports-02.md#node-19) | `IntegerSettingsAdvanced` | 3 / 0 | `INT` |
| [Switch (Three Way)](ports-02.md#node-20) | `ThreeWaySwitch` | 1 / 3 | `*` |
| [Switch (Two Way)](ports-03.md#node-21) | `TwoWaySwitch` | 1 / 2 | `*` |

<a name="group-6"></a>

### ControlAltAI Nodes/Utility

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Text Bridge](ports-03.md#node-22) | `TextBridge` | 1 / 1 | `STRING` |
