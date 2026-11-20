---
title: "[!DNL Adobe Brand Concierge] Integration Overview"
description: "Learn how [!DNL Adobe Brand Concierge] uses Shopper MCP Server to bring your [!DNL Adobe Commerce] catalog into conversational product discovery and comparison."
role: Admin, Developer, Leader
feature: Integration
recommendations: noCatalog
---

# [!DNL Adobe Brand Concierge] integration overview

[!DNL Adobe Brand Concierge] is an Adobe application for building on-brand conversational experiences on your website. Shoppers ask questions in natural language, and [!DNL Adobe Brand Concierge] answers with your brand's content and products. For more information, see the [[!DNL Adobe Brand Concierge] documentation](https://experienceleague.adobe.com/en/docs/brand-concierge/content/home).

When you connect [!DNL Adobe Commerce] to [!DNL Adobe Brand Concierge], shoppers can find products in your catalog and compare them in the conversation, using your live product data.

## How the integration works {#how-it-works}

[!DNL Adobe Brand Concierge] connects to [!DNL Adobe Commerce] through the [!DNL Adobe Commerce] [Shopper MCP Server](/help/shopper-mcp/overview.md). Shopper MCP Server provides Model Context Protocol (MCP) tools that agents use to read Commerce data, so [!DNL Adobe Brand Concierge] does not call the underlying REST or GraphQL APIs directly.

[!DNL Adobe Brand Concierge] organizes what its agent can do into *skills*. Each Commerce skill uses one or more Shopper MCP Server tools.

![[!DNL Adobe Commerce] connects to [!DNL Adobe Brand Concierge] through Shopper MCP Server](assets/comm-smcp-bc.png){width="500" zoomable="yes"}

<!-- TBD (SME): The diagram lists "Cart & orders" and "Requests and shopping actions," which suggests cart and checkout work in Brand Concierge today. Update the diagram to show discovery and comparison only, or label cart and checkout as upcoming. -->

<!-- TBD (SME): The previous draft said the integration "sends product catalog data from Adobe Commerce to an Adobe Experience Platform knowledge base." Confirm whether Brand Concierge reads catalog data live through Shopper MCP Server, ingests it into a knowledge base, or both, and describe it here. -->

## Available skills {#skills}

| Skill | What it does for shoppers | Shopper MCP Server tools |
| --- | --- | --- |
| [!UICONTROL Adobe Commerce Catalog Discovery] | Finds products by keyword or attribute, looks up variants, and returns full details for a product. | `product_search`, `searchable_attributes`, `product_facets`, `product_data`, `product_variants` |
| [!UICONTROL Adobe Commerce Product Comparison] | Compares two or more products side by side. | `product_data` |

<!-- TBD (SME): Confirm the exact tool list for each skill, especially Product Comparison. -->

Catalog discovery uses search tools, so [!DNL Live Search] must be configured. See [Shopper MCP Server prerequisites](/help/shopper-mcp/prerequisites.md#live-search).

## Upcoming capabilities {#upcoming}

Cart and checkout skills are planned for [!DNL Adobe Brand Concierge]. Until they are available, when a shopper is ready to buy, [!DNL Adobe Brand Concierge] links to the product page on your storefront, where the shopper adds the product to the cart and checks out.

## Supported deployments {#deployments}

The integration supports [!DNL Adobe Commerce] on cloud infrastructure or on-premises, [!DNL Adobe Commerce as a Cloud Service], and [!DNL Adobe Commerce Optimizer]. How you configure the connection depends on your deployment. See [Connect [!DNL Adobe Brand Concierge] to Commerce](connect.md).

## Next step {#next-step}

[Connect [!DNL Adobe Brand Concierge] to Commerce](connect.md)
