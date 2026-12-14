---
doc_id: webex-cloud-calling-post-telephony-config-knowledgebasedisclaimers
source: webex-openapi-specs/public-spec/webex-cloud-calling.json
api: Webex Cloud Calling
api_version: 1.0.0
method: POST
path: /telephony/config/knowledgeBaseDisclaimers
operation_id: acceptKnowledgeBaseDisclaimer
tags: AI Receptionist for Webex Calling, AI Receptionist
deprecated: false
scopes: 
license: CC-BY-4.0
retrieved_at: 2026-12-14T20:40:58.647963+00:00
---

# POST /telephony/config/knowledgeBaseDisclaimers

**API:** Webex Cloud Calling
**Área:** AI Receptionist for Webex Calling, AI Receptionist
**operationId:** `acceptKnowledgeBaseDisclaimer`

## Resumen
Accept Knowledge Base Disclaimer

## Descripción
Accept the customer disclaimer for knowledge base general or website (URL) documents.

AI Receptionist knowledge-base documents store information that the AI Receptionist uses to answer caller questions. Before any general or website (URL) source documents are created, an administrator must accept the corresponding disclaimer by specifying the disclaimer type.

**Authentication:** Integration and service app tokens are not supported.

## Parámetros
- `orgId` [query] (string): Organization ID. If not specified, the organization associated with the OAuth access token is used. Specify a target organization ID to perform cross-organization or delegated access.

## Cuerpo de la petición (application/json)
- `acknowledgementType` (string) (**requerido**): Disclaimer type. Identifies the knowledge base source type for which the administrator is accepting the disclaimer. - `generalSources`: Accept the disclaimer for general text-based articles and file-uploaded documents in the knowledge base. - `websiteSources`: Accepts the disclaimer for website (URL) documents that are automatically crawled and synchronized. Valores: generalSources, websiteSources.

### Ejemplo — petición
```json
{
  "acknowledgementType": "websiteSources"
}
```

## Ejemplo de invocación
```bash
curl -X POST '/telephony/config/knowledgeBaseDisclaimers' \
  -H 'Authorization: Bearer <TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{"acknowledgementType": "<acknowledgementType>"}'
```

## Respuestas correctas
**204**: No Content: The disclaimer was successfully accepted.

## Respuestas de error
- **400**: Bad Request: The request was invalid or cannot be otherwise served.
- **401**: Unauthorized: Authentication credentials were missing or incorrect.
- **403**: Forbidden: The request is understood, but it has been refused or access is not allowed.
- **404**: Not Found: The URI requested is invalid or the resource requested does not exist.
- **500**: Internal Server Error: Something went wrong on the server. If the issue persists, feel free to contact the [Webex Developer Support team](/explore/support).

## Contexto de la API
The Webex Cloud Calling APIs enable comprehensive management of cloud-based calling services, including user provisioning, device assignment, call routing, feature configuration, and number management. These APIs facilitate integration with enterprise directories, automation of telephony workflows, and centralized management of global calling infrastructure. Use cases include automated onboarding, self-service portals, integration with CRM/ERP systems, and real-time monitoring of call quality and usage.

---
> Fuente: webex/webex-openapi-specs (Cisco), licencia CC BY 4.0.
> https://github.com/webex/webex-openapi-specs