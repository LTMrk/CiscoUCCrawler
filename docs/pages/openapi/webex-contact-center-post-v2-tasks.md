---
doc_id: webex-contact-center-post-v2-tasks
source: webex-openapi-specs/public-spec/webex-contact-center.json
api: Webex Contact Center
api_version: 1.0.0
method: POST
path: /v2/tasks
operation_id: createTaskRouteV2
tags: Tasks
deprecated: false
scopes: 
license: CC-BY-4.0
retrieved_at: 2026-11-30T15:10:46.978094+00:00
---

# POST /v2/tasks

**API:** Webex Contact Center
**Área:** Tasks
**operationId:** `createTaskRouteV2`

## Resumen
Create Task

## Descripción
Creates a new contact center task using the v2 task contract. The request body must include a `channelProperties.channelType` discriminator to select the task variant — `workItem` for structured form tasks, `customMessaging` for conversational messaging tasks, or `telephony` for voice tasks.

On success, returns a `202` response containing the task ID, which can be used to track the task lifecycle.

For partner-initiated inbound tasks (`workItem`, `customMessaging`), use an access token from a Service App authorized for the customer organization. The token must include the `cjp:task_write` OAuth scope. When an authenticated agent initiates an outdial (`telephony`) task, ensure the `cjp:task_write` scope is included in the agent's access token.

