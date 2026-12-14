# ControlAltAI Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `HiDreamResolutionNode`　·　菜单 `ControlAltAI Nodes/HiDream`

![HiDream Resolution · 接线图](art/node-011.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `resolution` | `COMBO` | 下拉选项 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |
| 输出 3 | `resolution` | `STRING` | 文本 |
| 输出 4 | `preview` | `IMAGE` | 图像批次 |

可作为工作流执行终点。

<a name="node-12"></a>

### Get Image Size Ratio

工作流标识 `GetImageSizeRatio`　·　菜单 `ControlAltAI Nodes/Image`

![Get Image Size Ratio · 接线图](art/node-012.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |
| 输出 3 | `ratio` | `STRING` | 文本 |

<a name="node-13"></a>

### Noise Plus Blend

工作流标识 `NoisePlusBlend`　·　菜单 `ControlAltAI Nodes/Image`

![Noise Plus Blend · 接线图](art/node-013.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `noise_scale` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `blend_opacity` | `INT` | 0 ～ 100 |
| 可选 | `mask` | `MASK` | 遮罩 |
| 输出 1 | `blended_image_output` | `IMAGE` | 图像批次 |
| 输出 2 | `noise_output` | `IMAGE` | 图像批次 |

<a name="node-14"></a>

### Perturbation Texture

工作流标识 `PerturbationTexture`　·　菜单 `ControlAltAI Nodes/Image`

![Perturbation Texture · 接线图](art/node-014.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `noise_scale` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `texture_strength` | `INT` | 0 ～ 100 |
| 必填 | `texture_type` | `COMBO` | 下拉选项 |
| 必填 | `frequency` | `FLOAT` | 0.2 ～ 5.0 |
| 必填 | `perturbation_factor` | `FLOAT` | 0.01 ～ 0.5 |
| 必填 | `use_mask` | `BOOLEAN` | 布尔值 |
| 可选 | `mask` | `MASK` | 遮罩 |
| 可选 | `seed` | `INT` | 整数 |
| 输出 1 | `textured_image_output` | `IMAGE` | 图像批次 |
| 输出 2 | `texture_layer` | `IMAGE` | 图像批次 |

<a name="node-15"></a>

### Boolean Basic

工作流标识 `BooleanBasic`　·　菜单 `ControlAltAI Nodes/Logic`

![Boolean Basic · 接线图](art/node-015.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `boolean` | `BOOLEAN` | 布尔值 |
| 输出 1 | `BOOLEAN` | `BOOLEAN` | 布尔值 |

<a name="node-16"></a>

### Boolean Reverse

工作流标识 `BooleanReverse`　·　菜单 `ControlAltAI Nodes/Logic`

![Boolean Reverse · 接线图](art/node-016.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `boolean` | `BOOLEAN` | 布尔值 |
| 输出 1 | `BOOLEAN` | `BOOLEAN` | 布尔值 |

<a name="node-17"></a>

### Choose Upscale Model

工作流标识 `ChooseUpscaleModel`　·　菜单 `ControlAltAI Nodes/Logic`

![Choose Upscale Model · 接线图](art/node-017.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `upscale_model_1` | `UPSCALE_MODEL` | — |
| 必填 | `upscale_model_2` | `UPSCALE_MODEL` | — |
| 必填 | `use_model_1` | `BOOLEAN` | 布尔值 |
| 输出 1 | `upscale_model` | `UPSCALE_MODEL` | — |

<a name="node-18"></a>

### Integer Settings

工作流标识 `IntegerSettings`　·　菜单 `ControlAltAI Nodes/Logic`

![Integer Settings · 接线图](art/node-018.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `setting` | `BOOLEAN` | 布尔值 |
| 输出 1 | `setting_value` | `INT` | 整数 |

<a name="node-19"></a>

### Integer Settings Advanced

工作流标识 `IntegerSettingsAdvanced`　·　菜单 `ControlAltAI Nodes/Logic`

![Integer Settings Advanced · 接线图](art/node-019.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `setting_1` | `BOOLEAN` | 布尔值 |
| 必填 | `setting_2` | `BOOLEAN` | 布尔值 |
| 必填 | `setting_3` | `BOOLEAN` | 布尔值 |
| 输出 1 | `setting_value` | `INT` | 整数 |

<a name="node-20"></a>

### Switch (Three Way)

工作流标识 `ThreeWaySwitch`　·　菜单 `ControlAltAI Nodes/Logic`

![Switch (Three Way) · 接线图](art/node-020.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `selection_setting` | `INT` | 1 ～ 3 |
| 可选 | `input_1` | `*` | 通配类型 |
| 可选 | `input_2` | `*` | 通配类型 |
| 可选 | `input_3` | `*` | 通配类型 |
| 输出 1 | `output` | `*` | 通配类型 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
