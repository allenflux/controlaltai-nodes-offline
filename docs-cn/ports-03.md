# ControlAltAI Nodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Switch (Two Way)](#node-21) | `TwoWaySwitch` | 1 / 2 | `*` |
| [Text Bridge](#node-22) | `TextBridge` | 1 / 1 | `STRING` |

<a name="node-21"></a>

### Switch (Two Way)

工作流标识 `TwoWaySwitch`　·　菜单 `ControlAltAI Nodes/Logic`

![Switch (Two Way) · 接线图](art/node-021.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `selection_setting` | `INT` | 1 ～ 2 |
| 可选 | `input_1` | `*` | 通配类型 |
| 可选 | `input_2` | `*` | 通配类型 |
| 输出 1 | `output` | `*` | 通配类型 |

<a name="node-22"></a>

### Text Bridge

工作流标识 `TextBridge`　·　菜单 `ControlAltAI Nodes/Utility`

![Text Bridge · 接线图](art/node-022.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text_input` | `STRING` | 文本 |
| 可选 | `passthrough_text` | `STRING` | 接线输入 |
| 输出 1 | `text_output` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)
