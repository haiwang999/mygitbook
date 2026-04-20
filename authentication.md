# 鉴权说明

## Bearer Token

大多数 relay 接口使用 OpenAI 兼容的鉴权头：

```http
Authorization: Bearer sk-xxxx
```

## 厂商特定请求头

- Claude 格式接口通常需要 `anthropic-version` 这类请求头。
- Gemini 格式接口可能使用 `x-goog-api-key` 或 `key` 查询参数。

## 备注

- 生产环境建议使用 HTTPS。
- 用户 Token 与上游厂商 Key 应分开管理。
