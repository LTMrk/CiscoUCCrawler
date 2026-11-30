---
doc_id: webex-contact-center-post-organization-orgid-multimedia-profile-bulk
source: webex-openapi-specs/public-spec/webex-contact-center.json
api: Webex Contact Center
api_version: 1.0.0
method: POST
path: /organization/{orgid}/multimedia-profile/bulk
operation_id: saveAllConfigMultimediaProfile
tags: Multimedia Profile
deprecated: false
scopes: 
license: CC-BY-4.0
retrieved_at: 2026-11-30T15:10:46.866915+00:00
---

# POST /organization/{orgid}/multimedia-profile/bulk

**API:** Webex Contact Center
**Área:** Multimedia Profile
**operationId:** `saveAllConfigMultimediaProfile`

## Resumen
Bulk save Multimedia Profiles

## Descripción
Create, Update or delete Multimedia Profiles in bulk in a given organization.

## Parámetros
- `orgid` [path] (string) (**requerido**): Organization ID to be used for this operation. The specified security token must have permission to interact with the organization.

## Cuerpo de la petición (application/json)
- `items` (array): List of items in the bulk request.
  - `itemIdentifier` (integer/int32): Unique item identifier for a bulk operation.
  - `item` (object): Multimedia Profile schema.
    - `organizationId` (string/uuid): ID of the contact center organization. This field is required for all bulk save operations. Long. max: 36.
    - `id` (string): ID of this contact center resource. It should not be specified when creating a new resource. However, it is mandatory when updating a resource.
    - `version` (integer/int32): The version of this resource. For a newly created resource, it will be 0 unless specified otherwise.
    - `name` (string) (**requerido**): Enter the name for the multimedia profile. Generally, use names that indicate the type of the profile, such as Default Telephony Profile. Long. max: 80.
    - `description` (string): Enter a description for the multimedia profile. Long. max: 255.
    - `chat` (integer/int32) (**requerido**): Define the upper limits for this channel type. It should range from 0 or 1(depends on the 'BlendingMode') to 5.
    - `email` (integer/int32) (**requerido**): Define the upper limits for this channel type. It should range from 0 to 5.
    - `telephony` (integer/int32) (**requerido**): Define the upper limits for this channel type. It should be either 0 or 1(depends on the 'BlendingMode').
    - `social` (integer/int32) (**requerido**): Define the upper limits for this channel type. It should range from 0 to 5.
    - `workItem` (integer/int32): Define the upper limits for this channel type. It should range from 0 to 5.
    - `customMessaging` (integer/int32): Define the upper limits for this channel type. It should range from 0 to 5.
    - `active` (boolean) (**requerido**): Specify whether the multimedia profile is active or not.
    - `blendingModeEnabled` (boolean) (**requerido**): Specify whether the blending mode is enabled or not for a multimedia profile.
    - `blendingMode` (string) (**requerido**): Blending mode can be one the following:  BLENDED: This mode allows agents to handle multiple contacts of different channel types simultaneously. Number of contacts that you can set for Voice: 0–1 and for Chat, Email, and Social Channel: 0–5  BLENDED_REALTIME: This allows agents to handle a contact of one real-time channel at a time - either voice or chat. Along with this they can handle non-realtime contacts which include email and social channels. Number of contacts that you can set for Voice: 1 (mandatory), Chat: 1–5, Email and Social Channel: 0–5  EXCLUSIVE: This mode allows agents to focus on one customer contact at a time.
    - `systemDefault` (boolean): Indicates whether the created resource is system created or not
    - `manuallyAssignable` (object): Multimedia Profile Channel schema.
      - `organizationId` (string/uuid): ID of the contact center organization. This field is required for all bulk save operations. Long. max: 36.
      - `id` (string): ID of this contact center resource. It should not be specified when creating a new resource. However, it is mandatory when updating a resource.
      - `version` (integer/int32): The version of this resource. For a newly created resource, it will be 0 unless specified otherwise.
      - `telephony` (integer/int32) (**requerido**): Define the upper limits for this channel type. It should be either 0 or 1.
      - `chat` (integer/int32) (**requerido**): Define the upper limits for this channel type. It should range from 0 to 5.
      - `email` (integer/int32) (**requerido**): Define the upper limits for this channel type. It should range from 0 to 10.
      - `social` (integer/int32) (**requerido**): Define the upper limits for this channel type. It should range from 0 to 5.
      - `workItem` (integer/int32): Define the upper limits for this channel type. It should range from 0 to 10.
      - `customMessaging` (integer/int32): Define the upper limits for this channel type. It should range from 0 to 10.
      - `createdTime` (integer/int64): This is the created time of the entity.
      - `lastUpdatedTime` (integer/int64): This is the updated time of the entity.
    - `pauseAndResume` (object): Pause And Resume schema.
      - `email` (integer/int32) (**requerido**): Define the maximum number of contacts that can be paused for email channel.
      - `social` (integer/int32) (**requerido**): Define the maximum number of contacts that can be paused for social channel.
      - `workItem` (integer/int32): Define the maximum number of contacts that can be paused for workItem channel.
      - `customMessaging` (integer/int32): Define the maximum number of contacts that can be paused for customMessaging channel.
    - `createdTime` (integer/int64): This is the created time of the entity.
    - `lastUpdatedTime` (integer/int64): This is the updated time of the entity.
  - `requestAction` (string): Identifier for action type. Possible values are `SAVE` and `DELETE`.

