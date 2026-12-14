---
doc_id: webex-cloud-calling-post-telephony-config-knowledgebases-knowledgebaseid-documents-documentid-actions-manualsync-invoke
source: webex-openapi-specs/public-spec/webex-cloud-calling.json
api: Webex Cloud Calling
api_version: 1.0.0
method: POST
path: /telephony/config/knowledgeBases/{knowledgeBaseId}/documents/{documentId}/actions/manualSync/invoke
operation_id: manualSyncDocument
tags: AI Receptionist for Webex Calling, AI Receptionist
deprecated: false
scopes: 
license: CC-BY-4.0
retrieved_at: 2026-12-14T20:40:58.647775+00:00
---

# POST /telephony/config/knowledgeBases/{knowledgeBaseId}/documents/{documentId}/actions/manualSync/invoke

**API:** Webex Cloud Calling
**Área:** AI Receptionist for Webex Calling, AI Receptionist
**operationId:** `manualSyncDocument`

## Resumen
Trigger Manual Sync for Website Document

## Descripción
Manually trigger synchronization for a website (URL) document to refresh its content. This API is used to manually crawl and update the content from the specified website URL.

AI Receptionist knowledge-base documents store information that the AI Receptionist uses to answer caller questions. Documents can be articles (text content), files (uploaded documents), or URLs (websites that are automatically crawled and synchronized).

**Authentication:** Integration and service app tokens are not supported.

## Parámetros
- `knowledgeBaseId` [path] (string) (**requerido**): Knowledge base ID.
- `documentId` [path] (string) (**requerido**): Document ID present inside the knowledge base. Must be a URL/website type document.
- `orgId` [query] (string): Optional target organization identifier. Defaults to token's organization if not provided.

## Ejemplo de invocación
```bash
curl -X POST '/telephony/config/knowledgeBases/<knowledgeBaseId>/documents/<documentId>/actions/manualSync/invoke' \
  -H 'Authorization: Bearer <TOKEN>'
```

## Respuestas correctas
**200**: OK: The manual sync request was processed.
- `message` (string): Confirmation message for the manual sync request.

### Ejemplo — respuesta 200
```json
{
  "message": "Manual sync triggered successfully."
}
```

## Respuestas de error
- **400**: Bad Request: The request was invalid or the document is not a URL type.
- **401**: Unauthorized: Authentication credentials were missing or incorrect.
- **403**: Forbidden: The request is understood, but it has been refused or access is not allowed.
- **404**: Not Found: The URI requested is invalid or the resource requested does not exist.
- **500**: Internal Server Error: Something went wrong on the server. If the issue persists, feel free to contact the [Webex Developer Support team](/explore/support).

## Contexto de la API
The Webex Cloud Calling APIs enable comprehensive management of cloud-based calling services, including user provisioning, device assignment, call routing, feature configuration, and number management. These APIs facilitate integration with enterprise directories, automation of telephony workflows, and centralized management of global calling infrastructure. Use cases include automated onboarding, self-service portals, integration with CRM/ERP systems, and real-time monitoring of call quality and usage.

---
> Fuente: webex/webex-openapi-specs (Cisco), licencia CC BY 4.0.
> https://github.com/webex/webex-openapi-specs