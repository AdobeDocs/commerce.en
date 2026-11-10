---
title: "Catalog Integration with [!DNL Brand Concierge]"
description: "Learn how [!DNL Adobe Commerce] catalog data supports [!DNL Brand Concierge] product discovery and comparison through Storefront MCP. Review required connection details."
role: Admin, Developer
---

# [!DNL Adobe Commerce] catalog data for [!DNL Brand Concierge]

[!DNL Adobe Commerce] integrates with [!DNL Brand Concierge] to make product catalog data available for conversational product discovery. Shoppers can ask about products and receive details such as SKUs, descriptions, variants, and category assets.

Watch the following video for a high-level overview of the Adobe Commerce and Brand Concierge integration:

>[!VIDEO](https://video.tv.adobe.com/v/3492285)

## Catalog data integration

The integration sends product catalog data from [!DNL Adobe Commerce] to an [!DNL Adobe Experience Platform] knowledge base for use in [!DNL Brand Concierge]. The catalog data can include product titles, descriptions, SKUs, variants, and category assets.

Map your catalog fields to the standard product schema. Extend the schema to include additional product fields that [!DNL Brand Concierge] needs to answer product questions.

Catalog ingestion and Storefront MCP serve different roles. Catalog ingestion makes product information available in the knowledge base. Storefront MCP exposes Commerce catalog and search capabilities as tools that the [!DNL Brand Concierge] skills can use.

## Catalog ingestion and updates

When you first configure the integration, ingest the product catalog in bulk. The integration can then send incremental updates when SKUs are added or removed, or when product titles, descriptions, or variants change.

By default, the integration updates the catalog every 24 hours. You can also trigger an update manually. Confirm the configured schedule and available controls for your integration.

## How [!DNL Brand Concierge] uses Storefront MCP

[!DNL Brand Concierge] connects to [!DNL Adobe Commerce] through [Storefront MCP](/help/storefront-mcp/storefront-mcp.md). Storefront MCP exposes Commerce capabilities as tools that compatible agents can use without connecting directly to the underlying REST or GraphQL APIs.

The Commerce integration in [!DNL Brand Concierge] focuses on product discovery and uses a subset of Storefront MCP product-discovery tools. It provides two Commerce skills:

- *Catalog discovery* uses catalog and search tools to find products and retrieve product details, variants, facets, and searchable attributes.
- *Product comparison* helps shoppers compare products using catalog information.

When shoppers are ready to purchase, the current [!DNL Brand Concierge] experience sends them to the product detail page on the storefront. They add products to a cart and check out on the storefront, not in the [!DNL Brand Concierge] conversation. Storefront MCP cart management is available separately. Its checkout tools remain in early access. See [Connect to Storefront MCP](/help/storefront-mcp/storefront-mcp.md) for tool availability and deployment details.

### Configure the connection

The connection requires Commerce environment information, including an environment identifier, website code, and store code. As of October 27, 2026, you could configure PaaS deployments in the [!DNL Brand Concierge] administration experience. The interface did not yet support [!DNL Adobe Commerce as a Cloud Service] or [!DNL Adobe Commerce Optimizer]. For those deployments, contact your [!DNL Adobe Commerce] implementation team to configure the connection. Confirm the current process because the configuration experience can change.

## Related shopping scenarios

The catalog data integration described here supports product discovery. Real-time pricing or inventory, checkout or payments, order tracking, and customer support are separate scenarios. Confirm whether these capabilities are supported for your deployment.
