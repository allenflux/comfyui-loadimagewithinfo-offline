# Load Image with Info

简体中文 · [English](README.en.md)

## 简介

读取图像时同时取出文件名、尺寸、格式、DPI 和 EXIF。

**主要功能**

- 读取文件名、图像格式、DPI 和 EXIF
- 直接输出宽高、长边、短边和文件大小
- 保存时可沿用原格式或单独设置格式和质量

<details>
<summary>常用参数的可选值</summary>

- [Save Image With Info](#node-2) · `format`  
  `original` · `avif` · `webp` · `jpg` · `png` · `tiff`

</details>

<a name="catalog"></a>

[查看全部 2 个节点及接线图](#ports)

## 示例

<details>
<summary>保存照片时保留拍摄信息</summary>

相关节点　[Load Image With Info](#node-1) · [Save Image With Info](#node-2)

![保存照片时保留拍摄信息](docs-cn/art/workflow.svg)

![Load Image With Info 接线图](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

在画布上添加 [Load Image With Info](#node-1)。

加载照片时同步读取文件名、尺寸和拍摄信息。需要沿用原始信息时，把相应输出接到保存节点，再选择新文件的格式和压缩质量。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-loadimagewithinfo-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Load Image With Info`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>Load Image With Info</summary>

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

</details>

<a name="node-2"></a>

<details>
<summary>Save Image With Info</summary>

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

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
