- Flow: 管理员创建的流程
  - Field: 发起人所需要填写的字段
  - Vertex & Edge: 节点和边，可以构建出流程的策略图

- Journey: 用户发起的流程
  - Assignment: 处理者收到的任务
    - Response: 处理者填写的数据
  - Moment: 一条流程所有的事件，发起、通过、拒绝、转交...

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

| Journey Status | Meaning |
| :-------- | :--------|
| processing | 处理中 |
| finished | 已完成 |
| suspended | 异常 |
| cancelled | 用户撤销 |
| receding | 回退 |
| aborted | 管理员终止 |

| Assignment Column | Meaning |
| :-------- | :--------|
| vertex_id | 节点id |
| status | 状态 |
| operation_data | 处理的相关数据 |
| operation_data[comment] | 处理意见 |
| operation_data[esignature] | 电子签名，base64编码的图片 |
| operation_data[next_vertex_id] | 下一节点id |
| operation_data[next_reviewer_ids] | 指定下一节点处理人id |
| operation_data[duration_thresholds] | 下一节点处理时间限制 |
| operation_data[carbon_copy_user_ids] | 抄送给其他用户id |

| Moment Column | Meaning |
| :-------- | :--------|
| status | 意义参考journey status |
| comment | 处理意见 |
| esignature | 电子签名，base64编码的图片 |
| vertex_id | 处理节点id |
| user | 发起人或处理人 |


| User Column | Meaning |
| :-------- | :--------|
| name | 姓名 |
| identifier | 识别码 |
| headimgurl | 头像 |

| Response Column | Meaning |
| :-------- | :--------|
| cached_values | `json` 数据 |

**Response cached_values 说明**
> 展示建议使用`text_value`

一般字段
```
  {
    `field_id`: {
      {
        value: [...],
        text_value: [...],
        exported_value: [...]
      }
    }
  }
```

明细(`Field::Detail`)字段

```
  {
    `detail_id`: {
      group_ids: [...],
      child_ids: [...]
    }
  }

```

明细内的字段

```
{
  `child_id`: {
    grouped_ids: [...],
    grouped_values: [
      `group_id`: {
        group_id: `group_id`,
        value: [...],
        text_value: [...],
        exported_value: [...]
      }
    ]
  }
}

```