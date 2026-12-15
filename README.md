# Easy SAM 3

简体中文 · [English](README.en.md)

## 简介

用 SAM 3 分割单张图片或连续视频中的对象。

**主要功能**

- 支持单张图片与视频对象分割
- 预览对象编号并按编号提取蒙版
- 可视化分割结果并逐帧编辑

<a name="catalog"></a>

[查看全部 9 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>按对象编号提取逐帧蒙版</summary>

对视频做分割后，先预览结果并核对目标编号，再按编号提取逐帧蒙版。可以将同一个对象的蒙版用于局部调色、抠图或重绘。

相关节点　[Load SAM3 Model](docs-cn/ports-01.md#node-2) · [SAM3 Video Segmentation](docs-cn/ports-01.md#node-7) · [SAM3 Get Object IDs](docs-cn/ports-01.md#node-3) · [SAM3 Get Object Mask](docs-cn/ports-01.md#node-4)

![按对象编号提取逐帧蒙版](docs-cn/art/workflow.svg)

![Load SAM3 Model 接线图](docs-cn/art/node-002.svg)

</details>

<details>
<summary>解析边界框坐标</summary>

将字符串 `8,12,72,48` 解析为边界框的起止坐标。

示例节点　[String to BBox](docs-cn/ports-01.md#node-9)

![解析边界框坐标](docs-cn/art/node-009.svg)

</details>

<details>
<summary>在多人场景中提取目标蒙版</summary>

![在多人场景中提取目标蒙版](assets/image.png)

</details>

<details>
<summary>跨帧跟踪服装蒙版</summary>

![跨帧跟踪服装蒙版](assets/video.png)

</details>

## ComfyUI 工作流

[解析边界框坐标 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/020-bounding-box-parser.json)

预览文本应包含 `"endX": 72`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-easy-sam3-offline@1.0.9 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `SAM3 Get Object Mask`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-easy-sam3-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-Easy-Sam3](https://github.com/yolain/ComfyUI-Easy-Sam3.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`17` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `2` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
