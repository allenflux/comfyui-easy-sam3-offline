# Easy SAM 3

[简体中文](README.md) · English

## About

Segment objects in images and videos with SAM 3. Select an object by ID to extract its mask across frames.

**Features**

- Segment objects in still images and videos
- Inspect object IDs and extract a mask by ID
- Visualize segmentation results and edit individual frames

<a name="catalog"></a>

[Browse all 9 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Extract video masks by object ID</summary>

1. Load the segmentation model.
2. Segment objects in the video.
3. Select an object ID.
4. Extract masks for each frame.

Nodes · [Load SAM3 Model](docs-en/ports-01.md#node-2) · [SAM3 Video Segmentation](docs-en/ports-01.md#node-7) · [SAM3 Get Object IDs](docs-en/ports-01.md#node-3) · [SAM3 Get Object Mask](docs-en/ports-01.md#node-4)

![Extract video masks by object ID (Chinese diagram)](docs-cn/art/workflow.svg)

![Load SAM3 Model wiring diagram](docs-cn/art/node-002.svg)

</details>

<details>
<summary>Bounding box coordinates</summary>

The string `8,12,72,48` supplies the starting and ending coordinates of a bounding box.

Example node · [String to BBox](docs-en/ports-01.md#node-9)

![Bounding box coordinates](docs-cn/art/node-009.svg)

</details>

<details>
<summary>Isolate subjects in a crowded scene</summary>

![Isolate subjects in a crowded scene](assets/image.png)

</details>

<details>
<summary>Track a garment mask across video frames</summary>

![Track a garment mask across video frames](assets/video.png)

</details>

## ComfyUI workflow

[Bounding box coordinates · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/020-bounding-box-parser.json)

The preview should contain `"endX": 72`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-easy-sam3-offline@1.0.9 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `SAM3 Get Object Mask`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
