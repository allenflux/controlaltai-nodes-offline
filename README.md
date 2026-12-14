<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="ControlAltAI Nodes · 用结构控制图约束画面中的主体布局"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/119-aspect-ratio.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

为 Flux 和 HiDream 工作流准备分辨率、区域遮罩与采样参数。可在 Flux 分支叠加 ControlNet 和注意力控制，再通过噪声混合调整画面纹理。

## 使用示例

![按目标画幅选择尺寸 → 准备结构控制图 → 施加结构约束 → 采样检查主体布局](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.1.8**　·　**22** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install controlaltai-nodes-offline@1.1.8 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Flux Resolution Calc**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Flux Resolution Calc](docs-cn/ports-01.md#node-1) | `FluxResolutionNode` | 4 / 1 | `INT` · `STRING` · `IMAGE` |
| [Flux Sampler](docs-cn/ports-01.md#node-2) | `FluxSampler` | 8 / 0 | `LATENT` |
| [Flux Union ControlNet Apply](docs-cn/ports-01.md#node-3) | `FluxUnionControlNetApply` | 8 / 0 | `CONDITIONING` · `VAE` |
| [Flux Attention Cleanup](docs-cn/ports-01.md#node-4) | `FluxAttentionCleanup` | 1 / 0 | `STRING` |
| [Flux Attention Control](docs-cn/ports-01.md#node-5) | `FluxAttentionControl` | 7 / 4 | `MODEL` · `CONDITIONING` |
| [Region Mask Conditioning](docs-cn/ports-01.md#node-6) | `RegionMaskConditioning` | 5 / 8 | `REGION` · `INT` · `IMAGE` |
| [Region Mask Generator](docs-cn/ports-01.md#node-7) | `RegionMaskGenerator` | 15 / 0 | `IMAGE` · `MASK` · `INT` … |
| [Region Mask Processor](docs-cn/ports-01.md#node-8) | `RegionMaskProcessor` | 6 / 4 | `MASK` · `BBOX` · `IMAGE` … |
| [Region Mask Validator](docs-cn/ports-01.md#node-9) | `RegionMaskValidator` | 5 / 4 | `MASK` · `BBOX` · `INT` … |
| [Region Overlay Visualizer](docs-cn/ports-01.md#node-10) | `RegionOverlayVisualizer` | 3 / 0 | `IMAGE` |
| [HiDream Resolution](docs-cn/ports-02.md#node-11) | `HiDreamResolutionNode` | 1 / 0 | `INT` · `STRING` · `IMAGE` |
| [Get Image Size Ratio](docs-cn/ports-02.md#node-12) | `GetImageSizeRatio` | 1 / 0 | `INT` · `STRING` |
| [Noise Plus Blend](docs-cn/ports-02.md#node-13) | `NoisePlusBlend` | 3 / 1 | `IMAGE` |
| [Perturbation Texture](docs-cn/ports-02.md#node-14) | `PerturbationTexture` | 7 / 2 | `IMAGE` |
| [Boolean Basic](docs-cn/ports-02.md#node-15) | `BooleanBasic` | 1 / 0 | `BOOLEAN` |
| [Boolean Reverse](docs-cn/ports-02.md#node-16) | `BooleanReverse` | 1 / 0 | `BOOLEAN` |
| [Choose Upscale Model](docs-cn/ports-02.md#node-17) | `ChooseUpscaleModel` | 3 / 0 | `UPSCALE_MODEL` |
| [Integer Settings](docs-cn/ports-02.md#node-18) | `IntegerSettings` | 1 / 0 | `INT` |
| [Integer Settings Advanced](docs-cn/ports-02.md#node-19) | `IntegerSettingsAdvanced` | 3 / 0 | `INT` |
| [Switch (Three Way)](docs-cn/ports-02.md#node-20) | `ThreeWaySwitch` | 1 / 3 | `*` |
| [Switch (Two Way)](docs-cn/ports-03.md#node-21) | `TwoWaySwitch` | 1 / 2 | `*` |
| [Text Bridge](docs-cn/ports-03.md#node-22) | `TextBridge` | 1 / 1 | `STRING` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# controlaltai-nodes-offline

Offline-ready, memory-guarded repackaging of [ControlAltAI-Nodes](https://github.com/gseth/ControlAltAI-Nodes.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`21` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `1` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
