---
doc_id: webex-cloud-calling-get-telephony-config-knowledgebases-knowledgebaseid-documents
source: webex-openapi-specs/public-spec/webex-cloud-calling.json
api: Webex Cloud Calling
api_version: 1.0.0
method: GET
path: /telephony/config/knowledgeBases/{knowledgeBaseId}/documents
operation_id: listKnowledgeBaseDocuments
tags: AI Receptionist for Webex Calling, AI Receptionist
deprecated: false
scopes: 
license: CC-BY-4.0
retrieved_at: 2026-12-14T20:40:58.644840+00:00
---

# GET /telephony/config/knowledgeBases/{knowledgeBaseId}/documents

**API:** Webex Cloud Calling
**Área:** AI Receptionist for Webex Calling, AI Receptionist
**operationId:** `listKnowledgeBaseDocuments`

## Resumen
List Knowledge Base Documents

## Descripción
Get list of documents in a Knowledge Base.

Documents are files uploaded to a Knowledge Base that AI Receptionists use to answer caller queries.

**Authentication:** Integration and service app tokens are not supported.

## Parámetros
- `knowledgeBaseId` [path] (string) (**requerido**): Unique identifier for the Knowledge Base.
- `orgId` [query] (string): Optional target organization identifier. Defaults to token's organization if not provided.
- `max` [query] (integer): Maximum number of items returned in the response. Default: 100.
- `start` [query] (integer): Zero-based offset for pagination.

## Ejemplo de invocación
```bash
curl -X GET '/telephony/config/knowledgeBases/<knowledgeBaseId>/documents' \
  -H 'Authorization: Bearer <TOKEN>'
```

## Respuestas correctas
**200**: OK
- `documents` (array): List of documents in the Knowledge Base.
  - `id` (string): Unique identifier for the document.
  - `knowledgeBaseId` (string): Unique identifier for the Knowledge Base this document belongs to.
  - `name` (string): Name of the document.
  - `content` (string): Content of the document (for article type documents).
  - `description` (string): Description of the document.
  - `fileName` (string): Original file name if the document was uploaded as a file.
  - `fileSize` (integer/int64): Size of the document in bytes.
  - `websiteUrl` (string/uri): The website URL (for URL type documents).
  - `knowledgeType` (string): Type of knowledge content.
  - `status` (object): Processing status of the document.
  - `errorMessage` (string): Error details when document processing failed.
  - `createdAt` (string/date-time): Timestamp indicating when the document was created, in ISO 8601 format.
  - `createdBy` (string): Username of the administrator who created the document.
  - `updatedAt` (string/date-time): Timestamp indicating when the document was last modified, in ISO 8601 format.

### Ejemplo — respuesta 200
```json
{
  "documents": [
    {
      "id": "Y2lzY29zcGFyazovL3VzL0tCX0RPQ1VNRU5ULzY5YzNlY2NjZDc5MzYzZGM2ODliM2UyYw",
      "knowledgeBaseId": "Y2lzY29zcGFyazovL3VzL0tOT1dMRURHRV9CQVNFLzY5YzNlY2NjZDc5MzYzZGM2ODliM2UyYw",
      "name": "FAQ Document",
      "content": "This document contains frequently asked questions.",
      "description": "Company FAQ",
      "fileName": "FAQ.pdf",
      "fileSize": 1024,
      "knowledgeType": "file",
      "status": "Success",
      "createdAt": "2024-08-16T18:30:20.882Z",
      "updatedAt": "2024-08-16T18:30:20.882Z"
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