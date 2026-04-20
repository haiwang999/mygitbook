# 模型列表

本节列出该能力下当前已实现的接口。

## 获取模型列表

`GET` `/v1/models`

获取当前可用的模型列表。

根据请求头自动识别返回格式：
- 包含 `x-api-key` 和 `anthropic-version` 头时返回 Anthropic 格式
- 包含 `x-goog-api-key` 头或 `key` 查询参数时返回 Gemini 格式
- 其他情况返回 OpenAI 格式

### 鉴权

- Bearer Token (`Authorization: Bearer <token>`)

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- | --- |
| key | query | string | no | Google API Key (用于 Gemini 格式) |
| x-api-key | header | string | no | Anthropic API Key (用于 Claude 格式) |
| anthropic-version | header | string | no | Anthropic API 版本 |
| x-goog-api-key | header | string | no | Google API Key (用于 Gemini 格式) |

### 返回

| 状态码 | 说明 | Schema |
| --- | --- | --- |
| 200 | 成功获取模型列表 | ModelsResponse |
| 401 | 认证失败 | ErrorResponse |

## Gemini 格式获取

`GET` `/v1beta/models`

以 Gemini API 格式返回可用模型列表

### 鉴权

- Bearer Token (`Authorization: Bearer <token>`)

### 返回

| 状态码 | 说明 | Schema |
| --- | --- | --- |
| 200 | 成功获取模型列表 | GeminiModelsResponse |
