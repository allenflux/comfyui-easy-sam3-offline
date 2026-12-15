# Easy SAM 3 · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `easy framesEditor` · Menu `EasyUse/Sam3`

![Frames Editor · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `info` | `STRING` | Text |
| Required | `preview_rescale` | `FLOAT` | 0.05 to 1.0 |
| Output 1 | `positive_coords` | `STRING` | Text |
| Output 2 | `negative_coords` | `STRING` | Text |
| Output 3 | `bboxes` | `BBOX` | — |
| Output 4 | `frame_index` | `INT` | Integer |

This node can serve as a workflow output.

<a name="node-2"></a>

### Load SAM3 Model

Workflow ID `easy sam3ModelLoader` · Menu `EasyUse/Sam3`

![Load SAM3 Model · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `device` | `COMBO` | Dropdown |
| Required | `model` | `COMBO` | Dropdown |
| Required | `precision` | `COMBO` | Dropdown |
| Required | `segmentor` | `COMBO` | Dropdown |
| Output 1 | `sam3_model` | `EASY_SAM3_MODEL` | — |

<a name="node-3"></a>

### SAM3 Get Object IDs

Workflow ID `easy sam3GetObjectIds` · Menu `EasyUse/Sam3`

![SAM3 Get Object IDs · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `objects` | `EASY_SAM3_OBJECTS_OUTPUT` | — |
| Output 1 | `object_ids` | `INT` | Integer |
| Output 2 | `count` | `INT` | Integer |

<a name="node-4"></a>

### SAM3 Get Object Mask

Workflow ID `easy sam3GetObjectMask` · Menu `EasyUse/Sam3`

![SAM3 Get Object Mask · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `obj_id` | `INT` | 0 to 1000 |
| Required | `objects` | `EASY_SAM3_OBJECTS_OUTPUT` | — |
| Output 1 | `mask` | `MASK` | Mask |

<a name="node-5"></a>

### Sam3 Image Segmentation

Workflow ID `easy sam3ImageSegmentation` · Menu `EasyUse/Sam3`

![Sam3 Image Segmentation · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `add_background` | `COMBO` | Dropdown |
| Required | `detection_limit` | `INT` | -1 to 1000 |
| Required | `images` | `IMAGE` | Image batch |
| Required | `keep_model_loaded` | `BOOLEAN` | Boolean |
| Required | `prompt` | `STRING` | Text |
| Required | `sam3_model` | `EASY_SAM3_MODEL` | — |
| Required | `threshold` | `FLOAT` | 0.0 to 1.0 |
| Optional | `bboxes` | `BBOX` | — |
| Optional | `coordinates_negative` | `STRING` | Connected input |
| Optional | `coordinates_positive` | `STRING` | Connected input |
| Optional | `mask` | `MASK` | Mask |
| Output 1 | `masks` | `MASK` | Mask |
| Output 2 | `images` | `IMAGE` | Image batch |
| Output 3 | `obj_masks` | `MASK` | Mask |
| Output 4 | `boxes` | `BBOX` | — |
| Output 5 | `scores` | `FLOAT` | Float |

<a name="node-6"></a>

### SAM3 Video Model Extra Config

Workflow ID `easy sam3VideoModelExtraConfig` · Menu `EasyUse/Sam3`

![SAM3 Video Model Extra Config · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `assoc_iou_thresh` | `FLOAT` | 0.0 to 1.0 |
| Required | `decrease_alive_for_empty_masks` | `BOOLEAN` | Boolean |
| Required | `det_nms_thresh` | `FLOAT` | 0.0 to 1.0 |
| Required | `enable_masklet_confirmation` | `BOOLEAN` | Boolean |
| Required | `fill_hole_area` | `INT` | 0 to 1000 |
| Required | `hotstart_delay` | `INT` | 0 to 100 |
| Required | `hotstart_dup_thresh` | `INT` | 0 to 100 |
| Required | `hotstart_unmatch_thresh` | `INT` | 0 to 100 |
| Required | `image_size` | `INT` | 256 to 2048 |
| Required | `init_trk_keep_alive` | `INT` | -10 to 100 |
| Required | `max_trk_keep_alive` | `INT` | 0 to 100 |
| Required | `min_trk_keep_alive` | `INT` | -100 to 0 |
| Required | `new_det_thresh` | `FLOAT` | 0.0 to 1.0 |
| Required | `recondition_every_nth_frame` | `INT` | -1 to 1000 |
| Required | `suppress_det_at_boundary` | `BOOLEAN` | Boolean |
| Required | `suppress_overlap_occlusion_thresh` | `FLOAT` | 0.0 to 1.0 |
| Required | `suppress_unmatched_within_hotstart` | `BOOLEAN` | Boolean |
| Output 1 | `extra_config` | `EASY_SAM3_EXTRA_CONFIG` | — |

<a name="node-7"></a>

### SAM3 Video Segmentation

Workflow ID `easy sam3VideoSegmentation` · Menu `EasyUse/Sam3`

![SAM3 Video Segmentation · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `close_after_propagation` | `BOOLEAN` | Boolean |
| Required | `frame_index` | `INT` | 0 to 100000 |
| Required | `keep_model_loaded` | `BOOLEAN` | Boolean |
| Required | `max_frames_to_track` | `INT` | Integer |
| Required | `new_det_thresh` | `FLOAT` | 0.0 to 1.0 |
| Required | `object_id` | `INT` | 1 to 1000 |
| Required | `prompt` | `STRING` | Text |
| Required | `propagation_direction` | `COMBO` | Dropdown |
| Required | `sam3_model` | `EASY_SAM3_MODEL` | — |
| Required | `score_threshold_detection` | `FLOAT` | 0.0 to 1.0 |
| Required | `start_frame_index` | `INT` | 0 to 100000 |
| Required | `video_frames` | `IMAGE` | Image batch |
| Optional | `bbox` | `BBOX` | — |
| Optional | `extra_config` | `EASY_SAM3_EXTRA_CONFIG` | — |
| Optional | `negative_coords` | `STRING` | Connected input |
| Optional | `positive_coords` | `STRING` | Connected input |
| Optional | `session_id` | `STRING` | Connected input |
| Output 1 | `masks` | `MASK` | Mask |
| Output 2 | `session_id` | `STRING` | Text |
| Output 3 | `objects` | `EASY_SAM3_OBJECTS_OUTPUT` | — |
| Output 4 | `obj_masks` | `MASK` | Mask |

<a name="node-8"></a>

### SAM3 Visualization

Workflow ID `easy sam3Visualization` · Menu `EasyUse/Sam3`

![SAM3 Visualization · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `alpha` | `FLOAT` | 0.0 to 1.0 |
| Required | `font_size` | `INT` | 8 to 100 |
| Required | `image` | `IMAGE` | Image batch |
| Required | `obj_masks` | `MASK` | Mask |
| Required | `stroke_width` | `INT` | 1 to 100 |
| Optional | `scores` | `FLOAT` | Connected input |
| Output 1 | `visualization` | `IMAGE` | Image batch |

<a name="node-9"></a>

### String to BBox

Workflow ID `easy stringToBBox` · Menu `EasyUse/Sam3`

![String to BBox · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `bbox_string` | `STRING` | Connected input |
| Output 1 | `bbox` | `BBOX` | — |

[Node index](nodes.md)
