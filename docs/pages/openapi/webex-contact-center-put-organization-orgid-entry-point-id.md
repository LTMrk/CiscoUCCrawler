---
doc_id: webex-contact-center-put-organization-orgid-entry-point-id
source: webex-openapi-specs/public-spec/webex-contact-center.json
api: Webex Contact Center
api_version: 1.0.0
method: PUT
path: /organization/{orgid}/entry-point/{id}
operation_id: updateConfigEntryPoint
tags: Entry Point
deprecated: false
scopes: 
license: CC-BY-4.0
retrieved_at: 2026-11-30T15:10:46.861451+00:00
---

# PUT /organization/{orgid}/entry-point/{id}

**API:** Webex Contact Center
**Área:** Entry Point
**operationId:** `updateConfigEntryPoint`

## Resumen
Update specific Entry Point by ID

## Descripción
Update an existing Entry Point by ID in a given organization.

## Parámetros
- `orgid` [path] (string) (**requerido**): Organization ID to be used for this operation. The specified security token must have permission to interact with the organization.
- `id` [path] (string) (**requerido**): Resource ID of the Entry Point.

## Cuerpo de la petición (application/json)
- `organizationId` (string/uuid): ID of the contact center organization. This field is required for all bulk save operations. Long. max: 36.
- `id` (string): ID of this contact center resource. It should not be specified when creating a new resource. However, it is mandatory when updating a resource.
- `version` (integer/int32): The version of this resource. For a newly created resource, it will be 0 unless specified otherwise.
- `name` (string) (**requerido**): A unique name for the entry point within the organization. It is required only during a create or an update operation.
- `description` (string): A short description of the entry point.
- `entryPointType` (string) (**requerido**): Setting to indicate if this entry point is meant for incoming or outgoing contacts. Use uppercase. Can be set to either `INBOUND` or `OUTBOUND`. With Outbound Type, Only Telephony channel is supported. It is required only during a create or an update operation. Valores: INBOUND, OUTBOUND.
- `channelType` (string) (**requerido**): Setting to indicate the channel type. Use uppercase. Supported channel types are:  `TELEPHONY`, `EMAIL`, `VIDEO`, `SOCIAL_CHANNEL`, `FAX`, `CHAT`, `WORK_ITEM` and `OTHERS`.  It is required only during a create or an update operation. Valores: TELEPHONY, EMAIL, FAX, CHAT, VIDEO, OTHERS, SOCIAL_CHANNEL, WORK_ITEM, CUSTOM_MESSAGING.
- `socialChannelType` (string): Setting to indicate the type of Social Channel.This setting is available only when channel type is `SOCIAL_CHANNEL`.Use uppercase. Can be set to either `MESSAGEBIRD` or `MESSENGER`. Valores: MESSAGEBIRD, MESSENGER, WHATSAPP, APPLE_BUSINESS_CHAT, GOOGLE_BUSINESS_MESSAGES.
- `active` (boolean) (**requerido**): Used to toggle the state of the entrypoint from active to inactive and vice-versa. It is required only during a create or an update operation.
- `serviceLevelThreshold` (integer/int32) (**requerido**): Allows to set the time that a customer request can be in a queue before the system flags it as outside the service level.    If the agent completes a customer service request within this time interval, the system considers it within the service level.  It is required only for a create or an update operation.
- `maximumActiveContacts` (integer/int32) (**requerido**): Caps the maximum number of simultaneous calls for this entry point.  The system busies out any additional calls when the number of active calls exceeds this number.  It is required only for a create or an update operation.
- `controlFlowScriptUrl` (string): The system automatically populates this field with the URL for this entry point or the default control script of the queue.It happens when you don’t configure the control script using the Webex Contact Center Routing Strategy module.This setting is available for the Telephony channel type.
- `overflowNumber` (string): Allows to set the destination phone number to which the system diverts the customer calls when they exceed the Maximum Time in Queue   that has been set in the routing strategy.  This setting is applicable only for the Telephony channel type.
- `timezone` (string): (Optional) Any routing strategy for this entry point uses the time zone that you select here.
- `imiOrgType` (string): Refers to the type of digital channels used by the org. It takes two values: IMI (if all channels used are IMI) and MIXED_MODE (if both native and IMI channels are used). Valores: MIXED_MODE, IMI.
- `assetId` (string): ID of the asset in IMI that corresponds to this entrypoint.
- `channelId` (string): ID of the custom channel (required when channelType is WORK_ITEM or CUSTOM_MESSAGING)
- `channelAssetId` (string): ID of the custom channel specific asset (required when channelType is WORK_ITEM or CUSTOM_MESSAGING)
- `xspVersion` (string): (Optional) Used to subscribe for recording events. Long. max: 80.
- `subscriptionId` (string): (Optional) Used to subscribe for recording events. Long. max: 80.
- `routePointId` (string): The identifier of a route point of WxC which is similar to entry point of WxCC
- `flowId` (string): Flow Id.
- `flowTagId` (string): Flow Tag Id.
- `musicOnHoldId` (string): Music On Hold Id.
- `outdialQueueId` (string): Outdial Queue Id.
- `systemDefault` (boolean): Indicates whether the created resource is system created or not
- `callbackEnabled` (boolean): Indicates whether the created resource is call back enabled or not
- `systemInternal` (boolean): Indicates whether the created resource is system created internal or not
- `outdialTransferToQueueEnabled` (boolean): Indicates whether the resource is Default Outdial Transfer to Queue.
- `dnEpMappingCount` (integer/int64): Dn Ep Mapping Count.
- `logoType` (string): Logo type of the linked channel (present only when includeCustomChannelImageInfo=true) Valores: MOMENTUM, LOGO_URL.
- `logoIconName` (string): Momentum icon name of the linked channel (present only when includeCustomChannelImageInfo=true)
- `logoUrlVersioned` (string): Versioned logo URL of the linked channel (present only when includeCustomChannelImageInfo=true)
- `flowOverrideSettings` (array): List of Flow Override Settings.
  - `name` (string) (**requerido**): Name.
  - `type` (string) (**requerido**): Type.
  - `entityType` (string): Entity Type.
  - `entityId` (string): Entity Id.
  - `value` (string): Value.
