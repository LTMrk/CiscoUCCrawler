---
doc_id: webex-contact-center-post-v2-tasks-taskid-messages
source: webex-openapi-specs/public-spec/webex-contact-center.json
api: Webex Contact Center
api_version: 1.0.0
method: POST
path: /v2/tasks/{taskId}/messages
operation_id: appendTaskMessageV2
tags: Tasks
deprecated: false
scopes: 
license: CC-BY-4.0
retrieved_at: 2026-11-30T15:10:46.978537+00:00
---

# POST /v2/tasks/{taskId}/messages

**API:** Webex Contact Center
**Área:** Tasks
**operationId:** `appendTaskMessageV2`

## Resumen
Append Task Message

## Descripción
Appends an inbound Custom Messaging message or updates Work Item metadata for an existing task. Use this API after the initial task has been created through Create Task. Inbound message appends require an access token from a Service App authorized for the customer organization. The token must include the `cjp:task_write` OAuth scope.

On success, returns a `202` response containing the append event identifier as `data.id`. Partners can use this identifier to correlate subsequent webhook delivery for the appended message.

## Parámetros
- `taskId` [path] (string/uuid) (**requerido**): UUID of the existing task to which the message will be appended.

## Cuerpo de la petición (application/json)
- (uno de:)
  - `channelProperties` (object) (**requerido**): Channel properties for a Work Item metadata update.
    - `channelType` (string) (**requerido**): Channel type for this request. Must be `workItem`. Valores: workItem.
    - `channel` (string) (**requerido**): Identifier of the configured workItem channel in the organization. Required for `workItem` requests.
    - `message` (object) (**requerido**): Work item message payload.
      - `type` (string) (**requerido**): Message type. Must be `work-item-form`. Valores: work-item-form.
      - `direction` (string) (**requerido**): Direction of the message. Must be lowercase `inbound`. Valores: inbound.
      - `aliasId` (string): Optional partner-assigned message identifier. May be a UUID or another string. If omitted, null or empty, the platform generates a message alias.
      - `workItemData` (object) (**requerido**): Structured key-value payload for the work item form. In the developer portal, use the **Request Body (JSON)** tab to enter or edit `channelProperties.message.workItemData` as a JSON object within the complete request body. Maximum 50 entries; keys up to 100 UTF-8 bytes, values up to 1024 UTF-8 bytes. For updates, include at least one field defined in the Work Item asset schema and send only changed fields. Unchanged required fields need not be repeated; an included required field must have a nonempty string value.
      - `timestampEpoch` (integer/int64) (**requerido**): Unix epoch timestamp in milliseconds representing when the work item was originated.
  - `channelProperties` (object) (**requerido**): Custom Messaging channel properties. Use `message.type` to select `text` or `text-with-attachments`. The channel type and channel must match those used to create the task. The compact UTF-8 channelProperties object must not exceed 900,000 bytes. Configured channel messaging policies also apply.
    - `channelType` (string) (**requerido**): Channel type for this request. Must be `customMessaging`. Valores: customMessaging.
    - `channel` (string) (**requerido**): Identifier of the configured custom messaging channel in the organization. Required for `customMessaging` requests.
    - `message` (object) (**requerido**): Custom Messaging message payload. The `type` field selects `text` or `text-with-attachments`.

### Update Work Item metadata — petición
```json
{
  "channelProperties": {
    "channelType": "workItem",
    "channel": "custom-channel-name",
    "message": {
      "type": "work-item-form",
      "direction": "inbound",
      "aliasId": "alias-wi-001",
      "workItemData": {
        "name": "customer name",
        "email": "customer@domain.com"
      },
      "timestampEpoch": 1732786800000
    }
  }
}
```

### Append a customMessaging text message — petición
```json
{
  "channelProperties": {
    "channelType": "customMessaging",
    "channel": "custom-channel-name",
    "message": {
      "type": "text",
      "direction": "inbound",
      "aliasId": "123e4567-e89b-12d3-a456-426614174000",
      "text": "I have additional details to share.",
      "timestampEpoch": 1732786800000
    }
  }
}
```

### Append a customMessaging message with attachments — petición
```json
{
  "channelProperties": {
    "channelType": "customMessaging",
    "channel": "custom-channel-name",
    "message": {
      "type": "text-with-attachments",
      "direction": "inbound",
      "aliasId": "123e4567-e89b-12d3-a456-426614174001",
      "text": "Please review the attached files.",
      "attachments": [
        {
          "fileName": "details.pdf",
          "mimeType": "application/pdf",
          "url": "https://cdn.example.com/files/details.pdf"
        }
      ],
      "timestampEpoch": 1732786800000
    }
  }
}
```

### Append an attachment with empty text and no supplied alias — petición
```json
{
  "channelProperties": {
    "channelType": "customMessaging",
    "channel": "custom-channel-name",
    "message": {
      "type": "text-with-attachments",
      "direction": "inbound",
      "text": "",
      "attachments": [
        {
          "fileName": "details.pdf",
          "url": "https://cdn.example.com/files/details.pdf"
        }
      ],
      "timestampEpoch": 1732786800000
    }
  }
}
```

## Ejemplo de invocación
```bash
curl -X POST '/v2/tasks/<taskId>/messages' \
  -H 'Authorization: Bearer <TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{}'
```

## Respuestas correctas
**202**: Accepted. The response returns the append event identifier in `data.id`.
- `meta` (object) (**requerido**): Response metadata.
  - `orgId` (string/uuid) (**requerido**): UUID of the organization, inferred from the authorization token.
- `data` (object) (**requerido**): Response data.
  - `id` (string/uuid) (**requerido**): Append event identifier for the message. If `aliasId` in the Append Task Message request is a valid UUID, the platform reuses it as the event identifier; otherwise a UUID is generated. Use this ID to correlate downstream webhook delivery for the appended message.

### Ejemplo — respuesta 202
```json
{
  "meta": {
    "orgId": "658d1102-8c11-4850-a809-d7a99cc1c22f"
  },
  "data": {
    "id": "123e4567-e89b-12d3-a456-426614174000"
  }
}
```

## Respuestas de error
- **400**: Bad Request
- **401**: Unauthorized, Token is Invalid
- **403**: Forbidden Request
- **429**: Too Many Requests
- **500**: Internal Server Error

## Contexto de la API
The Webex Contact Center APIs allow developers to deeply integrate, configure, and manage cloud-based contact center solutions. These APIs cover agent lifecycle management, queue and routing configuration, customer journey tracking, and access to real-time and historical analytics. Use cases include embedding agent controls in custom UIs, automating workforce management, integrating with CRM and ticketing systems, and building custom reporting dashboards. The APIs empower organizations to deliver personalized, efficient customer experiences and optimize contact center operations.

---
> Fuente: webex/webex-openapi-specs (Cisco), licencia CC BY 4.0.
> https://github.com/webex/webex-openapi-specs