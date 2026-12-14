<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Easy SAM 3 · 按目标编号提取视频的逐帧蒙版"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/020-bounding-box-parser.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

用 SAM 3 分割单张图片或连续视频中的对象。可先预览对象编号，再按编号提取目标蒙版，交给局部调色、抠图或重绘节点。

## 使用示例

![加载分割模型 → 分割视频对象 → 选择目标编号 → 提取逐帧蒙版](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.9**　·　**9** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-easy-sam3-offline@1.0.9 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Frames Editor**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Frames Editor](docs-cn/ports-01.md#node-1) | `easy framesEditor` | 3 / 0 | `STRING` · `BBOX` · `INT` |
| [Load SAM3 Model](docs-cn/ports-01.md#node-2) | `easy sam3ModelLoader` | 4 / 0 | `EASY_SAM3_MODEL` |
| [SAM3 Get Object IDs](docs-cn/ports-01.md#node-3) | `easy sam3GetObjectIds` | 1 / 0 | `INT` |
| [SAM3 Get Object Mask](docs-cn/ports-01.md#node-4) | `easy sam3GetObjectMask` | 2 / 0 | `MASK` |
| [Sam3 Image Segmentation](docs-cn/ports-01.md#node-5) | `easy sam3ImageSegmentation` | 7 / 4 | `MASK` · `IMAGE` · `BBOX` … |
| [SAM3 Video Model Extra Config](docs-cn/ports-01.md#node-6) | `easy sam3VideoModelExtraConfig` | 17 / 0 | `EASY_SAM3_EXTRA_CONFIG` |
| [SAM3 Video Segmentation](docs-cn/ports-01.md#node-7) | `easy sam3VideoSegmentation` | 12 / 5 | `MASK` · `STRING` · `EASY_SAM3_OBJECTS_OUTPUT` |
| [SAM3 Visualization](docs-cn/ports-01.md#node-8) | `easy sam3Visualization` | 5 / 1 | `IMAGE` |
| [String to BBox](docs-cn/ports-01.md#node-9) | `easy stringToBBox` | 1 / 0 | `BBOX` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
