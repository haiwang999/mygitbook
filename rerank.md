# Rerank

This section lists the implemented endpoints under this capability.

## Rerank documents

`POST` `/v1/rerank`

Rerank documents by relevance to the supplied query.

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

### Request Body

- Content-Type: `application/json`
- Schema: `RerankRequest`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| model | string | yes | - |
| query | string | yes | 查询文本 |
| documents | array | yes | 要重排序的文档列表 |
| top_n | integer | no | 返回前 N 个结果 |
| return_documents | boolean | no | - |

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | 成功重排序 | RerankResponse |
