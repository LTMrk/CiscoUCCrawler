---
doc_id: webex-cloud-calling-get-telephony-config-knowledgebases-knowledgebaseid-documents-documentid-synchistories
source: webex-openapi-specs/public-spec/webex-cloud-calling.json
api: Webex Cloud Calling
api_version: 1.0.0
method: GET
path: /telephony/config/knowledgeBases/{knowledgeBaseId}/documents/{documentId}/syncHistories
operation_id: getKnowledgeBaseUrlDocumentSyncHistories
tags: AI Receptionist for Webex Calling, AI Receptionist
deprecated: false
scopes: 
license: CC-BY-4.0
retrieved_at: 2026-12-14T20:40:58.647682+00:00
---

# GET /telephony/config/knowledgeBases/{knowledgeBaseId}/documents/{documentId}/syncHistories

**API:** Webex Cloud Calling
**Área:** AI Receptionist for Webex Calling, AI Receptionist
**operationId:** `getKnowledgeBaseUrlDocumentSyncHistories`

## Resumen
Get URL Document Sync Histories

## Descripción
Get the last 10 synchronization attempts for a knowledge base URL document.

AI Receptionist for Webex Calling with Knowledge Base URL Scraping periodically crawls website URLs to keep knowledge base content current. Synchronization history records the processing outcome, timing, and any available change summary for each crawl attempt, allowing administrators to monitor content freshness and diagnose synchronization failures.

**Authentication:** Integration and service app tokens are not supported.

## Parámetros
- `knowledgeBaseId` [path] (string) (**requerido**): Knowledge base ID.
- `documentId` [path] (string) (**requerido**): Document ID present inside the knowledge base. Must identify a URL document.
- `orgId` [query] (string): Optional target organization identifier for cross-organization or delegated access. Defaults to the token's organization if not provided.

## Ejemplo de invocación
```bash
curl -X GET '/telephony/config/knowledgeBases/<knowledgeBaseId>/documents/<documentId>/syncHistories' \
  -H 'Authorization: Bearer <TOKEN>'
```

## Respuestas correctas
**200**: OK
- `syncHistories` (array): List of the last 10 synchronization attempts for this URL document, ordered from most recent to oldest.
  - `status` (object) (**requerido**): Current processing status of the URL document synchronization.
  - `createdBy` (string): Username of the administrator who created the website URL. Omitted when creator information is unavailable for the synchronization attempt.
  - `startTime` (string/date-time): Timestamp when the document synchronization started, in ISO 8601 format. Omitted while the attempt is queued and has not started.
  - `endTime` (string/date-time): Timestamp when the document synchronization completed, in ISO 8601 format. Omitted until the attempt reaches a terminal status.
  - `changeSummary` (string): Changes identified between the previous synchronization and the current synchronization. Omitted when the attempt has not completed successfully or no change summary is available.
  - `errorMessage` (string): Error details when the web crawler synchronization fails. Present only when status is 'Failed' or 'Failed to sync'.

### Ejemplo — respuesta 200
```json
{
  "syncHistories": [
    {
      "status": "Success",
      "createdBy": "john.smith@example.com",
      "startTime": "2024-08-16T18:00:00.000Z",
      "endTime": "2024-08-16T18:05:00.000Z",
      "changeSummary": "Website content was synchronized successfully."
    }
  ]
}
```

## Respuestas de error
- **400**: Bad Request: An identifier is missing or invalid, the knowledge base does not belong to the organization, or sync histories were requested for a non-URL document.
  The knowledge base does not exist or belongs to another organization:
```json
{
  "errorCode": "WXC-BIFROST-AIR1000",
  "message": "The knowledge base does not exist or does not belong to the organization."
}
```
- **401**: Unauthorized: Authentication credentials were missing or incorrect.
- **403**: Forbidden: The request is understood, but it has been refused or access is not allowed.
- **404**: Not Found: The document does not exist.
- **500**: Internal Server Error: Something went wrong on the server. If the issue persists, feel free to contact the [Webex Developer Support team](/explore/support).

## Contexto de la API
The Webex Cloud Calling APIs enable comprehensive management of cloud-based calling services, including user provisioning, device assignment, call routing, feature configuration, and number management. These APIs facilitate integration with enterprise directories, automation of telephony workflows, and centralized management of global calling infrastructure. Use cases include automated onboarding, self-service portals, integration with CRM/ERP systems, and real-time monitoring of call quality and usage.

---
> Fuente: webex/webex-openapi-specs (Cisco), licencia CC BY 4.0.
> https://github.com/webex/webex-openapi-specs