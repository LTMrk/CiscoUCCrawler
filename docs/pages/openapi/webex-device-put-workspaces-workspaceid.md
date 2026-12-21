---
doc_id: webex-device-put-workspaces-workspaceid
source: webex-openapi-specs/public-spec/webex-device.json
api: Webex Device
api_version: 1.0.0
method: PUT
path: /workspaces/{workspaceId}
operation_id: updateWorkspace
tags: Workspaces
deprecated: false
scopes: 
license: CC-BY-4.0
retrieved_at: 2026-12-21T11:41:28.714780+00:00
---

# PUT /workspaces/{workspaceId}

**API:** Webex Device
**Área:** Workspaces
**operationId:** `updateWorkspace`

## Resumen
Update a Workspace

## Descripción
Updates details for a workspace by ID.

Specify the workspace ID in the `workspaceId` parameter in the URI. Include all details for the workspace that are present in a [GET request for the workspace details](/docs/api/v1/workspaces/get-workspace-details). Not including the optional `capacity`, `type` or `notes` fields will result in the fields no longer being defined for the workspace. A `locationId` must be provided when the `floorId` is set. The `locationId`, `workspaceLocationId`, `floorId`, `supportedDevices`, `calendar`, `calling` and `dimensions` fields do not change when omitted from the update request.

* Information for Webex Calling fields may be found here: [locations](/docs/api/v1/locations/list-locations) and [available numbers](/docs/api/v1/numbers/get-phone-numbers-for-an-organization-with-given-criterias).

* Updating the `calling` parameter is only supported if the existing `calling` type is `freeCalling`, `none`, `thirdPartySipCalling` or `webexCalling`.

* Updating the `calling` parameter to `none`, `thirdPartySipCalling` or `webexCalling` is not supported if the workspace contains any devices.

* The `locationId` and `supportedDevices` fields cannot be changed once configured.

* When updating `webexCalling` information on a workspace that is not hot desk only, a `locationId` and either a `phoneNumber` or `extension` or both is required. Furthermore, the `licenses` field can be set with a list of Webex Calling license IDs, if desired. If multiple license IDs are provided, the oldest suitable one will be applied. If a previously applied license ID is omitted, it will be replaced with one from the list provided. If the `licenses` field is omitted, the current calling license will be retained.

* When specifying a hot desk only license on a hot desk only workspace, `deviceHostedMeetingsEnabled`, and `calendar` services are not supported and will be automatically disabled. In addition to this, the `phoneNumber` and `extension` will be removed from the workspace. Attempting to enable any of these services, or provide a `phoneNumber` or `extension` will result in an error. The `calling` type for these requests is `webexCalling`.

* Enabling Enhanced AI requires a Webex Calling Professional workspace. Set `enhancedAI.enabled` to `true` to enable it. Providing `enhancedAI.license` replaces the currently applied Enhanced AI license with the specified license. If `license` is omitted, the existing Enhanced AI license is retained; if none is applied, a license is automatically selected from the oldest suitable subscription with available capacity. The request fails if no suitable license is available. Set `enhancedAI.enabled` to `false` to disable Enhanced AI and remove its license. Omitting `enhancedAI` leaves the current Enhanced AI configuration unchanged.

## Parámetros
- `workspaceId` [path] (string) (**requerido**): A unique identifier for the workspace.

## Cuerpo de la petición (application/json)
- `displayName` (string): A friendly name for the workspace.
- `locationId` (string): Location associated with the workspace. Must be provided when the `floorId` is set.
- `workspaceLocationId` (string): Legacy workspace location ID associated with the workspace. Prefer `locationId`.
- `floorId` (string): Floor associated with the workspace.
- `capacity` (number): How many people the workspace is suitable for. If set, must be 0 or higher.
- `type` (string): The type that best describes the workspace.  * `notSet` - No workspace type set.  * `focus` - High concentration.  * `huddle` - Brainstorm/collaboration.  * `meetingRoom` - Dedicated meeting space.  * `open` - Unstructured agile.  * `desk` - Individual.  * `trainingRoom` - Classroom-style training.  * `auditorium` - Large audience presentations.  * `homeOffice` - Workspace in a private home.  * `other` - Unspecified. Valores: notSet, focus, huddle, meetingRoom, open, desk, trainingRoom, auditorium, homeOffice, other.
- `calendar` (object): An empty or null `calendar` field will not cause any changes. Provide a `type` (`microsoft`, `google`, or `none`), an `emailAddress`, and a `resourceGroupId`. To remove a calendar, set the `type` to `none`; this does not require an `emailAddress` or `resourceGroupId`.
  - `type` (string):
  - `emailAddress` (string): Workspace email address. Will not be set when the calendar type is `none`.
  - `resourceGroupId` (string): The `ResourceGroup` ID is associated with the workspace and is only applicable for on-premise MICROSOFT calendar.
