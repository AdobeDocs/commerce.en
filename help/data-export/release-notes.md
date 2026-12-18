---
title: '[!DNL SaaS Data Export Extension] Release Notes'
description: The latest release information for [!DNL Data Export Extension] for Adobe Commerce.
autotag-review: '2026-06-17T15:08:59.000Z'
feature: Services, Release Notes
recommendations: noCatalog
exl-id: 8ae51d3d-8c12-4607-b7e5-985033143a84
TQID: 'https://experienceleague.adobe.com/l3Z3-ncMTQ3j-4s6xL9X8ZYtlBHqzhBfMLc2jL4Kv6A'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
feature_v2:
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: da76473c-f99b-5ad0-9b14-896aed473f8a
    internal-label: Services
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
---
# [!DNL SaaS Data Export Extension] Release Notes

These release notes describe the latest versions of the [!DNL SaaS data export] extension. Support is provided for the current major released version. Release notes for older versions are provided for reference.

Updates include:

![New](../assets/new.svg) New features
![Fix](../assets/fix.svg) Fixes and improvements
![Bug](../assets/bug.svg) Known issues

>[!NOTE]
>
>The [!DNL SaaS data export] extension is a collection of modules that is installed automatically with [!DNL Live Search], [!DNL Product Recommendations], and [!DNL Catalog Service]. You can check the version installed on your system using [!DNL Composer]. In some cases, you might want to upgrade the data export extension on your system to pick up fixes or new capabilities without updating the Commerce Service version.

## 2026 releases {#release-notes-2026}

### 103.6.4 Release

_December 16, 2026_

![Fix](../assets/fix.svg) Corrected a condition that caused dependency-injection compilation to fail. <!--MDEE-1501-->

### 103.6.3 Release

_December 9, 2026_

![Fix](../assets/fix.svg) Added the ability to define and manage custom category attributes from the Admin. <!--MDEE-1463-->
![Fix](../assets/fix.svg) Corrected tier price handling when different discount types are applied. <!--MDEE-1494-->
![Fix](../assets/fix.svg) Fixed product availability updates when switching stocks. <!--MDEE-729-->

### 103.6.2 Release

_December 4, 2026_

![Fix](../assets/fix.svg) **Improved the URL validation for API requests.** This fix reduces the risk of credentials being exposed to unintended destinations. <!--MDEE-1495-->

### 103.6.1 Release

_November 16, 2026_

![Fix](../assets/fix.svg) Removed the `InventoryDataExporter` and `SaaSInventory` modules. As a result, some inventory-related data is no longer exported. <!--MDEE-1482-->
![Fix](../assets/fix.svg) Remove obsolete metapackages. <!--MDEE-1197-->

### 103.6.0 Release

_October 21, 2026_

![New](../assets/new.svg) **Product review summary attributes**–Added system-managed product attributes for approved review count (`ac_review_count`) and average rating (`ac_rating_summary`). When review summary synchronization is enabled, these values are exported to Catalog Service so storefronts can display review counts and star ratings. <!--MDEE-1414-->

### 103.5.2 Release

_October 19, 2026_

