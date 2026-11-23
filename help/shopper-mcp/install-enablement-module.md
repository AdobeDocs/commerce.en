---
title: Install the Shopper MCP Enablement Module
description: Install the Shopper MCP enablement module on [!DNL Adobe Commerce] on cloud infrastructure or on-premises to add the OAuth 2.0 server and register your store with Shopper MCP Server.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
---

# Install the Shopper MCP enablement module

[!BADGE PaaS only]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applies to Adobe Commerce on Cloud projects (Adobe-managed PaaS infrastructure) and on-premises projects only."}

The Shopper MCP enablement module adds the [!DNL Adobe Commerce] OAuth 2.0 server that lets shoppers sign in from an AI agent, and lets you register your store with Shopper MCP Server. It is the first step in [setting up shopper authentication](authentication.md).

## When you need this module {#when-needed}

| You want agents to | Module needed? |
| --- | --- |
| Search, browse, and compare products | No |
| Manage a guest cart | No |
| Read or update a signed-in shopper's cart, orders, addresses, profile, or wish list | Yes, on [!DNL Adobe Commerce] on cloud infrastructure or on-premises |

The module does not provide catalog data. Shopper MCP Server reads catalog data from [!DNL Catalog Service] for every deployment. See [Prerequisites](prerequisites.md#catalog-data).

[!DNL Adobe Commerce as a Cloud Service] includes these capabilities, so you do not need to install the module there.

<!-- TBD (SME, dilie or Codrina): Confirm that store registration (Activate on the Shopper MCP page) is needed only for shopper authentication, and not for guest product discovery or guest cart connections. If every store must register, update the table above. -->

## Before you begin {#before-you-begin}

- Complete the [prerequisites](prerequisites.md#cloud-on-prem).
- Configure the Commerce Services Connector API keys for the production or sandbox environment that you want to connect. See [Commerce Services Connector](https://experienceleague.adobe.com/en/docs/commerce/user-guides/integration-services/saas).

## Install the module {#install}

1. Add the module. It also installs the [!DNL Adobe Commerce] OAuth 2.0 server (`adobe-commerce/module-oauth2-server`):

   ```bash
   composer require adobe-commerce/module-shopper-mcp-enablement
   bin/magento setup:upgrade
   ```

1. In production mode, compile the code and deploy static content.

   ```bash
   bin/magento setup:di:compile
   bin/magento setup:static-content:deploy
   ```

The OAuth 2.0 server is active as soon as the module is installed.

## Next step {#next-step}

[Set up shopper authentication](authentication.md)
