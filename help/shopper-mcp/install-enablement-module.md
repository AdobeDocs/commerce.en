---
title: Install the Shopper MCP Catalog Enablement Module
description: Install the Shopper MCP Catalog enablement module on [!DNL Adobe Commerce] on cloud infrastructure or on-premises to export catalog data for Shopper MCP Server.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
---

# Install the Shopper MCP Catalog enablement module

The Shopper MCP Catalog enablement module is an optional way for [!DNL Adobe Commerce] on cloud infrastructure or on-premises deployments to make catalog data available to the Shopper MCP Server. It exports catalog data from your Commerce instance to [!DNL Adobe Commerce] SaaS services. If you already use [!DNL Catalog Service], you do not need this module.

The module provides catalog data only. It does not configure [!DNL Live Search] or [!DNL Product Recommendations]. See [Configure the services that you need](prerequisites.md#services).

## Before you begin {#before-you-begin}

- Confirm that your organization approves sharing catalog information, including products, attributes, prices, and categories, with Adobe SaaS services.
- Confirm that cron jobs and indexers are running.

## Install the module {#install}

1. Add and install the module:

   ```bash
   composer require magento/module-storefront-mcp-enablement --no-update
   composer update magento/module-storefront-mcp-enablement --with-dependencies
   bin/magento setup:upgrade
   ```

1. Configure the Commerce Services Connector API keys.

   <!-- TBD (SME): Link to the Commerce Services Connector configuration topic. -->

1. Start the initial catalog sync:

   ```bash
   bin/magento saas:resync --feed productattributes
   bin/magento saas:resync --feed products
   bin/magento saas:resync --feed scopesCustomerGroup
   bin/magento saas:resync --feed scopesWebsite
   bin/magento saas:resync --feed prices
   bin/magento saas:resync --feed productoverrides
   bin/magento saas:resync --feed variants
   bin/magento saas:resync --feed categories
   bin/magento saas:resync --feed categoryPermissions
   ```

Initial synchronization can take from approximately 30 minutes to several hours, depending on catalog size and complexity.

For details about how the module handles custom product types, see [Support for custom product types in SaaS catalog data export](/help/data-export/custom-product-types.md).

## Next step {#next-step}

[Connect to Shopper MCP Server](connect.md)
