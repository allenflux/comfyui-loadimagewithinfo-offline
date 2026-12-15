# Load Image with Info

[简体中文](README.md) · English

## About

Read image dimensions, filenames, DPI, and EXIF alongside the pixels. Choose which metadata to pass through when saving a new file.

**Features**

- Read the filename, image format, DPI, and EXIF
- Access width, height, longest and shortest sides, and file size
- Keep the original format or choose a new format and quality

<details>
<summary>Supported options for common parameters</summary>

- [Save Image With Info](#node-2) · `format`  
  `original` · `avif` · `webp` · `jpg` · `png` · `tiff`

</details>

<a name="catalog"></a>

[Browse all 2 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Preserve photo metadata on export</summary>

Nodes · [Load Image With Info](#node-1) · [Save Image With Info](#node-2)

![Preserve photo metadata on export (Chinese diagram)](docs-cn/art/workflow.svg)

![Load Image With Info wiring diagram](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

Start with [Load Image With Info](#node-1).

1. Load the original photo.
2. Read the filename and EXIF.
3. Choose output format and quality.
4. Save and verify metadata.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-loadimagewithinfo-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Load Image With Info`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>Load Image With Info</summary>

Workflow ID `LoadImageWithInfo` · Menu `image`

![Load Image With Info · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `COMBO` | Dropdown |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `mask` | `MASK` | Mask |
| Output 3 | `filename` | `STRING` | Text |
| Output 4 | `format` | `STRING` | Text |
| Output 5 | `dpi` | `INT` | Integer |
| Output 6 | `width` | `INT` | Integer |
| Output 7 | `height` | `INT` | Integer |
| Output 8 | `long_edge` | `INT` | Integer |
| Output 9 | `short_edge` | `INT` | Integer |
| Output 10 | `file_size` | `INT` | Integer |
| Output 11 | `exif` | `STRING` | Text |

</details>

<a name="node-2"></a>

<details>
<summary>Save Image With Info</summary>

Workflow ID `SaveImageWithInfo` · Menu `image`

![Save Image With Info · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `filename` | `STRING` | Text |
| Required | `format` | `COMBO` | `original` / `avif` / `webp` / `jpg` / `png` / `tiff` |
| Required | `original_format` | `STRING` | Text |
| Required | `quality` | `INT` | 1 to 100 |
| Required | `dpi` | `INT` | Integer |
| Required | `exif` | `STRING` | Text |
| Required | `always_save_png` | `BOOLEAN` | Boolean |
| Required | `image_preview` | `BOOLEAN` | Boolean |

This node can serve as a workflow output.

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
