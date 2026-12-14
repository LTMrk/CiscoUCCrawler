---
doc_id: webex-cloud-calling-put-telephony-config-locations-locationid-aireceptionists-aireceptionistid-limits
source: webex-openapi-specs/public-spec/webex-cloud-calling.json
api: Webex Cloud Calling
api_version: 1.0.0
method: PUT
path: /telephony/config/locations/{locationId}/aiReceptionists/{aiReceptionistId}/limits
operation_id: modifyAiReceptionistSessionLimit
tags: AI Receptionist for Webex Calling, AI Receptionist
deprecated: false
scopes: 
license: CC-BY-4.0
retrieved_at: 2026-12-14T20:40:58.654726+00:00
---

# PUT /telephony/config/locations/{locationId}/aiReceptionists/{aiReceptionistId}/limits

**API:** Webex Cloud Calling
**Área:** AI Receptionist for Webex Calling, AI Receptionist
**operationId:** `modifyAiReceptionistSessionLimit`

## Resumen
Modify AI Receptionist Session Limit

## Descripción
Modify AI Receptionist session limit configuration.

AI Receptionist is a Webex Calling feature that uses AI to greet callers and intelligently route calls to people or services. Session limit controls the maximum duration of AI Receptionist calls.

**Authentication:** Integration and service app tokens are not supported.

## Parámetros
- `locationId` [path] (string) (**requerido**): Location ID.
- `aiReceptionistId` [path] (string) (**requerido**): Unique identifier for the AI Receptionist.
- `orgId` [query] (string): Optional target organization identifier. Defaults to token's organization if not provided.

## Cuerpo de la petición (application/json)
- `sessionLimit` (object): Session limit configuration for the AI Receptionist.
  - `enabled` (boolean): Enables or disables the session limit.
  - `sessionDuration` (integer): Maximum session duration in seconds.
  - `fallbackAction` (string): Action performed when the session limit is reached.  - `PLAY_MESSAGE_AND_DISCONNECT` - Play an audio message and disconnect the call. - `TRANSFER_TO_OPERATOR` - Transfer the call to an operator. Valores: PLAY_MESSAGE_AND_DISCONNECT, TRANSFER_TO_OPERATOR.
  - `transferTo` (object): Transfer destination configuration when fallbackAction is `TRANSFER_TO_OPERATOR`. Set to `null` to remove an existing transfer destination.
    - (todos de:)
      - `contactType` (string): Type of contact for the transfer target:  - `PEOPLE` - A person in the organization. - `RESOURCE_GROUP` - A group resource such as a call queue or hunt group. - `CONTACT` - An organization contact. - `PHONE_NUMBER` - A raw phone number or extension. Valores: PEOPLE, RESOURCE_GROUP, CONTACT, PHONE_NUMBER.
      - `contactId` (string): Identifier of the contact to transfer to. Not applicable when contactType is PHONE_NUMBER meaning contactId is not sent in request for PHONE_NUMBER.
      - `phoneNumber` (string): Phone number to transfer the call to.

### Ejemplo — petición
```json
{
  "sessionLimit": {
    "enabled": true,
    "sessionDuration": 300,
    "fallbackAction": "TRANSFER_TO_OPERATOR",
    "transferTo": {
      "contactType": "PEOPLE",
      "contactId": "Y2lzY29zcGFyazovL3VzL1BFT1BMRS9hYmNkZWYxMi0zNDU2LTc4OTAtYWJjZC1lZjEyMzQ1Njc4OTA"
    }
  }
}
```

## Ejemplo de invocación
```bash
curl -X PUT '/telephony/config/locations/<locationId>/aiReceptionists/<aiReceptionistId>/limits' \
  -H 'Authorization: Bearer <TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{}'
```

## Respuestas correctas
**204**: No Content

## Respuestas de error
- **400**: Bad Request: The request was invalid or cannot be otherwise served. An accompanying error message will explain further.
- **401**: Unauthorized: Authentication credentials were missing or incorrect.
- **403**: Forbidden: The request is understood, but it has been refused or access is not allowed.
- **404**: Not Found: The URI requested is invalid or the resource requested, such as a user, does not exist. Also returned when the requested format is not supported by the requested method.
- **405**: Method Not Allowed: The request was made to a resource using an HTTP request method that is not supported.
- **409**: Conflict: The request could not be processed because it conflicts with some established rule of the system. For example, a person may not be added to a room more than once.
- **410**: Gone: The requested resource is no longer available.
- **415**: Unsupported Media Type: The request was made to a resource without specifying a media type or used a media type that is not supported.
- **423**: Locked: The requested resource is temporarily unavailable. A Retry-After header may be present that specifies how many seconds you need to wait before attempting the request again.
- **428**: Precondition Required: File(s) cannot be scanned for malware and need to be force downloaded.
- **429**: Too Many Requests: Too many requests have been sent in a given amount of time and the request has been rate limited. A Retry-After header should be present that specifies how many seconds you need to wait before a successful request can be made.
- **500**: Internal Server Error: Something went wrong on the server. If the issue persists, feel free to contact the [Webex Developer Support team](/explore/support).
- **502**: Bad Gateway: The server received an invalid response from an upstream server while processing the request. Try again later.
- **503**: Service Unavailable: Server is overloaded with requests. Try again later.
- **504**: Gateway Timeout: An upstream server failed to respond on time. If your query uses max parameter, please try to reduce it.

## Contexto de la API
The Webex Cloud Calling APIs enable comprehensive management of cloud-based calling services, including user provisioning, device assignment, call routing, feature configuration, and number management. These APIs facilitate integration with enterprise directories, automation of telephony workflows, and centralized management of global calling infrastructure. Use cases include automated onboarding, self-service portals, integration with CRM/ERP systems, and real-time monitoring of call quality and usage.

---
> Fuente: webex/webex-openapi-specs (Cisco), licencia CC BY 4.0.
> https://github.com/webex/webex-openapi-specs