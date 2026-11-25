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
| [[!DNL Catalog Service]](/help/catalog-service/overview.md) | Product, category, and variant data | All product discovery tools. On cloud infrastructure or on-premises, you can use the [Shopper MCP Catalog enablement module](#catalog-data) instead. |
| [[!DNL Live Search]](/help/live-search/overview.md) or [Product discovery](../optimizer/merchandising/rules/overview.md) ([!DNL Adobe Commerce Optimizer]) | Product search, search facets, and category search | `product_search`, `searchable_attributes`, `product_facets`, `search_categories` |
| [[!DNL Product Recommendations]](/help/product-recommendations/overview.md) or [Recommendations](../optimizer/merchandising/recommendations/overview.md) ([!DNL Adobe Commerce Optimizer]) | Product recommendations | `product_recommendations` |

Ask your Commerce administrator to configure any services that your use cases need.

### Configure [!DNL Live Search] for consistent results {#live-search}

Shopper MCP Server calls the [!DNL Live Search] API, which uses the search configuration that you set up in the Commerce Admin. Configure [!DNL Live Search] even if your storefront does not use it. With the same configuration, including facets, ranking, and merchandising rules, an AI agent returns the same results that shoppers see on your storefront.

Without that configuration, Shopper MCP Server falls back to a basic search, and results might differ from your storefront.

### Use a different search provider {#other-search-providers}

If your storefront uses another search provider, such as [!DNL Algolia], you do not need to set up [!DNL Live Search] for Shopper MCP Server. Instead, bring your provider's APIs into Shopper MCP Server with [custom tools](custom-tools/create-server.md). Custom tools are in [early access](early-access.md).

## [!DNL Adobe Commerce as a Cloud Service] and [!DNL Adobe Commerce Optimizer] {#cloud-service}

These products include the Commerce services that Shopper MCP Server uses, so you do not need to install them, the Shopper MCP Catalog enablement module, or the Shopper MCP Authentication enablement module. You still need to [configure the services](#services) that your use cases need.

## [!DNL Adobe Commerce] on cloud infrastructure or on-premises {#cloud-on-prem}

### Make catalog data available {#catalog-data}

Choose one option:

| Option | When to use it |
| --- | --- |
| [[!DNL Catalog Service]](/help/catalog-service/overview.md) | You already use [!DNL Catalog Service], or plan to. |
| [Shopper MCP Catalog enablement module](install-enablement-module.md) | You want to export catalog data to [!DNL Adobe Commerce] SaaS services without setting up [!DNL Catalog Service]. |

>[!IMPORTANT]
>
>The Shopper MCP Catalog enablement module shares catalog information, including products, attributes, prices, and categories, with Adobe SaaS services. Before you install it, confirm that your organization approves this data sharing.

Then [configure the other services](#services) that your use cases need.

The Shopper MCP Authentication enablement module does not provide catalog data. Install it only if agents need to act for signed-in shoppers. See [When you need this module](authentication/install-module.md#when-needed).

## Get access {#request-access}

Product discovery and cart management are generally available and do not require enrollment. Checkout and custom tools are in early access. See [Early access](early-access.md).

Adobe assigns an endpoint and connection details for your tenant and environment. To get them, contact your [!DNL Adobe Commerce] representative. Test in a non-production environment before you use production.

## Next step {#next-step}

- If you are installing the Shopper MCP Catalog enablement module, go to [Install the Shopper MCP Catalog enablement module](install-enablement-module.md).
- If agents need the shopper's cart, orders, or account, go to [Install the Shopper MCP Authentication enablement module](authentication/install-module.md) ([!DNL Adobe Commerce] on cloud infrastructure or on-premises) or [Set up shopper authentication](authentication.md) ([!DNL Adobe Commerce as a Cloud Service]).
- Otherwise, go to [Connect to Shopper MCP Server](connect.md).
