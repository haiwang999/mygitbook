# Models

This section lists the implemented endpoints under this capability.

## List models

`GET` `/v1/models`

Get the list of currently available models.

The response format is inferred from request headers:
- Return Anthropic format when `x-api-key` and `anthropic-version` are present
- Return Gemini format when `x-goog-api-key` is present or the `key` query parameter is provided
- Otherwise return OpenAI format

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| key | query | string | no | Google API Key (用于 Gemini 格式) |
| x-api-key | header | string | no | Anthropic API Key (用于 Claude 格式) |
| anthropic-version | header | string | no | Anthropic API 版本 |
| x-goog-api-key | header | string | no | Google API Key (用于 Gemini 格式) |

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | 成功获取模型列表 | ModelsResponse |
| 401 | 认证失败 | ErrorResponse |

## List models in Gemini format

`GET` `/v1beta/models`

Return the available model list in Gemini API format.

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | 成功获取模型列表 | GeminiModelsResponse |
