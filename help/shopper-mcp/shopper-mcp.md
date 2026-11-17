---
title: "Connect to [!DNL Adobe Commerce] Shopper MCP Server"
description: "Learn how to connect your [!DNL Adobe Commerce] instance to the [!DNL Adobe Commerce] Shopper MCP Server for product discovery and cart management, and request early access to checkout tools and custom tools."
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

# Connect to Adobe Commerce Shopper MCP Server

[!DNL Adobe Commerce] Shopper MCP Server lets compatible AI assistants use tools for Commerce catalog discovery, cart management, and so on. This guide describes the onboarding path for [!DNL Adobe Commerce] on Cloud infrastructure or on-premises, [!DNL Adobe Commerce as a Cloud Service], and [!DNL Adobe Commerce Optimizer].

Shopper MCP Server exposes existing Commerce capabilities through MCP tools for any compatible agent or client, including [[!DNL Brand Concierge]](../comm-bc-integration/comm-bc-integration.md). The client does not need to call the underlying REST or GraphQL APIs directly.

## Prerequisites

Prerequisites depend on your deployment. [!DNL Adobe Commerce as a Cloud Service] and [!DNL Adobe Commerce Optimizer] include the Commerce services that Shopper MCP Server uses. For [!DNL Adobe Commerce] on Cloud infrastructure or on-premises deployments, choose how to make catalog data available and enable other services based on your use cases.

### For [!DNL Adobe Commerce] on Cloud infrastructure or on-premises deployments

You can use existing Commerce services or install the MCP enablement module to make catalog data available to Shopper MCP Server.

| Service or setting | What it enables |
| --- | --- |
| [[!DNL Catalog Service]](../catalog-service/overview.md) | Provides catalog data for Shopper MCP Server. |
| [[!DNL Live Search]](../live-search/overview.md) | Enables search capabilities, including product search, search facets, and category search. Enable it if your use case needs search. |
| [[!DNL Product Recommendations]](../product-recommendations/overview.md) | Enables product recommendations. Enable it if your use case needs recommendations. |
| [!DNL Adobe Commerce] Catalog subscription | Required when you use existing Commerce services for this path. |

Confirm that the services for your use cases are enabled. Ask your Commerce administrator to enable any services that are not configured.

Alternatively, install the MCP enablement module to export catalog data from your Commerce instance to [!DNL Adobe Commerce] SaaS services. The module provides catalog data. It does not enable [!DNL Live Search] or [!DNL Product Recommendations], which you must configure separately if your use cases need them.

