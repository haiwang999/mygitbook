# Embeddings

本节列出该能力下当前已实现的接口。

## 创建文本嵌入

`POST` `/v1/embeddings`

将文本转换为向量嵌入

### 鉴权

- Bearer Token (`Authorization: Bearer <token>`)

### 请求体

- Content-Type: `application/json`
- Schema: `EmbeddingRequest`

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| model | string | yes | - |
| input | - | yes | 要嵌入的文本 |
| encoding_format | string | no | - |
| dimensions | integer | no | 输出向量维度 |

### 返回

| 状态码 | 说明 | Schema |
| --- | --- | --- |
| 200 | 成功创建嵌入 | EmbeddingResponse |
