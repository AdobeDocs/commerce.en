---
title: Shopper MCP Server Prerequisites
description: Review the Commerce services, catalog data, and access requirements for connecting your [!DNL Adobe Commerce] deployment to Shopper MCP Server.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
---

# Prerequisites

Prerequisites depend on your deployment. [!DNL Adobe Commerce as a Cloud Service] and [!DNL Adobe Commerce Optimizer] include the Commerce services that Shopper MCP Server uses. For [!DNL Adobe Commerce] on cloud infrastructure or on-premises, you choose how to make catalog data available and enable other services based on your use cases.

## [!DNL Adobe Commerce as a Cloud Service] and [!DNL Adobe Commerce Optimizer] {#cloud-service}

These products include the Commerce services that Shopper MCP Server uses. You do not need to install the MCP enablement module or configure these services separately. Continue to [Request access](#request-access).

## [!DNL Adobe Commerce] on cloud infrastructure or on-premises {#cloud-on-prem}

### Make catalog data available {#catalog-data}

Choose one option:

| Option | When to use it |
| --- | --- |
| [[!DNL Catalog Service]](/help/catalog-service/overview.md) | You already use [!DNL Catalog Service], or plan to. |
| [MCP enablement module](install-enablement-module.md) | You want to export catalog data to [!DNL Adobe Commerce] SaaS services without setting up [!DNL Catalog Service]. |

>[!IMPORTANT]
>
>The MCP enablement module shares catalog information, including products, attributes, prices, and categories, with Adobe SaaS services. Before you install it, confirm that your organization approves this data sharing.

### Enable services for your use cases {#services}

Neither catalog data option enables search or recommendations. Enable these services separately if your use cases need them:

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

- If you are installing the MCP enablement module, go to [Install the MCP enablement module](install-enablement-module.md).
- Otherwise, go to [Connect to Shopper MCP Server](connect.md).
