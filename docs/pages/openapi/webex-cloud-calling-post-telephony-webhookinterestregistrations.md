---
doc_id: webex-cloud-calling-post-telephony-webhookinterestregistrations
source: webex-openapi-specs/public-spec/webex-cloud-calling.json
api: Webex Cloud Calling
api_version: 1.0.0
method: POST
path: /telephony/webhookInterestRegistrations
operation_id: createWebhookInterestRegistration
tags: Webhook Interest Registrations
deprecated: false
scopes: 
license: CC-BY-4.0
retrieved_at: 2026-12-14T20:40:59.157508+00:00
---

# POST /telephony/webhookInterestRegistrations

**API:** Webex Cloud Calling
**Área:** Webhook Interest Registrations
**operationId:** `createWebhookInterestRegistration`

## Resumen
Create a Webhook Interest Registration

## Descripción
Adds or updates a webhook interest registration associated with the authenticated user and the client derived from the access token. At least one item in `interests` is required and `duration` is optional. The client identifier is not supplied in the request. If a registration does not already exist for the authenticated user and client, it is created; otherwise, it is updated with the incoming registration information.

Registrations are managed for a specific user and client, but registered interests apply to all applicable webhooks in the organization. The API accepts `Workspaces` and `Virtual Lines` as actor interests, but these values do not currently control webhook event delivery.

This API is reserved for administrators and requires the `spark-admin:calls_read` scope.

## Cuerpo de la petición (application/json)
- `interests` (array) (**requerido**): The collection of webhook interests for this registration. At least one interest is required. Each interest is either resource-based or actor-based (exactly one of `resource` or `actor` is set).
  - `resource` (string): Resource-based interest. Set exactly one of `resource` or `actor` per interest entry.  - `Hook Status` - Enables webhook events for the `telephony_hookstatus` resource. - `Agent` - Enables webhook events for the `telephony_agent` resource. - `Services` - Enables webhook events for the `telephony_services` resource. - `Agent Monitoring` - Enables webhook events for the `telephony_agentMonitoring` resource. - `Queue` - Enables webhook events for the `telephony_queue` resource. - `Queue Monitoring` - Enables webhook events for the `telephony_queueMonitoring` resource. Valores: Hook Status, Agent, Services, Agent Monitoring, Queue, Queue Monitoring.
  - `actor` (string): Actor-based interest. Set exactly one of `resource` or `actor` per entry.  - `Workspaces` - Reserved for future use; currently has no effect. - `Virtual Lines` - Reserved for future use; currently has no effect. Valores: Workspaces, Virtual Lines.
- `duration` (integer): Optional time, in days, after which the registration expires. When omitted, the registration defaults to expire after 60 days.

### Ejemplo — petición
```json
{
  "interests": [
    {
      "resource": "Agent"
    },
    {
      "actor": "Workspaces"
    }
  ],
  "duration": 30
}
```

## Ejemplo de invocación
```bash
curl -X POST '/telephony/webhookInterestRegistrations' \
  -H 'Authorization: Bearer <TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{"interests": []}'
```

## Respuestas correctas
**204**: No Content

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