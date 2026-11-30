---
doc_id: webex-contact-center-get-organization-orgid-contact-service-queue-by-skill-profile-id-id
source: webex-openapi-specs/public-spec/webex-contact-center.json
api: Webex Contact Center
api_version: 1.0.0
method: GET
path: /organization/{orgid}/contact-service-queue/by-skill-profile-id/{id}
operation_id: getSkillBasedCSQsBySkillProfileIdPublicContactServiceQueue
tags: Contact Service Queue
deprecated: false
scopes: 
license: CC-BY-4.0
retrieved_at: 2026-11-30T15:10:46.835040+00:00
---

# GET /organization/{orgid}/contact-service-queue/by-skill-profile-id/{id}

**API:** Webex Contact Center
**Área:** Contact Service Queue
**operationId:** `getSkillBasedCSQsBySkillProfileIdPublicContactServiceQueue`

## Resumen
List skill-based Contact Service Queues by skill profile ID (public)

## Descripción
Retrieve a list of skill-based Contact Service Queues associated with a given skill profile ID, accessible to authorized clients in a given organization.

## Parámetros
- `orgid` [path] (string) (**requerido**): Organization ID to be used for this operation. The specified security token must have permission to interact with the organization.
- `id` [path] (string) (**requerido**): ID of this contact center resource.
- `includeBusinessHoursName` [query] (boolean): If includeBusinessHoursName is set to true, the API will return businessHoursName in the response when it is requested in attributes, and filtering, searching, and sorting on businessHoursName will also be enabled where applicable. Por defecto: False.

## Ejemplo de invocación
```bash
curl -X GET '/organization/<orgid>/contact-service-queue/by-skill-profile-id/<id>' \
  -H 'Authorization: Bearer <TOKEN>'
```

## Respuestas correctas
**200**: OK
- `meta` (object): Additional properties for Meta.
- `data` (array): List of Data.
  - `organizationId` (string/uuid): ID of the contact center organization. This field is required for all bulk save operations. Long. max: 36.
  - `id` (string/uuid): Unique identifier of the contact service queue.
  - `version` (integer/int32): The version of this resource. For a newly created resource, it will be 0 unless specified otherwise.
  - `channelType` (string): Channel type of the contact service queue (for example, `TELEPHONY`, `CHAT`, `EMAIL`, `SOCIAL`).
  - `name` (string): Display name of the contact service queue.
  - `skillScore` (integer/int32): Aggregated score (0-100) of how well the queue's static skill requirements match the caller's skill profile. Higher is a better match.
  - `qsrType` (string): Type of queue skill requirement evaluated. Typical values: `PROFICIENCY`, `TEXT`, `BOOLEAN`, `ENUM`.
  - `dynamicSkillScore` (integer/int32): Aggregated score (0-100) of how well the queue's dynamic skill requirements match the caller's supplied dynamic skill values.
  - `skillProfileSkillsMatch` (boolean): `true` if every static skill requirement defined on the queue is satisfied by the caller's skill profile.
  - `dynamicSkillsMatch` (boolean): `true` if every dynamic skill requirement defined on the queue is satisfied by the caller's dynamic skill values.
  - `createdTime` (integer/int64): This is the created time of the entity.
  - `lastUpdatedTime` (integer/int64): This is the updated time of the entity.

### Ejemplo — respuesta 200
```json
{
  "meta": {},
  "data": [
    {
      "id": "26e2df70-0f77-41b8-8e8f-1d76e92c9638",
      "name": "SupportQueue",
      "channelType": "TELEPHONY",
      "skillScore": 85,
      "qsrType": "PROFICIENCY",
      "dynamicSkillScore": 70,
      "skillProfileSkillsMatch": true,
      "dynamicSkillsMatch": true
    }
  ]
}
```

## Respuestas de error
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