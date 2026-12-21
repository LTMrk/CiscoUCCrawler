---
doc_id: webex-cloud-calling-get-telephony-config-workspaces-workspaceid-voicemailaccesslines
source: webex-openapi-specs/public-spec/webex-cloud-calling.json
api: Webex Cloud Calling
api_version: 1.0.0
method: GET
path: /telephony/config/workspaces/{workspaceId}/voicemailAccessLines
operation_id: getWorkspaceVoicemailAccessLines
tags: Workspace Call Settings (2/2)
deprecated: false
scopes: 
license: CC-BY-4.0
retrieved_at: 2026-12-21T11:41:27.944376+00:00
---

# GET /telephony/config/workspaces/{workspaceId}/voicemailAccessLines

**API:** Webex Cloud Calling
**Área:** Workspace Call Settings (2/2)
**operationId:** `getWorkspaceVoicemailAccessLines`

## Resumen
Get Voicemail Access Lines for a Workspace

## Descripción
Retrieve a workspace's voicemail access line settings. Voicemail access lines are features—such as call queues, hunt groups, or auto attendants—for which the workspace is a shared voicemail member.

The voicemail feature transfers callers to voicemail based on your settings. You can then retrieve voice messages via Voicemail. Voicemail audio is sent in Waveform Audio File Format, `.wav`, format. Optionally, notifications can be sent to a mobile phone via text or email. These notifications will not include the voicemail files.

This API requires a full, device, read-only, or location administrator auth token with the `spark-admin:telephony_config_read` scope.

## Parámetros
- `workspaceId` [path] (string) (**requerido**): Unique identifier for the workspace.
- `orgId` [query] (string): Optional target organization identifier. Defaults to token's organization if not provided.

## Ejemplo de invocación
```bash
curl -X GET '/telephony/config/workspaces/<workspaceId>/voicemailAccessLines' \
  -H 'Authorization: Bearer <TOKEN>'
```

## Respuestas correctas
**200**: OK
- `features` (array) (**requerido**): Array of voicemail access line settings for the workspace. All items are returned in a single response; this list is not paginated.
  - `id` (string) (**requerido**): Unique identifier for the feature.
  - `name` (string) (**requerido**): Name of the feature.
  - `lineLabel` (string): Label assigned to the voicemail access line. When not set, the feature name is used as the label.
  - `lineIndex` (integer) (**requerido**): Index position of the voicemail access line.
  - `phoneNumber` (string): Phone number of the feature in E.164 format.
  - `extension` (string): Extension of the feature.
  - `type` (string) (**requerido**): Type of the feature.  - `CALL_QUEUE` - Feature is a call queue. - `AUTO_ATTENDANT` - Feature is an auto attendant. - `HUNT_GROUP` - Feature is a hunt group. Valores: CALL_QUEUE, AUTO_ATTENDANT, HUNT_GROUP.
  - `hasCxEssentials` (boolean): Indicates whether the queue is a Customer Assist queue. Present only when the feature is a queue.
  - `location` (object) (**requerido**): Location details of the feature.
    - `id` (string) (**requerido**): Unique identifier for the location.
    - `name` (string) (**requerido**): Name of the location.

### Ejemplo — respuesta 200
```json
{
  "features": [
    {
      "id": "Y2lzY29zcGFyazovL3VzL0NBTExfUVVFVUUvNTg0Y2Y0Y2QtZWVhNy00YzhjLTgzZWUtNjdkODhmYzZlYWE1",
      "name": "Test CQ",
      "lineLabel": "CQ Line",
      "lineIndex": 1,
      "phoneNumber": "+12345354678",
      "extension": "1234",
      "type": "CALL_QUEUE",
      "hasCxEssentials": false,
      "location": {
        "id": "Y2lzY29zcGFyazovL3VzL0xPQ0FUSU9OLzhmZjMwMjg5LWVhMzMtNDc1Ny1iMTBmLWQ2MWIyNzFhMDVlZg",
        "name": "Denver"
      }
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
The Webex Cloud Calling APIs enable comprehensive management of cloud-based calling services, including user provisioning, device assignment, call routing, feature configuration, and number management. These APIs facilitate integration with enterprise directories, automation of telephony workflows, and centralized management of global calling infrastructure. Use cases include automated onboarding, self-service portals, integration with CRM/ERP systems, and real-time monitoring of call quality and usage.

---
> Fuente: webex/webex-openapi-specs (Cisco), licencia CC BY 4.0.
> https://github.com/webex/webex-openapi-specs