# AI 模型接口文档

这套 GitBook 文档由已实现的 relay OpenAPI 规范自动生成，已经排除了 `Files`、`Fine-tunes` 等未实现接口。

## 覆盖范围

- OpenAI 兼容模型访问
- Chat Completions 与 Responses API
- Embeddings、音频、图片、视频接口
- Claude、Gemini、Rerank、审核、Realtime 接口

## 服务地址

```text
https://你的域名.example.com
```

## 鉴权方式

大多数接口使用 Bearer Token：

```http
Authorization: Bearer sk-xxxx
```

## 已实现接口数量

- 28 个 path
