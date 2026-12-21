---
doc_id: webex-device-get-hotdesk-sessions-sessionid
source: webex-openapi-specs/public-spec/webex-device.json
api: Webex Device
api_version: 1.0.0
method: GET
path: /hotdesk/sessions/{sessionId}
operation_id: getSession
tags: Hot Desk
deprecated: false
scopes: 
license: CC-BY-4.0
retrieved_at: 2026-12-21T11:41:28.706054+00:00
---

# GET /hotdesk/sessions/{sessionId}

**API:** Webex Device
**Área:** Hot Desk
**operationId:** `getSession`

## Resumen
Get Session

## Descripción
Get a hot desk session. Requires `spark-admin:workspaces_read` and administrator access to the workspace organization. Delegated administrators are supported.

Use the `sessionId` returned by Create Session or List Sessions.

## Parámetros
- `sessionId` [path] (string) (**requerido**): The session ID returned by Create Session or List Sessions.

## Ejemplo de invocación
```bash
curl -X GET '/hotdesk/sessions/<sessionId>' \
  -H 'Authorization: Bearer <TOKEN>'
```

## Respuestas correctas
**200**: OK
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
  "sessionId": "Y2lzY29zcGFyazovL3VybjpURUFNOnVzLWVhc3QtMV9pbnQxMy9IRFNFU1NJT04vMTExMTExMTEtMjIyMi00MzMzLTg0NDQtNTU1NTU1NTU1NTU1fDIwMjYtMTAtMzFUMTI6MDA6MDAuMTIzNDU2Wg==",
  "workspaceId": "Y2lzY29zcGFyazovL3VybjpURUFNOnVzLWVhc3QtMV9pbnQxMy9QTEFDRS8xMTExMTExMS0yMjIyLTQzMzMtODQ0NC01NTU1NTU1NTU1NTU=",
  "personId": "Y2lzY29zcGFyazovL3VybjpURUFNOnVzLWVhc3QtMV9pbnQxMy9QRU9QTEUvNjY2NjY2NjYtNzc3Ny00ODg4LTg5OTktYWFhYWFhYWFhYWFh",
  "createdTime": "2026-10-31T12:00:00.123456Z",
  "bookingStartTime": "2026-10-31T12:00:05Z",
  "bookingEndTime": "2026-10-31T12:30:00Z",
  "status": "active"
}
```

## Respuestas de error
- **400**: Bad Request: The request was invalid or cannot be otherwise served. An accompanying error message will explain further.
- **401**: Unauthorized: Authentication credentials were missing or incorrect.
- **403**: Forbidden: The request is understood, but it has been refused or access is not allowed.
- **404**: Not Found: Session is unavailable or has been replaced.
- **429**: Too Many Requests: Too many requests have been sent in a given amount of time and the request has been rate limited. A Retry-After header should be present that specifies how many seconds you need to wait before a successful request can be made.
- **500**: Internal Server Error: Something went wrong on the server. If the issue persists, feel free to contact the [Webex Developer Support team](/explore/support).
- **502**: Bad Gateway: The server could not obtain a valid response from an upstream service. Try again later.
- **503**: Service Unavailable: The service is temporarily unavailable. Try again later.
- **504**: Gateway Timeout: An upstream server failed to respond on time.

## Contexto de la API
The Webex Device APIs provide endpoints for managing and monitoring Webex devices, including registration, configuration, status retrieval, workspace assignment, and firmware management. These APIs support automation of device onboarding, health monitoring, remote troubleshooting, and bulk configuration updates. Integration scenarios include custom device dashboards, proactive alerting, and seamless workspace management for meeting rooms and shared spaces. The APIs are essential for IT teams managing large fleets of Webex devices across distributed environments.

---
> Fuente: webex/webex-openapi-specs (Cisco), licencia CC BY 4.0.
> https://github.com/webex/webex-openapi-specs