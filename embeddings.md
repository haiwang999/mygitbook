# Embeddings

This section lists the implemented endpoints under this capability.

## Create embeddings

`POST` `/v1/embeddings`

Convert text into vector embeddings.

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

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