- `sipAddress` (string): The `sipAddress` field can only be provided when calling type is `thirdPartySipCalling`.
- `calling` (object): Calling types supported on update are `freeCalling`, `thirdPartySipCalling`, `webexCalling` and `none`.
  - `type` (string): The calling type that is supported on the workspace.  * `freeCalling` - Free Calling (Default).  * `hybridCalling` - Hybrid Calling.  * `webexCalling` - Webex Calling.  * `webexEdgeForDevices` - Webex Edge For Devices.  * `thirdPartySipCalling` - Third-party SIP URI.  * `none` - No Calling. Valores: freeCalling, hybridCalling, webexCalling, webexEdgeForDevices, thirdPartySipCalling, none.
  - `webexCalling` (object): The `webexCalling` object only applies when calling type is `webexCalling`.
    - `phoneNumber` (string): End user phone number.
    - `extension` (string): End user extension.
    - `locationId` (string): Calling location ID.
    - `licenses` (array): A list of Webex Calling license IDs. If multiple license IDs are provided, the oldest suitable one will be applied.
- `notes` (string): Notes associated to the workspace.
- `hotdeskingStatus` (string): Hot desking status of the workspace.  * `on` - Workspace supports hotdesking.  * `off` - Workspace does not support hotdesking. Valores: on, off.
- `deviceHostedMeetings` (object): To enable device hosted meetings, set a Webex `siteUrl` and the `enabled` flag to `true`.
  - `enabled` (boolean): Set to `true` to enable or `false` to disable.
  - `siteUrl` (string): The Webex site for device hosting meetings.
- `enhancedAI` (object): Enhanced AI configuration. Enabling requires a Webex Calling Professional workspace. Omit this object to leave the current configuration unchanged.
  - `enabled` (boolean) (**requerido**): Set to `true` to enable Enhanced AI or `false` to disable it and remove its license.
  - `license` (string): An Enhanced AI license. Only Enhanced AI licenses are accepted. Specify a license to replace the current Enhanced AI license. If omitted when enabling, the existing license is retained, or a suitable license is selected automatically if none is applied. Not required when disabling.
- `indoorNavigation` (object): Indoor navigation configuration.
  - `url` (string): URL of a map locating the workspace. Passing `null` will remove the configuration.
- `dimensions` (object): Physical dimensions of the workspace, in centimeters. `width`, `length` and `height` must all be set, or all be `null` to remove the dimensions. Omitting `dimensions` leaves them unchanged.
  - `width` (integer): Width of the camera wall, in centimeters.
  - `length` (integer): Distance from the camera wall to the opposite wall, in centimeters.
  - `height` (integer): Floor to ceiling height, in centimeters.

