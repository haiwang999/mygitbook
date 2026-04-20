# Moderations

This section lists the implemented endpoints under this capability.

## Create moderation

`POST` `/v1/moderations`

Check whether text content violates usage policies.

### Authentication

- Bearer Token (`Authorization: Bearer <token>`)

### Request Body

- Content-Type: `application/json`
- Schema: `ModerationRequest`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| input | - | yes | - |
| model | string | no | - |

### Responses

| Status | Description | Schema |
| --- | --- | --- |
| 200 | Moderation completed successfully | ModerationResponse |
