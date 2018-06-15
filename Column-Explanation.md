| Flow Column | Meaning |
| :-------- | :--------|
| title | 流程名称 |

| Field Column | Meaning |
| :-------- | :--------|
| title | 字段名称 |
| description | 字段描述 |

| Vertex Column | Meaning |
| :-------- | :--------|
| name | 节点名称 |
| type | 节点类型 |

| Edge Column | Meaning |
| :-------- | :--------|
| from_vertex_id | 入节点id |
| to_vertex_id | 出节点id |

| Journey Column | Meaning |
| :-------- | :--------|
| sn | 流程编号 |
| status | 状态 |
| current_vertex_id | 当前节点id |
| reviewer_vertex_ids | 已完成的节点ids |


| User Column | Meaning |
| :-------- | :--------|
| name | 姓名 |
| identifier | 识别码 |
| headimgurl | 头像 |


| Assignment Column | Meaning |
| :-------- | :--------|
| vertex_id | 节点id |
| status | 状态 |

| Response Column | Meaning |
| :-------- | :--------|
| cached_values | `json` 数据 |

| Journey Status | Meaning |
| :-------- | :--------|
| processing | 处理中 |
| finished | 已完成 |
| suspended | 异常 |
| cancelled | 用户撤销 |
| receding | 回退 |
| aborted | 管理员终止 |
