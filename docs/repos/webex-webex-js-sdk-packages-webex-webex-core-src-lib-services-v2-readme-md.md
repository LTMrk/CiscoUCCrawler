---
doc_id: webex-webex-js-sdk-packages-webex-webex-core-src-lib-services-v2-readme-md
source_url: https://github.com/webex/webex-js-sdk/blob/next/packages/%40webex/webex-core/src/lib/services-v2/README.md
repo: webex/webex-js-sdk
ruta: packages/@webex/webex-core/src/lib/services-v2/README.md
licencia: NOASSERTION
retrieved_at: 2026-12-07T15:00:14.840965+00:00
---

# webex-js-sdk — packages/@webex/webex-core/src/lib/services-v2/README.md

Repositorio: webex/webex-js-sdk
Descripcion del repositorio: JavaScript SDK for Webex

[![standard-readme compliant](https://img.shields.io/badge/readme%20style-standard-brightgreen.svg?style=flat-square)](https://github.com/RichardLitt/standard-readme)

> Services plugin for the U2CV2 catalog format. This is the default `services` plugin; the v1 plugin in `/services` is still exported for apps that register it themselves.

Accepted cached hostmaps restore active service mappings and the service list before catalog readiness, so service-name resolution and host helpers work after a reload with `calling.cacheU2C` enabled. Both bare and wrapped cache entries remain supported.

Configured `services.override` URLs take precedence over discovered active-cluster URLs for unscoped lookups. A lookup with an explicit service group continues to search only that group.

To keep using V1, follow the [Services V1 registration guide](../../../README.md#continue-using-services-v1) in the public core README.

---
> Fuente: https://github.com/webex/webex-js-sdk/blob/next/packages/%40webex/webex-core/src/lib/services-v2/README.md (licencia NOASSERTION)
