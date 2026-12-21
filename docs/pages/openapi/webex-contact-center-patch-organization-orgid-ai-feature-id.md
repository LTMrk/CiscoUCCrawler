---
doc_id: webex-contact-center-patch-organization-orgid-ai-feature-id
source: webex-openapi-specs/public-spec/webex-contact-center.json
api: Webex Contact Center
api_version: 1.0.0
method: PATCH
path: /organization/{orgid}/ai-feature/{id}
operation_id: patchConfigAiFeature
tags: AI Feature
deprecated: false
scopes: 
license: CC-BY-4.0
retrieved_at: 2026-12-21T11:41:28.255457+00:00
---

# PATCH /organization/{orgid}/ai-feature/{id}

**API:** Webex Contact Center
**Área:** AI Feature
**operationId:** `patchConfigAiFeature`

## Resumen
Partially update AI Feature resource by ID

## Descripción
Partially update AI Feature resource by ID in a given organization.

## Parámetros
- `orgid` [path] (string) (**requerido**): Organization ID to be used for this operation. The specified security token must have permission to interact with the organization.
- `id` [path] (string) (**requerido**): Resource ID of the AI Feature resource.

## Cuerpo de la petición (application/json)
- `organizationId` (string/uuid): ID of the contact center organization. This field is required for all bulk save operations. Long. max: 36.
- `id` (string): ID of this contact center resource. It should not be specified when creating a new resource. However, it is mandatory when updating a resource.
- `version` (integer/int32): The version of this resource. For a newly created resource, it will be 0 unless specified otherwise.
- `realtimeTranscripts` (object): This is applicable/available when either AI Assistant/AI Quality Management add-on offer/license is added to the organization.
  - `enable` (boolean) (**requerido**): Used to toggle the state of the AI feature sub feature  configuration from active to inactive and vice-versa. Mandatory for create/update operation. If the value is missing in response, the consumer should assume a value as false.
  - `agentInclusionType` (string) (DEPRECADO): Provides information whether all or specific agents are selected for realtime transcripts. Valores: ALL, SPECIFIC.
  - `queuesInclusionType` (string): Provides information whether all or specific queues are selected for Real time transcription. If the value is missing in response, the consumer should assume a value as ALL. Valores: ALL, SPECIFIC.
- `suggestedResponses` (object): This is applicable/available only when AI Assistant add-on offer/license is added to the organization.
  - `enable` (boolean) (**requerido**): Used to toggle the state of the AI feature sub feature  configuration from active to inactive and vice-versa. Mandatory for create/update operation. If the value is missing in response, the consumer should assume a value as false.
- `generatedSummaries` (object): This is applicable/available only when AI Assistant add-on offer/license is added to the organization.
  - `callDropSummariesEnabled` (boolean): Used to toggle the enable/disable call drop summaries for Generated Summaries configuration. Mandatory for create/update operation. If the value is missing in response, the consumer should assume a value as false.
  - `virtualAgentTransferSummariesEnabled` (boolean): Used to toggle the enable/disable virtual agent transfer summaries for Generated Summaries configuration. Mandatory for create/update operation. If the value is missing in response, the consumer should assume a value as false.
  - `consultTransferSummariesEnabled` (boolean): Used to toggle the enable/disable mid call consult/transfer summaries in Generated Summaries configuration. Mandatory for create/update operation. If the value is missing in response, the consumer should assume a value as false.
  - `wrapUpSummariesEnabled` (boolean): Used to toggle the enable/disable post call summaries in Generated Summaries configuration. Mandatory for create/update operation. If the value is missing in response, the consumer should assume a value as false.
  - `queuesInclusionType` (string): Provides information whether all or specific queues are selected for Generated Summaries resource. If the value is missing in response, the consumer should assume a value as ALL. Valores: ALL, SPECIFIC.
- `agentWellbeing` (object): This is applicable/available only when AI Assistant add-on offer/license is added to the organization.
  - `enable` (boolean) (**requerido**): Used to toggle the state of the AI feature sub feature  configuration from active to inactive and vice-versa. Mandatory for create/update operation. If the value is missing in response, the consumer should assume a value as false.
  - `agentInclusionType` (string) (**requerido**): Provides information whether all or specific agents are selected for Agent Wellbeing. If the value is missing in response, the consumer should assume a value as ALL. Valores: ALL, SPECIFIC.
  - `wellnessBreakReminders` (string): Provides information whether Wellness break reminders are enabled or disabled. If the value is missing in response, the consumer should assume a value as DISABLED. Valores: DISABLED, ENABLED.
