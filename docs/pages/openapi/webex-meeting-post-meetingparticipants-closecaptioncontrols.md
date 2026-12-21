---
doc_id: webex-meeting-post-meetingparticipants-closecaptioncontrols
source: webex-openapi-specs/public-spec/webex-meeting.json
api: Webex Meetings
api_version: 1.0.0
method: POST
path: /meetingParticipants/closeCaptionControls
operation_id: meetingParticipantCloseCaptionControl
tags: Participants
deprecated: false
scopes: 
license: CC-BY-4.0
retrieved_at: 2026-12-21T11:41:28.964818+00:00
---

# POST /meetingParticipants/closeCaptionControls

**API:** Webex Meetings
**Área:** Participants
**operationId:** `meetingParticipantCloseCaptionControl`
**Autenticación:** bearer-key

## Resumen
Control Participant Closed Captions

## Descripción
Starts or stops closed captions for a participant of an **in-progress** meeting on behalf of a 3rd-party integration app. When `action` is `start`, the participant's closed captions are turned on and meeting participants are notified with both audio and visual announcements that the participant is using a 3rd-party integration app to get closed-caption data. When `action` is `stop`, the participant's closed captions are turned off and participants are notified accordingly. Participants can see which users are using a 3rd-party integration app.

Requires a token with scope `meeting:participants_write`.

## Cuerpo de la petición (application/json)
- `action` (string) (**requerido**): Closed caption control action.   * `start` - Turn on closed captions for the participant and announce that the participant is using a 3rd-party integration app.  * `stop` - Turn off closed captions for the participant. Valores: start, stop.
- `meetingId` (string): Unique identifier for the meeting. Required if meetingNumber and webLink are not provided.
- `meetingNumber` (string): Meeting number. Required if meetingId and webLink are not provided.
- `webLink` (string): Link to a meeting information page where the meeting client is launched if the meeting is ready to start or join. Required if meetingId and meetingNumber are not provided.
- `deviceUrl` (string) (**requerido**): Device URL used to join the meeting. Obtain it from the meeting DTO via the Meeting SDK.
- `participantId` (string) (**requerido**): Unique identifier of the participant. Obtain it from the meeting DTO via the Meeting SDK.

### Ejemplo — petición
```json
{
  "action": "start",
  "meetingId": "089b137c3cf34b578896941e2d49dfe8",
  "meetingNumber": "123456789",
  "webLink": "https://site4-example.webex.com/site4/j.php?MTID=md41817da6a55b0925530cb88b3577b1",
  "deviceUrl": "https://wdm-a.wbx2.com/wdm/api/v1/devices/b2f1c6a0-0000-0000-0000-000000000000",
  "participantId": "3f5c1a7e-0000-0000-0000-000000000000"
}
```

## Ejemplo de invocación
```bash
curl -X POST '/meetingParticipants/closeCaptionControls' \
  -H 'Authorization: Bearer <TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{"action": "<action>", "deviceUrl": "<deviceUrl>", "participantId": "<participantId>"}'
```

## Respuestas correctas
**204**: Closed caption control request accepted for processing.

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
- **429**: Too Many Requests: Too many requests have been sent in a given amount of time and the request has been rate limited. A Retry-After header should be present that specifies how many seconds you need to wait before a successful request can be made.
- **500**: Internal Server Error: Something went wrong on the server. If the issue persists, feel free to contact the [Webex Developer Support team](/explore/support).
- **502**: Bad Gateway: The server received an invalid response from an upstream server while processing the request. Try again later.
- **503**: Service Unavailable: Server is overloaded with requests. Try again later.
- **504**: Gateway Timeout: An upstream server failed to respond on time. If your query uses max parameter, please try to reduce it.

## Contexto de la API
The Webex Meetings APIs enable developers to schedule, manage, and retrieve information about Webex meetings, webinars, and events. They provide endpoints for meeting creation, participant management, recordings, transcripts, in-meeting features such as chat and closed captions, and post-meeting analytics. Common use cases include integrating meeting scheduling into calendar apps, automating follow-ups with recordings and transcripts, embedding meeting controls in custom portals, and extracting insights for compliance or productivity analysis. The APIs support both real-time and asynchronous w...

---
> Fuente: webex/webex-openapi-specs (Cisco), licencia CC BY 4.0.
> https://github.com/webex/webex-openapi-specs