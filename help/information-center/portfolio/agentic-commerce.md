---
title: Agentic Commerce Capabilities
description: "Explore [!DNL Adobe Commerce] agentic commerce capabilities for AI product discovery, conversational shopping, product data enrichment, and brand visibility."
role: Admin, Developer, Leader, User
feature: Storefront, Integration
recommendations: noCatalog
---

# Agentic commerce capabilities

Agentic commerce uses AI agents to help shoppers discover and evaluate products and move toward a purchase. Shoppers can delegate parts of a task and take control when they need to make a decision. [!DNL Adobe Commerce] capabilities support different parts of this journey through agent connections, conversational shopping, product data enrichment, and brand visibility. Available actions depend on the product and deployment.

## Connect AI agents

[!DNL Adobe Commerce] Storefront MCP, based on the Model Context Protocol (MCP), exposes [!DNL Adobe Commerce] catalog and storefront functions as tools for compatible AI clients. Agents can use these tools to search products, retrieve product details, and manage carts where supported. This lets clients use [!DNL Adobe Commerce] without calling its REST or GraphQL APIs directly. Available tools depend on the deployment and tenant configuration.

Learn more about the [Storefront MCP](https://experienceleague.adobe.com/en/docs/commerce/storefront-mcp/storefront-mcp).

## Support conversational shopping

[!DNL Brand Concierge] can use Storefront MCP tools for product discovery and comparison. Catalog ingestion makes product information available to [!DNL Brand Concierge], while Storefront MCP provides tools to search the catalog and retrieve product details. In the current [!DNL Adobe Commerce] integration, shoppers continue to the storefront to add products to a cart and complete checkout.

Learn more about the [[!DNL Brand Concierge] integration with Commerce](https://experienceleague.adobe.com/en/docs/commerce/comm-bc-integration/comm-bc-integration).

## Improve brand visibility

[!DNL AI Product Discovery] is a native [!DNL Adobe Commerce] capability that enriches product information for AI discovery. Product Detail Page (PDP) Enrichment prepares structured product facts, such as attributes, variants, options, category relationships, pricing, and availability, for AI crawlers. It uses [!DNL Optimize at Edge] without changing the shopper-facing storefront. Catalog Enrichment improves product names and descriptions to align with shopper intent. Merchants can review and approve suggestions before applying them to the [!DNL Adobe Commerce] catalog, and brand governance rules can guide the suggested copy. Learn more about [[!DNL AI Product Discovery]](https://experienceleague.adobe.com/en/docs/commerce-admin/ai-product-discovery/guide-overview).

[!DNL Adobe Brand Visibility] is an integration with [!DNL Adobe Commerce] that helps merchants review brand and product visibility opportunities across AI discovery experiences. The integration varies by catalog architecture. Merchants can connect an [!DNL Adobe Commerce] catalog directly, or use [!DNL Adobe Commerce Optimizer] as an intermediary for third-party catalogs. Learn more about the [[!DNL Adobe Brand Visibility] integration with Commerce](https://experienceleague.adobe.com/en/docs/commerce/abv-integration/overview).

## How the capabilities fit

These capabilities support different stages of the customer journey. AI Product Discovery and [!DNL Adobe Brand Visibility] help merchants prepare product information and improve product visibility in AI discovery experiences. Storefront MCP exposes supported [!DNL Adobe Commerce] functions to agents, and [!DNL Brand Concierge] uses product data and Storefront MCP tools to support conversational product discovery. Together, they support discovery and engagement to help customers find and ultimately purchase products on your storefront.

For broader architecture guidance, see [Design a commerce platform for shoppers and AI agents](../guidance-and-insights/agentic-commerce/architectural-foundations-agentic-commerce.md).