- `autoCSAT` (object): This is applicable/available when either AI Assistant/AI Quality Management add-on offer/license is added to the organization.
  - `enable` (boolean) (**requerido**): Used to toggle the state of the AI feature sub feature  configuration from active to inactive and vice-versa. Mandatory for create/update operation. If the value is missing in response, the consumer should assume a value as false.
  - `queuesInclusionType` (string): Provides information whether all or specific queues are selected for Auto CSAT. If the value is missing in response, the consumer should assume a value as ALL. Valores: ALL, SPECIFIC.
  - `selectedGlobalVariableId` (string): Selected Global Variable ID for Auto CSAT. If the value is missing in response, the consumer should assume a value as null.
  - `surveyDataSource` (string): Survey Data Source Type for Auto CSAT. If the value is missing in response, the consumer should assume a value as EXPERIENCE_MANAGEMENT. Valores: EXPERIENCE_MANAGEMENT, GLOBAL_VARIABLE.
- `coachingInsights` (object): This is applicable/available only when AI Quality Management add-on offer/license is added to the organization.
  - `enable` (boolean) (**requerido**): Used to toggle the state of the Coaching Insights  configuration from active to inactive and vice-versa. Mandatory for create/update operation. If the value is missing in response, the consumer should assume a value as false.
- `evaluationsAndAnalytics` (object): This is applicable/available only when AI Quality Management add-on offer/license is added to the organization.
  - `enable` (boolean) (**requerido**): Used to toggle the state of the Evaluations and Analytics  configuration from active to inactive and vice-versa. Mandatory for create/update operation. If the value is missing in response, the consumer should assume a value as false.
- `sentimentAnalysis` (object): This is applicable/available when either AI Assistant/AI Quality Management add-on offer/license is added to the organization.
  - `enable` (boolean) (**requerido**): Used to toggle the state of the Sentiment Analysis  configuration from active to inactive and vice-versa. Mandatory for create/update operation. If the value is missing in response, the consumer should assume a value as false.
  - `queuesInclusionType` (string): Provides information whether all or specific queues are selected for Sentiment Analysis. If the value is missing in response, the consumer should assume a value as ALL. Valores: ALL, SPECIFIC.
- `aiAgentSentimentAnalysis` (object): Applies to the entire organization. Requires both AI Quality Management (AIQM) and Webex AI Agents (WEBEXAIAGENTS) licenses. Responses omit this setting for organizations without both licenses.
  - `enable` (boolean) (**requerido**): Set to true to enable sentiment analysis for AI agents, or false to disable it. Defaults to false for a new configuration.
- `aiAgentEvaluationsAndAnalytics` (object): Applies to the entire organization. Requires both AI Quality Management (AIQM) and Webex AI Agents (WEBEXAIAGENTS) licenses. Responses omit this setting for organizations without both licenses.
  - `enable` (boolean) (**requerido**): Set to true to enable evaluations and analytics for AI agents, or false to disable it. Defaults to false for a new configuration.
- `predictedWaitTime` (object): AI wait time feature configuration
  - `enable` (boolean) (**requerido**): Used to toggle the state of the Predicted Wait Time  configuration from active to inactive and vice-versa. Mandatory for create/update operation.
  - `queuesInclusionType` (string): Provides information whether all or specific queues are selected for Predicted Wait Time. Valores: ALL, SPECIFIC.
- `personalizedAIRouting` (object):
  - `enable` (boolean): Used to toggle the state of the Personalized AI Routing  configuration from active to inactive and vice-versa. Mandatory for create/update operation.
  - `cjdsWorkspaceId` (string): Id of the CJDS workspace id to be used for model training.
  - `cjdsProfileTemplateId` (string): Id of the CJDS Profile template to be used for model training.
- `createdTime` (integer/int64): This is the created time of the entity.
- `lastUpdatedTime` (integer/int64): This is the updated time of the entity.

### Real time transcripts configuration update — petición
```json
{
  "id": "26e2df70-0f77-41b8-8e8f-1d76e92c9638",
  "realtimeTranscripts": {
    "enable": true
  }
}
```

### Generated Summaries configuration update — petición
```json
{
  "id": "26e2df70-0f77-41b8-8e8f-1d76e92c9638",
  "generatedSummaries": {
    "callDropSummariesEnabled": true,
    "virtualAgentTransferSummariesEnabled": true,
    "consultTransferSummariesEnabled": true,
    "wrapUpSummariesEnabled": true,
    "queuesInclusionType": "ALL"
  }
}
```

### Enable AI Agent Sentiment Analysis — petición
```json
{
  "id": "26e2df70-0f77-41b8-8e8f-1d76e92c9638",
  "aiAgentSentimentAnalysis": {
    "enable": true
  }
}
```

