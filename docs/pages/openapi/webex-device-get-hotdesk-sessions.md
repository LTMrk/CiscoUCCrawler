---
doc_id: webex-device-get-hotdesk-sessions
source: webex-openapi-specs/public-spec/webex-device.json
api: Webex Device
api_version: 1.0.0
method: GET
path: /hotdesk/sessions
operation_id: listSessions
tags: Hot Desk
deprecated: false
scopes: 
license: CC-BY-4.0
retrieved_at: 2026-12-21T11:41:28.705354+00:00
---

# GET /hotdesk/sessions

**API:** Webex Device
**Área:** Hot Desk
**operationId:** `listSessions`

## Resumen
List Sessions

## Descripción
List pending and active hot desk sessions.

Use query parameters to filter the response.
The `orgId` parameter is for use by partner administrators acting on a managed organization.
The `personId` and `workspaceId` parameters are optional and are used to filter the response to only include sessions for a specific person or workspace.
When used together they are used as an AND filter.

## Parámetros
- `orgId` [query] (string): List sessions in this organization. Only admin users of another organization (such as partners) may use this parameter.
- `personId` [query] (string): List sessions for this person.
- `workspaceId` [query] (string): List sessions for this workspace.

## Ejemplo de invocación
```bash
curl -X GET '/hotdesk/sessions' \
  -H 'Authorization: Bearer <TOKEN>'
```

## Respuestas correctas
**200**: OK
- `items` (array):
  - `sessionId` (string): A unique identifier for a hot desk session.
  - `workspaceId` (string): The workspace associated with the hot desk session.
  - `personId` (string): The person signed in to the device.
  - `bookingEndTime` (string/date-time): The session end time in UTC. Omitted when unavailable.
  - `createdTime` (string/date-time): The UTC session creation time, fixed for the life of the session.
  - `bookingStartTime` (string/date-time): The device-reported session start time in UTC. Omitted until the device reports a start time.
  - `status` (string): The current state of the hot desk session. Valores: pending, active, error.
  - `errorDescription` (string): The error description, returned only when `status` is `error`.

### Ejemplo — respuesta 200
```json
{
  "items": [
    {
      "sessionId": "Y2lzY29zcGFyazovL3VybjpURUFNOnVzLWVhc3QtMV9pbnQxMy9IRFNFU1NJT04vMTExMTExMTEtMjIyMi00MzMzLTg0NDQtNTU1NTU1NTU1NTU1fDIwMjYtMTAtMzFUMTI6MDA6MDAuMTIzNDU2Wg==",
      "workspaceId": "Y2lzY29zcGFyazovL3VybjpURUFNOnVzLWVhc3QtMV9pbnQxMy9QTEFDRS8xMTExMTExMS0yMjIyLTQzMzMtODQ0NC01NTU1NTU1NTU1NTU=",
      "personId": "Y2lzY29zcGFyazovL3VybjpURUFNOnVzLWVhc3QtMV9pbnQxMy9QRU9QTEUvNjY2NjY2NjYtNzc3Ny00ODg4LTg5OTktYWFhYWFhYWFhYWFh",
      "createdTime": "2026-10-31T12:00:00.123456Z",
      "bookingStartTime": "2026-10-31T12:00:05Z",
      "bookingEndTime": "2026-10-31T12:30:00Z",
      "status": "active"
    }
  ]
}
```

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
The Webex Device APIs provide endpoints for managing and monitoring Webex devices, including registration, configuration, status retrieval, workspace assignment, and firmware management. These APIs support automation of device onboarding, health monitoring, remote troubleshooting, and bulk configuration updates. Integration scenarios include custom device dashboards, proactive alerting, and seamless workspace management for meeting rooms and shared spaces. The APIs are essential for IT teams managing large fleets of Webex devices across distributed environments.

---
> Fuente: webex/webex-openapi-specs (Cisco), licencia CC BY 4.0.
> https://github.com/webex/webex-openapi-specs