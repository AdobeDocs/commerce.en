---
title: "[!DNL Adobe Brand Concierge] Integration Overview"
description: "Learn how [!DNL Adobe Commerce] catalog data supports [!DNL Adobe Brand Concierge] product discovery and comparison through Shopper MCP Server."
role: Admin, Developer
badgePaas: label="PaaS only" type="Informative" url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applies to Adobe Commerce on Cloud projects (Adobe-managed PaaS infrastructure) and on-premises projects only."
---

# [!DNL Adobe Commerce] integration with [!DNL Adobe Brand Concierge]

[!DNL Adobe Commerce] integrates with [!DNL Adobe Brand Concierge] to make product catalog data available for conversational product discovery. Shoppers can ask about products and receive details such as SKUs, descriptions, variants, and category assets.

Watch the following video for a high-level overview of the [!DNL Adobe Commerce] and [!DNL Adobe Brand Concierge] integration:

>[!VIDEO](https://video.tv.adobe.com/v/3492285)

## How [!DNL Adobe Brand Concierge] connects to your [!DNL Adobe Commerce] instance

[!DNL Adobe Brand Concierge] connects to [!DNL Adobe Commerce] through the [Shopper MCP Server](/help/shopper-mcp/shopper-mcp.md). The Shopper MCP Server exposes Commerce capabilities as skills that compatible agents, such as [!DNL Adobe Brand Concierge], can use without connecting directly to the underlying REST or GraphQL APIs.

![Adobe Commerce to [!DNL Adobe Brand Concierge] path](assets/comm-smcp-bc.png){width="500" zoomable="yes"}

## Commerce capabilities available in [!DNL Adobe Brand Concierge]

The Commerce integration in [!DNL Adobe Brand Concierge] focuses on the following product discovery tools, which are part of the Shopper MCP Server:

- *Catalog discovery* uses catalog and search tools to find products and retrieve product details, variants, facets, and searchable attributes.
- *Product comparison* helps shoppers compare products using catalog information.

By bringing [!DNL Adobe Commerce] catalog data into the [!DNL Adobe Brand Concierge] conversational interface through these capabilities, shoppers are able to narrow down the products they are interested in and compare multiple products side-by-side. When shoppers are ready to purchase, the current [!DNL Adobe Brand Concierge] experience sends them to the product detail page on the storefront. They add products to a cart and check out on the storefront, not in the [!DNL Adobe Brand Concierge] conversation.

## Prerequisites

To integrate your [!DNL Adobe Commerce] instance with [!DNL Adobe Brand Concierge], complete the following prerequisites.

1. Ensure your account is provisioned to use [!DNL Adobe Brand Concierge].

1. Install the [Shopper MCP Server](../shopper-mcp/shopper-mcp.md).

With these prerequisites completed, you can configure the connection to [!DNL Adobe Commerce] through the [!DNL Adobe Brand Concierge] administration experience.

## Configure the connection

>[!IMPORTANT]
>
>The [!DNL Adobe Brand Concierge] administration experience lets merchants configure the connection to Adobe Commerce on Cloud or on-premises only. The administration experience does not yet support connecting to [!DNL Adobe Commerce as a Cloud Service] or [!DNL Adobe Commerce Optimizer]. For those deployments, contact your [!DNL Adobe Commerce] implementation team to configure the connection manually.

Complete the following steps in the [!DNL Adobe Brand Concierge] administration experience to connect it to [!DNL Adobe Commerce].

1. Open [!DNL Adobe Brand Concierge].
1. Open the configuration page. How to navigate to here?

    ![[!DNL Adobe Brand Concierge] Commerce Configuration](assets/cfg-comm-bc.png){width="500" zoomable="yes"}

1. Click the **Commerce MCP** tile.

    The **Commerce MCP** configuration panel appears on the right.

1. Enter the **Instance name**. What is this? Commerce instance?
1. Enter the your Commerce instance **Environment ID**. How to get?
1. Enter your Commerce instance **Website code**, **Store code**, and **Store view code**.
1. Enter the Commerce instance **API key**. How to get?
1. Click **[!UICONTROL Done]**.

    The connection between [!DNL Adobe Brand Concierge] and [!DNL Adobe Commerce] is established. The integration sends product catalog data from [!DNL Adobe Commerce] to an [!DNL Adobe Experience Platform] knowledge base for use in [!DNL Adobe Brand Concierge]. The catalog data can include product titles, descriptions, SKUs, variants, and category assets.

After the connection is established, you then have access to the product discovery and product comparison skills, which you then need to configure.

![Available Commerce Skills](assets/commerce-skills.png)

## Configure the skills

Select each skill and configure them.

### Configure product discovery skill

### Configure product comparison skill
