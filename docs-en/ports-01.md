# ControlAltAI Nodes · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `FluxResolutionNode` · Menu `ControlAltAI Nodes/Flux`

![Flux Resolution Calc · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `megapixel` | `COMBO` | Dropdown |
| Required | `aspect_ratio` | `COMBO` | Dropdown |
| Required | `divisible_by` | `COMBO` | Dropdown |
| Required | `custom_ratio` | `BOOLEAN` | Boolean |
| Optional | `custom_aspect_ratio` | `STRING` | Text |
| Output 1 | `width` | `INT` | Integer |
| Output 2 | `height` | `INT` | Integer |
| Output 3 | `resolution` | `STRING` | Text |
| Output 4 | `preview` | `IMAGE` | Image batch |

This node can serve as a workflow output.

<a name="node-2"></a>

### Flux Sampler

Workflow ID `FluxSampler` · Menu `ControlAltAI Nodes/Flux`

![Flux Sampler · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `conditioning` | `CONDITIONING` | Conditioning |
| Required | `latent_image` | `LATENT` | Latent samples |
| Required | `sampler_name` | `COMBO` | Dropdown |
| Required | `scheduler` | `COMBO` | Dropdown |
| Required | `steps` | `INT` | 1 to 10000 |
| Required | `denoise` | `FLOAT` | 0.0 to 1.0 |
| Required | `noise_seed` | `INT` | Integer |
| Output 1 | `latent` | `LATENT` | Latent samples |

<a name="node-3"></a>

### Flux Union ControlNet Apply

Workflow ID `FluxUnionControlNetApply` · Menu `ControlAltAI Nodes/Flux`

![Flux Union ControlNet Apply · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `conditioning` | `CONDITIONING` | Conditioning |
| Required | `control_net` | `CONTROL_NET` | ControlNet |
| Required | `image` | `IMAGE` | Image batch |
| Required | `union_controlnet_type` | `COMBO` | Dropdown |
| Required | `strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `start_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `vae` | `VAE` | VAE |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |
| Output 2 | `VAE` | `VAE` | VAE |

<a name="node-4"></a>

### Flux Attention Cleanup

Workflow ID `FluxAttentionCleanup` · Menu `ControlAltAI Nodes/Flux Region`

![Flux Attention Cleanup · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `any_input` | `*` | Wildcard |
| Output 1 | `message` | `STRING` | Text |

<a name="node-5"></a>

### Flux Attention Control

Workflow ID `FluxAttentionControl` · Menu `ControlAltAI Nodes/Flux Region`

![Flux Attention Control · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `condition` | `CONDITIONING` | Conditioning |
| Required | `latent_dimensions` | `LATENT` | Latent samples |
| Required | `region1` | `REGION` | — |
| Required | `number_of_regions` | `INT` | 1 to 3 |
| Required | `enabled` | `BOOLEAN` | Boolean |
| Required | `feather_radius1` | `FLOAT` | 0.0 to 100.0 |
| Optional | `region2` | `REGION` | — |
| Optional | `feather_radius2` | `FLOAT` | 0.0 to 100.0 |
| Optional | `region3` | `REGION` | — |
| Optional | `feather_radius3` | `FLOAT` | 0.0 to 100.0 |
| Output 1 | `model` | `MODEL` | Diffusion model |
| Output 2 | `conditioning` | `CONDITIONING` | Conditioning |

<a name="node-6"></a>

### Region Mask Conditioning

Workflow ID `RegionMaskConditioning` · Menu `ControlAltAI Nodes/Flux Region`

![Region Mask Conditioning · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask1` | `MASK` | Mask |
| Required | `bbox1` | `BBOX` | — |
| Required | `conditioning1` | `CONDITIONING` | Conditioning |
| Required | `number_of_regions` | `INT` | 1 to 3 |
| Required | `strength1` | `FLOAT` | 0.0 to 10.0 |
| Optional | `mask2` | `MASK` | Mask |
| Optional | `bbox2` | `BBOX` | — |
| Optional | `conditioning2` | `CONDITIONING` | Conditioning |
| Optional | `strength2` | `FLOAT` | 0.0 to 10.0 |
| Optional | `mask3` | `MASK` | Mask |
| Optional | `bbox3` | `BBOX` | — |
| Optional | `conditioning3` | `CONDITIONING` | Conditioning |
| Optional | `strength3` | `FLOAT` | 0.0 to 10.0 |
| Output 1 | `region1` | `REGION` | — |
| Output 2 | `region2` | `REGION` | — |
| Output 3 | `region3` | `REGION` | — |
| Output 4 | `region_count` | `INT` | Integer |
| Output 5 | `preview_image` | `IMAGE` | Image batch |

<a name="node-7"></a>

### Region Mask Generator

Workflow ID `RegionMaskGenerator` · Menu `ControlAltAI Nodes/Flux Region`

![Region Mask Generator · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `width` | `INT` | Integer |
| Required | `height` | `INT` | Integer |
| Required | `number_of_regions` | `INT` | 1 to 3 |
| Required | `region1_x1` | `FLOAT` | 0.0 to 1.0 |
| Required | `region1_y1` | `FLOAT` | 0.0 to 1.0 |
| Required | `region1_x2` | `FLOAT` | 0.0 to 1.0 |
| Required | `region1_y2` | `FLOAT` | 0.0 to 1.0 |
| Required | `region2_x1` | `FLOAT` | 0.0 to 1.0 |
| Required | `region2_y1` | `FLOAT` | 0.0 to 1.0 |
| Required | `region2_x2` | `FLOAT` | 0.0 to 1.0 |
| Required | `region2_y2` | `FLOAT` | 0.0 to 1.0 |
| Required | `region3_x1` | `FLOAT` | 0.0 to 1.0 |
| Required | `region3_y1` | `FLOAT` | 0.0 to 1.0 |
| Required | `region3_x2` | `FLOAT` | 0.0 to 1.0 |
| Required | `region3_y2` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `colored_regions_image` | `IMAGE` | Image batch |
| Output 2 | `bbox_preview` | `IMAGE` | Image batch |
| Output 3 | `mask1` | `MASK` | Mask |
| Output 4 | `mask2` | `MASK` | Mask |
| Output 5 | `mask3` | `MASK` | Mask |
| Output 6 | `number_of_regions` | `INT` | Integer |
| Output 7 | `bbox1` | `BBOX` | — |
| Output 8 | `bbox2` | `BBOX` | — |
| Output 9 | `bbox3` | `BBOX` | — |

<a name="node-8"></a>

### Region Mask Processor

Workflow ID `RegionMaskProcessor` · Menu `ControlAltAI Nodes/Flux Region`

![Region Mask Processor · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask1` | `MASK` | Mask |
| Required | `bbox1` | `BBOX` | — |
| Required | `blur_radius` | `INT` | 0 to 32 |
| Required | `threshold` | `FLOAT` | 0.0 to 1.0 |
| Required | `feather_edges` | `BOOLEAN` | Boolean |
| Required | `number_of_regions` | `INT` | 1 to 3 |
| Optional | `mask2` | `MASK` | Mask |
| Optional | `bbox2` | `BBOX` | — |
| Optional | `mask3` | `MASK` | Mask |
| Optional | `bbox3` | `BBOX` | — |
| Output 1 | `processed_mask1` | `MASK` | Mask |
| Output 2 | `processed_bbox1` | `BBOX` | — |
| Output 3 | `processed_mask2` | `MASK` | Mask |
| Output 4 | `processed_bbox2` | `BBOX` | — |
| Output 5 | `processed_mask3` | `MASK` | Mask |
| Output 6 | `processed_bbox3` | `BBOX` | — |
| Output 7 | `preview_image` | `IMAGE` | Image batch |
| Output 8 | `region_count` | `INT` | Integer |

<a name="node-9"></a>

### Region Mask Validator

Workflow ID `RegionMaskValidator` · Menu `ControlAltAI Nodes/Flux Region`

![Region Mask Validator · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask1` | `MASK` | Mask |
| Required | `bbox1` | `BBOX` | — |
| Required | `number_of_regions` | `INT` | 1 to 3 |
| Required | `min_region_size` | `INT` | 32 to 512 |
| Required | `max_overlap` | `FLOAT` | 0.0 to 0.5 |
| Optional | `mask2` | `MASK` | Mask |
| Optional | `bbox2` | `BBOX` | — |
| Optional | `mask3` | `MASK` | Mask |
| Optional | `bbox3` | `BBOX` | — |
| Output 1 | `valid_mask1` | `MASK` | Mask |
| Output 2 | `valid_bbox1` | `BBOX` | — |
| Output 3 | `valid_mask2` | `MASK` | Mask |
| Output 4 | `valid_bbox2` | `BBOX` | — |
| Output 5 | `valid_mask3` | `MASK` | Mask |
| Output 6 | `valid_bbox3` | `BBOX` | — |
| Output 7 | `valid_region_count` | `INT` | Integer |
| Output 8 | `is_valid` | `BOOLEAN` | Boolean |
| Output 9 | `validation_message` | `STRING` | Text |
| Output 10 | `validation_preview` | `IMAGE` | Image batch |

<a name="node-10"></a>

### Region Overlay Visualizer

Workflow ID `RegionOverlayVisualizer` · Menu `ControlAltAI Nodes/Flux Region`

![Region Overlay Visualizer · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `region_preview` | `IMAGE` | Image batch |
| Required | `opacity` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Next](ports-02.md)
