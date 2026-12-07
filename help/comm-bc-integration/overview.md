---
title: "[!DNL Adobe Brand Concierge] Integration Overview"
description: "Learn how [!DNL Adobe Brand Concierge] uses Shopper MCP Server to bring your [!DNL Adobe Commerce] catalog into conversational product discovery and comparison."
role: Admin, Developer, Leader
feature: Integration
recommendations: noCatalog
---

# [!DNL Adobe Brand Concierge] integration overview

[!DNL Adobe Brand Concierge] is an Adobe application for building on-brand conversational experiences on your website. Shoppers ask questions in natural language, and [!DNL Adobe Brand Concierge] answers with your brand's content and products. For more information, see the [[!DNL Adobe Brand Concierge] documentation](https://experienceleague.adobe.com/en/docs/brand-concierge/content/home).

[!DNL Adobe Commerce] integrates with [!DNL Adobe Brand Concierge] to:

- Make large, complex product catalogs available for personalized discovery and engagement.
- Provide accurate pricing and inventory data in real time, so shoppers can make well-informed purchase decisions.
- Drive frictionless conversion with in-context checkout ([upcoming](#upcoming)).
- Build long-term brand loyalty with post-purchase support and future recommendations ([upcoming](#upcoming)).

With this integration, shoppers can find products in your catalog and compare them in the conversation, using your live product data.

>[!IMPORTANT]
>
>The [!DNL Adobe Brand Concierge] composer UI can configure the connection only for [!DNL Adobe Commerce] on cloud infrastructure or on-premises. If you use [!DNL Adobe Commerce as a Cloud Service] or [!DNL Adobe Commerce Optimizer], do not configure the connection yourself. Contact your [!DNL Adobe Commerce] account manager, and the Adobe implementation team configures the connection for you.

## How the integration works {#how-it-works}

[!DNL Adobe Brand Concierge] connects to [!DNL Adobe Commerce] through [Shopper MCP Server](/help/shopper-mcp/overview.md). Brand Concierge uses the server’s Model Context Protocol (MCP) tools to retrieve catalog data. It does not call the underlying REST or GraphQL APIs directly.

[!DNL Adobe Brand Concierge] organizes what its agent can do into *skills*. Each Commerce skill uses one or more Shopper MCP Server tools.

![[!DNL Adobe Commerce] connects to [!DNL Adobe Brand Concierge] through Shopper MCP Server](assets/comm-smcp-bc.png){width="500" zoomable="yes"}

<!-- TBD (SME): The diagram lists "Cart & orders" and "Requests and shopping actions," which suggests cart and checkout work in Brand Concierge today. Update the diagram to show discovery and comparison only, or label cart and checkout as upcoming. -->

## Available skills {#skills}

| Skill | What it does for shoppers | Shopper MCP Server tools |
| --- | --- | --- |
| [!UICONTROL Adobe Commerce Catalog Discovery] | Finds products by keyword or attribute, looks up variants, and returns full details for a product. | `product_search`, `searchable_attributes`, `product_facets`, `product_data`, `product_variants` |
| [!UICONTROL Adobe Commerce Product Comparison] | Compares two or more products side by side. | `product_data` |

Catalog discovery uses search tools, so [!DNL Live Search] must be configured. See [Shopper MCP Server prerequisites](/help/shopper-mcp/prerequisites.md#live-search).

The Catalog Discovery skill uses search tools to find products in your Commerce catalog. These tools rely on [!DNL Live Search], which must be configured before you use the skill. See [Shopper MCP Server prerequisites](/help/shopper-mcp/prerequisites.md#live-search).

## Upcoming capabilities {#upcoming}

Adobe plans to add these capabilities to the Commerce integration for [!DNL Adobe Brand Concierge]:

- In-conversation cart and checkout
- Post-purchase support
- Product recommendations

For now, shoppers complete purchases on your storefront. When they’re ready to buy, [!DNL Adobe Brand Concierge] links them to the product page, where they can add the item to their cart and check out.

## Next step {#next-step}

[Connect [!DNL Adobe Brand Concierge] to Commerce](connect.md)
