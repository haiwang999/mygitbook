# Audio

This section lists the implemented endpoints under this capability.

## Create transcription

`POST` `/v1/audio/transcriptions`

Convert audio into text.

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

### Request Body

- Content-Type: `multipart/form-data`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| file | string | yes | 音频文件 |
| model | string | yes | - |
| language | string | no | ISO-639-1 语言代码 |
| prompt | string | no | - |
| response_format | string | no | - |
| temperature | number | no | - |
| timestamp_granularities | array[string] | no | - |

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | 成功转录 | AudioTranscriptionResponse |

## Create translation

`POST` `/v1/audio/translations`

Translate audio into English text.

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

### Request Body

- Content-Type: `multipart/form-data`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| file | string | yes | - |
| model | string | yes | - |
| prompt | string | no | - |
| response_format | string | no | - |
| temperature | number | no | - |

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | 成功翻译 | AudioTranscriptionResponse |

## Create speech

`POST` `/v1/audio/speech`

Convert text into audio.

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

### Request Body

- Content-Type: `application/json`
- Schema: `SpeechRequest`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| model | string | yes | - |
| input | string | yes | 要转换的文本 |
| voice | string | yes | - |
| response_format | string | no | - |
| speed | number | no | - |

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | 成功生成音频 | string |