### Enable AI Agent Evaluations and Analytics — petición
```json
{
  "id": "26e2df70-0f77-41b8-8e8f-1d76e92c9638",
  "aiAgentEvaluationsAndAnalytics": {
    "enable": true
  }
}
```

### Agent Wellbeing configuration update — petición
```json
{
  "id": "26e2df70-0f77-41b8-8e8f-1d76e92c9638",
  "agentWellbeing": {
    "enable": true,
    "agentInclusionType": "ALL",
    "wellnessBreakReminders": "ENABLED"
  }
}
```

## Ejemplo de invocación
```bash
curl -X PATCH '/organization/<orgid>/ai-feature/<id>' \
  -H 'Authorization: Bearer <TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{}'
```

## Respuestas correctas
**200**: OK
- `organizationId` (string/uuid): ID of the contact center organization. This field is required for all bulk save operations. Long. max: 36.
- `id` (string): ID of this contact center resource. It should not be specified when creating a new resource. However, it is mandatory when updating a resource.
- `version` (integer/int32): The version of this resource. For a newly created resource, it will be 0 unless specified otherwise.
- `realtimeTranscripts` (object): This is applicable/available when either AI Assistant/AI Quality Management add-on offer/license is added to the organization.
  - `enable` (boolean) (**requerido**): Used to toggle the state of the AI feature sub feature  configuration from active to inactive and vice-versa. Mandatory for create/update operation. If the value is missing in response, the consumer should assume a value as false.
  - `agentInclusionType` (string) (DEPRECADO): Provides information whether all or specific agents are selected for realtime transcripts. Valores: ALL, SPECIFIC.
  - `queuesInclusionType` (string): Provides information whether all or specific queues are selected for Real time transcription. If the value is missing in response, the consumer should assume a value as ALL. Valores: ALL, SPECIFIC.
- `suggestedResponses` (object): This is applicable/available only when AI Assistant add-on offer/license is added to the organization.
  - `enable` (boolean) (**requerido**): Used to toggle the state of the AI feature sub feature  configuration from active to inactive and vice-versa. Mandatory for create/update operation. If the value is missing in response, the consumer should assume a value as false.
- `generatedSummaries` (object): This is applicable/available only when AI Assistant add-on offer/license is added to the organization.
  - `callDropSummariesEnabled` (boolean): Used to toggle the enable/disable call drop summaries for Generated Summaries configuration. Mandatory for create/update operation. If the value is missing in response, the consumer should assume a value as false.
  - `virtualAgentTransferSummariesEnabled` (boolean): Used to toggle the enable/disable virtual agent transfer summaries for Generated Summaries configuration. Mandatory for create/update operation. If the value is missing in response, the consumer should assume a value as false.
  - `consultTransferSummariesEnabled` (boolean): Used to toggle the enable/disable mid call consult/transfer summaries in Generated Summaries configuration. Mandatory for create/update operation. If the value is missing in response, the consumer should assume a value as false.
  - `wrapUpSummariesEnabled` (boolean): Used to toggle the enable/disable post call summaries in Generated Summaries configuration. Mandatory for create/update operation. If the value is missing in response, the consumer should assume a value as false.
  - `queuesInclusionType` (string): Provides information whether all or specific queues are selected for Generated Summaries resource. If the value is missing in response, the consumer should assume a value as ALL. Valores: ALL, SPECIFIC.
- `agentWellbeing` (object): This is applicable/available only when AI Assistant add-on offer/license is added to the organization.
  - `enable` (boolean) (**requerido**): Used to toggle the state of the AI feature sub feature  configuration from active to inactive and vice-versa. Mandatory for create/update operation. If the value is missing in response, the consumer should assume a value as false.
  - `agentInclusionType` (string) (**requerido**): Provides information whether all or specific agents are selected for Agent Wellbeing. If the value is missing in response, the consumer should assume a value as ALL. Valores: ALL, SPECIFIC.
  - `wellnessBreakReminders` (string): Provides information whether Wellness break reminders are enabled or disabled. If the value is missing in response, the consumer should assume a value as DISABLED. Valores: DISABLED, ENABLED.
- `autoCSAT` (object): This is applicable/available when either AI Assistant/AI Quality Management add-on offer/license is added to the organization.
  - `enable` (boolean) (**requerido**): Used to toggle the state of the AI feature sub feature  configuration from active to inactive and vice-versa. Mandatory for create/update operation. If the value is missing in response, the consumer should assume a value as false.
  - `queuesInclusionType` (string): Provides information whether all or specific queues are selected for Auto CSAT. If the value is missing in response, the consumer should assume a value as ALL. Valores: ALL, SPECIFIC.
  - `selectedGlobalVariableId` (string): Selected Global Variable ID for Auto CSAT. If the value is missing in response, the consumer should assume a value as null.
  - `surveyDataSource` (string): Survey Data Source Type for Auto CSAT. If the value is missing in response, the consumer should assume a value as EXPERIENCE_MANAGEMENT. Valores: EXPERIENCE_MANAGEMENT, GLOBAL_VARIABLE.
