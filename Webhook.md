### Webhook

Http Header: `X-Slp-Event` 事件名称

#### All Events
  - `AssignmentEvent`

#### Payload

**AssignmentEvent**

| Key | Type | Description |
| :-------- | :--------| :--------|
| `action` | `string` |  |
| `assignemnt` | `object` |  |
| `assignemnt[response]` | `object` | 填写的数据 |
| `assignment[journey]` | `object` | 用户发起的一条流程 |
| `assignment[user]` | `User` | 发起人 or 处理人 |
| `flow` | `object` |  |

**action** 可能值
  - `proposed` 发起
  - `approved` 通过
  - `refused` 回退
  - `transferred` 转交
  - `cancelled` 发起人撤销
  - `suspended` 异常
  - `finished` 流程完成
  - `aborted` 管理员终止