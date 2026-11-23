---
title: Shopper MCP Server Prerequisites
description: Review the Commerce services, catalog data, and access requirements for connecting your [!DNL Adobe Commerce] deployment to Shopper MCP Server.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
---

# Prerequisites

Shopper MCP Server uses Commerce services to answer requests: [!DNL Catalog Service] for catalog data, [!DNL Live Search] for search, and [!DNL Product Recommendations] for recommendations. For every deployment, the services that your use cases need must be configured and in use. Installing or including a service is not enough.

## Configure services for your use cases {#services}

| Service | What it enables | Required for |
| --- | --- | --- |
| [[!DNL Catalog Service]](/help/catalog-service/overview.md) | Product, category, and variant data | All product discovery tools |
| [[!DNL Live Search]](/help/live-search/overview.md) | Product search, search facets, and category search | `product_search`, `searchable_attributes`, `product_facets`, `search_categories` |
| [[!DNL Product Recommendations]](/help/product-recommendations/overview.md) | Product recommendations | `product_recommendations` |

Ask your Commerce administrator to configure any services that your use cases need.

### Configure [!DNL Live Search] for consistent results {#live-search}

Shopper MCP Server calls the [!DNL Live Search] API, which uses the search configuration that you set up in the Commerce Admin. Configure [!DNL Live Search] even if your storefront does not use it. With the same configuration, including facets, ranking, and merchandising rules, an AI agent returns the same results that shoppers see on your storefront.

Without that configuration, Shopper MCP Server falls back to a basic search, and results might differ from your storefront.

### Use a different search provider {#other-search-providers}

If your storefront uses another search provider, such as [!DNL Algolia], you do not need to set up [!DNL Live Search] for Shopper MCP Server. Instead, bring your provider's APIs into Shopper MCP Server with [custom tools](custom-tools/create-server.md). Custom tools are in [early access](early-access.md).

## [!DNL Adobe Commerce as a Cloud Service] and [!DNL Adobe Commerce Optimizer] {#cloud-service}

These products include the Commerce services that Shopper MCP Server uses, so you do not need to install them or the Shopper MCP enablement module. You still need to [configure the services](#services) that your use cases need.

<!-- TBD (SME): Confirm where Adobe Commerce Optimizer customers configure search behavior that Shopper MCP Server uses (for example, the Adobe Commerce Optimizer merchandising UI), and link to it. -->

## [!DNL Adobe Commerce] on cloud infrastructure or on-premises {#cloud-on-prem}

### Set up [!DNL Catalog Service] {#catalog-data}

Shopper MCP Server reads product, category, and variant data from [!DNL Catalog Service]. Install and configure [[!DNL Catalog Service]](/help/catalog-service/overview.md), then [configure the other services](#services) that your use cases need.

You do not need the Shopper MCP enablement module for catalog data. Install it only if agents need to act for signed-in shoppers. See [When you need this module](install-enablement-module.md#when-needed).

<!-- TBD (SME, dilie or Codrina): Until November 20, this guide documented a different module, magento/module-storefront-mcp-enablement, as an optional alternative to Catalog Service for catalog data. help/data-export/custom-product-types.md still documents that module for custom product types. Confirm whether it is still supported and, if so, whether it is only for custom product types or also an alternative to Catalog Service. -->

## Get access {#request-access}

Product discovery and cart management are generally available and do not require enrollment. Checkout and custom tools are in early access. See [Early access](early-access.md).

Adobe assigns an endpoint and connection details for your tenant and environment. To get them, contact your [!DNL Adobe Commerce] representative. Test in a non-production environment before you use production.

## Next step {#next-step}

- If agents need the shopper's cart, orders, or account, go to [Install the Shopper MCP enablement module](install-enablement-module.md) ([!DNL Adobe Commerce] on cloud infrastructure or on-premises) or [Set up shopper authentication](authentication.md) ([!DNL Adobe Commerce as a Cloud Service]).
- Otherwise, go to [Connect to Shopper MCP Server](connect.md).
