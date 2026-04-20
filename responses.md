# Responses API

This section lists the implemented endpoints under this capability.

## Create response (OpenAI Responses API)

`POST` `/v1/responses`

OpenAI Responses API endpoint for creating model responses.
Supports multi-turn conversations, tool calls, reasoning, and more.

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

### Request Body

- Content-Type: `application/json`
- Schema: `ResponsesRequest`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| model | string | yes | - |
| input | - | no | 输入内容，可以是字符串或消息数组 |
| instructions | string | no | - |
| max_output_tokens | integer | no | - |
| temperature | number | no | - |
| top_p | number | no | - |
| stream | boolean | no | - |
| tools | array[object] | no | - |
| tool_choice | - | no | - |
| reasoning | object | no | - |
| previous_response_id | string | no | - |
| truncation | string | no | - |

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | 成功创建响应 | ResponsesResponse |

## Compact conversation (OpenAI Responses API)

`POST` `/v1/responses/compact`

OpenAI Responses API endpoint for compacting long conversations.

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

### Request Body

- Content-Type: `application/json`
- Schema: `ResponsesCompactionRequest`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| model | string | yes | - |
| input | - | no | 输入内容，可以是字符串或消息数组 |
| instructions | string | no | - |
| previous_response_id | string | no | - |

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | 成功压缩对话 | ResponsesCompactionResponse |
