---
title: Shopper MCP Server Early Access Program
description: Learn which Shopper MCP Server capabilities are in early access, where they are available, and how to request an invitation for checkout and custom tools.
role: Admin, Developer, Leader
feature: Storefront, Integration
recommendations: noCatalog
---

# Early access program

Product discovery and cart management are generally available and do not require enrollment. The capabilities on this page are in early access, so you need an invitation to join the Early Access program before you can use them.

## Early access capabilities {#capabilities}

| Capability | What it includes | Supported deployments |
| --- | --- | --- |
| [Checkout and payment](tools-reference.md#checkout) | Guest checkout tools, including shipping, billing, and payment method selection, order placement, and guest order lookup. See [Set up [!DNL Google Pay]](payments-integration.md) for [!DNL Google Pay]. | [!DNL Adobe Commerce] on cloud infrastructure or on-premises, [!DNL Adobe Commerce as a Cloud Service] |
| [Custom tools](custom-tools/create-server.md) | Your own tools, built on [!DNL Adobe App Builder] and registered with the Shopper MCP Server. Use custom tools to add business-specific functionality or to bring in APIs from other providers, such as a third-party search service. | [!DNL Adobe Commerce] on cloud infrastructure or on-premises, [!DNL Adobe Commerce as a Cloud Service]. Custom tools support for [!DNL Adobe Commerce Optimizer] is planned. |

## Regional availability {#regions}

Early access capabilities are available in the same regions as Shopper MCP Server, with one exception: early access payment tools are not available in India (IN) and Japan (JP). For the full list of regions, see [Regional availability](overview.md#regions).

<!-- TBD (SME): Confirm whether only the payment tools (get_payment_configuration, create_payment_order, get_payment_order, and Google Pay) are unavailable in India and Japan, or all early access checkout tools. -->

## Request early access {#request}

To request an invitation, send an email to [commerceeap@adobe.com](mailto:commerceeap@adobe.com) that includes:

- The capability that you want to use: checkout, custom tools, or both
- Your deployment type
- Your target environment, and whether it is production or non-production
- Your intended use case

The Adobe team responds with next steps and eligibility requirements. After you are enrolled, test early access capabilities in a non-production environment before you use them in production.
