---
doc_id: webex-cloud-calling-post-telephony-config-knowledgebases-knowledgebaseid-documents-actions-validateurl-invoke
source: webex-openapi-specs/public-spec/webex-cloud-calling.json
api: Webex Cloud Calling
api_version: 1.0.0
method: POST
path: /telephony/config/knowledgeBases/{knowledgeBaseId}/documents/actions/validateUrl/invoke
operation_id: validateKnowledgeBaseDocumentWebsiteUrl
tags: AI Receptionist for Webex Calling, AI Receptionist
deprecated: false
scopes: 
license: CC-BY-4.0
retrieved_at: 2026-12-14T20:40:58.647497+00:00
---

# POST /telephony/config/knowledgeBases/{knowledgeBaseId}/documents/actions/validateUrl/invoke

**API:** Webex Cloud Calling
**Área:** AI Receptionist for Webex Calling, AI Receptionist
**operationId:** `validateKnowledgeBaseDocumentWebsiteUrl`

## Resumen
Validate Knowledge Base Document Website URL

## Descripción
Validate that a website URL is secure and can be crawled before using it in a knowledge base document.

AI Receptionist for Webex Calling with Knowledge Base URL Scraping allows administrators to pre-validate website URLs before adding them as knowledge base documents. The AI Receptionist uses crawled website content to answer caller questions, so URL validation ensures the target site is reachable, uses HTTPS, and passes Cisco Secure Access domain verification.

**Authentication:** Integration and service app tokens are not supported.

## Parámetros
- `knowledgeBaseId` [path] (string) (**requerido**): Knowledge base ID.
- `orgId` [query] (string): Optional target organization identifier for cross-organization or delegated access. Defaults to the token's organization if not provided.

## Cuerpo de la petición (application/json)
- `websiteUrl` (string/uri) (**requerido**): The website URL to validate before creating a URL knowledge base document.

### Ejemplo — petición
```json
{
  "websiteUrl": "https://www.example.com"
}
```

## Ejemplo de invocación
```bash
curl -X POST '/telephony/config/knowledgeBases/<knowledgeBaseId>/documents/actions/validateUrl/invoke' \
  -H 'Authorization: Bearer <TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{"websiteUrl": "<websiteUrl>"}'
```

## Respuestas correctas
**200**: OK: The website URL is secure and crawlable.
- `websiteUrl` (string/uri): The website URL that was validated.
- `isValid` (boolean): Whether the URL passed all validation checks.

### Ejemplo — respuesta 200
```json
{
  "websiteUrl": "https://www.example.com",
  "isValid": true
}
```

## Respuestas de error
- **400**: Bad Request: The website URL is missing, invalid, cannot be parsed, failed SSL certificate validation, or was rejected by Cisco Secure Access.
  The required URL is missing:
```json
{
  "errorCode": "WXC-BIFROST-AIR1007",
  "message": "The required url value is missing. This is a legacy, non-catalog code."
}
```
- **401**: Unauthorized: Authentication credentials were missing or incorrect.
- **403**: Forbidden: The request is understood, but it has been refused or access is not allowed.
- **404**: Not Found: The knowledge base does not exist.
- **500**: Internal Server Error: URL categorization, domain validation, or organization verification failed.
  URL categorization or domain validation failed:
```json
{
  "errorCode": "WXC-BIFROST-AIR1011",
  "message": "URL categorization failed or the domain-validation service was unavailable."
}
```

## Contexto de la API
The Webex Cloud Calling APIs enable comprehensive management of cloud-based calling services, including user provisioning, device assignment, call routing, feature configuration, and number management. These APIs facilitate integration with enterprise directories, automation of telephony workflows, and centralized management of global calling infrastructure. Use cases include automated onboarding, self-service portals, integration with CRM/ERP systems, and real-time monitoring of call quality and usage.

---
> Fuente: webex/webex-openapi-specs (Cisco), licencia CC BY 4.0.
> https://github.com/webex/webex-openapi-specs