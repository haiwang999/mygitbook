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
| key | query | string | no | Google API key (for Gemini format) |
| x-api-key | header | string | no | Anthropic API key (for Claude format) |
| anthropic-version | header | string | no | Anthropic API version |
| x-goog-api-key | header | string | no | Google API key (for Gemini format) |

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | Model list retrieved successfully | ModelsResponse |
| 401 | Authentication failed | ErrorResponse |

## List models in Gemini format

`GET` `/v1beta/models`

Return the available model list in Gemini API format.

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | Model list retrieved successfully | GeminiModelsResponse |
