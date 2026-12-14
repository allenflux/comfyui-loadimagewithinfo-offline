<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Load Image with Info · 读写图像时保留拍摄信息和文件属性"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a></p>

读取图像时同时取出文件名、尺寸、格式、DPI 和 EXIF。保存时可沿用指定的原始信息，也可单独调整输出格式和压缩质量。

## 使用示例

![读取原始照片 → 提取文件名与拍摄信息 → 选择输出格式和质量 → 保存并核对元数据](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.4**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-loadimagewithinfo-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Load Image With Info**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Load Image With Info](#node-1) | `LoadImageWithInfo` | 1 / 0 | `IMAGE` · `MASK` · `STRING` … |
| [Save Image With Info](#node-2) | `SaveImageWithInfo` | 9 / 0 | 执行终点 |

<a name="node-1"></a>

### Load Image With Info

工作流标识 `LoadImageWithInfo`　·　菜单 `image`

![Load Image With Info · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `COMBO` | 下拉选项 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `mask` | `MASK` | 遮罩 |
| 输出 3 | `filename` | `STRING` | 文本 |
| 输出 4 | `format` | `STRING` | 文本 |
| 输出 5 | `dpi` | `INT` | 整数 |
| 输出 6 | `width` | `INT` | 整数 |
| 输出 7 | `height` | `INT` | 整数 |
| 输出 8 | `long_edge` | `INT` | 整数 |
| 输出 9 | `short_edge` | `INT` | 整数 |
| 输出 10 | `file_size` | `INT` | 整数 |
| 输出 11 | `exif` | `STRING` | 文本 |

<a name="node-2"></a>

### Save Image With Info

工作流标识 `SaveImageWithInfo`　·　菜单 `image`

![Save Image With Info · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `filename` | `STRING` | 文本 |
| 必填 | `format` | `COMBO` | `original` / `avif` / `webp` / `jpg` / `png` / `tiff` |
| 必填 | `original_format` | `STRING` | 文本 |
| 必填 | `quality` | `INT` | 1 ～ 100 |
| 必填 | `dpi` | `INT` | 整数 |
| 必填 | `exif` | `STRING` | 文本 |
| 必填 | `always_save_png` | `BOOLEAN` | 布尔值 |
| 必填 | `image_preview` | `BOOLEAN` | 布尔值 |

可作为工作流执行终点。

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-loadimagewithinfo-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-LoadImageWithInfo](https://github.com/sjh00/ComfyUI-LoadImageWithInfo) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`3` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
