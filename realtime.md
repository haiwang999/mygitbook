# Realtime

本节列出该能力下当前已实现的接口。

## 实时 WebSocket 连接

`GET` `/v1/realtime`

建立 WebSocket 连接用于实时对话。

**注意**: 这是一个 WebSocket 端点，需要使用 WebSocket 协议连接。

连接 URL 示例: `wss://api.example.com/v1/realtime?model=gpt-4o-realtime`

### 鉴权

- Bearer Token (`Authorization: Bearer <token>`)

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- | --- |
| model | query | string | no | 要使用的模型 |

### 返回

| 状态码 | 说明 | Schema |
| --- | --- | --- |
| 101 | WebSocket 协议切换 | - |
| 400 | 请求错误 | ErrorResponse |
