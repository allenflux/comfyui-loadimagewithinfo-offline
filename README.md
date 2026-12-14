# LoadImageWithInfo

读取图像时同时取出文件名、尺寸、格式、DPI 和 EXIF。保存时可沿用指定的原始信息，也可单独调整输出格式和压缩质量。

[节点索引](#catalog)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["读取原始照片"] --> B["提取文件名与拍摄信息"] --> C["选择输出格式和质量"] --> D["保存并核对元数据"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.0.4**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-loadimagewithinfo-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Load Image With Info**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Load Image With Info](#node-1) | `LoadImageWithInfo` | 1 / 0 | `IMAGE` · `MASK` · `STRING` … |
| [Save Image With Info](#node-2) | `SaveImageWithInfo` | 9 / 0 | 执行终点 |

<a name="node-1"></a>

### Load Image With Info

工作流标识 `LoadImageWithInfo`　·　菜单 `image`

```mermaid
flowchart LR
    N["Load Image With Info"]
    A["image · COMBO"] -->|必填| N
    N -->|输出| Z["image · IMAGE<br/>mask · MASK<br/>filename · STRING<br/>format · STRING<br/>另有 7 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Save Image With Info"]
    A["image · IMAGE<br/>filename · STRING<br/>format · COMBO<br/>original_format · STRING<br/>另有 5 项"] -->|必填| N
    N --> Z["执行终点"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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
