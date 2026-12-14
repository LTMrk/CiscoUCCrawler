---
doc_id: webex-cloud-calling-put-telephony-config-knowledgebases-knowledgebaseid-documents-documentid
source: webex-openapi-specs/public-spec/webex-cloud-calling.json
api: Webex Cloud Calling
api_version: 1.0.0
method: PUT
path: /telephony/config/knowledgeBases/{knowledgeBaseId}/documents/{documentId}
operation_id: updateKnowledgeBaseDocument
tags: AI Receptionist for Webex Calling, AI Receptionist
deprecated: false
scopes: 
license: CC-BY-4.0
retrieved_at: 2026-12-14T20:40:58.646413+00:00
---

# PUT /telephony/config/knowledgeBases/{knowledgeBaseId}/documents/{documentId}

**API:** Webex Cloud Calling
**Área:** AI Receptionist for Webex Calling, AI Receptionist
**operationId:** `updateKnowledgeBaseDocument`

## Resumen
Modify Knowledge Base Document

## Descripción
Modify a document in a Knowledge Base.

Documents are content entries in a Knowledge Base that AI Receptionists use to answer caller queries. This API allows updating the name, description and content of an existing article document, or the website URL and crawl settings of an existing URL document. A URL document can be modified only when it is not queued, syncing or being processed.

**Authentication:** Integration and service app tokens are not supported.

## Parámetros
- `knowledgeBaseId` [path] (string) (**requerido**): Unique identifier for the Knowledge Base.
- `documentId` [path] (string) (**requerido**): Unique identifier for the document.
- `orgId` [query] (string): Optional target organization identifier. Defaults to token's organization if not provided.

## Cuerpo de la petición (application/json)
- `name` (string): The display name assigned to the Knowledge Base document. Used to identify the document across the platform. Long. max: 64.
- `content` (string): The content of the document. Applies to article documents.
- `description` (string): A human-readable description. Mandatory for URL documents, optional for article documents. Long. max: 800.
- `knowledgeType` (string): The type of document: - `article`: Text content directly entered - `url`: Website that is automatically crawled and synchronized - `file`: Uploaded document file Valores: article, url, file.
- `websiteUrl` (string/uri): The website URL to be crawled (for URL type documents). Maximum length 2048 characters. Long. max: 2048.
- `crawlFilters` (object): Different filters and settings for crawling the website.
  - `allowedDomains` (array): List of allowed domains or subdomains to crawl. A maximum of 10 entries can be provided.
  - `excludedTags` (array): HTML tags to exclude during crawling.
  - `patternFilters` (array): URL patterns to exclude from crawling. A maximum of 10 entries can be provided.
- `crawlDepth` (integer): Maximum depth of links to follow when crawling the website.
- `maxPages` (integer): Maximum number of pages to crawl from the website.

### Modify an article document — petición
```json
{
  "name": "Updated FAQ Document",
  "content": "This is the updated content for the FAQ document."
}
```

### Modify a URL document — petición
```json
{
  "description": "Public website with information about our company services.",
  "knowledgeType": "url",
  "websiteUrl": "https://www.example.com",
  "crawlDepth": 2,
  "maxPages": 100,
  "crawlFilters": {
    "allowedDomains": [
      "docs.example.com"
    ],
    "excludedTags": [
      "footer",
      "nav",
      "form"
    ],
    "patternFilters": [
      "*/blog/*",
      "*/careers/*"
    ]
  }
}
```

## Ejemplo de invocación
```bash
curl -X PUT '/telephony/config/knowledgeBases/<knowledgeBaseId>/documents/<documentId>' \
  -H 'Authorization: Bearer <TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{}'
```

## Respuestas correctas
**204**: No Content

## Respuestas de error
- **400**: Bad Request: The request was invalid or cannot be otherwise served. An accompanying error message will explain further. For example, the Knowledge Base does not exist or does not belong to the organization, a required acknowledgement is missing, or the URL document is queued, syncing or being processed and cannot be modified.
- **401**: Unauthorized: Authentication credentials were missing or incorrect.
- **403**: Forbidden: The request is understood, but it has been refused or access is not allowed.
- **404**: Not Found: The URI requested is invalid or the resource requested, such as a document, does not exist. Also returned when the requested format is not supported by the requested method.
- **500**: Internal Server Error: Something went wrong on the server. If the issue persists, feel free to contact the [Webex Developer Support team](/explore/support).

## Contexto de la API
The Webex Cloud Calling APIs enable comprehensive management of cloud-based calling services, including user provisioning, device assignment, call routing, feature configuration, and number management. These APIs facilitate integration with enterprise directories, automation of telephony workflows, and centralized management of global calling infrastructure. Use cases include automated onboarding, self-service portals, integration with CRM/ERP systems, and real-time monitoring of call quality and usage.

---
> Fuente: webex/webex-openapi-specs (Cisco), licencia CC BY 4.0.
> https://github.com/webex/webex-openapi-specs