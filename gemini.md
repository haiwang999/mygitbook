# Gemini

This section lists the implemented endpoints under this capability.

## Gemini image generation (Nano Banana)

`POST` `/v1beta/models/{model}:generateContent`

Gemini image generation endpoint.

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| model | path | string | yes | 模型名称 |

### Request Body

- Content-Type: `application/json`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| contents | array[object] | yes | - |
| generationConfig | object | yes | - |

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | 成功 | GeminiResponse |

## Gemini embeddings

`POST` `/v1/engines/{model}/embeddings`

Create embeddings with the specified engine or model.

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| model | path | string | yes | 模型/引擎 ID |

### Request Body

- Content-Type: `application/json`
- Schema: `EmbeddingRequest`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| model | string | yes | - |
| input | - | yes | 要嵌入的文本 |
| encoding_format | string | no | - |
| dimensions | integer | no | 输出向量维度 |

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | 成功创建嵌入 | EmbeddingResponse |
