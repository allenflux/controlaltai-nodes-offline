# ControlAltAI Nodes · Node reference

[Node index](nodes.md) · [Previous](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Switch (Two Way)](#node-21) | `TwoWaySwitch` | 1 / 2 | `*` |
| [Text Bridge](#node-22) | `TextBridge` | 1 / 1 | `STRING` |

<a name="node-21"></a>

### Switch (Two Way)

Workflow ID `TwoWaySwitch` · Menu `ControlAltAI Nodes/Logic`

![Switch (Two Way) · wiring diagram](../docs-cn/art/node-021.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `selection_setting` | `INT` | 1 to 2 |
| Optional | `input_1` | `*` | Wildcard |
| Optional | `input_2` | `*` | Wildcard |
| Output 1 | `output` | `*` | Wildcard |

<a name="node-22"></a>

### Text Bridge

Workflow ID `TextBridge` · Menu `ControlAltAI Nodes/Utility`

![Text Bridge · wiring diagram](../docs-cn/art/node-022.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text_input` | `STRING` | Text |
| Optional | `passthrough_text` | `STRING` | Connected input |
| Output 1 | `text_output` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-02.md)