### Ejemplo — petición
```json
{
  "displayName": "SFO-12 Capanina",
  "locationId": "YL34GrT...",
  "workspaceLocationId": "YL34GrT...",
  "floorId": "Y2lzY29z...",
  "capacity": 5,
  "type": "focus",
  "calendar": {
    "type": "microsoft",
    "emailAddress": "workspace@example.com",
    "resourceGroupId": "Y2lzY29zcGFyazovL3VybjpURUFNOk5vcndheS9SRVNPVVJDRV9HUk9VUC9jOGFiMDJhNC01NjI5LTRiNTctOGUyNy03ZDZkZjJlN2YzNzA="
  },
  "calling": {
    "type": "webexCalling",
    "webexCalling": {
      "phoneNumber": "+12145654032",
      "extension": "28278",
      "locationId": "Y2lzY29g4...",
      "licenses": [
        "Y2lzY29g4...1,Y2lzY29g4...2,Y2lzY29g4...n"
      ]
    }
  },
  "notes": "this is a note",
  "hotdeskingStatus": "on",
  "deviceHostedMeetings": {
    "enabled": true,
    "siteUrl": "'example.webex.com'"
  },
  "enhancedAI": {
    "enabled": true,
    "license": "Y2lzY29zcGFyazovL3VzL0xJQ0VOU0UvMTExMTExMTEtMTExMS00MTExLTgxMTEtMTExMTExMTExMTExOlBSRU1BSV8yMjIyMjIyMi0yMjIyLTQyMjItODIyMi0yMjIyMjIyMjIyMjI"
  },
  "indoorNavigation": {}
}
```

## Ejemplo de invocación
```bash
curl -X PUT '/workspaces/<workspaceId>' \
  -H 'Authorization: Bearer <TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{}'
```

## Respuestas correctas
**200**: OK
- `id` (string): Unique identifier for the Workspace.
- `orgId` (string): `OrgId` associated with the workspace.
- `locationId` (string): Location associated with the workspace (ID to use for the [/locations API](/docs/api/v1/locations)).
- `workspaceLocationId` (string): Legacy workspace location ID associated with the workspace. Prefer `locationId`.
- `floorId` (string): Floor associated with the workspace.
- `displayName` (string): A friendly name for the workspace.
- `capacity` (number): How many people the workspace is suitable for.
- `type` (string): The workspace type.  * `notSet` - No workspace type set.  * `focus` - High concentration.  * `huddle` - Brainstorm/collaboration.  * `meetingRoom` - Dedicated meeting space.  * `open` - Unstructured agile.  * `desk` - Individual.  * `trainingRoom` - Classroom-style training.  * `auditorium` - Large audience presentations.  * `homeOffice` - Workspace in a private home.  * `other` - Unspecified. Valores: notSet, focus, huddle, meetingRoom, open, desk, trainingRoom, auditorium, homeOffice, other.
- `sipAddress` (string): `SipUrl` to call all the devices associated with the workspace.
- `created` (string): The date and time that the workspace was registered, in ISO8601 format.
- `calling` (object): Calling type.
  - `type` (string): Calling.  * `freeCalling` - Free Calling.  * `hybridCalling` - Hybrid Calling.  * `webexCalling` - Webex Calling.  * `webexEdgeForDevices` - Webex Edge For Devices.  * `thirdPartySipCalling` - Third-party SIP URI.  * `none` - No Calling. Valores: freeCalling, hybridCalling, webexCalling, webexEdgeForDevices, thirdPartySipCalling, none.
  - `hybridCalling` (object): The `hybridCalling` object only applies when calling type is `hybridCalling`.
    - `emailAddress` (string): End user email address in Cisco Unified CM.
  - `webexCalling` (object): The `webexCalling` object only applies when calling type is `webexCalling`.
    - `licenses` (array): The Webex Calling license associated with this workspace.
- `calendar` (object): Calendar type. Calendar of type `none` does not include an `emailAddress` field.
  - `type` (string): * `none` - No calendar.  * `google` - Google Calendar.  * `microsoft` - Microsoft Exchange or Office 365. Valores: none, google, microsoft.
  - `emailAddress` (string): Workspace email address. Will not be set when the calendar type is `none`.
- `notes` (string): Notes associated to the workspace.
- `hotdeskingStatus` (string): Hot desking status of the workspace.  * `on` - Workspace supports hotdesking.  * `off` - Workspace does not support hotdesking. Valores: on, off.
- `supportedDevices` (string): The supported devices for the workspace. Default is `collaborationDevices`.  * `collaborationDevices` - Workspace supports collaboration devices.  * `phones` - Workspace supports MPP phones. Valores: collaborationDevices, phones.
- `deviceHostedMeetings` (object): Device hosted meetings configuration.
  - `enabled` (boolean): `true` if enabled or `false` otherwise.
  - `siteUrl` (string): The Webex site for the device hosting meetings.
