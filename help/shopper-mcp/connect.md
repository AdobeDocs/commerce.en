---
title: Connect to Shopper MCP Server
description: Connect an MCP client to Shopper MCP Server by identifying your environment, setting the required headers, initializing a session, and verifying the tools.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
---

# Connect to Shopper MCP Server

Connect your MCP client to the Shopper MCP Server endpoint assigned to your environment, send the required headers, and verify that the expected tools and catalog data are returned.

## Before you begin {#before-you-begin}

- Verify that your deployment meets the [prerequisites](prerequisites.md).
- For cart, order, and account tools, [set up shopper authentication](authentication.md). On [!DNL Adobe Commerce Optimizer], [set up shopper authentication for custom tools](authentication/aco-merchant.md).
- Use an MCP client that supports HTTP POST and JSON-RPC 2.0.
- Start in a non-production environment.

## Step 1: Identify your environment {#identify-environment}

Find the identifier for the Commerce instance and environment that you want to connect. Data spaces and tenants are isolated, so do not reuse an identifier across environments.

| Deployment | Identifier | Where to find it |
| --- | --- | --- |
| [!DNL Adobe Commerce] on cloud infrastructure or on-premises | Environment ID or SaaS Data Space ID (a UUID) | In the Commerce Admin, go to **[!UICONTROL System]** > **[!UICONTROL Services]** > **[!UICONTROL Commerce Services Connector]**, then select the production or non-production data space. |
| [!DNL Adobe Commerce as a Cloud Service] | Tenant ID or instance ID (a short, non-UUID value) and cell ID | In [!DNL Commerce Cloud Manager], or in the tenant segment of the storefront GraphQL endpoint or `config.json`. Cell ID is your region. For example, in North America it is `na1` and Europe is `eu1`. |
| [!DNL Adobe Commerce Optimizer] | Assigned tenant or instance identifier, and the view identifier (`X-View-Id`) | Confirm both values with your [!DNL Adobe Commerce] representative. |

## Step 2: Get the endpoint {#get-endpoint}

Use the endpoint assigned to your tenant and environment. The following patterns are for reference only. Your assigned endpoint is authoritative.

| Deployment | Endpoint pattern |
| --- | --- |
| [!DNL Adobe Commerce] on cloud infrastructure or on-premises (production) | `https://commerce-storefront.adobe.io/mcp` |
| [!DNL Adobe Commerce] on cloud infrastructure or on-premises (sandbox) | `https://commerce-storefront-sandbox.adobe.io/mcp` |
| [!DNL Adobe Commerce as a Cloud Service] (`<cell-id>` is your region, such as `na1`) | `https://<cell-id>[-sandbox].api.commerce.adobe.com/<tenant-id>/storefront/mcp` |
| [!DNL Adobe Commerce Optimizer] (production) | `https://commerce-storefront.adobe.io/mcp` |
| [!DNL Adobe Commerce Optimizer] (sandbox) | `https://commerce-storefront-sandbox.adobe.io/mcp` |

### Endpoints by region and environment {#endpoints}

[!DNL Adobe Commerce as a Cloud Service] and [!DNL Adobe Commerce Optimizer] use the following MCP Registry and MCP Auth Server endpoints for shopper authentication. For the Shopper MCP Server endpoint, see the table in this step.

