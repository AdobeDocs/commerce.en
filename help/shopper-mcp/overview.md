---
title: Shopper MCP Server Overview
description: Learn how Shopper MCP Server lets AI assistants search your [!DNL Adobe Commerce] catalog, manage carts, and check out shoppers, and which tools each deployment supports.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
product_v2:
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1e9-fca32f83a87c
    internal-label: Implementation
---

# Shopper MCP Server overview

[!DNL Adobe Commerce] Shopper MCP Server lets compatible AI assistants use Model Context Protocol (MCP) tools for catalog discovery, cart management, and checkout. It exposes existing Commerce capabilities to any compatible agent or client, including [[!DNL Adobe Brand Concierge]](/help/comm-bc-integration/overview.md), so the client does not need to call the underlying REST or GraphQL APIs directly.

Shopper MCP Server supports [!DNL Adobe Commerce] on cloud infrastructure or on-premises, [!DNL Adobe Commerce as a Cloud Service], and [!DNL Adobe Commerce Optimizer].

## How it works {#how-it-works}

An MCP client sends JSON-RPC 2.0 requests over HTTP to the Shopper MCP Server endpoint configured for the target environment. Request headers identify the tenant and environment, and specify the data scope: website, store, and store view for [!DNL Adobe Commerce] on cloud or on-premises, or the catalog view for [!DNL Adobe Commerce as a Cloud Service with CCDM] and [!DNL Adobe Commerce Optimizer]. The Shopper MCP Server uses this context to process the request and then:

- Answers product discovery requests from Commerce services, such as catalog, search, and recommendations services.
- Routes cart and checkout requests to your Commerce backend.
- Forwards requests for [custom tools](custom-tools/create-server.md) to the [!DNL Adobe App Builder] server that you register.

## Use cases {#use-cases}

Compatible agents can use the available tools to support these storefront scenarios:

- **Find products.** Interpret a shopper's request, search the catalog, and refine results with filters or category context.
- **Evaluate products.** Retrieve product details and configurable variants, summarize differences between products, and, if recommendations are configured, suggest related products.
- **Manage a cart.** Add products to a guest cart, show contents and totals, change quantities, and remove items.
- **Check out as a guest** ([early access](early-access.md)). Collect guest checkout details, offer shipping and payment options, and place the order after the shopper confirms. See [Call order for guest checkout](tools-reference.md#guest-checkout). To accept [!DNL Google Pay], see [Set up [!DNL Google Pay]](payments-integration.md).
- **Check out as a signed-in shopper** ([early access](early-access.md)). After the shopper signs in from the agent, use their cart, addresses, and account to check out, and look up their orders. See [Set up shopper authentication](authentication.md).

For the tools and dependencies behind each scenario, see the [Tools reference](tools-reference.md).

The following video shows a demo shopping assistant that uses Shopper MCP Server to bring product discovery, cart management, and checkout together in one conversation.

>[!VIDEO](https://video.tv.adobe.com/v/3492285)

## Availability by deployment {#availability}

| Tool group | [!DNL Adobe Commerce] on cloud infrastructure or on-premises | [!DNL Adobe Commerce as a Cloud Service] | [!DNL Adobe Commerce Optimizer] |
| --- | --- | --- | --- |
| [Product discovery](tools-reference.md#product-discovery) | Generally available | Generally available | Generally available |
| [Cart management](tools-reference.md#cart-management) | Generally available | Generally available | Not available ([!DNL Adobe Commerce Optimizer] has no Commerce transaction backend). Use [custom tools](custom-tools/create-server.md) (planned) built on the APIs of your third-party commerce system. |
| [Checkout](tools-reference.md#checkout) | [Early access](early-access.md) | [Early access](early-access.md) | Not available ([!DNL Adobe Commerce Optimizer] has no Commerce transaction backend). Use [custom tools](custom-tools/create-server.md) (planned) built on the APIs of your third-party commerce system. |
| [Custom tools](custom-tools/create-server.md) | [Early access](early-access.md) | [Early access](early-access.md) | Planned |

Tool availability also depends on feature enablement and tenant configuration. The live `tools/list` response for your connection is authoritative. For early access capabilities and how to request an invitation, see [Early access](early-access.md).

## Regional availability {#regions}

| Deployment | Supported regions | Other regions |
| --- | --- | --- |
| [!DNL Adobe Commerce as a Cloud Service] | North America (NA), European Union (EU), Australia (AU), United Kingdom (UK), Singapore (SG), India (IN), and Japan (JP) | Coming soon |
| [!DNL Adobe Commerce Optimizer] | North America (NA), European Union (EU), Australia (AU), United Kingdom (UK), Singapore (SG), India (IN), and Japan (JP) | Coming soon |
| [!DNL Adobe Commerce] on cloud infrastructure or on-premises | North America (NA) | All regions route to North America |

Early access payment tools are not available in India (IN) and Japan (JP). See [Early access](early-access.md#regions).

<!-- TBD (SME): Confirm whether only the payment tools (get_payment_configuration, create_payment_order, get_payment_order, and Google Pay) are unavailable in India and Japan, or all early access checkout tools. -->

## Get started {#get-started}

Follow the path for your deployment. For the details of each step, see [Prerequisites](prerequisites.md).

| Deployment | Path |
| --- | --- |
| [!DNL Adobe Commerce] on cloud infrastructure or on-premises | 1. Complete the [prerequisites](prerequisites.md).<br>2. Optional, for authenticated checkout: [install the Shopper MCP Authentication enablement module](authentication/install-module.md), then [set up shopper authentication](authentication.md).<br>3. [Connect to Shopper MCP Server](connect.md). |
| [!DNL Adobe Commerce as a Cloud Service] | 1. Complete the [prerequisites](prerequisites.md).<br>2. Optional, for authenticated checkout: [set up shopper authentication](authentication.md).<br>3. [Connect to Shopper MCP Server](connect.md). |
| [!DNL Adobe Commerce Optimizer] | 1. Complete the [prerequisites](prerequisites.md).<br>2. [Connect to Shopper MCP Server](connect.md).<br>3. Optional, for checkout: build [custom tools](custom-tools/create-server.md) that call the checkout APIs of your third-party commerce system, then [set up shopper authentication for custom tools](authentication/aco-merchant.md) and [set up your AI agent](authentication/aco-agent.md). Custom tools for [!DNL Adobe Commerce Optimizer] are planned. |

On [!DNL Adobe Commerce] on cloud infrastructure or on-premises and [!DNL Adobe Commerce as a Cloud Service], you can also [create custom tools](custom-tools/create-server.md) for business-specific functionality.

## Related documentation {#related}

- [Integrate [!DNL Adobe Brand Concierge] with Commerce](/help/comm-bc-integration/overview.md)
- [Set up Commerce services](/help/information-center/implementation-guides/set-up-commerce-services.md)
- [Storefronts](/help/information-center/storefronts/overview.md)