## Cuerpo de la petición (application/json)
- (uno de:)
  - `origin` (object) (**requerido**): Origin of the task. For inbound `workItem` tasks, this represents the customer.
    - `address` (string) (**requerido**): Customer's identifier, such as an email address.
    - `name` (string): Optional human-readable display name for the customer.
    - `type` (string) (**requerido**): Must be `customerAddress` for `workItem` tasks. Valores: customerAddress.
  - `destination` (object) (**requerido**): Destination for the workItem task. The `type` must be `businessAddress`.
    - `address` (string) (**requerido**): Business address associated with the configured workItem channel entry point.
    - `type` (string) (**requerido**): Must be `businessAddress` for `workItem` tasks. Valores: businessAddress.
    - `name` (string): Optional destination display name.
  - `globalVariables` (object): Schema-free data map to pass specific data depending on the outbound type. Values are validated against the global variables configured in the organization. Supports a maximum of 30 tuples. Each tuple can have a key up to 200 bytes and a value up to 1024 bytes. In the developer portal, use the **Request Body (JSON)** tab to enter or edit `globalVariables` as a JSON object within the complete request body. **Migrating from v1:** Previously named `attributes`.
  - `channelProperties` (object) (**requerido**): Channel properties for a workItem Create Task request.
    - `channelType` (string) (**requerido**): Discriminator field. Must be `workItem` for custom channel task creation. Valores: workItem.
    - `channel` (string) (**requerido**): Identifier of the configured workItem channel in the organization. Required for `workItem` requests.
    - `message` (object) (**requerido**): Work item message payload.
      - `type` (string) (**requerido**): Must be `work-item-form` for work item messages. Valores: work-item-form.
      - `direction` (string) (**requerido**): Direction of the message. Must be lowercase `inbound`. Valores: inbound.
      - `aliasId` (string): Optional partner-assigned message identifier. May be a UUID or another string. If omitted, null or empty, the platform generates a message alias.
      - `workItemData` (object) (**requerido**): Structured key-value payload for the work item form. In the developer portal, use the **Request Body (JSON)** tab to enter or edit `channelProperties.message.workItemData` as a JSON object within the complete request body. Maximum 50 entries; keys up to 100 UTF-8 bytes, values up to 1024 UTF-8 bytes.
      - `timestampEpoch` (integer/int64) (**requerido**): Unix epoch timestamp in milliseconds representing when the work item was originated.
  - `origin` (object) (**requerido**): Origin of the task. For inbound `customMessaging` tasks, this represents the customer.
    - `address` (string) (**requerido**): Customer's identifier, such as an email address or user ID.
    - `name` (string): Optional human-readable display name for the customer.
    - `type` (string) (**requerido**): Must be `customerAddress` for `customMessaging` tasks. Valores: customerAddress.
  - `destination` (object) (**requerido**): Destination for the customMessaging task. The `type` must be `businessAddress`.
    - `address` (string) (**requerido**): Business address associated with the configured custom messaging channel entry point.
    - `type` (string) (**requerido**): Must be `businessAddress` for `customMessaging` tasks. Valores: businessAddress.
    - `name` (string): Optional destination display name.
  - `globalVariables` (object): Schema-free data map to pass specific data depending on the outbound type. Values are validated against the global variables configured in the organization. Supports a maximum of 30 tuples. Each tuple can have a key up to 200 bytes and a value up to 1024 bytes. In the developer portal, use the **Request Body (JSON)** tab to enter or edit `globalVariables` as a JSON object within the complete request body. **Migrating from v1:** Previously named `attributes`.
  - `channelProperties` (object) (**requerido**): Channel properties for a customMessaging Create Task request.
    - `channelType` (string) (**requerido**): Channel type for this request. Valores: customMessaging.
    - `channel` (string) (**requerido**): Identifier of the configured custom messaging channel in the organization. Required for `customMessaging` requests.
    - `message` (object) (**requerido**): Custom messaging message payload. The `type` field is a discriminator that determines the shape of the message. Use `text` for a plain text message, or `text-with-attachments` for a message with one or more file attachments.
  - `origin` (object): Optional origin of the outbound telephony task. When supplied, `address` is a configured outbound ANI in the organization; when omitted, Routing uses the agent's default outbound ANI.
    - `address` (string) (**requerido**): Configured outbound ANI used for the telephony call.
    - `name` (string): Optional display name. May be omitted or null for telephony tasks.
    - `type` (string) (**requerido**): Origin address type for the supplied outbound ANI. Must be `businessAddress`. Valores: businessAddress.
  - `destination` (object) (**requerido**): Destination for the telephony task. The `type` must be `phoneNumber`.
    - `address` (string) (**requerido**): The dial number to call. **Migrating from v1:** Previously the top-level `destination` field (plain string).
    - `type` (string) (**requerido**): Must be `phoneNumber` for `telephony` tasks. Valores: phoneNumber.
    - `name` (string): Optional destination display name.
  - `flowSettings` (object): Schema-free data map to pass specific data to the externalized flow settings. Supports a maximum of 15 tuples. Each tuple can have a key up to 200 bytes and a value up to 512 bytes.
  - `globalVariables` (object): Schema-free data map to pass specific data depending on the outbound type. Values are validated against the global variables configured in the organization. Supports a maximum of 30 tuples. Each tuple can have a key up to 200 bytes and a value up to 1024 bytes. In the developer portal, use the **Request Body (JSON)** tab to enter or edit `globalVariables` as a JSON object within the complete request body. **Migrating from v1:** Previously named `attributes`.
  - `channelProperties` (object) (**requerido**): Channel properties for a telephony Create Task request. Voice uses typed `taskParams` and does not include `message`.
    - `channelType` (string) (**requerido**): Discriminator field. Must be `telephony` for voice task creation. **Migrating from v1:** Previously named `mediaType`. Valores: telephony.
    - `taskParams` (object) (**requerido**): Telephony channel parameters.

### Create a workItem task — petición
```json
{
  "origin": {
    "address": "customer@domain.com",
    "name": "Customer Name",
    "type": "customerAddress"
  },
  "destination": {
    "address": "customer-support@biz.com",
    "type": "businessAddress"
  },
  "channelProperties": {
    "channelType": "workItem",
    "channel": "support-form",
    "message": {
      "type": "work-item-form",
      "direction": "inbound",
      "aliasId": "msg-001",
      "workItemData": {},
      "timestampEpoch": 1732786800000
    }
  }
}
```