## Ejemplo de invocación
```bash
curl -X POST '/organization/<orgid>/multimedia-profile/bulk' \
  -H 'Authorization: Bearer <TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{}'
```

## Respuestas correctas
**207**: Multi-Status
- `items` (array):
  - `itemIdentifier` (integer/int32): Unique item identifier for a bulk operation.
  - `status` (integer/int32): Indicates the error status code.
  - `operationType` (string): The kind of operation desired of an entity. Valores: CREATE, UPDATE, DELETE, GET.
  - `href` (string): The resource URI of an entity.
  - `apiError` (object): Response body for an API error.
    - `trackingId` (string): An opaque identifier for mapping protocol failures to service internal codes.   When specified in a request, it can be used for co-relating events across services
    - `error` (object): An object containing details about the error.

## Respuestas de error
- **400**: The request was invalid and cannot be served. An accompanying error message will explain further
  Ejemplo:
```json
{
  "trackingId": "ccconfig_af9eecc5-0472-4549-9a83-2afdae0d4ba0",
  "error": {
    "key": "400",
    "reason": "Test reason",
    "message": [
      {
        "description": "Test error",
        "code": "400",
        "entity": "cc_user",
        "references": []
      }
    ]
  }
}
```
- **401**: Unauthorized Operation
  Ejemplo:
```json
{
  "trackingId": "ccconfig_af9eecc5-0472-4549-9a83-2afdae0d4ba0",
  "error": {
    "key": "401",
    "reason": "Test reason",
    "message": [
      {
        "description": "Test error",
        "code": "401",
        "entity": "cc_user",
        "references": []
      }
    ]
  }
}
```
- **403**: Operation is forbidden
  Ejemplo:
```json
{
  "trackingId": "ccconfig_af9eecc5-0472-4549-9a83-2afdae0d4ba0",
  "error": {
    "key": "403",
    "reason": "Test reason",
    "message": [
      {
        "description": "Test error",
        "code": "403",
        "entity": "cc_user",
        "references": []
      }
    ]
  }
}
```
- **409**: Similar entity is already present
  Ejemplo:
```json
{
  "trackingId": "ccconfig_af9eecc5-0472-4549-9a83-2afdae0d4ba0",
  "error": {
    "key": "409",
    "reason": "Test reason",
    "message": [
      {
        "description": "Test error",
        "code": "409",
        "entity": "cc_user",
        "references": []
      }
    ]
  }
}
```
- **429**: Too many requests have been sent in a given amount of time and the request has been rate limited
  Ejemplo:
```json
{
  "trackingId": "ccconfig_af9eecc5-0472-4549-9a83-2afdae0d4ba0",
  "error": {
    "key": "429",
    "reason": "Test reason",
    "message": [
      {
        "description": "Test error",
        "code": "429",
        "entity": "cc_user",
        "references": []
      }
    ]
  }
}
```
- **500**: An Unexpected Error Occurred
  Ejemplo:
```json
{
  "trackingId": "ccconfig_af9eecc5-0472-4549-9a83-2afdae0d4ba0",
  "error": {
    "key": "500",
    "reason": "Test reason",
    "message": [
      {
        "description": "Test error",
        "code": "500",
        "entity": "cc_user",
        "references": []
      }
    ]
  }
}
```

## Contexto de la API
The Webex Contact Center APIs allow developers to deeply integrate, configure, and manage cloud-based contact center solutions. These APIs cover agent lifecycle management, queue and routing configuration, customer journey tracking, and access to real-time and historical analytics. Use cases include embedding agent controls in custom UIs, automating workforce management, integrating with CRM and ticketing systems, and building custom reporting dashboards. The APIs empower organizations to deliver personalized, efficient customer experiences and optimize contact center operations.

---
> Fuente: webex/webex-openapi-specs (Cisco), licencia CC BY 4.0.
> https://github.com/webex/webex-openapi-specs