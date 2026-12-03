---
title: Shopper MCP Server Prerequisites
description: Review the Commerce services, catalog data, and access requirements for connecting your [!DNL Adobe Commerce] deployment to Shopper MCP Server.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
---

# Prerequisites

Shopper MCP Server answers requests with Commerce services, such as catalog, search, and recommendations services. Which services you set up, and how, depends on your deployment. For every deployment, the services that your use cases need must be configured and in use. Installing or including a service is not enough.

Complete the following steps in order.

## Step 1: Identify your deployment type {#deployment}

| Deployment | Commerce services | What you set up |
| --- | --- | --- |
| [!DNL Adobe Commerce as a Cloud Service] | Included | Skip [Step 2](#catalog-data). [Configure the services](#services) that your use cases need. |
| [!DNL Adobe Commerce Optimizer] | Included | Skip [Step 2](#catalog-data). [Configure the services](#services) that your use cases need. |
| [!DNL Adobe Commerce] on cloud infrastructure or on-premises | Installed separately | [Make catalog data available](#catalog-data), then [configure the services](#services) that your use cases need. |

## Step 2: Make catalog data available {#catalog-data}

This step applies only to [!DNL Adobe Commerce] on cloud infrastructure or on-premises. Choose one option:

| Option | When to use it |
| --- | --- |
| [[!DNL Catalog Service]](/help/catalog-service/overview.md) | You already use [!DNL Catalog Service], or plan to. |
| [Shopper MCP Catalog enablement module](install-enablement-module.md) | You want to export catalog data to [!DNL Adobe Commerce] SaaS services without setting up [!DNL Catalog Service]. |

>[!IMPORTANT]
>
>The Shopper MCP Catalog enablement module shares catalog information, including products, attributes, prices, and categories, with Adobe SaaS services. Before you install it, confirm that your organization approves this data sharing.

## Step 3: Configure the services that you need {#services}

Ask your Commerce administrator to configure each service that your use cases need:

| Service | What it enables | Used by |
| --- | --- | --- |
| Catalog data: [[!DNL Catalog Service]](/help/catalog-service/overview.md) or the [Shopper MCP Catalog enablement module](#catalog-data) ([!DNL Adobe Commerce] on cloud infrastructure or on-premises). Included in [!DNL Adobe Commerce as a Cloud Service] and [!DNL Adobe Commerce Optimizer]. | Product, category, and variant data | All product discovery tools |
| [[!DNL Live Search]](/help/live-search/overview.md) ([!DNL Adobe Commerce]) or [Product discovery](/help/optimizer/merchandising/rules/overview.md) ([!DNL Adobe Commerce Optimizer]) | Product search, search facets, and category search | `product_search`, `searchable_attributes`, `product_facets`, `search_categories`. See [Step 4](#live-search). |
| [[!DNL Product Recommendations]](/help/product-recommendations/overview.md) ([!DNL Adobe Commerce]) or [Recommendations](/help/optimizer/merchandising/recommendations/overview.md) ([!DNL Adobe Commerce Optimizer]) | Product recommendations | `product_recommendations` |
| [[!DNL Payment Services]](/help/payment-services/guide-overview.md) ([!DNL Adobe Commerce] on cloud infrastructure or on-premises, [!DNL Adobe Commerce as a Cloud Service]) | Wallet payments, such as [!DNL Google Pay] | `get_payment_configuration`, `create_payment_order`, `get_payment_order`. See [Set up [!DNL Google Pay]](payments-integration.md). |

## Step 4: Set up search {#live-search}

How the search tools behave depends on your search setup:

| Your search setup | Result |
| --- | --- |
| [!DNL Live Search] or Product discovery is configured | Shopper MCP Server uses your search configuration, including facets, ranking, and merchandising rules. AI agents return the same results that shoppers see on your storefront. |
| No search service is configured | Shopper MCP Server falls back to a basic search. Results might differ from your storefront. |
| You use another search provider, such as [!DNL Algolia] | You do not need to set up [!DNL Live Search]. Bring your provider's APIs into Shopper MCP Server with [custom tools](custom-tools/create-server.md), which are in [early access](early-access.md). |

For consistent results, configure [!DNL Live Search] in the Commerce Admin even if your storefront does not use it.

<!-- TBD (SME): Confirm where Adobe Commerce Optimizer customers configure the search behavior that Shopper MCP Server uses, and whether the basic search fallback also applies to Adobe Commerce Optimizer. -->

## Step 5 (optional): Install the Shopper MCP Authentication enablement module {#authentication}

Install this module only if agents need to act for signed-in shoppers, for example for authenticated checkout, and only on [!DNL Adobe Commerce] on cloud infrastructure or on-premises. The module does not provide catalog data. See [When you need this module](authentication/install-module.md#when-needed).

- [!DNL Adobe Commerce as a Cloud Service] includes the module's capabilities. Go to [Set up shopper authentication](authentication.md).
- [!DNL Adobe Commerce Optimizer] does not use the module. See [Set up shopper authentication for Adobe Commerce Optimizer](authentication/aco-merchant.md).

## Get access {#request-access}

Product discovery and cart management are generally available. Checkout and custom tools are available to customers participating in the early access program. To join, see [Early access](early-access.md).

Adobe assigns an endpoint and connection details for your tenant and environment. To get them, contact your [!DNL Adobe Commerce] representative. Test in a non-production environment before you use production.

## Next steps {#next-step}

| Deployment | Next step |
| --- | --- |
| [!DNL Adobe Commerce] on cloud infrastructure or on-premises | If you chose the module in Step 2, [install the Shopper MCP Catalog enablement module](install-enablement-module.md). For signed-in shoppers, [install the Shopper MCP Authentication enablement module](authentication/install-module.md). Then [connect to Shopper MCP Server](connect.md). |
| [!DNL Adobe Commerce as a Cloud Service] | For signed-in shoppers, [set up shopper authentication](authentication.md). Then [connect to Shopper MCP Server](connect.md). |
| [!DNL Adobe Commerce Optimizer] | [Connect to Shopper MCP Server](connect.md). |
