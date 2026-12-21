---
doc_id: webex-device-post-hotdesk-sessions
source: webex-openapi-specs/public-spec/webex-device.json
api: Webex Device
api_version: 1.0.0
method: POST
path: /hotdesk/sessions
operation_id: createSession
tags: Hot Desk
deprecated: false
scopes: 
license: CC-BY-4.0
retrieved_at: 2026-12-21T11:41:28.705635+00:00
---

# POST /hotdesk/sessions

**API:** Webex Device
**Área:** Hot Desk
**operationId:** `createSession`

## Resumen
Create Session

## Descripción
Start a remote hot desk session. Requires an administrator token with `spark-admin:workspaces_write` and `Identity:one_time_password`.

The person and workspace identified by `personId` and `workspaceId` must belong to the caller's organization. Remote sign-in must be enabled, and the workspace must have hotdesking enabled with one supported device.

Returns a pending session. Use the `Location` header or `sessionId` with Get Session to check activation.

## Cuerpo de la petición (application/json)
- `workspaceId` (string) (**requerido**): The Webex workspace ID.
- `personId` (string) (**requerido**): The Webex person ID of the user to sign in.
- `sessionEndTime` (string/date-time): UTC session end time, at least 1 minute after request acceptance and within the effective maximum sign-in duration. If omitted, the end time defaults to 24 hours after acceptance or the latest allowed end time, whichever comes first. Fractional seconds are truncated.

### Ejemplo — petición
```json
{
  "workspaceId": "Y2lzY29zcGFyazovL3VybjpURUFNOnVzLWVhc3QtMV9pbnQxMy9QTEFDRS8xMTExMTExMS0yMjIyLTQzMzMtODQ0NC01NTU1NTU1NTU1NTU=",
  "personId": "Y2lzY29zcGFyazovL3VybjpURUFNOnVzLWVhc3QtMV9pbnQxMy9QRU9QTEUvNjY2NjY2NjYtNzc3Ny00ODg4LTg5OTktYWFhYWFhYWFhYWFh",
  "sessionEndTime": "2026-10-31T12:30:00Z"
}
```

## Ejemplo de invocación
```bash
curl -X POST '/hotdesk/sessions' \
  -H 'Authorization: Bearer <TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{"workspaceId": "<workspaceId>", "personId": "<personId>"}'
```

## Respuestas correctas
**202**: Accepted
- `sessionId` (string): A unique identifier for a hot desk session.
- `workspaceId` (string): The workspace associated with the hot desk session.
- `personId` (string): The person signed in to the device.
- `bookingEndTime` (string/date-time): The session end time in UTC. Omitted when unavailable.
- `createdTime` (string/date-time): The UTC session creation time, fixed for the life of the session.
- `bookingStartTime` (string/date-time): The device-reported session start time in UTC. Omitted until the device reports a start time.
- `status` (string): The current state of the hot desk session. Valores: pending, active, error.
- `errorDescription` (string): The error description, returned only when `status` is `error`.

### Ejemplo — respuesta 202
```json
{
  "sessionId": "Y2lzY29zcGFyazovL3VybjpURUFNOnVzLWVhc3QtMV9pbnQxMy9IRFNFU1NJT04vMTExMTExMTEtMjIyMi00MzMzLTg0NDQtNTU1NTU1NTU1NTU1fDIwMjYtMTAtMzFUMTI6MDA6MDAuMTIzNDU2Wg==",
  "workspaceId": "Y2lzY29zcGFyazovL3VybjpURUFNOnVzLWVhc3QtMV9pbnQxMy9QTEFDRS8xMTExMTExMS0yMjIyLTQzMzMtODQ0NC01NTU1NTU1NTU1NTU=",
  "personId": "Y2lzY29zcGFyazovL3VybjpURUFNOnVzLWVhc3QtMV9pbnQxMy9QRU9QTEUvNjY2NjY2NjYtNzc3Ny00ODg4LTg5OTktYWFhYWFhYWFhYWFh",
  "createdTime": "2026-10-31T12:00:00.123456Z",
  "bookingEndTime": "2026-10-31T12:30:00Z",
  "status": "pending"
}
```
- Cabecera `Location`: The session URL.

## Respuestas de error
- **400**: Bad Request: The request was invalid or cannot be otherwise served. An accompanying error message will explain further.
- **401**: Unauthorized: Authentication credentials were missing or incorrect.
- **403**: Forbidden: The request is understood, but it has been refused or access is not allowed.
- **404**: Not Found: Person, workspace, or remote sign-in unavailable.
- **409**: Conflict: Workspace already has an active or pending session.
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