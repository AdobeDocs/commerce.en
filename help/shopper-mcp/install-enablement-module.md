---
title: Install the Shopper MCP Enablement Module
description: Install the Shopper MCP enablement module on [!DNL Adobe Commerce] on cloud infrastructure or on-premises to add the OAuth 2.0 server and register your store with Shopper MCP Server.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
---

# Install the Shopper MCP enablement module

[!BADGE PaaS only]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applies to Adobe Commerce on Cloud projects (Adobe-managed PaaS infrastructure) and on-premises projects only."}

The Shopper MCP enablement module registers your store with Shopper MCP Server and adds the [!DNL Adobe Commerce] OAuth 2.0 server that lets shoppers sign in from an AI agent. [!DNL Adobe Commerce as a Cloud Service] includes these capabilities, so you do not need to install the module there.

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
