### Wechat Client api-v4
  - [jsapi_ticket](#jsapi_ticket)

#### jsapi_ticket

`GET /api/v4/wechat_clients/jsapi_tickets`

**Parameters**
`None`

**Response**
```
Status: 200 OK
```

```json
{
    "ticket": "sM4AOVdWfPE4DxkXGEs8VAT3lleStXwJQ-0K5TVdAa6VYKz9sECvxATXHT4fR5Vcqy8B4XnR3_fiV-xuSIWfjQ",
    "expired_at": "1535715059" // 过期的 unix 时间戳
}
```