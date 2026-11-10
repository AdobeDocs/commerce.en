---
title: Connect to Adobe Commerce Storefront MCP
description: Learn how to connect an AI assistant to [!DNL Adobe Commerce] Storefront MCP for product discovery and cart management, and request early access to checkout tools and custom tools.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
product_v2:
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1e9-fca32f83a87c
    internal-label: Implementation
---

# Connect to Adobe Commerce Storefront MCP

[!DNL Adobe Commerce] Storefront MCP lets compatible AI assistants use tools for Commerce catalog discovery and, where supported, cart and checkout workflows. This guide describes the onboarding path for Adobe Commerce on cloud infrastructure or on-premises (PaaS), [!DNL Adobe Commerce as a Cloud Service], and [!DNL Adobe Commerce Optimizer].

Storefront MCP exposes existing Commerce capabilities through MCP tools for any compatible agent or client, including [!DNL Brand Concierge]. The client does not need to call the underlying REST or GraphQL APIs directly.

Watch the following video for a high-level overview of the Storefront MCP:

>[!VIDEO](https://video.tv.adobe.com/v/3492285)

## Prerequisites

If you use [!DNL Adobe Commerce Optimizer], the services used by Storefront MCP are already installed and configured for you. For [!DNL Adobe Commerce] on cloud infrastructure or on-premises (PaaS) and [!DNL Adobe Commerce as a Cloud Service], choose an onboarding path based on your existing services and data-sharing requirements.

### Use existing Commerce services

For this path, [!DNL Catalog Service] provides catalog data. If your use case needs search, add [!DNL Live Search]. If it needs recommendations, add [!DNL Product Recommendations].

| Service or setting | What it enables |
|---|---|
| [[!DNL Catalog Service]](../../catalog-service/overview.md) | Provides catalog data for Storefront MCP. |
| [[!DNL Live Search]](../../live-search/overview.md) | Enables search capabilities, including product search, search facets, and category search. Enable it if your use case needs search. |
| [[!DNL Product Recommendations]](../../product-recommendations/overview.md) | Enables product recommendations. Enable it only if your use case needs recommendations. |
| [!DNL Adobe Commerce] Catalog subscription | An active subscription is needed for this onboarding path. |

If you use existing Commerce services, confirm that the required services for your use cases are enabled. Ask your Commerce administrator to enable any services that are not configured.

### Use the MCP enablement module

As an alternative, install the MCP enablement module to export catalog data from your Commerce instance to [!DNL Adobe Commerce] SaaS services. These services process your catalog information, such as products, attributes, prices, and categories, to provide Storefront MCP functionality. Before you install the module, confirm that your organization approves sharing this catalog data with Adobe. For installation steps, see [Install the MCP enablement module](#optional-install-the-mcp-enablement-module).

## Get access

Product discovery and cart management do not require early-access enrollment. To request early access to checkout tools or custom tool support, contact your [!DNL Adobe Commerce] representative and provide your deployment type, target environment, intended use case, and whether the environment is production or non-production.

Use the endpoint and connection details assigned to your tenant and environment. Confirm the prerequisites and feature set for your use case, then test in a non-production environment before using production.

## Identify your deployment and environment

Use the identifier for the Commerce instance and environment you intend to connect. Data spaces and tenants are isolated; do not reuse an identifier across environments.

| Deployment | Identifier | Where to find it |
|---|---|---|
| PaaS | Environment ID or SaaS Data Space ID (a UUID) | In Commerce Admin, go to **System** > **Services** > **Commerce Services Connector** and select the production or non-production data space. |
| [!DNL Adobe Commerce as a Cloud Service] | Tenant ID or Instance ID (a short, non-UUID value) | In Commerce Cloud Manager, or in the tenant segment of the storefront GraphQL endpoint or `config.json`. |
| [!DNL Adobe Commerce Optimizer] | Assigned tenant or instance identifier and [!DNL Adobe Commerce Optimizer] view identifier | Confirm the assigned tenant identifier and `X-View-Id` with your Adobe Commerce representative. |

## Connect to Storefront MCP

Use the endpoint assigned to your environment, provide the required deployment-specific headers, and initialize your MCP client before testing the available tools.

### Get the endpoint

Use the endpoint assigned to your tenant and environment. The following public endpoint patterns are provided for reference; your assigned endpoint is authoritative.

| Deployment | Endpoint pattern |
|---|---|
| PaaS production | `https://commerce-storefront.adobe.io/mcp` |
| PaaS sandbox | `https://commerce-storefront-sandbox.adobe.io/mcp` |
| Cell deployment | `https://<cell-id>[-sandbox].api.commerce.adobe.com/<tenant-id>/storefront/mcp` |

Do not infer or substitute a production or sandbox endpoint.

### Gather the configuration values

Find website, store, and store-view codes in Commerce Admin under **Stores** > **All Stores**. Copy each value exactly as configured.

| Header or value | Description | Applicability |
|---|---|---|
| `X-Catalog-Endpoint` | Adobe Catalog Service GraphQL endpoint, for example `https://catalog-service.adobe.io/graphql`. | Optional |
| `X-Environment-Id` | PaaS data space ID or assigned [!DNL Adobe Commerce as a Cloud Service]/[!DNL Adobe Commerce Optimizer] tenant or instance identifier. | Required |
| `X-Website-Code` | Website to target. A common default is `base`; confirm the value in Commerce Admin. | Required |
| `X-Store-Code` | Store group to target. Confirm the value in Commerce Admin. | Required |
| `X-Store-View-Code` | Store view that determines the returned locale and related store-view data. | Required |
| `X-View-Id` | [!DNL Adobe Commerce Optimizer] view identifier used for [!DNL Adobe Commerce Optimizer] tenant routing. | [!DNL Adobe Commerce Optimizer] only |
| `X-Customer-Group` | Customer group ID. Defaults to `0` if omitted. | Optional |
| `X-Api-Key` | Public Commerce Services Connector API key. Use the key that matches the production or sandbox environment. | PaaS only |
| `X-Magento-Admin-Endpoint` | Commerce GraphQL URL, typically the store base URL plus `/graphql`. Routes supported cart and checkout mutations to the Commerce backend. | PaaS only |

The public API key is not the private half of the Commerce Services Connector key pair. Do not put private keys or other secrets in MCP request headers.

### Initialize and test the connection

Use an MCP client that supports HTTP POST and JSON-RPC 2.0. Include the required headers with requests. This example initializes the connection; replace the placeholders with the values for your environment.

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

If required for your deployment, also include `X-Api-Key`, `X-Magento-Admin-Endpoint`, or `X-View-Id`.

After initialization:

1. Store the returned `Mcp-Session-Id` and include it on subsequent requests as required by your MCP client.
1. Call `tools/list` to discover the tools enabled for your tenant.
1. Test a basic `product_search` request.
1. Confirm that the response contains products from the expected catalog and store view.

The available tool set varies by feature enablement and deployment. Treat the live `tools/list` response as authoritative for your connection.

## Available tools

Storefront MCP is generally available for PaaS, [!DNL Adobe Commerce as a Cloud Service], and [!DNL Adobe Commerce Optimizer]. General availability includes product discovery and cart management. Checkout tools and custom tool support remain in early access. Tool availability also depends on feature enablement and tenant configuration. Use `tools/list` to confirm which tools are available to your environment.

### Product discovery

| Tool | Purpose | Dependency or note |
|---|---|---|
| `product_search` | Search products using a phrase, filters, sorting, and pagination. | [!DNL Live Search] is required. |
| `searchable_attributes` | List attribute codes available for filtering and sorting. | [!DNL Live Search] is required. Use supported attribute codes in search filters. |
| `product_facets` | Return available filter values and counts for a search context. | [!DNL Live Search] is required. |
| `search_categories` | Find candidate categories for a phrase. | [!DNL Live Search] is required. |
| `product_data` | Retrieve product details by exact SKU. | Catalog data must be available. Search first if you need to find the SKU. |
| `product_variants` | Retrieve variants and option combinations for a configurable product. | Catalog data must be available. |
| `categories_data` | Retrieve a category and up to three levels of descendants by category ID. | Uses Commerce category data. |
| `product_recommendations` | Retrieve recommendation units for a product and page context. | [!DNL Product Recommendations] is required. This feature-gated tool might be absent from `tools/list`. |

### Cart management

| Tool | Purpose | Dependency or note |
|---|---|---|
| `add_to_cart` | Create a guest cart when needed and add products. | Save the returned cart ID for later operations. |
| `get_cart` | Retrieve cart contents, item details, and totals. | Requires the cart ID. |
| `remove_from_cart` | Remove a cart item by its item UID. | Requires the cart ID and item UID. |
| `update_cart_items` | Change quantities of existing cart items; a quantity of `0` removes an item. | Documented for PaaS only. |

### Checkout

Checkout tools remain in early access. They are documented for PaaS and [!DNL Adobe Commerce as a Cloud Service], not [!DNL Adobe Commerce Optimizer].

| Tool | Purpose | Dependency or note |
|---|---|---|
| `set_guest_email` | Set the email address on a guest cart. | Used in the guest checkout workflow. |
| `set_shipping_address` | Set the cart's shipping address. | Required before retrieving shipping methods. |
| `get_available_shipping_methods` | Retrieve shipping methods for the cart. | Set the shipping address first. |
| `set_shipping_method` | Select a shipping method. | Use a method returned by `get_available_shipping_methods`. |
| `set_billing_address` | Set the billing address or indicate that it matches shipping. | Required before retrieving payment methods and placing an order. |
| `get_available_payment_methods` | Retrieve payment methods available for the cart. | Set the billing address first. |
| `set_payment_method` | Set the selected payment method. | Use a method supported by the Commerce store. |
| `place_order` | Submit the cart as an order. | Irreversible. Requires cart items, a billing address, a payment method, and—unless the cart is virtual—a shipping address and shipping method. |
| `guest_order` | Retrieve guest order details using the order number, email, and billing last name. | Documented for PaaS and [!DNL Adobe Commerce as a Cloud Service]; supplied details must match the order. |

## Use cases

Compatible agents can use the available tools to support these storefront scenarios. The tools available to your agent depend on deployment, feature enablement, and tenant configuration.

### Help shoppers find products

An agent can interpret a shopper's request, search the catalog, and refine results with filters or category context. This use case requires [!DNL Live Search].

### Help shoppers evaluate products

An agent can retrieve product details by SKU, inspect configurable variants, and use category data to answer questions about products. If [!DNL Product Recommendations] is enabled, the agent can also retrieve recommendations for a product and page context. Agents can use retrieved details to summarize differences between products.

### Help shoppers manage a cart

An agent can add products to a guest cart, show cart contents and totals, or remove items. Where `update_cart_items` is available, the agent can also change quantities. The agent must retain the cart ID for later operations.

### Help shoppers check out

In PaaS and [!DNL Adobe Commerce as a Cloud Service] deployments with checkout tools enabled, an agent can collect guest checkout details, retrieve shipping and payment options, and submit an order. Checkout tools remain in early access and are not documented for [!DNL Adobe Commerce Optimizer]. The agent must review the cart with the shopper before calling `place_order`, which is irreversible.

### Guest checkout workflow

For deployments with checkout tools enabled:

1. Set the guest email, if applicable.
1. Set the shipping address.
1. Retrieve and select a shipping method.
1. Set the billing address.
1. Retrieve and select a payment method.
1. Review the cart and obtain shopper confirmation before calling `place_order`.

`place_order` submits the order and is irreversible. Checkout tools are not documented for [!DNL Adobe Commerce Optimizer].

The payment tools select a payment method configured for the Commerce store. The onboarding material does not specify separate payment-processor integrations or broader payment handling; confirm those requirements with your Adobe Commerce representative.

## Add custom tools

Custom tools extend an existing Storefront MCP deployment. They do not provide Storefront MCP access by themselves. Build a separate MCP server with the [!DNL Adobe App Builder] template, deploy it to [!DNL Adobe I/O Runtime], and register its endpoint so Storefront MCP can list and invoke your tools.

Custom tool support is available only through early access. Contact your [!DNL Adobe Commerce] representative to confirm availability for your deployment.

### Prerequisites

- Your organization is allowlisted for Storefront MCP and actively uses it.
- Your deployment uses [!DNL Adobe Commerce] on cloud infrastructure or on-premises (PaaS), or [!DNL Adobe Commerce as a Cloud Service].
- Node.js 22 or later is installed.
- You have the [!DNL Adobe I/O CLI], an [!DNL Adobe Developer Console] project with [!DNL Adobe App Builder] access, and a Runtime workspace.
- [!DNL Catalog Service] or the MCP enablement module is configured.
- An MCP client or tool for testing, such as MCP Inspector. This prerequisite is optional.

### Build and deploy the server

1. Sign in to the [!DNL Adobe I/O CLI], create a project directory, and initialize it with the custom tools template.

   ```bash
   aio login
   mkdir my-commerce-tools
   cd my-commerce-tools
   aio app init --template @adobe/generator-app-commerce-merchandising-mcp-custom-tools
   ```

1. Install dependencies, create the local environment file, and link the project to your Runtime workspace.

   ```bash
   npm install
   cp .env.example .env
   aio app use
   ```

   Set `IMS_ENV=prod` in `.env`.

1. In `actions/mcp-tool/tools.js`, define each tool with `defineTool()`. Specify its name, description, input schema, and handler, then add it to the `TOOLS` array.

1. Set `authenticated: true` only when a tool needs the caller's identity. The handler then receives the caller's token, client ID, and scopes. All MCP POST requests require an [!DNL Adobe Identity Management Services] (IMS) access token. Never log or return the token. Configure backend secrets as action inputs in `app.config.yaml`.

1. Run the tests and lint checks, then build and deploy the app.

   ```bash
   npm test
   npm run lint
   aio app build
   aio app deploy
   ```

   The deploy output includes an HTTPS endpoint in this format: `https://<namespace>.adobeioruntime.net/api/v1/web/<runtime-package>/mcp-tool`.

### Register the server

Register the deployed endpoint from the [!DNL Adobe Commerce] application root with the Adobe-provided `bin/onboard-custom-tools` script. Registration requests use [!DNL Adobe Commerce] JWT authentication. IMS technical-account credentials might not be accepted.

1. Preview the registration request without sending it.

   ```bash
   php bin/onboard-custom-tools onboard --dry-run \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<runtime-package>/mcp-tool
   ```

1. Register the endpoint using the URL from your deployment.

   ```bash
   php bin/onboard-custom-tools onboard \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<runtime-package>/mcp-tool
   ```

   Register the exact endpoint URL. The script does not append `/mcp`.

1. Confirm the registration and discovered tools.

   ```bash
   php bin/onboard-custom-tools get
   ```

After you deploy tool changes, run `php bin/onboard-custom-tools refresh` to update the registered tool definitions. To remove the registration, run `php bin/onboard-custom-tools delete`.

## Optional: install the MCP enablement module

An alternative onboarding path uses the MCP enablement module to make catalog data available to Adobe Commerce SaaS services. Confirm that this data-sharing option is approved for your organization and that it is appropriate for your environment before proceeding.

Before starting, confirm that cron jobs and indexers are running. Add and install the module:

```bash
composer require magento/module-storefront-mcp-enablement --no-update
composer update magento/module-storefront-mcp-enablement --with-dependencies
bin/magento setup:upgrade
```

Configure the Commerce Services Connector API keys, then start the initial catalog sync:

```bash
bin/magento saas:resync --feed productattributes
bin/magento saas:resync --feed products
bin/magento saas:resync --feed scopesCustomerGroup
bin/magento saas:resync --feed scopesWebsite
bin/magento saas:resync --feed prices
bin/magento saas:resync --feed productoverrides
bin/magento saas:resync --feed variants
bin/magento saas:resync --feed categories
bin/magento saas:resync --feed categoryPermissions
```

Initial synchronization can take from approximately 30 minutes to several hours, depending on catalog size and complexity. For details about how the module handles custom product types, see [Support for custom product types in SaaS catalog data export](../../data-export/custom-product-types.md).

## Optional: route through a custom domain

A CDN reverse proxy can expose the MCP endpoint on a merchant-controlled domain, such as `https://yourdomain.com/mcp`. Configure the proxy to route the `/mcp` path to the endpoint assigned by Adobe and pass through or set the required headers.

CDN routing is optional. Coordinate the implementation with your CDN provider and Adobe Commerce representative, and verify the endpoint, headers, and TLS configuration.

## Validate the setup

- Confirm that you are using the endpoint assigned to your environment.
- Check that the environment or tenant ID, website code, store code, and store-view code match the intended store.
- Verify that the required features are enabled and catalog synchronization is complete.
- Call `tools/list` and confirm that the expected tools appear.
- Test a basic product search and check that product data matches the selected store view.
- Test recommendations only if [!DNL Product Recommendations] is enabled.
- Test cart and checkout operations only in an appropriate test environment.

## Troubleshooting

| Symptom | Checks |
|---|---|
| Authentication or tenant-validation error | Verify the endpoint, environment or tenant ID, and deployment-specific headers. For PaaS, confirm that the API key matches the selected environment. |
| Search tools missing or failing | Confirm that [!DNL Live Search] is enabled and catalog data is available. |
| Recommendations tool missing | Confirm that [!DNL Product Recommendations] is enabled for the tenant. |
| Wrong products or store data | Check the environment, website, store, and store-view values. |
| Cart or checkout call fails | Confirm that the deployment supports the tool, required cart or address values are present, and the PaaS Commerce endpoint is configured where applicable. |
| Connection test fails | Check network access, firewall rules, TLS support, endpoint path, request format, and required headers. |

If the issue persists, contact your Adobe Commerce representative with the environment identifier, endpoint, error response, and a sanitized request example. Redact secrets and customer data.

## Related documentation

- [Set up Commerce services](set-up-commerce-services.md)
- [Storefronts](../storefronts/overview.md)
- [Support for custom product types in SaaS catalog data export](../../data-export/custom-product-types.md)
