# ControlAltAI Nodes

简体中文 · [English](README.en.md)

## 简介

为 Flux 和 HiDream 工作流准备分辨率、区域遮罩与采样参数。

**主要功能**

- 自定义画幅比例，用 `divisible_by` 指定宽高对齐倍数
- 调节 Union ControlNet 强度和生效区间
- 可调整 FLUX 的注意力设置

<details>
<summary>常用参数的可选值</summary>

- [Flux Resolution Calc](docs-cn/ports-01.md#node-1) · `aspect_ratio`  
  `1:1 (Perfect Square)` · `2:3 (Classic Portrait)` · `3:4 (Golden Ratio)` · `3:5 (Elegant Vertical)` · `4:5 (Artistic Frame)` · `5:7 (Balanced Portrait)` · `5:8 (Tall Portrait)` · `7:9 (Modern Portrait)` · `9:16 (Slim Vertical)` · `9:19 (Tall Slim)` · `9:21 (Ultra Tall)` · `9:32 (Skyline)` · `3:2 (Golden Landscape)` · `4:3 (Classic Landscape)` · `5:3 (Wide Horizon)` · `5:4 (Balanced Frame)` · `7:5 (Elegant Landscape)` · `8:5 (Cinematic View)` · `9:7 (Artful Horizon)` · `16:9 (Panorama)` · `19:9 (Cinematic Ultrawide)` · `21:9 (Epic Ultrawide)` · `32:9 (Extreme Ultrawide)`

</details>

<a name="catalog"></a>

[查看全部 22 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>用结构控制图约束构图</summary>

在生成前选好目标画幅，准备区域遮罩和结构控制图。使用控制网络约束主体布局时，可固定提示词与种子，逐步调整结构引导强度。

相关节点　[Flux Resolution Calc](docs-cn/ports-01.md#node-1) · [Flux Union ControlNet Apply](docs-cn/ports-01.md#node-3)

![用结构控制图约束构图](docs-cn/art/workflow.svg)

![Flux Resolution Calc 接线图](docs-cn/art/node-001.svg)

</details>

<details>
<summary>化简画幅比例</summary>

将 `96 × 64` 图像的宽高比化为最简整数比。

示例节点　[Get Image Size Ratio](docs-cn/ports-02.md#node-12)

![化简画幅比例](docs-cn/art/node-012.svg)

</details>

## ComfyUI 工作流

[化简画幅比例 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/119-aspect-ratio.json)

预览文本应包含 `3:2`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install controlaltai-nodes-offline@1.1.8 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Flux Union ControlNet Apply`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
