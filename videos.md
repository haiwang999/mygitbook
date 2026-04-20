# Videos

This section lists the implemented endpoints under this capability.

## Create video

`POST` `/v1/videos`

OpenAI-compatible video generation endpoint.

Reference: https://platform.openai.com/docs/api-reference/videos/create

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

### Request Body

- Content-Type: `multipart/form-data`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| model | string | no | 模型名称 |
| prompt | string | no | 提示词 |
| seconds | string | no | 生成秒数 |
| input_reference | string | no | 参考图片文件 |

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | 成功创建视频任务 | object |
| 400 | 请求参数错误 | ErrorResponse |

## Get video task status

`GET` `/v1/videos/{task_id}`

OpenAI-compatible endpoint for querying video task status.

Returns detailed task status information.

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| task_id | path | string | yes | 视频任务 ID |

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | 成功获取视频任务状态 | object |
| 404 | 任务不存在 | ErrorResponse |

## Get video content

`GET` `/v1/videos/{task_id}/content`

Get the generated video file content for a completed task.

This endpoint proxies the video file stream.

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| task_id | path | string | yes | 视频任务 ID |

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | 成功获取视频内容 | string |
| 404 | 视频不存在或未完成 | ErrorResponse |

## Kling text-to-video

`POST` `/kling/v1/videos/text2video`

Generate a video from a text prompt using Kling models.

Supported models include `kling-v1`, `kling-v1-5`, and more.

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

### Request Body

- Content-Type: `application/json`
- Schema: `VideoRequest`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| model | string | no | 模型/风格 ID |
| prompt | string | no | 文本描述提示词 |
| image | string | no | 图片输入 (URL 或 Base64) |
| duration | number | no | 视频时长（秒） |
| width | integer | no | 视频宽度 |
| height | integer | no | 视频高度 |
| fps | integer | no | 视频帧率 |
| seed | integer | no | 随机种子 |
| n | integer | no | 生成视频数量 |
| response_format | string | no | 响应格式 |
| user | string | no | 用户标识 |
| metadata | object | no | 扩展参数 (如 negative_prompt, style, quality_level 等) |

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | 成功创建视频生成任务 | VideoResponse |
| 400 | 请求参数错误 | ErrorResponse |

## Get Kling text-to-video task status

`GET` `/kling/v1/videos/text2video/{task_id}`

Query the status and result of a Kling text-to-video task.

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| task_id | path | string | yes | 任务 ID |

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | 成功获取任务状态 | VideoTaskResponse |
| 404 | 任务不存在 | ErrorResponse |

## Kling image-to-video

`POST` `/kling/v1/videos/image2video`

Generate a video from an image using Kling models.

The `image` field accepts either an image URL or Base64-encoded image data.

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

### Request Body

- Content-Type: `application/json`
- Schema: `VideoRequest`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| model | string | no | 模型/风格 ID |
| prompt | string | no | 文本描述提示词 |
| image | string | no | 图片输入 (URL 或 Base64) |
| duration | number | no | 视频时长（秒） |
| width | integer | no | 视频宽度 |
| height | integer | no | 视频高度 |
| fps | integer | no | 视频帧率 |
| seed | integer | no | 随机种子 |
| n | integer | no | 生成视频数量 |
| response_format | string | no | 响应格式 |
| user | string | no | 用户标识 |
| metadata | object | no | 扩展参数 (如 negative_prompt, style, quality_level 等) |

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | 成功创建视频生成任务 | VideoResponse |
| 400 | 请求参数错误 | ErrorResponse |

## Get Kling image-to-video task status

`GET` `/kling/v1/videos/image2video/{task_id}`

Query the status and result of a Kling image-to-video task.

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| task_id | path | string | yes | 任务 ID |

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | 成功获取任务状态 | VideoTaskResponse |
| 404 | 任务不存在 | ErrorResponse |

## Jimeng video generation

`POST` `/jimeng/`

Jimeng official API style endpoint for video generation.

Use the `Action` query parameter to choose the operation:
- `CVSync2AsyncSubmitTask`: submit a video generation task
- `CVSync2AsyncGetResult`: query task result

The `Action` and `Version` query parameters are required.

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| Action | query | string | yes | API 操作类型 |
| Version | query | string | yes | API 版本 |

### Request Body

- Content-Type: `application/json`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| req_key | string | no | 请求类型标识 |
| prompt | string | no | 文本描述 |
| binary_data_base64 | array[string] | no | Base64 编码的图片数据 |

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | 成功处理请求 | object |
| 400 | 请求参数错误 | ErrorResponse |

## Create video generation task

`POST` `/v1/video/generations`

Submit a video generation task. Supports both text-to-video and image-to-video workflows.

Returns a task ID that can be used with the GET status endpoint.

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

### Request Body

- Content-Type: `application/json`
- Schema: `VideoRequest`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| model | string | no | 模型/风格 ID |
| prompt | string | no | 文本描述提示词 |
| image | string | no | 图片输入 (URL 或 Base64) |
| duration | number | no | 视频时长（秒） |
| width | integer | no | 视频宽度 |
| height | integer | no | 视频高度 |
| fps | integer | no | 视频帧率 |
| seed | integer | no | 随机种子 |
| n | integer | no | 生成视频数量 |
| response_format | string | no | 响应格式 |
| user | string | no | 用户标识 |
| metadata | object | no | 扩展参数 (如 negative_prompt, style, quality_level 等) |

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | 成功创建视频生成任务 | VideoResponse |
| 400 | 请求参数错误 | ErrorResponse |

## Get video generation task status

`GET` `/v1/video/generations/{task_id}`

Query the status and result of a video generation task.

Task status values:
- `queued`: waiting in queue
- `in_progress`: generation in progress
- `completed`: finished successfully
- `failed`: generation failed

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| task_id | path | string | yes | 任务 ID |

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | 成功获取任务状态 | VideoTaskResponse |
| 404 | 任务不存在 | ErrorResponse |