Installing the module shares catalog information, including products, attributes, prices, and categories, with Adobe SaaS services. Before you install the module, confirm that your organization approves this data sharing. For installation steps, see [Install the MCP enablement module](#optional-install-the-mcp-enablement-module).

### For cloud services

[!DNL Adobe Commerce as a Cloud Service] and [!DNL Adobe Commerce Optimizer] include the Commerce services used by Shopper MCP Server. You do not need to install the MCP enablement module or separately configure these services.

## Get access

Product discovery and cart management do not require early-access enrollment. Checkout tools and custom tools remain in early access. To learn about building and registering custom tools, see [Add custom tools](customize-mcp.md). Contact your [!DNL Adobe Commerce] representative to confirm access and provide your deployment type, target environment, intended use case, and whether the environment is production or non-production.

Use the endpoint and connection details assigned to your tenant and environment. Confirm the prerequisites for your use case, then test in a non-production environment before using production.

## Identify your deployment and environment

Use the identifier for the Commerce instance and environment you intend to connect. Data spaces and tenants are isolated; do not reuse an identifier across environments.

| Deployment | Identifier | Where to find it |
| --- | --- | --- |
| [!DNL Adobe Commerce] on Cloud infrastructure or on-premises | Environment ID or SaaS Data Space ID (a UUID) | In Commerce Admin, go to **System** > **Services** > **Commerce Services Connector** and select the production or non-production data space. |
| [!DNL Adobe Commerce as a Cloud Service] | Tenant ID or Instance ID (a short, non-UUID value) | In Commerce Cloud Manager, or in the tenant segment of the storefront GraphQL endpoint or `config.json`. |
| [!DNL Adobe Commerce Optimizer] | Assigned tenant or instance identifier and [!DNL Adobe Commerce Optimizer] view identifier | Confirm the assigned tenant identifier and `X-View-Id` with your Adobe Commerce representative. |

## Connect to Shopper MCP Server

Use the endpoint assigned to your environment, provide the required deployment-specific headers, and initialize your MCP client before testing the available tools.

### Get the endpoint

Use the endpoint assigned to your tenant and environment. The following public endpoint patterns are provided for reference; your assigned endpoint is authoritative.

| Deployment | Endpoint pattern |
| --- | --- |
| [!DNL Adobe Commerce] on Cloud infrastructure or on-premises (production) | `https://commerce-storefront.adobe.io/mcp` |
| [!DNL Adobe Commerce] on Cloud infrastructure or on-premises (sandbox) | `https://commerce-storefront-sandbox.adobe.io/mcp` |
| [!DNL Adobe Commerce as a Cloud Service] and [!DNL Adobe Commerce Optimizer] | `https://<cell-id>[-sandbox].api.commerce.adobe.com/<tenant-id>/storefront/mcp` |

### Gather the configuration values

Find website, store, and store-view codes in the Commerce Admin under **Stores** > **All Stores**. Copy each value exactly as configured.

>[!NOTE]
>
>If you are using Shopper MCP Server with [!DNL Adobe Brand Concierge], website, store, and store-view codes are automatically retrieved for you.

| Header or value | Description | Applicability |
| --- | --- | --- |
| `X-Environment-Id` | Data space ID for [!DNL Adobe Commerce] on Cloud infrastructure or on-premises, or the assigned [!DNL Adobe Commerce as a Cloud Service] or [!DNL Adobe Commerce Optimizer] tenant or instance identifier. | Required |
| `X-Website-Code` | Website to target. A common default is `base`; confirm the value in Commerce Admin. | Required |
| `X-Store-Code` | Store group to target. Confirm the value in Commerce Admin. | Required |
| `X-Store-View-Code` | Store view that determines the returned locale and related store-view data. | Required |
| `X-View-Id` | [!DNL Adobe Commerce Optimizer] view identifier used for [!DNL Adobe Commerce Optimizer] tenant routing. | [!DNL Adobe Commerce Optimizer] only |
| `X-Customer-Group` | Customer group ID. Defaults to `0` if omitted. | Optional |
| `X-Api-Key` | Public Commerce Services Connector API key. Use the key that matches the production or sandbox environment. | [!DNL Adobe Commerce] on Cloud infrastructure or on-premises only |
| `X-Magento-Admin-Endpoint` | Commerce GraphQL URL, typically the store base URL plus `/graphql`. Routes supported cart and checkout mutations to the Commerce backend. | [!DNL Adobe Commerce] on Cloud infrastructure or on-premises only |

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
1. Confirm that the response contains products from the expected catalog of the store view ([!DNL Adobe Commerce] on Cloud infrastructure or on-premises, [!DNL Adobe Commerce as a Cloud Service]), or catalog view ([!DNL Adobe Commerce Optimizer]).

The available tool set varies by feature enablement and deployment. Treat the live `tools/list` response as authoritative for your connection.

## Available tools

Available functionality depends on your [!DNL Adobe Commerce] product and deployment.

| Product | Available functionality |
|---|---|
| [!DNL Adobe Commerce] on Cloud infrastructure or on-premises | Product discovery and cart management are generally available. Checkout tools and custom tools are in early access. |
| [!DNL Adobe Commerce as a Cloud Service] | Product discovery and cart management are generally available. Checkout tools and custom tools are in early access. |
| [!DNL Adobe Commerce Optimizer] | Product discovery is generally available. Use third-party services for cart management and checkout. Checkout tools and custom tools are not currently available for this product. |

Tool availability also depends on feature enablement and tenant configuration. Use `tools/list` to confirm which tools are available to your environment.

### Custom tools

Custom tools let you add business-specific functionality when your implementation needs differ from the available Shopper MCP Server tools. Support for [!DNL Adobe Commerce Optimizer] is planned for the first half of 2027. For requirements and setup, see [Add custom tools](customize-mcp.md).

### Product discovery

| Tool | Purpose | Dependency or note |
| --- | --- | --- |
| `product_search` | Search products using a phrase, filters, sorting, and pagination. | [!DNL Live Search] is required for [!DNL Adobe Commerce] on Cloud infrastructure or on-premises deployments. |
| `searchable_attributes` | List attribute codes available for filtering and sorting. | [!DNL Live Search] is required for [!DNL Adobe Commerce] on Cloud infrastructure or on-premises deployments. Use supported attribute codes in search filters. |
| `product_facets` | Return available filter values and counts for a search context. | [!DNL Live Search] is required for [!DNL Adobe Commerce] on Cloud infrastructure or on-premises deployments. |
| `search_categories` | Find candidate categories for a phrase. | [!DNL Live Search] is required for [!DNL Adobe Commerce] on Cloud infrastructure or on-premises deployments. |
| `product_data` | Retrieve product details by exact SKU. | Catalog data must be available. Search first if you need to find the SKU. |
| `product_variants` | Retrieve variants and option combinations for a configurable product. | Catalog data must be available. |
| `categories_data` | Retrieve a category and up to three levels of descendants by category ID. | Uses Commerce category data. |
| `product_recommendations` | Retrieve recommendation units for a product and page context. | [!DNL Product Recommendations] is required for [!DNL Adobe Commerce] on Cloud infrastructure or on-premises deployments. |

### Cart management

| Tool | Purpose | Dependency or note |
| --- | --- | --- |
| `add_to_cart` | Create a guest cart when needed and add products. | Save the returned cart ID for later operations. |
| `get_cart` | Retrieve cart contents, item details, and totals. | Requires the cart ID. |
| `remove_from_cart` | Remove a cart item by its item UID. | Requires the cart ID and item UID. |
| `update_cart_items` | Change quantities of existing cart items; a quantity of `0` removes an item. | Documented for [!DNL Adobe Commerce] on Cloud infrastructure or on-premises only. |

### Checkout

Checkout tools are in early access for [!DNL Adobe Commerce] on Cloud infrastructure or on-premises and [!DNL Adobe Commerce as a Cloud Service]. They are not available for [!DNL Adobe Commerce Optimizer], which uses third-party services for cart management and checkout.

| Tool | Purpose | Dependency or note |
| --- | --- | --- |
| `set_guest_email` | Set the email address on a guest cart. | Used in the guest checkout workflow. |
| `set_shipping_address` | Set the cart's shipping address. | Required before retrieving shipping methods. |
| `get_available_shipping_methods` | Retrieve shipping methods for the cart. | Set the shipping address first. |
| `set_shipping_method` | Select a shipping method. | Use a method returned by `get_available_shipping_methods`. |
| `set_billing_address` | Set the billing address or indicate that it matches shipping. | Required before retrieving payment methods and placing an order. |
| `get_available_payment_methods` | Retrieve payment methods available for the cart. | Set the billing address first. |
| `set_payment_method` | Set the selected payment method. | Use a method supported by the Commerce store. |
| `place_order` | Submit the cart as an order. | Irreversible. Requires cart items, a billing address, a payment method, and—unless the cart is virtual—a shipping address and shipping method. |
| `guest_order` | Retrieve guest order details using the order number, email, and billing last name. | Documented for [!DNL Adobe Commerce] on Cloud infrastructure or on-premises and [!DNL Adobe Commerce as a Cloud Service]; supplied details must match the order. |

## Use cases

Compatible agents can use the available tools to support these storefront scenarios. The tools available to your agent depend on deployment, feature enablement, and tenant configuration.

### Help shoppers find products

An agent can interpret a shopper's request, search the catalog, and refine results with filters or category context. This use case requires [!DNL Live Search] for [!DNL Adobe Commerce] on Cloud infrastructure or on-premises deployments.

### Help shoppers evaluate products

An agent can retrieve product details by SKU, inspect configurable variants, and use category data to answer questions about products. If [!DNL Product Recommendations] is enabled, the agent can also retrieve recommendations for a product and page context. Agents can use retrieved details to summarize differences between products.

### Help shoppers manage a cart

An agent can add products to a guest cart, show cart contents and totals, or remove items. Where `update_cart_items` is available, the agent can also change quantities. The agent must retain the cart ID for later operations.

### Help shoppers check out

In [!DNL Adobe Commerce] on Cloud infrastructure or on-premises and [!DNL Adobe Commerce as a Cloud Service] deployments with checkout tools enabled, an agent can collect guest checkout details, retrieve shipping and payment options, and submit an order. Checkout tools remain in early access and are not documented for [!DNL Adobe Commerce Optimizer]. The agent must review the cart with the shopper before calling `place_order`, which is irreversible.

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

## Optional: install the MCP enablement module

The MCP enablement module is an optional path for [!DNL Adobe Commerce] on Cloud infrastructure or on-premises deployments to make catalog data available to Adobe Commerce SaaS services. Installing the module shares catalog information, including products, attributes, prices, and categories, with Adobe SaaS services. Before you proceed, confirm that your organization approves this data sharing.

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

Initial synchronization can take from approximately 30 minutes to several hours, depending on catalog size and complexity. For details about how the module handles custom product types, see [Support for custom product types in SaaS catalog data export](../data-export/custom-product-types.md).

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
| --- | --- |
| Authentication or tenant-validation error | Verify the endpoint, environment or tenant ID, and deployment-specific headers. For [!DNL Adobe Commerce] on Cloud infrastructure or on-premises, confirm that the API key matches the selected environment. |
| Search tools missing or failing | Confirm that [!DNL Live Search] is enabled and catalog data is available. |
| Recommendations tool missing | Confirm that [!DNL Product Recommendations] is enabled for the tenant. |
| Wrong products or store data | Check the environment, website, store, and store-view values. |
| Cart or checkout call fails | Confirm that the deployment supports the tool, required cart or address values are present, and the [!DNL Adobe Commerce] endpoint is configured where applicable. |
| Connection test fails | Check network access, firewall rules, TLS support, endpoint path, request format, and required headers. |

If the issue persists, contact your Adobe Commerce representative with the environment identifier, endpoint, error response, and a sanitized request example. Redact secrets and customer data.

## Related documentation

- [Integrate Brand Concierge with Commerce](../comm-bc-integration/comm-bc-integration.md)
- [Set up Commerce services](/help/information-center/implementation-guides/set-up-commerce-services.md)
- [Storefronts](/help/information-center/storefronts/overview.md)
- [Support for custom product types in SaaS catalog data export](../data-export/custom-product-types.md)