![Fix](../assets/fix.svg) **Consistent category identification**—Restored category feed identification using category ID and store view code in the [Catalog Service GraphQL API for Storefront Services](https://developer.adobe.com/commerce/webapi/graphql/schema/catalog-service/){page="_blank"} supported on Adobe Commerce as a Cloud Service, Adobe Commerce on Cloud and on-premises. This update, prevents category moves from incorrectly marking categories as deleted. <!--MDEE-1473-->

![Fix](../assets/fix.svg) **Reliable attribute option processing on PHP 8.5**—Fixed attribute option value handling to prevent product-feed export errors when option labels reference a missing store. <!--MDEE-1472-->

![Fix](../assets/fix.svg) **Reliable configurable product syncing on PHP 8.5**—Fixed an issue where null child attribute values prevented configurable products from synchronizing correctly. <!--MDEE-1474-->

### 103.5.1 Release

_October 14, 2026_

![Fix](../assets/fix.svg) **The Number attribute type is now available when creating product attributes in the Admin UI**. This attribute enables numeric sorting and range filtering in Live Search. <!--MDEE-1416 -->

### 103.5.0 Release

_October 13, 2026_

![Fix](../assets/fix.svg) **Accurate attribute visibility in exported metadata**–Fixed an issue where the attribute visibility field exported the Admin visibility setting instead of the storefront visibility setting. Connected Commerce services now receive the correct visibility for each attribute. <!--MDEE-932-->

![New](../assets/new.svg) **Range filters for numeric product attributes**–Updated product attributes to support the **Number** input type. This input type applies to attributes that store decimal values, including negative numbers, without displaying a currency symbol. They are exported with metadata that lets [!DNL Live Search] generate range facets, so shoppers can filter by measurements such as operating temperature. <!--MDEE-1416-->

![Fix](../assets/fix.svg) **Consistent custom price attribute values**–Custom price attribute values are now exported with two decimal places, in the store's default currency, so price formatting on the storefront matches the price data format.<!--MDEE-1459-->

### 103.4.35 Release

_September 17, 2026_

![Fix](../assets/fix.svg) Updates to support the Adobe Commerce Optimizer integration with Adobe Commerce.<!--MDEE-1464-->

### 103.4.34 Release

_September 2, 2026_

![Fix](../assets/fix.svg) Updates to support the Adobe Commerce Optimizer integration with Adobe Commerce.<!--MDEE-1417-->

### 103.4.33 Release

_September 1, 2026_

![Fix](../assets/fix.svg) **Faster resyncs for multi-store-view catalogs**–The products and categories feeds now filter by store view before extracting data, instead of extracting every store view and discarding the irrelevant results afterward. This update significantly improves resync performance for catalogs with many store views, especially when using Adobe Commerce Optimizer. <!--MDEE-1441-->

### 103.4.32 Release

_August 25, 2026_

![New](../assets/new.svg) **Customizable options included in the product feed**–Product customizable options, such as color swatches, size selections, or personalization fields, are now exported as a `customizable_options` product attribute. The attribute includes each option's title, whether it's required, and its available values, so connected Commerce services can display accurate customizable option data on the storefront. <!--MDEE-1029-->

![Fix](../assets/fix.svg) **Reliable category permissions sync**–Fixed an issue where the category permissions feed failed to fully resync for configurations missing a website ID, resulting in sync errors. <!--MDEE-1411-->

### 103.4.31 Release

_August 7, 2026_

![Fix](../assets/fix.svg) **Reduce unnecessary processing**–The SaaS Data Export extension now skips indexation to reduce unnecessary processing if the Commerce Services Connector is not configured. <!--MDEE-1413-->
![Fix](../assets/fix.svg) Do not use row_id. <!--MDEE-830-->

### 103.4.30 Release

_July 10, 2026_

![Fix](../assets/fix.svg) Fixed the Feed Status Grid filter by ID capability on the Data Feed Sync Status page in the Commerce Admin so that matching feed records are displayed correctly when you filter by feed ID. <!--MDEE-1396-->
![New](../assets/new.svg) Added a `--force` option to the `bin/magento saas:resync` command to resync all selected data feeds even when they already show as synchronized, making full resync and recovery scenarios easier. <!--MDEE-1334-->

### 103.4.29 Release

_July 6, 2026_

![Fix](../assets/fix.svg) Fixed an issue where the order of related, up-sell, and cross-sell product links in the products feed could vary between runs, causing unchanged products to be resubmitted on every `bin/magento saas:resync --feed products` run. These links are now exported in a consistent order, so products are resynced only when they actually change. <!--MDEE-1391-->
![Fix](../assets/fix.svg) Fixed an issue where the prices feed sent full base prices instead of catalog rule prices for websites in time zones behind UTC (for example, US and Canada) during the early morning hours in UTC. Catalog rule pricing is now delivered correctly regardless of a website's time zone. <!--MDEE-1401-->

### 103.4.28 Release

_June 11, 2026_

![Fix](../assets/fix.svg) **Accurate category URLs after scheduled updates**–Fixed an issue where scheduled category URL changes could leave duplicate or stale slugs in connected Commerce services. Category navigation and product category links now show the updated URL after the change is applied.

### 103.4.27 Release

_June 4, 2026_

![Fix](../assets/fix.svg) **Bundle products remain visible after concurrent catalog updates**–Fixed an issue where bundle products did not appear on the storefront when configurable and bundle products were updated at the same time. After you upgrade `magento/module-data-exporter` to version 103.4.27, the products feed is automatically scheduled for resync to correct existing bundle data inconsistencies in [!DNL Catalog Service], [!DNL Live Search], and other connected Commerce services.
<!--MDEE-1379-->

### 103.4.26 Release

_June 2, 2026_

![Fix](../assets/fix.svg) **Product feed updates after currency changes**–When you change store currency settings, affected products are now queued for export again so Live Search, Catalog Service, Product Recommendations, and other connected Commerce services display updated prices. <!--MDEE-1376-->

![Fix](../assets/fix.svg) **Child categories reflect disabled parent status**–When you disable a top-level category, child categories are now exported as inactive so connected Commerce services do not treat products in those categories as discoverable. <!--MDEE-1369-->

### 103.4.25 Release

_May 19, 2026_

![Fix](../assets/fix.svg) **Optimized cleanup of obsolete feed data**–Feed records left behind by deleted entities are now removed more efficiently, reducing database storage use.<!--MDEE-1355-->

### 103.4.24 Release

_May 5, 2026_

![Fix](../assets/fix.svg) **Easier troubleshooting from export logs**–Many export-related errors and warnings now include consistent log codes. These codes help you trace issues faster when working with support or documentation. For details, see the [Log codes reference](troubleshooting/log-codes-reference.md).
<!--MDEE-1276-->

![Fix](../assets/fix.svg) **Automatic resync when attribute option labels change**–Changing product attribute option labels for a store view (including multiselect attributes) now queues the affected products for export again so that Live Search, Product Recommendations, Catalog Service, and other connected Commerce services display the updated facet and filter labels in shopper views. Previously, label-only edits could leave SaaS catalogs showing stale wording until a broader product change triggered a sync.
<!--MDEE-1337-->

![Fix](../assets/fix.svg) **Reliable status and visibility when default scope data is missing**–Product export handles gaps on the default Admin scope so connected services get correct enabled, disabled, and visibility behavior. Store-specific values you set still take precedence.

<!--MDEE-1341-->

![Fix](../assets/fix.svg) **Catalog permissions respected across multiple store groups**–On complex store setups, allowed products stay discoverable in Live Search and related experiences for the right customer groups instead of being hidden when permission rules conflict.

<!--MDEE-1334-->

![Fix](../assets/fix.svg) **Clearer warning before a full feed reset**–Using `saas:resync` with the `--cleanup-feed` option now explains that local export state is reset and SaaS can fall out of sync with your catalog. Use this option only for full environment rebuilds, not routine troubleshooting.


### 103.4.23 Release

_April 20, 2026_

![Fix](../assets/fix.svg) **Resolved SQL errors when deleting static EAV attributes**–The ProductAttributeDelete plugin no longer generates SQL errors when deleting static EAV attributes, ensuring smoother attribute management and improved system reliability. <!--MDEE-1336-->
![Fix](../assets/fix.svg) **Fixed category path export after category moves**– Ensures that the categories feed correctly updates the `url_path` when a category is moved to a different parent, preventing missing or stale category paths in connected Commerce services.<!--MDEE-1331-->
![Fix](../assets/fix.svg) **Improved scheduled category updates for related products**–Scheduled updates to category URLs now affect only the intended categories, preserving data integrity and preventing unintended changes to related products. Now, scheduled category URL changes are correctly reflected in exported data, keeping storefront navigation and linked services aligned with your current catalog.
<!--MDEE-1321-->

### 103.4.22 Release

_April 13, 2026_

![Fix](../assets/fix.svg) **Improved data synchronization**

- Fixed an issue where deleted products were not properly removed from the connected Commerce services if the export service was unavailable during deletion. Retry and resync operations now ensure deleted products are correctly reflected in SaaS. <!--MDEE-1319-->
- Catalog entities (products and categories) can now be exported to connected Commerce services even if attribute values are missing for the admin store view. This improves compatibility with third-party extensions and reduces export errors due to missing default values. <!--MDEE-1333-->
  
![Fix](../assets/fix.svg) Resolved an error on the Data Feed Sync Status page that could occur when feed records contained unexpected or missing data. The system now gracefully handles such cases, improving stability and preventing crashes. If you are using the Adobe Commerce Optimizer Connector to sync data from Adobe Commerce to Adobe Commerce Optimizer, update to [Adobe Commerce Optimizer Connector version 1.0.11](https://experienceleague.adobe.com/en/docs/commerce/aco-optimizer-connector/release-notes) or later for the fix.<!--MDEE-1327-->

### 103.4.21 Release

_April 2, 2026_

![Fix](../assets/fix.svg) **Improved reliability of manual resync of category permission indexer**–Fixed an issue where running indexers in a certain order could cause some products to become temporarily invisible. The system now enforces the correct order and automatically triggers a full resync when needed, ensuring all products remain visible after manual reindex operations. <!--MDEE-1332-->

### 103.4.20 Release

_March 5, 2026_

![Fix](../assets/fix.svg) Ensured compatibility with future PHP versions by updating the Product Feed index process to avoid deprecated use of null as an array offset. This improves stability during indexation.<!--MDEE-1306-->

![Fix](../assets/fix.svg) Improved product feed synchronization for category data—Now, when you update a category URL in the Commerce Admin UI, the products feed automatically refreshes to reflect the new category path. No manual actions are required, and your product search results are always up-to-date after a category URL change.<!--MDEE-1294-->

### 103.4.19 Release

_February 6, 2026_

![Fix](../assets/fix.svg) Resolved an issue where the `di:compile` command failed on PHP 8.5. The compilation process now completes successfully, ensuring compatibility with the latest PHP version.<!--MDEE-1299-->

### 103.4.18 Release

_February 2, 2026_

![Fix](../assets/fix.svg) Fixed an issue where item batches could exceed the allowed limit during updates, causing `items_limit_exceeded` errors when syncing data to [Commerce services](https://experienceleague.adobe.com/en/docs/commerce/user-guides/home) or [Adobe Commerce Optimizer](https://experienceleague.adobe.com/en/docs/commerce/optimizer/setup/data-sync). <!--MDEE-1264-->

![Fix](../assets/fix.svg) Improved reliability of product data exports by adding logic to register failed items during bundle product options collection. <!--CCSAAS-4458-->

### 103.4.17 Release

_January 5, 2026_

![Fix](../assets/fix.svg) Updated the data export extension (`magento/module-data-exporter`) to remove the `magento/module-analytics` dependency, which is no longer required.<!--MDEE-1260-->

![Fix](../assets/fix.svg) Fixed an issue where updating a product's tier prices did not remove old values, resulting in duplicate or outdated tier price entries. Now, only the current tier prices are shown after updates. <!--MDEE-1157-->

![Fix](../assets/fix.svg) Fixed an issue where products with a $0 price or 100% discount were not displayed as free on the storefront. Storefront and cart pricing are now consistent. <!--MDEE-1159-->

![Fix](../assets/fix.svg) Symfony 7.4 LTS compatibility added to the data export extensions to support future upgrades and integrations. <!--MDEE-1272-->

## Older releases

### 103.4.16 Release

_November 24, 2025_

![Fix](../assets/fix.svg) Resolved an issue where certain indexers failed to switch to `Update On Schedule` mode during setup or upgrade due to missing ActionInterface implementations in multiple indexers. This fix ensures successful extension installation and upgrade without encountering indexer-related errors. <!--MDEE-1235-->

### 103.4.15 Release

_October 22, 2025_

![New](../assets/new.svg) Added support for the Data Feed Sync Status extension to monitor and troubleshoot data transfers from [!DNL Adobe Commerce] to connected services ([!DNL Catalog Service], [!DNL Live Search], and [!DNL Product Recommendations]). For details on installing and using this extension, see [Data Feed Sync Status Monitoring](https://experienceleague.adobe.com/en/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status) in the *Commerce Admin Guide*. <!--MDEE-954-->

### 103.4.14 Release

_October 10, 2025_

![Fix](../assets/fix.svg) Resolved an issue where the [mview indexer](https://developer.adobe.com/commerce/php/development/components/indexing/#mview) job could fail if the `cde_product_overrides_feed_cl` table is missing. The fix ensures stable reindexing and prevents job failures related to this table in multi-tenant environments. <!--MDEE-1175-->

### 103.4.13 Release

_September 24, 2025_

![Fix](../assets/fix.svg) Fixed issue where editing Web Configuration settings caused Product Feed Index to reset. <!--MDEE-1154-->

![Fix](../assets/fix.svg) Resolved an issue where bundle product options and variants could appear multiple times in the Catalog service response, particularly for products assigned to multiple stores or websites. With this fix, each bundle option/variant is now returned only once per product, ensuring accurate and consistent storefront displays for both merchants and customers. <!--MDEE-1167-->

### 103.4.12 Release

_September 18, 2025_

![Fix](../assets/fix.svg) Fixed an issue where the Product Detail Page (PDP) did not display catalog price rule discounts when customer group pricing was present. The PDP now correctly shows the lowest price.<!--MDEE-1158-->

### 103.4.11 Release

_August 29, 2025_

![New](../assets/new.svg) [!BADGE PaaS only]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applies to Adobe Commerce on Cloud projects (Adobe-managed PaaS infrastructure) and on-premises projects only."}
Added support for additional product attributes to include tax class, attribute set, and inventory data from Commerce product configurations in the product feed. Customers that want to include these attributes in product export feeds must add the Extra Product Attributes module to their Adobe Commerce project. See [Add tax class, attribute set, and inventory attributes](add-tax-attribute-set-inventory-attributes.md).<!--MDEE-1135-->

![Fix](../assets/fix.svg) Resolved an issue that caused incorrect synchronization of deleted product updates if an error occurred during a full product index. Now, all product deletions are correctly synchronized even if an error occurs during the indexing process. <!--MDEE-1144-->

### 103.4.10 Release

_August 18, 2025_

![Fix](../assets/fix.svg) Fixed an issue where the wrong type (`text` instead of `OBJECT`) was returned for some dynamically created attributes . Now, the correct type information is consistently returned, eliminating the need for manual resyncs or workarounds.<!--MDEE-1131-->

![Fix](../assets/fix.svg) Fixed an issue where product data collection during partial syncs could fail due to errors in the LowStock inventory provider. This fix ensures that product data is reliably exported, and no product IDs are skipped because of LowStock-related errors.<!--MDEE-1132-->

### 103.4.9 Release

_August 13, 2025_

![Fix](../assets/fix.svg) Fixed an issue where product price feeds were not regenerated when a product was deleted, or when the product SKU was changed.<!--MDEE-1125-->

![Fix](../assets/fix.svg) Improved product update processing to ensure that changes are accurately reflected when updating a newly created product with the same SKU as a previously deleted product. Product synchronization now correctly uses updated product IDs, ensuring accurate and reliable data export.<!--MDEE-1126-->

![Fix](../assets/fix.svg) Fixed an issue where the Catalog Service could return outdated variant data for configurable products by ensuring product update events are published after attribute deletions.<!--MDEE-1127-->

### 103.4.8 Release

_August 6, 2025_

![New](../assets/new.svg) Added tier price information to the prices feed. <!--MDEE-1070-->

![Fix](../assets/fix.svg) The Data Exporter extension now correctly exports website-scoped bundle selection prices, ensuring storefront pricing reflects accurate values based on the "Catalog Price Scope" configuration.<!--MDEE-1115-->

![Fix](../assets/fix.svg) Previously, products were synced with an incorrect `lowStock=true` status when using Inventory Management (Multi-source Inventory Management) with threshold configuration. This issue has been fixed to ensure accurate low stock reporting.<!--MDEE-1113-->

### 103.4.7 Release

_July 22, 2025_

![Fix](../assets/fix.svg) Removed obsolete tables that stored category permissions for products. <!--MDEE-1065-->

### 103.4.6 Release

_June 20, 2025_

![Fix](../assets/fix.svg) Export Adobe Commerce downloadable product data using the `ac_downloadable` attribute for use with Adobe Commerce Optimizer. <!--MDEE-1043-->

![Fix](../assets/fix.svg) Critical installation error fix for Adobe Commerce version 2.4.4. <!--MDEE-1074-->

### 103.4.5 Release

_May 27, 2025_

![New](../assets/new.svg) SaaS data export now supports the Adobe Commerce `giftcard` product type. In the data feed, Gift card products are exported as simple products with the product attribute type `ac_giftcard`. <!--MDEE-1042-->

![Fix](../assets/fix.svg) Improved data export error reporting. Logs now include more detailed error messages, including original technical details to make it easier to debug and trace errors. <!--MDEE-1064-->

### 103.4.4 Release

_May 15, 2025_

![New](../assets/new.svg) Added a warning message that displays when the `cleanup-feed` argument is added to the `saas:resync` CLI command. The `--cleanup-feed` option should be used cautiously and only in specific scenarios like after environment cleanup or with the `--dry-run` option. Using it in other cases can lead to data loss and sync issues. <!--MDEE-1047-->

![Fix](../assets/fix.svg) Added the `x-request-id` from the server response for improved traceability. <!--MDEE-1041-->

![Fix](../assets/fix.svg) Fixed an issue where the synchronization status was not saved for the entire feed batch, which led to unnecessary resynchronization. <!--MDEE-1049-->

![Fix](../assets/fix.svg) Fixed an issue where all feeds in the feed batch were skipped during synchronization if one feed contained an error. <!--MDEE-976-->

![Fix](../assets/fix.svg) Added support for dimensions in the category permissions indexer. <!--MDEE-654-->

### 103.4.3 Release

_April 22, 2025_

![Fix](../assets/fix.svg) Resolved an issue where products were skipped during the data export process due to missing EAV attributes. <!--MDEE-970-->

### 103.4.2 Release

_April 16, 2025_

![Fix](../assets/fix.svg) Added the ability to collect entity payloads in the `saas-export.log` when running the test resynchronization using the `saas:resync --dry-run` command with the `EXPORTER_EXTENDED_LOG=1` environment variable. <!--MDEE-1023-->

### 103.4.1 Release

_April 10, 2025_

![Fix](../assets/fix.svg) Added a prefix to QueryXml cache keys to prevent naming conflicts with other modules. <!--MDEE-1019-->

### 103.4.0 Release

_March 31, 2025_

![Fix](../assets/fix.svg) The product overrides feed no longer sends permissions if the product is not assigned to a category.<!--MDEE-449-->

### 103.3.21 Release

_March 11, 2025_

![New](../assets/new.svg) Added functionality to partially synchronize `products`, `productOverrides`, and `productAttributes` feeds based on a specified list of product SKUs. Use the new functionality by adding the `--by-ids` option to the resync CLI command: <!--MDEE-606-->

```shell
bin/magento saas:resync --feed=<FEED_NAME> --by-ids='<SKU1>,<SKU2>,<SKU3>'
```

![Fix](../assets/fix.svg) Reduced potential compatibility issues with PHP 8.4 by addressing deprecated functionality. <!--MDEE-1002-->

### 103.3.20 Release

_February 28, 2025_

![Fix](../assets/fix.svg) Fixed untraceable `BulkException` errors in the `cron.log` by improving messaging for errors related to Catalog Data Export cron job failures.<!--MDEE-966-->

![Fix](../assets/fix.svg) Improved performance of the product re-synchronization process on instances with a high number of store views. <!--MDEE-974-->

### 103.3.19 Release

_February 13, 2025_

![Fix](../assets/fix.svg) Updated the data export extension to improve feeds extensibility. <!--MDEE-936-->

![Fix](../assets/fix.svg) The data export processor now verifies the indexer status before a full resync to avoid accidental data loss in the feed table.

### 103.3.18 Release

_January 28, 2025_

![Fix](../assets/fix.svg) Staging updates for product and category entities are now triggered correctly on Data Export data updates.<!--MDEE-963-->

### 103.3.17 Release

_January 20, 2025_

![Fix](../assets/fix.svg) Added compatibility for PHP 8.4. <!--MDEE-941-->

### 103.3.16 Release

_January 6, 2025_

![Fix](../assets/fix.svg) Option values can be empty for configurable products for multiple store views. <!--MDEE-926-->

### 103.3.15 Release

_December 12, 2024_

![Fix](../assets/fix.svg) Ensured stable operation of integration tests on older configurations. <!--MDEE-869-->

![Fix](../assets/fix.svg) Stop propagating unnecessary attribute options. <!--MDEE-882-->

![Fix](../assets/fix.svg) Fixed the error message sent to the data export log when data serialization fails. <!--MDEE-913-->

![Fix](../assets/fix.svg) Enhanced the reliability of simple product updates with additional test coverage. <!--MDEE-886-->

### 103.3.14 Release

_October 8, 2024_

![Fix](../assets/fix.svg) The exporter indexer now maintains the correct status for dependent indexers. Previously, these indexes were incorrectly invalidated and required additional checks and validation that slowed indexing performance. <!--MDEE-866-->

### 103.3.13 Release

_October 1, 2024_

![Fix](../assets/fix.svg) Improved performance of the data synchronization process by adding a local cache for attribute options data.<!--MDEE-864-->

### 103.3.12 Release

_September 25, 2024_

![Fix](../assets/fix.svg) Resolved an issue that increased synchronization time for simple and virtual products. <!--MDEE-861-->

### 103.3.11 Release

_September 9, 2024_

![Fix](../assets/fix.svg) The data export service now sends special price data for bundle products as a percentage, correcting a previous issue where it was sent as a final price. <!--MDEE-854-->

![Fix](../assets/fix.svg) Updated the monolog implementation for compatibility with Monolog 3. <!--MDEE-858-->

### 103.3.10 Release

_August 26, 2024_

![Fix](../assets/fix.svg) Fixed multiple storeview filtration for the product custom options feed. <!--MDEE-842-->

![Fix](../assets/fix.svg) Invalid feeds are not resubmitted until the feed's hash value has changed.<!--MDEE-848-->

### 103.3.9 Release

_July 22, 2024_

![Fix](../assets/fix.svg) When an entity is deleted, the `deleted` flag is now propagated for the scoping service feeds for website (`scopesWebsite`) and customer group (`scopesCustomerGroup`).<!--MDEE-839-->

### 103.3.8 Release

_July 17, 2024_

![Fix](../assets/fix.svg) Disabled configuration options are no longer exported as active options.<!--MDEE-812-->

![Fix](../assets/fix.svg) Options and values are now updated on a configurable product when changes are made to a child product. <!--MDEE-835-->

![New](../assets/new.svg) Added the ability to include additional system attribute data in the product attributes feed.

### 103.3.7 Release

_June 25, 2024_

![Fix](../assets/fix.svg) Removed unnecessary dependencies from the InventoryDataExporter module.

![Fix](../assets/fix.svg) Changed required versions for inventory modules included in the CatalogInventoryDataExporter module to support Adobe Commerce version 2.4.4.

### 103.3.6 Release

_June 20, 2024_

![Fix](../assets/fix.svg) Fixed deadlocks that occurred during feed reindexing in multi-thread mode. Queries are now separated into Insert and Update operations.

![Fix](../assets/fix.svg) Optimized the Prices query for large catalogs with many websites.

![New](../assets/new.svg) Added retry logic to re-run failed transactions when deadlocks occur.

### 103.3.5 Release

_June 5, 2024_

![Fix](../assets/fix.svg) Set dependency for latest compatible data export version for the SaaS common module.

![Fix](../assets/fix.svg) Replaced `ScopeConfig` instance with `ServiceConfigInterface` to support different service configurations.

### 103.3.4 Release

_May 31, 2024_

![Fix](../assets/fix.svg) Added support for data transfer audit logging by adding a mechanism to dispatch a `data_sent_outside` event each time data is transmitted from the Commerce instance to a Commerce service. <!--MDEE-785-->

### 103.3.3 Release

_May 21, 2024_

![New](../assets/new.svg) SaaS data export now caches Entity-Attribute-Value (EAV) attributes for the attribute metadata query.

![Fix](../assets/fix.svg) Fixed an issue where the `InventoryStockStatus` feed was not saved on retry if product was deleted.

### 103.3.2 Release

_May 14, 2024_

![Fix](../assets/fix.svg) Fixed an issue where the `modifiedAt` field was missing from removed entities feeds.

### 103.3.1 Release

_May 8, 2024_

![Fix](../assets/fix.svg) Fixed an issue that caused an `Invalid Template File` message to appear during products feed reindexing when Page Builder is installed.

### 103.3.0 Release

_April 30, 2024_

![New](../assets/new.svg) Migrated immediate export feed tables to the unified structure:
`id`, `source_entity_id`, `feed_id`, `modified_at`, `is_deleted`, `status`, `feed_data`, `feed_hash`, `errors`

![New](../assets/new.svg) Migrated catalog and inventory feeds to the immediate export solution.

![New](../assets/new.svg) Renamed immediate export feed cron-jobs to `*_feed_resend_failed_items`.

![New](../assets/new.svg) Renamed immediate export feeds, indexer view IDs, and change log tables.

- feed tables (and indexer view IDs):

  - `catalog_data_exporter_products` -> `cde_products_feed`
  - `catalog_data_exporter_product_attributes` -> `cde_product_attributes_feed`
  - `catalog_data_exporter_categories` -> `cde_categories_feed`
  - `catalog_data_exporter_product_prices` -> `cde_product_prices_feed`
  - `catalog_data_exporter_product_variants` -> `cde_product_variants_feed`
  - `inventory_data_exporter_stock_status` -> `inventory_data_exporter_stock_status_feed`

- change log table names - Follows the same naming pattern as the feed tables but change log table names add a `_cl` suffix. For example `catalog_data_exporter_products_cl`-> `cde-products_feed_cl`

If you have custom code that references any of these entities, update the references with the new names to ensure that your code continues to function correctly.

![Fix](../assets/fix.svg) Set `modified_at` field in feed data only for feeds that require it.

![Fix](../assets/fix.svg) Modify the `productAttributes` query to retrieve only product attributes.

### 103.2.6 Release

_April 23, 2024_

![Fix](../assets/fix.svg) Fixed an issue that prevented feeds from being reindexed when tables have a prefix.

### 103.2.5 Release

_April 19, 2024_

![Fix](../assets/fix.svg) Optimized the Price query.

### 103.2.4 Release

_April 12, 2024_

![Fix](../assets/fix.svg) Fixed incorrect Stock status that displayed for a product when Commerce Inventory Management is enabled.

### 103.2.3 Release

_April 3, 2024_

![Fix](../assets/fix.svg) Fixed website level special pricing.

![Fix](../assets/fix.svg) Added mutex for all feeds that are processed.

### 103.2.2 Release

_March 14, 2024_

![Fix](../assets/fix.svg) Improved feeds batching strategy for large catalogs. The batches table is now filled with a limited number of IDs to reduce memory usage.

![Fix](../assets/fix.svg) Eliminated hard dependency of CommerceInventoryDataExporter to MSI modules.

![Fix](../assets/fix.svg) Improved `commerce-data-exporter` logs to collect more information and organize by different exporting stages.

### 103.2.1 Release

_March 5, 2024_

- Released updated version.

### 103.2.0 Release

_February 21, 2024_

- Added multi-thread data sync for products and prices.



