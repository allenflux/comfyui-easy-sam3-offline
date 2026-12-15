# Easy SAM 3 · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### EasyUse/Sam3

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Frames Editor](ports-01.md#node-1) | `easy framesEditor` | 3 / 0 | `STRING` · `BBOX` · `INT` |
| [Load SAM3 Model](ports-01.md#node-2) | `easy sam3ModelLoader` | 4 / 0 | `EASY_SAM3_MODEL` |
| [SAM3 Get Object IDs](ports-01.md#node-3) | `easy sam3GetObjectIds` | 1 / 0 | `INT` |
| [SAM3 Get Object Mask](ports-01.md#node-4) | `easy sam3GetObjectMask` | 2 / 0 | `MASK` |
| [Sam3 Image Segmentation](ports-01.md#node-5) | `easy sam3ImageSegmentation` | 7 / 4 | `MASK` · `IMAGE` · `BBOX` … |
| [SAM3 Video Model Extra Config](ports-01.md#node-6) | `easy sam3VideoModelExtraConfig` | 17 / 0 | `EASY_SAM3_EXTRA_CONFIG` |
| [SAM3 Video Segmentation](ports-01.md#node-7) | `easy sam3VideoSegmentation` | 12 / 5 | `MASK` · `STRING` · `EASY_SAM3_OBJECTS_OUTPUT` |
| [SAM3 Visualization](ports-01.md#node-8) | `easy sam3Visualization` | 5 / 1 | `IMAGE` |
| [String to BBox](ports-01.md#node-9) | `easy stringToBBox` | 1 / 0 | `BBOX` |
