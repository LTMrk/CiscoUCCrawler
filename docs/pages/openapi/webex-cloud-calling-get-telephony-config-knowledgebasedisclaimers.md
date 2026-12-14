---
doc_id: webex-cloud-calling-get-telephony-config-knowledgebasedisclaimers
source: webex-openapi-specs/public-spec/webex-cloud-calling.json
api: Webex Cloud Calling
api_version: 1.0.0
method: GET
path: /telephony/config/knowledgeBaseDisclaimers
operation_id: getKnowledgeBaseDisclaimers
tags: AI Receptionist for Webex Calling, AI Receptionist
deprecated: false
scopes: 
license: CC-BY-4.0
retrieved_at: 2026-12-14T20:40:58.647874+00:00
---

# GET /telephony/config/knowledgeBaseDisclaimers

**API:** Webex Cloud Calling
**Área:** AI Receptionist for Webex Calling, AI Receptionist
**operationId:** `getKnowledgeBaseDisclaimers`

## Resumen
Get Knowledge Base Disclaimer Details

## Descripción
Get the customer disclaimer acknowledgment details for knowledge base general and website (URL) documents.

AI Receptionist knowledge-base documents store information that the AI Receptionist uses to answer caller questions. Before any general or website (URL) source documents are created, an administrator must accept the corresponding disclaimer. This API returns the current acknowledgment state for each source type.

**Authentication:** Integration and service app tokens are not supported.

## Parámetros
- `orgId` [query] (string): Organization ID. If not specified, the organization associated with the OAuth access token is used. Specify a target organization ID to perform cross-organization or delegated access.

## Ejemplo de invocación
```bash
curl -X GET '/telephony/config/knowledgeBaseDisclaimers' \
  -H 'Authorization: Bearer <TOKEN>'
```

## Respuestas correctas
**200**: OK
- `acknowledgements` (object) (**requerido**): The list of administrator acknowledged source details.
  - `generalSources` (object) (**requerido**): The details of general source administrator acknowledgment.
    - `acknowledged` (boolean) (**requerido**): Disclaimer type for document with general document: when this is true, it means the administrator has already acknowledged it; when false, the administrator is yet to acknowledge.
    - `acknowledgedAt` (string/date-time): Timestamp indicating when the document was acknowledged for general document, in ISO 8601 format.
  - `websiteSources` (object) (**requerido**): The details of website source administrator acknowledgment.
    - `acknowledged` (boolean) (**requerido**): Disclaimer type for document with website document: when this is true, it means the administrator has already acknowledged it; when false, the administrator is yet to acknowledge.
    - `acknowledgedAt` (string/date-time): Timestamp indicating when the document was acknowledged for website document, in ISO 8601 format.

### Ejemplo — respuesta 200
```json
{
  "acknowledgements": {
    "generalSources": {
      "acknowledged": true,
      "acknowledgedAt": "2024-08-16T18:30:20.882Z"
    },
    "websiteSources": {
      "acknowledged": true,
      "acknowledgedAt": "2024-08-16T18:30:20.882Z"
    }
  }
}
```

## Respuestas de error
- **401**: Unauthorized: Authentication credentials were missing or incorrect.
- **403**: Forbidden: The request is understood, but it has been refused or access is not allowed.
- **404**: Not Found: The URI requested is invalid or the resource requested does not exist.
- **500**: Internal Server Error: Something went wrong on the server. If the issue persists, feel free to contact the [Webex Developer Support team](/explore/support).

## Contexto de la API
The Webex Cloud Calling APIs enable comprehensive management of cloud-based calling services, including user provisioning, device assignment, call routing, feature configuration, and number management. These APIs facilitate integration with enterprise directories, automation of telephony workflows, and centralized management of global calling infrastructure. Use cases include automated onboarding, self-service portals, integration with CRM/ERP systems, and real-time monitoring of call quality and usage.

---
> Fuente: webex/webex-openapi-specs (Cisco), licencia CC BY 4.0.
> https://github.com/webex/webex-openapi-specs