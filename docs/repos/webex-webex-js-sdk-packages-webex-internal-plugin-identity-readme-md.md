---
doc_id: webex-webex-js-sdk-packages-webex-internal-plugin-identity-readme-md
source_url: https://github.com/webex/webex-js-sdk/blob/next/packages/%40webex/internal-plugin-identity/README.md
repo: webex/webex-js-sdk
ruta: packages/@webex/internal-plugin-identity/README.md
licencia: NOASSERTION
retrieved_at: 2026-12-14T20:41:03.747148+00:00
---

# webex-js-sdk — packages/@webex/internal-plugin-identity/README.md

Repositorio: webex/webex-js-sdk
Descripcion del repositorio: JavaScript SDK for Webex

# @webex/internal-plugin-identity

Internal Webex SDK plugin for generating client identity credentials and obtaining signed
certificates from the Webex Certificate Authority. Credentials are cached per contact for the
lifetime of the Webex client instance.

The plugin self-registers when imported and is available as `webex.internal.identity`. Meetings
uses `getCredentials(contactId)` and `getTrustAnchors()` when joining E2EE meetings.

Set customer CA roots with `setUserIdentityRoots({userIdentityRootsPem})`. Pass one or more
concatenated PEM root certificates. Pass an empty string to clear them.

Register a customer certificate provider to issue certificates for SDK-generated identity keys:

```js
webex.internal.identity.setUserIdentityCertificateProvider({
  async issueCertificate({contactId, identity, csrPem}) {
    // Send the contact ID, email identity, and CSR to the customer CA service.
    return {certificateChainPem};
  },
});
```

The SDK keeps the generated private key and combines customer-issued credentials with Webex-issued
credentials when available. `contactId` is the SDK lookup ID; the certificate identity is provided
separately as `identity.email`.

---
> Fuente: https://github.com/webex/webex-js-sdk/blob/next/packages/%40webex/internal-plugin-identity/README.md (licencia NOASSERTION)