| Service | Production | Sandbox |
| --- | --- | --- |
| MCP Registry GraphQL API | `https://<region>1.api.commerce.adobe.com/mcp-registry/api/graphql`, where `<region>` is the two-letter code of your region. See [MCP Registry endpoints by region](#registry-endpoints). | `https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql` |
| MCP Auth Server callback | `https://commerce-merchandising-mcp-auth-server.adobe.io/oauth2/callback` | `https://commerce-merchandising-mcp-auth-server-sandbox.adobe.io/oauth2/callback` |

Sandbox environments are available only in North America (NA), so every region uses the North America sandbox endpoints.

#### MCP Registry endpoints by region {#registry-endpoints}

Use the production endpoint for the region of your tenant:

| Region | Production MCP Registry GraphQL API |
| --- | --- |
| North America (NA) | `https://na1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| European Union (EU) | `https://eu1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| United Kingdom (UK) | `https://uk1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Singapore (SG) | `https://sg1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Australia (AU) | `https://au1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| India (IN) | `https://in1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Japan (JP) | `https://jp1.api.commerce.adobe.com/mcp-registry/api/graphql` |

## Step 3: Gather the header values {#headers}

Find website, store, and store view codes in the Commerce Admin under **[!UICONTROL Stores]** > **[!UICONTROL All Stores]**. Copy each value exactly as configured.

If you use Shopper MCP Server with [!DNL Adobe Brand Concierge], website, store, and store view codes are retrieved automatically.

| Header | Description | Applies to |
| --- | --- | --- |
| `X-Environment-Id` | The identifier from [Step 1](#identify-environment). | Required for all deployments |
| `X-Website-Code` | Website to target. A common default is `base`. | Required for all deployments |
| `X-Store-Code` | Store group to target. | Required for all deployments |
| `X-Store-View-Code` | Store view that determines the returned locale and related store view data. | Required for all deployments |
| `X-View-Id` | View identifier used for tenant routing. | [!DNL Adobe Commerce Optimizer] only |
| `X-Api-Key` | Public Commerce Services Connector API key for the production or sandbox environment. | [!DNL Adobe Commerce] on cloud infrastructure or on-premises only |
| `X-Magento-Admin-Endpoint` | Commerce GraphQL URL, typically the store base URL plus `/graphql`. Routes cart and checkout requests to the Commerce backend. | [!DNL Adobe Commerce] on cloud infrastructure or on-premises only |
| `X-Customer-Group` | Customer group ID. Defaults to `0` if omitted. | Optional |
| `X-Agent-ID`, `X-Agent-Key`, `X-Session-Id`, `X-Mcp-Registry` | Agent credentials, shopper session, and registry lookup. `X-Mcp-Registry: true` is required to load the merchant's custom tools. See [Set up an AI agent for shopper authentication](authentication/aco-agent.md#headers). | [!DNL Adobe Commerce Optimizer] shopper authentication only |

>[!WARNING]
>
>`X-Api-Key` is the public key, not the private half of the Commerce Services Connector key pair. Do not put private keys or other secrets in MCP request headers.

## Step 4: Initialize the connection {#initialize}

Send an `initialize` request with the required headers. Replace the placeholders with the values for your environment, and add `X-Api-Key`, `X-Magento-Admin-Endpoint`, or `X-View-Id` if your deployment requires them.

```http
POST /mcp HTTP/1.1
Content-Type: application/json
Accept: application/json, text/event-stream
X-Environment-Id: <environment-or-tenant-id>
X-Website-Code: <website-code>
X-Store-Code: <store-code>
X-Store-View-Code: <store-view-code>

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "capabilities": {},
    "clientInfo": {
      "name": "your-agent-name",
      "version": "1.0.0"
    }
  }
}
```

Store the returned `Mcp-Session-Id` and include it on later requests, as your MCP client requires.

## Step 5: Verify the connection {#verify}

1. Call `tools/list` and confirm that the expected tools appear.

   The tool set varies by deployment, feature enablement, and tenant configuration. See [Availability by deployment](overview.md#availability).

1. Send a basic `product_search` request.
1. Confirm that the response contains products from the expected store view, or catalog view for [!DNL Adobe Commerce Optimizer].

Also confirm the following:

- The environment or tenant ID and the website, store, and store view codes match the intended store.
- Catalog synchronization is complete.
- If [!DNL Product Recommendations] is enabled, `product_recommendations` returns results.
- Cart and checkout tools are tested only in a non-production environment.

If a check fails, see [Troubleshooting](troubleshooting.md).

## Optional: route through a custom domain {#custom-domain}

You can use a CDN reverse proxy to expose the MCP endpoint on a domain you control, such as `https://yourdomain.com/mcp`. Configure the proxy to route the `/mcp` path to the endpoint assigned by Adobe and to pass through or set the required headers.

Coordinate the setup with your CDN provider and [!DNL Adobe Commerce] representative, then verify the endpoint, headers, and TLS configuration.

## Next steps {#next-steps}

- Review the [Tools reference](tools-reference.md).
- [Create custom tools](custom-tools/create-server.md) for business-specific functionality.
