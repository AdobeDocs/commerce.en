---
title: Troubleshoot Shopper MCP Server
description: Resolve common Shopper MCP Server connection, tool, and custom tools server issues, and learn what to send Adobe when you need help.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
---

# Troubleshooting

Use these checks to resolve common issues with Shopper MCP Server connections and custom tools servers.

## Connection and tools {#connection}

| Symptom | Checks |
| --- | --- |
| Authentication or tenant-validation error | Verify the endpoint, the environment or tenant ID, and the deployment-specific headers. For [!DNL Adobe Commerce] on cloud infrastructure or on-premises, confirm that the API key matches the selected environment. |
| Connection test fails | Check network access, firewall rules, TLS support, the endpoint path, the request format, and the required headers. |
| Search tools missing or failing | Confirm that [!DNL Live Search] is enabled and catalog data is available. |
| Recommendations tool missing | Confirm that [!DNL Product Recommendations] is enabled for the tenant. |
| Wrong products or store data | Check the environment ID and the website, store, and store view codes. |
| Cart or checkout call fails | Confirm that your deployment supports the tool, that required cart or address values are present, and, where applicable, that `X-Magento-Admin-Endpoint` is set. |
| **[!UICONTROL OAuth 2.0 Clients]** or **[!UICONTROL Shopper MCP]** missing from the Admin menu | Grant the **[!UICONTROL Agentic Commerce]** resources to the user's role. Custom roles do not receive them automatically. See [Admin permissions](authentication.md#admin-permissions). |
| Custom tools missing from `tools/list` | Run `php bin/onboard-custom-tools get` to confirm the registration, and `refresh` after you deploy tool changes. See [Register custom tools](custom-tools/register.md). |

For the full list of headers, see [Connect to Shopper MCP Server](connect.md#headers).

## Custom tools server {#custom-tools}

| Status | Meaning | What to check |
| --- | --- | --- |
| `401` | Missing or malformed bearer token, or an invalid or expired token | Token freshness |
| `503` | IMS could not be reached | Retry, and check network or IMS status. |
| `500` | Unexpected server error | The action logs |

To view action logs, list recent activations and open the one you want. The server logs the IMS rejection reason at the `info` level.

```bash
aio rt activation list
aio rt activation logs <activation-id>
```

If you change `.env` or tool code, run `aio app deploy` again.

## Contact Adobe {#contact}

If an issue persists, contact your [!DNL Adobe Commerce] representative with:

- The environment identifier
- The endpoint
- The error response
- A sanitized request example

Redact secrets and customer data before you send them.
