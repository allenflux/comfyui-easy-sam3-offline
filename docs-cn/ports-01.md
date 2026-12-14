# ComfyUI-Easy-Sam3 · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Frames Editor](#node-1) | `easy framesEditor` | 3 / 0 | `STRING` · `BBOX` · `INT` |
| [Load SAM3 Model](#node-2) | `easy sam3ModelLoader` | 4 / 0 | `EASY_SAM3_MODEL` |
| [SAM3 Get Object IDs](#node-3) | `easy sam3GetObjectIds` | 1 / 0 | `INT` |
| [SAM3 Get Object Mask](#node-4) | `easy sam3GetObjectMask` | 2 / 0 | `MASK` |
| [Sam3 Image Segmentation](#node-5) | `easy sam3ImageSegmentation` | 7 / 4 | `MASK` · `IMAGE` · `BBOX` … |
| [SAM3 Video Model Extra Config](#node-6) | `easy sam3VideoModelExtraConfig` | 17 / 0 | `EASY_SAM3_EXTRA_CONFIG` |
| [SAM3 Video Segmentation](#node-7) | `easy sam3VideoSegmentation` | 12 / 5 | `MASK` · `STRING` · `EASY_SAM3_OBJECTS_OUTPUT` |
| [SAM3 Visualization](#node-8) | `easy sam3Visualization` | 5 / 1 | `IMAGE` |
| [String to BBox](#node-9) | `easy stringToBBox` | 1 / 0 | `BBOX` |

<a name="node-1"></a>

### Frames Editor

工作流标识 `easy framesEditor`　·　菜单 `EasyUse/Sam3`

```mermaid
flowchart LR
    N["Frames Editor"]
    A["images · IMAGE<br/>info · STRING<br/>preview_rescale · FLOAT"] -->|必填| N
    N -->|输出| Z["positive_coords · STRING<br/>negative_coords · STRING<br/>bboxes · BBOX<br/>frame_index · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `info` | `STRING` | 文本 |
| 必填 | `preview_rescale` | `FLOAT` | 0.05 ～ 1.0 |
| 输出 1 | `positive_coords` | `STRING` | 文本 |
| 输出 2 | `negative_coords` | `STRING` | 文本 |
| 输出 3 | `bboxes` | `BBOX` | — |
| 输出 4 | `frame_index` | `INT` | 整数 |

可作为工作流执行终点。

<a name="node-2"></a>

### Load SAM3 Model

工作流标识 `easy sam3ModelLoader`　·　菜单 `EasyUse/Sam3`

```mermaid
flowchart LR
    N["Load SAM3 Model"]
    A["device · COMBO<br/>model · COMBO<br/>precision · COMBO<br/>segmentor · COMBO"] -->|必填| N
    N -->|输出| Z["sam3_model · EASY_SAM3_MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `device` | `COMBO` | 下拉选项 |
| 必填 | `model` | `COMBO` | 下拉选项 |
| 必填 | `precision` | `COMBO` | 下拉选项 |
| 必填 | `segmentor` | `COMBO` | 下拉选项 |
| 输出 1 | `sam3_model` | `EASY_SAM3_MODEL` | — |

<a name="node-3"></a>

### SAM3 Get Object IDs

工作流标识 `easy sam3GetObjectIds`　·　菜单 `EasyUse/Sam3`

```mermaid
flowchart LR
    N["SAM3 Get Object IDs"]
    A["objects · EASY_SAM3_OBJECTS_OUTPUT"] -->|必填| N
    N -->|输出| Z["object_ids · INT<br/>count · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `objects` | `EASY_SAM3_OBJECTS_OUTPUT` | — |
| 输出 1 | `object_ids` | `INT` | 整数 |
| 输出 2 | `count` | `INT` | 整数 |

<a name="node-4"></a>

### SAM3 Get Object Mask

工作流标识 `easy sam3GetObjectMask`　·　菜单 `EasyUse/Sam3`

```mermaid
flowchart LR
    N["SAM3 Get Object Mask"]
    A["obj_id · INT<br/>objects · EASY_SAM3_OBJECTS_OUTPUT"] -->|必填| N
    N -->|输出| Z["mask · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `obj_id` | `INT` | 0 ～ 1000 |
| 必填 | `objects` | `EASY_SAM3_OBJECTS_OUTPUT` | — |
| 输出 1 | `mask` | `MASK` | 遮罩 |

<a name="node-5"></a>

### Sam3 Image Segmentation

工作流标识 `easy sam3ImageSegmentation`　·　菜单 `EasyUse/Sam3`

```mermaid
flowchart LR
    N["Sam3 Image Segmentation"]
    A["add_background · COMBO<br/>detection_limit · INT<br/>images · IMAGE<br/>keep_model_loaded · BOOLEAN<br/>另有 3 项"] -->|必填| N
    B["bboxes · BBOX<br/>coordinates_negative · STRING<br/>coordinates_positive · STRING<br/>mask · MASK"] -->|可选| N
    N -->|输出| Z["masks · MASK<br/>images · IMAGE<br/>obj_masks · MASK<br/>boxes · BBOX<br/>另有 1 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `add_background` | `COMBO` | 下拉选项 |
| 必填 | `detection_limit` | `INT` | -1 ～ 1000 |
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `keep_model_loaded` | `BOOLEAN` | 布尔值 |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `sam3_model` | `EASY_SAM3_MODEL` | — |
| 必填 | `threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `bboxes` | `BBOX` | — |
| 可选 | `coordinates_negative` | `STRING` | 接线输入 |
| 可选 | `coordinates_positive` | `STRING` | 接线输入 |
| 可选 | `mask` | `MASK` | 遮罩 |
| 输出 1 | `masks` | `MASK` | 遮罩 |
| 输出 2 | `images` | `IMAGE` | 图像批次 |
| 输出 3 | `obj_masks` | `MASK` | 遮罩 |
| 输出 4 | `boxes` | `BBOX` | — |
| 输出 5 | `scores` | `FLOAT` | 浮点数 |

<a name="node-6"></a>

### SAM3 Video Model Extra Config

工作流标识 `easy sam3VideoModelExtraConfig`　·　菜单 `EasyUse/Sam3`

```mermaid
flowchart LR
    N["SAM3 Video Model Extra Config"]
    A["assoc_iou_thresh · FLOAT<br/>decrease_alive_for_empty_masks · BOOLEAN<br/>det_nms_thresh · FLOAT<br/>enable_masklet_confirmation · BOOLEAN<br/>另有 13 项"] -->|必填| N
    N -->|输出| Z["extra_config · EASY_SAM3_EXTRA_CONFIG"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `assoc_iou_thresh` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `decrease_alive_for_empty_masks` | `BOOLEAN` | 布尔值 |
| 必填 | `det_nms_thresh` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `enable_masklet_confirmation` | `BOOLEAN` | 布尔值 |
| 必填 | `fill_hole_area` | `INT` | 0 ～ 1000 |
| 必填 | `hotstart_delay` | `INT` | 0 ～ 100 |
| 必填 | `hotstart_dup_thresh` | `INT` | 0 ～ 100 |
| 必填 | `hotstart_unmatch_thresh` | `INT` | 0 ～ 100 |
| 必填 | `image_size` | `INT` | 256 ～ 2048 |
| 必填 | `init_trk_keep_alive` | `INT` | -10 ～ 100 |
| 必填 | `max_trk_keep_alive` | `INT` | 0 ～ 100 |
| 必填 | `min_trk_keep_alive` | `INT` | -100 ～ 0 |
| 必填 | `new_det_thresh` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `recondition_every_nth_frame` | `INT` | -1 ～ 1000 |
| 必填 | `suppress_det_at_boundary` | `BOOLEAN` | 布尔值 |
| 必填 | `suppress_overlap_occlusion_thresh` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `suppress_unmatched_within_hotstart` | `BOOLEAN` | 布尔值 |
| 输出 1 | `extra_config` | `EASY_SAM3_EXTRA_CONFIG` | — |

<a name="node-7"></a>

### SAM3 Video Segmentation

工作流标识 `easy sam3VideoSegmentation`　·　菜单 `EasyUse/Sam3`

```mermaid
flowchart LR
    N["SAM3 Video Segmentation"]
    A["close_after_propagation · BOOLEAN<br/>frame_index · INT<br/>keep_model_loaded · BOOLEAN<br/>max_frames_to_track · INT<br/>另有 8 项"] -->|必填| N
    B["bbox · BBOX<br/>extra_config · EASY_SAM3_EXTRA_CONFIG<br/>negative_coords · STRING<br/>positive_coords · STRING<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["masks · MASK<br/>session_id · STRING<br/>objects · EASY_SAM3_OBJECTS_OUTPUT<br/>obj_masks · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `close_after_propagation` | `BOOLEAN` | 布尔值 |
| 必填 | `frame_index` | `INT` | 0 ～ 100000 |
| 必填 | `keep_model_loaded` | `BOOLEAN` | 布尔值 |
| 必填 | `max_frames_to_track` | `INT` | 整数 |
| 必填 | `new_det_thresh` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `object_id` | `INT` | 1 ～ 1000 |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `propagation_direction` | `COMBO` | 下拉选项 |
| 必填 | `sam3_model` | `EASY_SAM3_MODEL` | — |
| 必填 | `score_threshold_detection` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `start_frame_index` | `INT` | 0 ～ 100000 |
| 必填 | `video_frames` | `IMAGE` | 图像批次 |
| 可选 | `bbox` | `BBOX` | — |
| 可选 | `extra_config` | `EASY_SAM3_EXTRA_CONFIG` | — |
| 可选 | `negative_coords` | `STRING` | 接线输入 |
| 可选 | `positive_coords` | `STRING` | 接线输入 |
| 可选 | `session_id` | `STRING` | 接线输入 |
| 输出 1 | `masks` | `MASK` | 遮罩 |
| 输出 2 | `session_id` | `STRING` | 文本 |
| 输出 3 | `objects` | `EASY_SAM3_OBJECTS_OUTPUT` | — |
| 输出 4 | `obj_masks` | `MASK` | 遮罩 |

<a name="node-8"></a>

### SAM3 Visualization

工作流标识 `easy sam3Visualization`　·　菜单 `EasyUse/Sam3`

```mermaid
flowchart LR
    N["SAM3 Visualization"]
    A["alpha · FLOAT<br/>font_size · INT<br/>image · IMAGE<br/>obj_masks · MASK<br/>另有 1 项"] -->|必填| N
    B["scores · FLOAT"] -->|可选| N
    N -->|输出| Z["visualization · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `alpha` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `font_size` | `INT` | 8 ～ 100 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `obj_masks` | `MASK` | 遮罩 |
| 必填 | `stroke_width` | `INT` | 1 ～ 100 |
| 可选 | `scores` | `FLOAT` | 接线输入 |
| 输出 1 | `visualization` | `IMAGE` | 图像批次 |

<a name="node-9"></a>

### String to BBox

工作流标识 `easy stringToBBox`　·　菜单 `EasyUse/Sam3`

```mermaid
flowchart LR
    N["String to BBox"]
    A["bbox_string · STRING"] -->|必填| N
    N -->|输出| Z["bbox · BBOX"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `bbox_string` | `STRING` | 接线输入 |
| 输出 1 | `bbox` | `BBOX` | — |

[返回节点索引](../README.md#catalog)