### Create a telephony (callback) task — petición
```json
{
  "origin": {
    "address": "+18000000000",
    "name": null,
    "type": "businessAddress"
  },
  "destination": {
    "address": "+19780000000",
    "type": "phoneNumber"
  },
  "channelProperties": {
    "channelType": "telephony",
    "taskParams": {
      "type": "CALLBACK",
      "entryPointId": "aef6455f-ccd6-4261-bb00-e80f845c01b0",
      "callback": {
        "type": "immediate",
        "origin": "web",
        "number": "+19780000000"
      }
    }
  }
}
```

### Create a customMessaging task (text only) — petición
```json
{
  "origin": {
    "address": "customer@example.com",
    "name": "Customer Name",
    "type": "customerAddress"
  },
  "destination": {
    "address": "support@channel.biz",
    "type": "businessAddress"
  },
  "globalVariables": {
    "Account": "66776677"
  },
  "channelProperties": {
    "channelType": "customMessaging",
    "channel": "my-custom-channel",
    "message": {
      "type": "text",
      "direction": "inbound",
      "aliasId": "123e4567-e89b-12d3-a456-426614174000",
      "text": "Hello, I need help with my order.",
      "timestampEpoch": 1732786800000
    }
  }
}
```

### Create a customMessaging task (text with attachments) — petición
```json
{
  "origin": {
    "address": "customer@example.com",
    "name": "Customer Name",
    "type": "customerAddress"
  },
  "destination": {
    "address": "support@channel.biz",
    "type": "businessAddress"
  },
  "globalVariables": {
    "Account": "66776677"
  },
  "channelProperties": {
    "channelType": "customMessaging",
    "channel": "my-custom-channel",
    "message": {
      "type": "text-with-attachments",
      "direction": "inbound",
      "aliasId": "123e4567-e89b-12d3-a456-426614174001",
      "text": "Please see the attached screenshot.",
      "attachments": [
        {
          "url": "https://cdn.example.com/files/screenshot.png",
          "fileName": "screenshot.png",
          "mimeType": "image/png"
        }
      ],
      "timestampEpoch": 1732786800000
    }
  }
}
```

## Ejemplo de invocación
```bash
curl -X POST '/v2/tasks' \
  -H 'Authorization: Bearer <TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{}'
```

## Respuestas correctas
**202**: The new task was accepted for creation
- `meta` (object) (**requerido**): Response metadata.
  - `orgId` (string/uuid) (**requerido**): UUID of the organization, inferred from the authorization token.
- `data` (object) (**requerido**): Response data.
  - `id` (string/uuid) (**requerido**): UUID of the created task. Use this ID to monitor and manage the task lifecycle via subsequent API calls.

### Ejemplo — respuesta 202
```json
{
  "meta": {
    "orgId": "658d1102-8c11-4850-a809-d7a99cc1c22f"
  },
  "data": {
    "id": "768d1102-8c11-4850-a809-d7a99cc1c22e"
  }
}
```

## Respuestas de error
- **400**: Bad Request
- **401**: Unauthorized, Token is Invalid
- **403**: Forbidden Request
- **413**: Request body exceeds the 900,000-byte UTF-8 size limit
- **500**: Internal Server Error
- **503**: Service Unavailable

## Contexto de la API
The Webex Contact Center APIs allow developers to deeply integrate, configure, and manage cloud-based contact center solutions. These APIs cover agent lifecycle management, queue and routing configuration, customer journey tracking, and access to real-time and historical analytics. Use cases include embedding agent controls in custom UIs, automating workforce management, integrating with CRM and ticketing systems, and building custom reporting dashboards. The APIs empower organizations to deliver personalized, efficient customer experiences and optimize contact center operations.

---
> Fuente: webex/webex-openapi-specs (Cisco), licencia CC BY 4.0.
> https://github.com/webex/webex-openapi-specs