# ControlAltAI-Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Flux Resolution Calc](#node-1) | `FluxResolutionNode` | 4 / 1 | `INT` · `STRING` · `IMAGE` |
| [Flux Sampler](#node-2) | `FluxSampler` | 8 / 0 | `LATENT` |
| [Flux Union ControlNet Apply](#node-3) | `FluxUnionControlNetApply` | 8 / 0 | `CONDITIONING` · `VAE` |
| [Flux Attention Cleanup](#node-4) | `FluxAttentionCleanup` | 1 / 0 | `STRING` |
| [Flux Attention Control](#node-5) | `FluxAttentionControl` | 7 / 4 | `MODEL` · `CONDITIONING` |
| [Region Mask Conditioning](#node-6) | `RegionMaskConditioning` | 5 / 8 | `REGION` · `INT` · `IMAGE` |
| [Region Mask Generator](#node-7) | `RegionMaskGenerator` | 15 / 0 | `IMAGE` · `MASK` · `INT` … |
| [Region Mask Processor](#node-8) | `RegionMaskProcessor` | 6 / 4 | `MASK` · `BBOX` · `IMAGE` … |
| [Region Mask Validator](#node-9) | `RegionMaskValidator` | 5 / 4 | `MASK` · `BBOX` · `INT` … |
| [Region Overlay Visualizer](#node-10) | `RegionOverlayVisualizer` | 3 / 0 | `IMAGE` |

<a name="node-1"></a>

### Flux Resolution Calc

工作流标识 `FluxResolutionNode`　·　菜单 `ControlAltAI Nodes/Flux`

```mermaid
flowchart LR
    N["Flux Resolution Calc"]
    A["megapixel · COMBO<br/>aspect_ratio · COMBO<br/>divisible_by · COMBO<br/>custom_ratio · BOOLEAN"] -->|必填| N
    B["custom_aspect_ratio · STRING"] -->|可选| N
    N -->|输出| Z["width · INT<br/>height · INT<br/>resolution · STRING<br/>preview · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `megapixel` | `COMBO` | 下拉选项 |
| 必填 | `aspect_ratio` | `COMBO` | 下拉选项 |
| 必填 | `divisible_by` | `COMBO` | 下拉选项 |
| 必填 | `custom_ratio` | `BOOLEAN` | 布尔值 |
| 可选 | `custom_aspect_ratio` | `STRING` | 文本 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |
| 输出 3 | `resolution` | `STRING` | 文本 |
| 输出 4 | `preview` | `IMAGE` | 图像批次 |

可作为工作流执行终点。

<a name="node-2"></a>

### Flux Sampler

工作流标识 `FluxSampler`　·　菜单 `ControlAltAI Nodes/Flux`

```mermaid
flowchart LR
    N["Flux Sampler"]
    A["model · MODEL<br/>conditioning · CONDITIONING<br/>latent_image · LATENT<br/>sampler_name · COMBO<br/>另有 4 项"] -->|必填| N
    N -->|输出| Z["latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 必填 | `sampler_name` | `COMBO` | 下拉选项 |
| 必填 | `scheduler` | `COMBO` | 下拉选项 |
| 必填 | `steps` | `INT` | 1 ～ 10000 |
| 必填 | `denoise` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `noise_seed` | `INT` | 整数 |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-3"></a>

### Flux Union ControlNet Apply

工作流标识 `FluxUnionControlNetApply`　·　菜单 `ControlAltAI Nodes/Flux`

```mermaid
flowchart LR
    N["Flux Union ControlNet Apply"]
    A["conditioning · CONDITIONING<br/>control_net · CONTROL_NET<br/>image · IMAGE<br/>union_controlnet_type · COMBO<br/>另有 4 项"] -->|必填| N
    N -->|输出| Z["CONDITIONING<br/>VAE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `control_net` | `CONTROL_NET` | 控制网络 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `union_controlnet_type` | `COMBO` | 下拉选项 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |
| 输出 2 | `VAE` | `VAE` | 图像编解码器 |

<a name="node-4"></a>

### Flux Attention Cleanup

工作流标识 `FluxAttentionCleanup`　·　菜单 `ControlAltAI Nodes/Flux Region`

```mermaid
flowchart LR
    N["Flux Attention Cleanup"]
    A["any_input · *"] -->|必填| N
    N -->|输出| Z["message · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `any_input` | `*` | 通配类型 |
| 输出 1 | `message` | `STRING` | 文本 |

<a name="node-5"></a>

### Flux Attention Control

工作流标识 `FluxAttentionControl`　·　菜单 `ControlAltAI Nodes/Flux Region`

```mermaid
flowchart LR
    N["Flux Attention Control"]
    A["model · MODEL<br/>condition · CONDITIONING<br/>latent_dimensions · LATENT<br/>region1 · REGION<br/>另有 3 项"] -->|必填| N
    B["region2 · REGION<br/>feather_radius2 · FLOAT<br/>region3 · REGION<br/>feather_radius3 · FLOAT"] -->|可选| N
    N -->|输出| Z["model · MODEL<br/>conditioning · CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `condition` | `CONDITIONING` | 条件数据 |
| 必填 | `latent_dimensions` | `LATENT` | 潜空间样本 |
| 必填 | `region1` | `REGION` | — |
| 必填 | `number_of_regions` | `INT` | 1 ～ 3 |
| 必填 | `enabled` | `BOOLEAN` | 布尔值 |
| 必填 | `feather_radius1` | `FLOAT` | 0.0 ～ 100.0 |
| 可选 | `region2` | `REGION` | — |
| 可选 | `feather_radius2` | `FLOAT` | 0.0 ～ 100.0 |
| 可选 | `region3` | `REGION` | — |
| 可选 | `feather_radius3` | `FLOAT` | 0.0 ～ 100.0 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |
| 输出 2 | `conditioning` | `CONDITIONING` | 条件数据 |

<a name="node-6"></a>

### Region Mask Conditioning

工作流标识 `RegionMaskConditioning`　·　菜单 `ControlAltAI Nodes/Flux Region`

```mermaid
flowchart LR
    N["Region Mask Conditioning"]
    A["mask1 · MASK<br/>bbox1 · BBOX<br/>conditioning1 · CONDITIONING<br/>number_of_regions · INT<br/>另有 1 项"] -->|必填| N
    B["mask2 · MASK<br/>bbox2 · BBOX<br/>conditioning2 · CONDITIONING<br/>strength2 · FLOAT<br/>另有 4 项"] -->|可选| N
    N -->|输出| Z["region1 · REGION<br/>region2 · REGION<br/>region3 · REGION<br/>region_count · INT<br/>另有 1 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask1` | `MASK` | 遮罩 |
| 必填 | `bbox1` | `BBOX` | — |
| 必填 | `conditioning1` | `CONDITIONING` | 条件数据 |
| 必填 | `number_of_regions` | `INT` | 1 ～ 3 |
| 必填 | `strength1` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `mask2` | `MASK` | 遮罩 |
| 可选 | `bbox2` | `BBOX` | — |
| 可选 | `conditioning2` | `CONDITIONING` | 条件数据 |
| 可选 | `strength2` | `FLOAT` | 0.0 ～ 10.0 |
| 可选 | `mask3` | `MASK` | 遮罩 |
| 可选 | `bbox3` | `BBOX` | — |
| 可选 | `conditioning3` | `CONDITIONING` | 条件数据 |
| 可选 | `strength3` | `FLOAT` | 0.0 ～ 10.0 |
| 输出 1 | `region1` | `REGION` | — |
| 输出 2 | `region2` | `REGION` | — |
| 输出 3 | `region3` | `REGION` | — |
| 输出 4 | `region_count` | `INT` | 整数 |
| 输出 5 | `preview_image` | `IMAGE` | 图像批次 |

<a name="node-7"></a>

### Region Mask Generator

工作流标识 `RegionMaskGenerator`　·　菜单 `ControlAltAI Nodes/Flux Region`

```mermaid
flowchart LR
    N["Region Mask Generator"]
    A["width · INT<br/>height · INT<br/>number_of_regions · INT<br/>region1_x1 · FLOAT<br/>另有 11 项"] -->|必填| N
    N -->|输出| Z["colored_regions_image · IMAGE<br/>bbox_preview · IMAGE<br/>mask1 · MASK<br/>mask2 · MASK<br/>另有 5 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `width` | `INT` | 整数 |
| 必填 | `height` | `INT` | 整数 |
| 必填 | `number_of_regions` | `INT` | 1 ～ 3 |
| 必填 | `region1_x1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `region1_y1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `region1_x2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `region1_y2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `region2_x1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `region2_y1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `region2_x2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `region2_y2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `region3_x1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `region3_y1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `region3_x2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `region3_y2` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `colored_regions_image` | `IMAGE` | 图像批次 |
| 输出 2 | `bbox_preview` | `IMAGE` | 图像批次 |
| 输出 3 | `mask1` | `MASK` | 遮罩 |
| 输出 4 | `mask2` | `MASK` | 遮罩 |
| 输出 5 | `mask3` | `MASK` | 遮罩 |
| 输出 6 | `number_of_regions` | `INT` | 整数 |
| 输出 7 | `bbox1` | `BBOX` | — |
| 输出 8 | `bbox2` | `BBOX` | — |
| 输出 9 | `bbox3` | `BBOX` | — |

<a name="node-8"></a>

### Region Mask Processor

工作流标识 `RegionMaskProcessor`　·　菜单 `ControlAltAI Nodes/Flux Region`

```mermaid
flowchart LR
    N["Region Mask Processor"]
    A["mask1 · MASK<br/>bbox1 · BBOX<br/>blur_radius · INT<br/>threshold · FLOAT<br/>另有 2 项"] -->|必填| N
    B["mask2 · MASK<br/>bbox2 · BBOX<br/>mask3 · MASK<br/>bbox3 · BBOX"] -->|可选| N
    N -->|输出| Z["processed_mask1 · MASK<br/>processed_bbox1 · BBOX<br/>processed_mask2 · MASK<br/>processed_bbox2 · BBOX<br/>另有 4 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask1` | `MASK` | 遮罩 |
| 必填 | `bbox1` | `BBOX` | — |
| 必填 | `blur_radius` | `INT` | 0 ～ 32 |
| 必填 | `threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `feather_edges` | `BOOLEAN` | 布尔值 |
| 必填 | `number_of_regions` | `INT` | 1 ～ 3 |
| 可选 | `mask2` | `MASK` | 遮罩 |
| 可选 | `bbox2` | `BBOX` | — |
| 可选 | `mask3` | `MASK` | 遮罩 |
| 可选 | `bbox3` | `BBOX` | — |
| 输出 1 | `processed_mask1` | `MASK` | 遮罩 |
| 输出 2 | `processed_bbox1` | `BBOX` | — |
| 输出 3 | `processed_mask2` | `MASK` | 遮罩 |
| 输出 4 | `processed_bbox2` | `BBOX` | — |
| 输出 5 | `processed_mask3` | `MASK` | 遮罩 |
| 输出 6 | `processed_bbox3` | `BBOX` | — |
| 输出 7 | `preview_image` | `IMAGE` | 图像批次 |
| 输出 8 | `region_count` | `INT` | 整数 |

<a name="node-9"></a>

### Region Mask Validator

工作流标识 `RegionMaskValidator`　·　菜单 `ControlAltAI Nodes/Flux Region`

```mermaid
flowchart LR
    N["Region Mask Validator"]
    A["mask1 · MASK<br/>bbox1 · BBOX<br/>number_of_regions · INT<br/>min_region_size · INT<br/>另有 1 项"] -->|必填| N
    B["mask2 · MASK<br/>bbox2 · BBOX<br/>mask3 · MASK<br/>bbox3 · BBOX"] -->|可选| N
    N -->|输出| Z["valid_mask1 · MASK<br/>valid_bbox1 · BBOX<br/>valid_mask2 · MASK<br/>valid_bbox2 · BBOX<br/>另有 6 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask1` | `MASK` | 遮罩 |
| 必填 | `bbox1` | `BBOX` | — |
| 必填 | `number_of_regions` | `INT` | 1 ～ 3 |
| 必填 | `min_region_size` | `INT` | 32 ～ 512 |
| 必填 | `max_overlap` | `FLOAT` | 0.0 ～ 0.5 |
| 可选 | `mask2` | `MASK` | 遮罩 |
| 可选 | `bbox2` | `BBOX` | — |
| 可选 | `mask3` | `MASK` | 遮罩 |
| 可选 | `bbox3` | `BBOX` | — |
| 输出 1 | `valid_mask1` | `MASK` | 遮罩 |
| 输出 2 | `valid_bbox1` | `BBOX` | — |
| 输出 3 | `valid_mask2` | `MASK` | 遮罩 |
| 输出 4 | `valid_bbox2` | `BBOX` | — |
| 输出 5 | `valid_mask3` | `MASK` | 遮罩 |
| 输出 6 | `valid_bbox3` | `BBOX` | — |
| 输出 7 | `valid_region_count` | `INT` | 整数 |
| 输出 8 | `is_valid` | `BOOLEAN` | 布尔值 |
| 输出 9 | `validation_message` | `STRING` | 文本 |
| 输出 10 | `validation_preview` | `IMAGE` | 图像批次 |

<a name="node-10"></a>

### Region Overlay Visualizer

工作流标识 `RegionOverlayVisualizer`　·　菜单 `ControlAltAI Nodes/Flux Region`

```mermaid
flowchart LR
    N["Region Overlay Visualizer"]
    A["image · IMAGE<br/>region_preview · IMAGE<br/>opacity · FLOAT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `region_preview` | `IMAGE` | 图像批次 |
| 必填 | `opacity` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