- `createdTime` (integer/int64): This is the created time of the entity.
- `lastUpdatedTime` (integer/int64): This is the updated time of the entity.

### Ejemplo — petición
```json
{
  "name": "Telephony-Ep Updated",
  "description": "Updated entry point for transferring calls",
  "entryPointType": "INBOUND",
  "channelType": "TELEPHONY",
  "active": false,
  "serviceLevelThreshold": 20,
  "maximumActiveContacts": 2
}
```

## Ejemplo de invocación
```bash
curl -X PUT '/organization/<orgid>/entry-point/<id>' \
  -H 'Authorization: Bearer <TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{"active": true, "channelType": "<channelType>", "entryPointType": "<entryPointType>", "maximumActiveContacts": 0, "name": "<name>", "serviceLevelThreshold": 0}'
```

## Respuestas correctas
**200**: OK
- `organizationId` (string/uuid): ID of the contact center organization. This field is required for all bulk save operations. Long. max: 36.
- `id` (string): ID of this contact center resource. It should not be specified when creating a new resource. However, it is mandatory when updating a resource.
- `version` (integer/int32): The version of this resource. For a newly created resource, it will be 0 unless specified otherwise.
- `name` (string) (**requerido**): A unique name for the entry point within the organization. It is required only during a create or an update operation.
- `description` (string): A short description of the entry point.
- `entryPointType` (string) (**requerido**): Setting to indicate if this entry point is meant for incoming or outgoing contacts. Use uppercase. Can be set to either `INBOUND` or `OUTBOUND`. With Outbound Type, Only Telephony channel is supported. It is required only during a create or an update operation. Valores: INBOUND, OUTBOUND.
- `channelType` (string) (**requerido**): Setting to indicate the channel type. Use uppercase. Supported channel types are:  `TELEPHONY`, `EMAIL`, `VIDEO`, `SOCIAL_CHANNEL`, `FAX`, `CHAT`, `WORK_ITEM` and `OTHERS`.  It is required only during a create or an update operation. Valores: TELEPHONY, EMAIL, FAX, CHAT, VIDEO, OTHERS, SOCIAL_CHANNEL, WORK_ITEM, CUSTOM_MESSAGING.
- `socialChannelType` (string): Setting to indicate the type of Social Channel.This setting is available only when channel type is `SOCIAL_CHANNEL`.Use uppercase. Can be set to either `MESSAGEBIRD` or `MESSENGER`. Valores: MESSAGEBIRD, MESSENGER, WHATSAPP, APPLE_BUSINESS_CHAT, GOOGLE_BUSINESS_MESSAGES.
- `active` (boolean) (**requerido**): Used to toggle the state of the entrypoint from active to inactive and vice-versa. It is required only during a create or an update operation.
- `serviceLevelThreshold` (integer/int32) (**requerido**): Allows to set the time that a customer request can be in a queue before the system flags it as outside the service level.    If the agent completes a customer service request within this time interval, the system considers it within the service level.  It is required only for a create or an update operation.
- `maximumActiveContacts` (integer/int32) (**requerido**): Caps the maximum number of simultaneous calls for this entry point.  The system busies out any additional calls when the number of active calls exceeds this number.  It is required only for a create or an update operation.
- `controlFlowScriptUrl` (string): The system automatically populates this field with the URL for this entry point or the default control script of the queue.It happens when you don’t configure the control script using the Webex Contact Center Routing Strategy module.This setting is available for the Telephony channel type.
- `overflowNumber` (string): Allows to set the destination phone number to which the system diverts the customer calls when they exceed the Maximum Time in Queue   that has been set in the routing strategy.  This setting is applicable only for the Telephony channel type.
- `timezone` (string): (Optional) Any routing strategy for this entry point uses the time zone that you select here.
- `imiOrgType` (string): Refers to the type of digital channels used by the org. It takes two values: IMI (if all channels used are IMI) and MIXED_MODE (if both native and IMI channels are used). Valores: MIXED_MODE, IMI.
- `assetId` (string): ID of the asset in IMI that corresponds to this entrypoint.
- `channelId` (string): ID of the custom channel (required when channelType is WORK_ITEM or CUSTOM_MESSAGING)
- `channelAssetId` (string): ID of the custom channel specific asset (required when channelType is WORK_ITEM or CUSTOM_MESSAGING)
- `xspVersion` (string): (Optional) Used to subscribe for recording events. Long. max: 80.
- `subscriptionId` (string): (Optional) Used to subscribe for recording events. Long. max: 80.
- `routePointId` (string): The identifier of a route point of WxC which is similar to entry point of WxCC
- `flowId` (string): Flow Id.
- `flowTagId` (string): Flow Tag Id.
- `musicOnHoldId` (string): Music On Hold Id.
- `outdialQueueId` (string): Outdial Queue Id.
- `systemDefault` (boolean): Indicates whether the created resource is system created or not
- `callbackEnabled` (boolean): Indicates whether the created resource is call back enabled or not
- `systemInternal` (boolean): Indicates whether the created resource is system created internal or not
- `outdialTransferToQueueEnabled` (boolean): Indicates whether the resource is Default Outdial Transfer to Queue.
- `dnEpMappingCount` (integer/int64): Dn Ep Mapping Count.
- `logoType` (string): Logo type of the linked channel (present only when includeCustomChannelImageInfo=true) Valores: MOMENTUM, LOGO_URL.
- `logoIconName` (string): Momentum icon name of the linked channel (present only when includeCustomChannelImageInfo=true)
- `logoUrlVersioned` (string): Versioned logo URL of the linked channel (present only when includeCustomChannelImageInfo=true)
- `flowOverrideSettings` (array): List of Flow Override Settings.
  - `name` (string) (**requerido**): Name.
  - `type` (string) (**requerido**): Type.
  - `entityType` (string): Entity Type.
  - `entityId` (string): Entity Id.
  - `value` (string): Value.
- `createdTime` (integer/int64): This is the created time of the entity.
- `lastUpdatedTime` (integer/int64): This is the updated time of the entity.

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
- **404**: Resource not found or URI is invalid
  Ejemplo:
```json
{
  "trackingId": "ccconfig_af9eecc5-0472-4549-9a83-2afdae0d4ba0",
  "error": {
    "key": "404",
    "reason": "Test reason",
    "message": [
      {
        "description": "Test error",
        "code": "404",
        "entity": "cc_user",
        "references": []
      }
    ]
  }
}
```
- **412**: Resource referred in other entity(s). Please get all the reference entities info by invoking Get incoming-references api.
  Ejemplo:
```json
{
  "trackingId": "ccconfig_af9eecc5-0472-4549-9a83-2afdae0d4ba0",
  "error": {
    "key": "412",
    "reason": "Test reason",
    "message": [
      {
        "description": "Test error",
        "code": "412",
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