- `enhancedAI` (object): Enhanced AI licensing state. When disabled, this object contains `enabled: false` without a `license`.
  - `enabled` (boolean) (**requerido**): Whether an Enhanced AI license is applied to the workspace.
  - `license` (string): The applied Enhanced AI license. Present only when `enabled` is `true`. This is the actual applied license, including when a license was selected automatically.
- `devicePlatform` (string): The device platform.  * `cisco` - Cisco.  * `microsoftTeamsRoom` - Microsoft Teams Room. Valores: cisco, microsoftTeamsRoom.
- `indoorNavigation` (object): Indoor navigation configuration.
  - `url` (string): URL of a map locating the workspace.
- `health` (object): The health of the workspace.
  - `level` (string): Health level. The level is based on the list of issues associated with the workspace. Valores: error, warning, info, ok.
  - `issues` (array): A list of workspace issues.
    - `id` (string): Issue id.
    - `createdAt` (string): Issue created timestamp.
    - `title` (string): Issue title.
    - `description` (string): Issue description.
    - `recommendedAction` (string): Recommended action to mitigate issue.
    - `level` (object): Issue level.
      - `Members` (string):  Valores: error, warning, info.
- `devices` (array): A list of devices associated with the workspace.
  - `id` (string): A unique identifier for the device.
  - `displayName` (string): A friendly name for the device.
  - `placeId` (string): The `placeId` field has been deprecated. Please use `workspaceId` instead.
  - `workspaceId` (string): The workspace associated with the device.
  - `personId` (string): The person associated with the device.
  - `orgId` (string): The organization associated with the device.
  - `capabilities` (array): The capabilities of the device.
  - `permissions` (array): The permissions the user has for this device. For example, `xapi` means this user is entitled to using the `xapi` against this device.
  - `connectionStatus` (string): The connection status of the device. Valores: connected, disconnected, connected_with_issues, offline_expired, activating, pending, unknown, offline_deep_sleep.
  - `product` (string): The product name. A display friendly version of the device's `model`.
  - `type` (string): The product type.
  - `tags` (array): Tags assigned to the device.
  - `ip` (string): The current IP address of the device.
  - `activeInterface` (string): The current network connectivity for the device. Valores: wired.
  - `mac` (string): The unique address for the network adapter.
  - `primarySipUrl` (string): The primary SIP address to dial this device.
  - `sipUrls` (array): All SIP addresses to dial this device.
  - `serial` (string): Serial number for the device.

### Ejemplo — respuesta 200
```json
{
  "id": "Y2lzY29zcGFyazovL3VzL1BMQUNFUy81MTAxQjA3Qi00RjhGLTRFRjctQjU2NS1EQjE5QzdCNzIzRjc",
  "orgId": "Y2lzY29zcGFyazovL3VzL09SR0FOSVpBVElPTi8xZWI2NWZkZi05NjQzLTQxN2YtOTk3NC1hZDcyY2FlMGUxMGY",
  "locationId": "YL34GrT...",
  "workspaceLocationId": "YL34GrT...",
  "floorId": "Y2lzY29z...",
  "displayName": "SFO-12 Capanina",
  "capacity": 5,
  "sipAddress": "test_workspace_1@trialorg.room.ciscospark.com",
  "created": "2016-04-21T17:00:00.000Z",
  "calling": {
    "type": "webexCalling",
    "webexCalling": {
      "licenses": [
        "Y2lzY29z..."
      ]
    }
  },
  "enhancedAI": {
    "enabled": true,
    "license": "Y2lzY29zcGFyazovL3VzL0xJQ0VOU0UvMTExMTExMTEtMTExMS00MTExLTgxMTEtMTExMTExMTExMTExOlBSRU1BSV8yMjIyMjIyMi0yMjIyLTQyMjItODIyMi0yMjIyMjIyMjIyMjI"
  },
  "calendar": {
    "type": "microsoft",
    "emailAddress": "workspace@example.com"
  },
  "notes": "this is a note",
  "supportedDevices": "collaborationDevices",
  "devicePlatform": "cisco",
  "indoorNavigation": {
    "url": "https://example.com"
  }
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