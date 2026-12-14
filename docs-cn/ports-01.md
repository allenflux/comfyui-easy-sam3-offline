# Easy SAM 3 · 接线图册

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

![Frames Editor · 接线图](art/node-001.svg)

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

![Load SAM3 Model · 接线图](art/node-002.svg)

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

![SAM3 Get Object IDs · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `objects` | `EASY_SAM3_OBJECTS_OUTPUT` | — |
| 输出 1 | `object_ids` | `INT` | 整数 |
| 输出 2 | `count` | `INT` | 整数 |

<a name="node-4"></a>

### SAM3 Get Object Mask

工作流标识 `easy sam3GetObjectMask`　·　菜单 `EasyUse/Sam3`

![SAM3 Get Object Mask · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `obj_id` | `INT` | 0 ～ 1000 |
| 必填 | `objects` | `EASY_SAM3_OBJECTS_OUTPUT` | — |
| 输出 1 | `mask` | `MASK` | 遮罩 |

<a name="node-5"></a>

### Sam3 Image Segmentation

工作流标识 `easy sam3ImageSegmentation`　·　菜单 `EasyUse/Sam3`

![Sam3 Image Segmentation · 接线图](art/node-005.svg)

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

![SAM3 Video Model Extra Config · 接线图](art/node-006.svg)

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

![SAM3 Video Segmentation · 接线图](art/node-007.svg)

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

![SAM3 Visualization · 接线图](art/node-008.svg)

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

![String to BBox · 接线图](art/node-009.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `bbox_string` | `STRING` | 接线输入 |
| 输出 1 | `bbox` | `BBOX` | — |

[返回节点索引](../README.md#catalog)