- `coachingInsights` (object): This is applicable/available only when AI Quality Management add-on offer/license is added to the organization.
  - `enable` (boolean) (**requerido**): Used to toggle the state of the Coaching Insights  configuration from active to inactive and vice-versa. Mandatory for create/update operation. If the value is missing in response, the consumer should assume a value as false.
- `evaluationsAndAnalytics` (object): This is applicable/available only when AI Quality Management add-on offer/license is added to the organization.
  - `enable` (boolean) (**requerido**): Used to toggle the state of the Evaluations and Analytics  configuration from active to inactive and vice-versa. Mandatory for create/update operation. If the value is missing in response, the consumer should assume a value as false.
- `sentimentAnalysis` (object): This is applicable/available when either AI Assistant/AI Quality Management add-on offer/license is added to the organization.
  - `enable` (boolean) (**requerido**): Used to toggle the state of the Sentiment Analysis  configuration from active to inactive and vice-versa. Mandatory for create/update operation. If the value is missing in response, the consumer should assume a value as false.
  - `queuesInclusionType` (string): Provides information whether all or specific queues are selected for Sentiment Analysis. If the value is missing in response, the consumer should assume a value as ALL. Valores: ALL, SPECIFIC.
- `aiAgentSentimentAnalysis` (object): Applies to the entire organization. Requires both AI Quality Management (AIQM) and Webex AI Agents (WEBEXAIAGENTS) licenses. Responses omit this setting for organizations without both licenses.
  - `enable` (boolean) (**requerido**): Set to true to enable sentiment analysis for AI agents, or false to disable it. Defaults to false for a new configuration.
- `aiAgentEvaluationsAndAnalytics` (object): Applies to the entire organization. Requires both AI Quality Management (AIQM) and Webex AI Agents (WEBEXAIAGENTS) licenses. Responses omit this setting for organizations without both licenses.
  - `enable` (boolean) (**requerido**): Set to true to enable evaluations and analytics for AI agents, or false to disable it. Defaults to false for a new configuration.
- `predictedWaitTime` (object): AI wait time feature configuration
  - `enable` (boolean) (**requerido**): Used to toggle the state of the Predicted Wait Time  configuration from active to inactive and vice-versa. Mandatory for create/update operation.
  - `queuesInclusionType` (string): Provides information whether all or specific queues are selected for Predicted Wait Time. Valores: ALL, SPECIFIC.
- `personalizedAIRouting` (object):
  - `enable` (boolean): Used to toggle the state of the Personalized AI Routing  configuration from active to inactive and vice-versa. Mandatory for create/update operation.
  - `cjdsWorkspaceId` (string): Id of the CJDS workspace id to be used for model training.
  - `cjdsProfileTemplateId` (string): Id of the CJDS Profile template to be used for model training.
- `createdTime` (integer/int64): This is the created time of the entity.
- `lastUpdatedTime` (integer/int64): This is the updated time of the entity.

### Ejemplo — respuesta 200
```json
{
  "organizationId": "28bde207-a31c-49de-8e66-9b83954d6355",
  "id": "d4bff13d-ae88-49d6-872f-e4b58bddc10b",
  "version": 9,
  "realtimeTranscripts": {
    "enable": true,
    "agentInclusionType": "ALL",
    "queuesInclusionType": "ALL"
  },
  "suggestedResponses": {
    "enable": false
  },
  "generatedSummaries": {
    "callDropSummariesEnabled": true,
    "virtualAgentTransferSummariesEnabled": true,
    "consultTransferSummariesEnabled": false,
    "wrapUpSummariesEnabled": false,
    "queuesInclusionType": "ALL"
  },
  "agentWellbeing": {
    "enable": true,
    "agentInclusionType": "ALL",
    "wellnessBreakReminders": "DISABLED"
  },
  "autoCSAT": {
    "enable": true,
    "queuesInclusionType": "SPECIFIC",
    "surveyDataSource": "EXPERIENCE_MANAGEMENT"
  },
  "aiAgentSentimentAnalysis": {
    "enable": true
  },
  "aiAgentEvaluationsAndAnalytics": {
    "enable": true
  },
  "links": [],
  "createdTime": 1770337368000,
  "lastUpdatedTime": 1771607999000
}
```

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