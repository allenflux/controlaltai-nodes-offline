# ControlAltAI Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [HiDream Resolution](#node-11) | `HiDreamResolutionNode` | 1 / 0 | `INT` · `STRING` · `IMAGE` |
| [Get Image Size Ratio](#node-12) | `GetImageSizeRatio` | 1 / 0 | `INT` · `STRING` |
| [Noise Plus Blend](#node-13) | `NoisePlusBlend` | 3 / 1 | `IMAGE` |
| [Perturbation Texture](#node-14) | `PerturbationTexture` | 7 / 2 | `IMAGE` |
| [Boolean Basic](#node-15) | `BooleanBasic` | 1 / 0 | `BOOLEAN` |
| [Boolean Reverse](#node-16) | `BooleanReverse` | 1 / 0 | `BOOLEAN` |
| [Choose Upscale Model](#node-17) | `ChooseUpscaleModel` | 3 / 0 | `UPSCALE_MODEL` |
| [Integer Settings](#node-18) | `IntegerSettings` | 1 / 0 | `INT` |
| [Integer Settings Advanced](#node-19) | `IntegerSettingsAdvanced` | 3 / 0 | `INT` |
| [Switch (Three Way)](#node-20) | `ThreeWaySwitch` | 1 / 3 | `*` |

<a name="node-11"></a>

### HiDream Resolution

Workflow ID `HiDreamResolutionNode` · Menu `ControlAltAI Nodes/HiDream`

![HiDream Resolution · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `resolution` | `COMBO` | Dropdown |
| Output 1 | `width` | `INT` | Integer |
| Output 2 | `height` | `INT` | Integer |
| Output 3 | `resolution` | `STRING` | Text |
| Output 4 | `preview` | `IMAGE` | Image batch |

This node can serve as a workflow output.

<a name="node-12"></a>

### Get Image Size Ratio

Workflow ID `GetImageSizeRatio` · Menu `ControlAltAI Nodes/Image`

![Get Image Size Ratio · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Output 1 | `width` | `INT` | Integer |
| Output 2 | `height` | `INT` | Integer |
| Output 3 | `ratio` | `STRING` | Text |

<a name="node-13"></a>

### Noise Plus Blend

Workflow ID `NoisePlusBlend` · Menu `ControlAltAI Nodes/Image`

![Noise Plus Blend · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `noise_scale` | `FLOAT` | 0.0 to 100.0 |
| Required | `blend_opacity` | `INT` | 0 to 100 |
| Optional | `mask` | `MASK` | Mask |
| Output 1 | `blended_image_output` | `IMAGE` | Image batch |
| Output 2 | `noise_output` | `IMAGE` | Image batch |

<a name="node-14"></a>

### Perturbation Texture

Workflow ID `PerturbationTexture` · Menu `ControlAltAI Nodes/Image`

![Perturbation Texture · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `noise_scale` | `FLOAT` | 0.0 to 1.0 |
| Required | `texture_strength` | `INT` | 0 to 100 |
| Required | `texture_type` | `COMBO` | Dropdown |
| Required | `frequency` | `FLOAT` | 0.2 to 5.0 |
| Required | `perturbation_factor` | `FLOAT` | 0.01 to 0.5 |
| Required | `use_mask` | `BOOLEAN` | Boolean |
| Optional | `mask` | `MASK` | Mask |
| Optional | `seed` | `INT` | Integer |
| Output 1 | `textured_image_output` | `IMAGE` | Image batch |
| Output 2 | `texture_layer` | `IMAGE` | Image batch |

<a name="node-15"></a>

### Boolean Basic

Workflow ID `BooleanBasic` · Menu `ControlAltAI Nodes/Logic`

![Boolean Basic · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `boolean` | `BOOLEAN` | Boolean |
| Output 1 | `BOOLEAN` | `BOOLEAN` | Boolean |

<a name="node-16"></a>

### Boolean Reverse

Workflow ID `BooleanReverse` · Menu `ControlAltAI Nodes/Logic`

![Boolean Reverse · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `boolean` | `BOOLEAN` | Boolean |
| Output 1 | `BOOLEAN` | `BOOLEAN` | Boolean |

<a name="node-17"></a>

### Choose Upscale Model

Workflow ID `ChooseUpscaleModel` · Menu `ControlAltAI Nodes/Logic`

![Choose Upscale Model · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `upscale_model_1` | `UPSCALE_MODEL` | — |
| Required | `upscale_model_2` | `UPSCALE_MODEL` | — |
| Required | `use_model_1` | `BOOLEAN` | Boolean |
| Output 1 | `upscale_model` | `UPSCALE_MODEL` | — |

<a name="node-18"></a>

### Integer Settings

Workflow ID `IntegerSettings` · Menu `ControlAltAI Nodes/Logic`

![Integer Settings · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `setting` | `BOOLEAN` | Boolean |
| Output 1 | `setting_value` | `INT` | Integer |

<a name="node-19"></a>

### Integer Settings Advanced

Workflow ID `IntegerSettingsAdvanced` · Menu `ControlAltAI Nodes/Logic`

![Integer Settings Advanced · wiring diagram](../docs-cn/art/node-019.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `setting_1` | `BOOLEAN` | Boolean |
| Required | `setting_2` | `BOOLEAN` | Boolean |
| Required | `setting_3` | `BOOLEAN` | Boolean |
| Output 1 | `setting_value` | `INT` | Integer |

<a name="node-20"></a>

### Switch (Three Way)

Workflow ID `ThreeWaySwitch` · Menu `ControlAltAI Nodes/Logic`

![Switch (Three Way) · wiring diagram](../docs-cn/art/node-020.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `selection_setting` | `INT` | 1 to 3 |
| Optional | `input_1` | `*` | Wildcard |
| Optional | `input_2` | `*` | Wildcard |
| Optional | `input_3` | `*` | Wildcard |
| Output 1 | `output` | `*` | Wildcard |

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)
