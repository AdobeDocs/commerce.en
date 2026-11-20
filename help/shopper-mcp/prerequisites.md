---
title: Shopper MCP Server Prerequisites
description: Review the Commerce services, catalog data, and access requirements for connecting your [!DNL Adobe Commerce] deployment to Shopper MCP Server.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
---

# Prerequisites

Prerequisites depend on your deployment. [!DNL Adobe Commerce as a Cloud Service] and [!DNL Adobe Commerce Optimizer] include the Commerce services that Shopper MCP Server uses. For [!DNL Adobe Commerce] on cloud infrastructure or on-premises, you set up [!DNL Catalog Service] and enable other services based on your use cases.

## [!DNL Adobe Commerce as a Cloud Service] and [!DNL Adobe Commerce Optimizer] {#cloud-service}

These products include the Commerce services that Shopper MCP Server uses. You do not need to install a module or configure these services separately. Continue to [Request access](#request-access).

## [!DNL Adobe Commerce] on cloud infrastructure or on-premises {#cloud-on-prem}

### Set up [!DNL Catalog Service] {#catalog-data}

Shopper MCP Server reads product, category, and variant data from [!DNL Catalog Service]. Install and configure [[!DNL Catalog Service]](/help/catalog-service/overview.md).

### Enable services for your use cases {#services}

[!DNL Catalog Service] does not enable search or recommendations. Enable these services separately if your use cases need them:

| Service | What it enables | Required for |
| --- | --- | --- |
| [[!DNL Live Search]](/help/live-search/overview.md) | Product search, search facets, and category search | `product_search`, `searchable_attributes`, `product_facets`, `search_categories` |
| [[!DNL Product Recommendations]](/help/product-recommendations/overview.md) | Product recommendations | `product_recommendations` |

Ask your Commerce administrator to enable any services that are not configured.

## Request access {#request-access}

Product discovery and cart management do not require early-access enrollment. Checkout tools and custom tools are in early access.

To confirm access or enroll in early access, contact your [!DNL Adobe Commerce] representative and provide:

- Deployment type
- Target environment
- Intended use case
- Whether the environment is production or non-production

Adobe assigns an endpoint and connection details for your tenant and environment. Test in a non-production environment before you use production.

## Next step {#next-step}

- If agents need the shopper's cart, orders, or account, go to [Install the Shopper MCP enablement module](install-enablement-module.md) ([!DNL Adobe Commerce] on cloud infrastructure or on-premises) or [Set up shopper authentication](authentication.md) ([!DNL Adobe Commerce as a Cloud Service]).
- Otherwise, go to [Connect to Shopper MCP Server](connect.md).
