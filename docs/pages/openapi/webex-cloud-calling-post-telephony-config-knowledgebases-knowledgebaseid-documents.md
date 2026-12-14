---
doc_id: webex-cloud-calling-post-telephony-config-knowledgebases-knowledgebaseid-documents
source: webex-openapi-specs/public-spec/webex-cloud-calling.json
api: Webex Cloud Calling
api_version: 1.0.0
method: POST
path: /telephony/config/knowledgeBases/{knowledgeBaseId}/documents
operation_id: createKnowledgeBaseDocument
tags: AI Receptionist for Webex Calling, AI Receptionist
deprecated: false
scopes: 
license: CC-BY-4.0
retrieved_at: 2026-12-14T20:40:58.645295+00:00
---

# POST /telephony/config/knowledgeBases/{knowledgeBaseId}/documents

**API:** Webex Cloud Calling
**Área:** AI Receptionist for Webex Calling, AI Receptionist
**operationId:** `createKnowledgeBaseDocument`

## Resumen
Create Knowledge Base Document

## Descripción
Create a new document in a Knowledge Base.

Documents are content entries in a Knowledge Base that AI Receptionists use to answer caller queries. A document can be an article (text content entered directly) or a URL (a website that is crawled and synchronized automatically). Set `knowledgeType` to `article` or `url` to choose the type. Use the Upload Knowledge Base Document API to add a file.

**Authentication:** Integration and service app tokens are not supported.

## Parámetros
- `knowledgeBaseId` [path] (string) (**requerido**): Unique identifier for the Knowledge Base.
- `orgId` [query] (string): Optional target organization identifier. Defaults to token's organization if not provided.

## Cuerpo de la petición (application/json)
- (uno de:)
  - `name` (string) (**requerido**): Name of the document. Cannot exceed 64 characters (60 characters if auto_ingestion_enabled is true). Long. max: 64.
  - `description` (string): A human-readable description providing additional context about the article document. Optional for article documents. Cannot exceed 800 characters. Long. max: 800.
  - `content` (string) (**requerido**): Content body of the article document. Required for article documents.
  - `knowledgeType` (string): The type of document:  - `article` — text content entered directly. When omitted, the server defaults this field to `article`, preserving compatibility with legacy requests that supply only `name` and `content`. Valores: article. Por defecto: article.
  - `name` (string) (**requerido**): Name of the document. Cannot exceed 64 characters. Long. max: 64.
  - `description` (string) (**requerido**): A human-readable description providing additional context about the URL document. Required for URL documents. Cannot exceed 800 characters. Long. max: 800.
  - `content` (string): Content body of the URL document. Optional for URL documents.
  - `knowledgeType` (string) (**requerido**): The type of document:  - `url` — a website that is automatically crawled and synchronized. Valores: url.
  - `websiteUrl` (string/uri) (**requerido**): The website URL to be crawled. Required for URL documents. Maximum length 2048 characters. Long. max: 2048.
  - `crawlFilters` (object): Different filters and settings for crawling the website. No filters are applied unless they are provided, except for `excludedTags`, which defaults to `footer` and `nav`.
    - `allowedDomains` (array): List of allowed domains or subdomains to crawl. A maximum of 10 entries can be provided.
    - `excludedTags` (array): HTML tags to exclude during crawling. Defaults to `footer` and `nav` when not provided. Por defecto: ['footer', 'nav'].
    - `patternFilters` (array): URL patterns to exclude from crawling. A maximum of 10 entries can be provided.
  - `crawlDepth` (integer): Maximum depth of links to follow when crawling the website. Defaults to `1`. Por defecto: 1.
  - `maxPages` (integer): Maximum number of pages to crawl from the website. Defaults to `50`. Por defecto: 50.

### Article document — petición
```json
{
  "name": "Company FAQ",
  "content": "This document contains frequently asked questions about our company services.",
  "knowledgeType": "article"
}
```

### URL document — petición
```json
{
  "name": "Company website",
  "description": "Public website with information about our company services.",
  "knowledgeType": "url",
  "websiteUrl": "https://www.example.com",
  "crawlDepth": 1,
  "maxPages": 50,
  "crawlFilters": {
    "allowedDomains": [
      "docs.example.com"
    ],
    "excludedTags": [
      "footer",
      "nav"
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
curl -X POST '/telephony/config/knowledgeBases/<knowledgeBaseId>/documents' \
  -H 'Authorization: Bearer <TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{}'
```

## Respuestas correctas
**201**: Created
- `id` (string) (**requerido**): Unique identifier of the newly created document.
- `status` (object) (**requerido**): Processing status of the newly created document.
- `createdAt` (string/date-time) (**requerido**): Timestamp indicating when the document was created, in ISO 8601 format.
- `createdBy` (string): Username of the administrator who created the document.

### Ejemplo — respuesta 201
```json
{
  "id": "Y2lzY29zcGFyazovL3VzL0tCX0RPQ1VNRU5ULzY5YzNlY2NjZDc5MzYzZGM2ODliM2UyYw",
  "status": "Created",
  "createdAt": "2024-08-16T18:30:20.882Z",
  "createdBy": "john.smith@example.com"
}
```

## Respuestas de error
- **400**: Bad Request: The request was invalid or cannot be otherwise served. An accompanying error message will explain further. For example, the Knowledge Base does not exist or does not belong to the organization, or a required acknowledgement is missing.
- **401**: Unauthorized: Authentication credentials were missing or incorrect.
- **403**: Forbidden: The request is understood, but it has been refused or access is not allowed.
- **404**: Not Found: The URI requested is invalid or the resource requested, such as a user, does not exist. Also returned when the requested format is not supported by the requested method.
- **500**: Internal Server Error: Something went wrong on the server. If the issue persists, feel free to contact the [Webex Developer Support team](/explore/support).

## Contexto de la API
The Webex Cloud Calling APIs enable comprehensive management of cloud-based calling services, including user provisioning, device assignment, call routing, feature configuration, and number management. These APIs facilitate integration with enterprise directories, automation of telephony workflows, and centralized management of global calling infrastructure. Use cases include automated onboarding, self-service portals, integration with CRM/ERP systems, and real-time monitoring of call quality and usage.

---
> Fuente: webex/webex-openapi-specs (Cisco), licencia CC BY 4.0.
> https://github.com/webex/webex-openapi-specs