---
title: AEM Assets Integration release notes
description: Review the release notes for information about all AEM Assets Integration releases.
feature: CMS, Media, Release Notes
exl-id: 0d639565-812f-481a-afd6-6e6fa54ed70e
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
  - id: 4ca54350-01cb-5b22-8966-5f2873dc6d90
    internal-label: Media
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# AEM Assets Integration release notes

These release notes describe all releases for the AEM Assets Integration and include:

![New](../assets/new.svg) New features
![Fixed issue](../assets/fix.svg) Fixes and improvements
![Known issue](../assets/bug.svg) Known issues

For feature changes and fixes released outside of the regular feature release version, review the _Hosted service updates_ sections.

Learn more about upcoming releases, product support, and which Adobe Commerce versions support the AEM Assets Integration extension, see the Adobe Commerce [Release schedule](https://experienceleague.adobe.com/en/docs/commerce-operations/release/planning/schedule) and [Product Availability](https://experienceleague.adobe.com/en/docs/commerce-operations/release/product-availability) topics.

## Hosted service updates

These release notes describe feature changes and fixes that occurred and were released outside of the regular feature releases for the hosted service.

+++Hosted service updates

_September 11, 2025_

![New issue](../assets/new.svg) Updated the [custom automatic matching](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank} endpoints with a new `asset_matches` attribute.

_February 11, 2025_

![New issue](../assets/new.svg) Now, merchants can synchronize images for products and categories.

+++

## v1.4.13

_December 14, 2026_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.6 and later releases.

![Fixed issue](../assets/fix.svg)<!-- Issue ACAP-1368 --> Fixed an issue where deleting an image from [!DNL AEM Assets] did not remove it from [!DNL Catalog Service] if the image had no assigned image role. These deletions now sync to [!DNL Catalog Service], so the image no longer appears on the storefront.

## v1.4.12

_October 28, 2026_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.6 and later releases.

![Fixed issue](../assets/fix.svg)<!-- Issue ACAP-1335 --> Fixed category image handling when switching visualization ownership between Adobe Commerce and AEM Assets. AEM asset selections are now stored in a dedicated `asset_role_image` attribute, preserving them when ownership changes. Category image reads and exports use the AEM asset-role value when AEM Assets owns visualization, including store-view-specific values during export. Existing HTTP/HTTPS AEM asset delivery URLs in the category `image` attribute are migrated to the new attribute without overwriting existing asset-role values.

![Fixed issue](../assets/fix.svg)<!-- Issue ACAP-2180 --> Corrected the category GraphQL `asset_role_image` field to return `null` when Adobe Commerce owns visualization and the category asset-role value when AEM Assets owns visualization.

![Fixed issue](../assets/fix.svg)<!-- Issue ACAP-2180 --> Fixed an issue where AEM asset roles were not exported correctly in the product feed. Now, AEM asset roles are exported correctly.

![Fixed issue](../assets/fix.svg)<!-- Issue ACAP-1338 --> Updated package dependencies, including restoring explicit requirements for Adobe IMS, Commerce eventing, and Services ID packages and removing the explicit `magento/framework` requirement.

## v1.4.9

_October 7, 2026_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![Fixed issue](../assets/fix.svg)<!-- Issue CCSAAS-5562 --> Fixed an intermittent issue where creating a category in the Admin displayed a `Deprecated Functionality` error because `null` was used as an array offset. Now, the **New Category** form loads without the deprecation notice, and categories can be created successfully.

## v1.4.8

_October 5, 2026_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![Fixed issue](../assets/fix.svg)<!-- Issue ACAP-1339 --> Fixed an issue where category images from AEM Assets were not exported to the catalog or returned in GraphQL responses when AEM Assets was the Visualization Owner. To export the image, reassign the AEM asset to the category after applying the fix.

## v1.4.7

_September 18, 2026_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![Fixed issue](../assets/fix.svg)<!-- Issue ACAP-1317 --> Fixed an issue where saving the **[!UICONTROL AEM Assets Integration]** configuration, including its `workspace.json` upload, with the `Commerce Async Config Save` (introduced in Adobe Commerce 2.4.7) enabled, failed to register or update the tenant with ARES. The configuration appeared to save successfully, but the App Builder OAuth values remained unchanged. Uploaded credentials are now processed correctly by the asynchronous consumer.

>[!IMPORTANT]
>
>If you use a custom matcher with Async Config Save enabled, re-upload your `workspace.json` file after upgrading. For instructions, see [Async Config Save](synchronize/custom-match.md#async-config-save).

## v1.4.6

_September 8, 2026_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![New issue](../assets/new.svg)<!-- Issue ACAP-1272 --> Custom AEM image roles are now retained during synchronization. Custom values in the AEM `commerce:roles` metadata field are ingested and mapped to Commerce product media-gallery data, in addition to the four standard roles (`image`, `small_image`, `thumbnail`, and `swatch_image`). For details, see [Custom automatic matching](synchronize/custom-match.md).

![New issue](../assets/new.svg)<!-- Issue ACAP-1272 --> Adobe Commerce can now check for AEM Assets Integration extension updates asynchronously and notify administrators in the Admin when a new version is available. Administrators can also run a manual check using `bin/magento aem:assets:check-update`. For details, see [Check for extension updates](get-started/check-for-updates.md).

## v1.4.5

_August 3, 2026_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![Fixed issue](../assets/fix.svg)<!-- Issue ACAP-1321 --> Fixed a backward-compatibility issue with store-view asset visibility. Existing asset synchronization requests that don't specify hidden store views continue to work without changes.

## v1.4.4

_July 30, 2026_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![New issue](../assets/new.svg) Now, merchants can hide specific store views for an AEM asset. When AEM Assets marks an image as hidden for one or more store views, Commerce excludes that image from the storefront on those store views. The Admin product media gallery now includes a **[!UICONTROL Store View Visibility]** field that shows which store views hide the image. <!-- Issue ACAP-1308 -->

![Fixed issue](../assets/fix.svg) Fixed an issue where the Page Builder integration package incorrectly required the `magento/module-page-builder` package, preventing the package from being installed independently.

## v1.4.2

_July 10, 2026_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![Fixed issue](../assets/fix.svg) Fixed an issue where asset role attributes (image, small image, thumbnail, and swatch image) could accumulate empty store-view-level values, causing images to appear missing on non-default store views. Now, these attributes are global in scope, and existing empty store-view rows are removed so that images inherit correctly from the default store view. <!-- Issue ACCS-1401 -->

## v1.4.1

_June 15, 2026_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![Fixed issue](../assets/fix.svg) Fixed an issue where the **[!UICONTROL OBSERVABILITY]** section header was missing from the Admin **[!UICONTROL System]** menu when the AEM Assets integration was enabled, leaving the **[!UICONTROL Subscription List]** link displayed without its heading. <!-- Issue ACAP-1302 -->

![Fixed issue](../assets/fix.svg) Fixed an issue where saving the AEM Assets integration configuration displayed a raw PHP warning instead of a clear message on instances where Dynamic Media Open API is not enabled. A clear, generic error message now appears. <!-- ACAP-1298 -->

## v1.4.0

_June 12, 2026_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![New issue](../assets/new.svg)<!-- Issue ACAP-1101 --> Improved overall stability and events processing performance through batched asset update calls.

## v1.3.7

_June 2, 2026_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![New issue](../assets/new.svg)<!-- Issue ACAP-1246 --> The Commerce Admin includes an asset-centric [!UICONTROL Sync Status] list to search, filter, sort, and review synchronized AEM Assets by asset attributes instead of product associations. See [View AEM Assets sync status](get-started/sync-status.md){target=_blank}.

## v1.3.6

_May 14, 2026_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![New issue](../assets/new.svg)<!-- Issue ACAP-1268 --> When images or assets are imported from AEM into a Commerce product media gallery, alt text is now carried over as part of the sync. Alt text can be set per store view in AEM Assets. See [Localized alt text in AEM Assets metadata](metadata.md#localized-alt-text-in-aem-assets-metadata){target=_blank}.

## v1.3.5

_April 1, 2026_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![Fixed issue](../assets/fix.svg)<!-- Issue ACAP-1223 --> Fixed an issue where duplicate sets of product image roles appeared in the Admin for configurable products.

![Fixed issue](../assets/fix.svg)<!-- Issue CCSAAS-4769 --> Fixed an issue in `UpdateAssetImageRolesDataPatch` that caused an integrity constraint violation during upgrades or data patches.

## v1.3.4

_March 11, 2026_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![New issue](../assets/new.svg)<!-- Issue PAY-1041 --> Added support for Adobe Commerce 2.4.9-beta1 and PHP 8.5.

![New issue](../assets/new.svg)<!-- Issue ACCS-169 --> The **[!UICONTROL Program ID]**, **[!UICONTROL Environment ID]**, and [**[!UICONTROL Domain mapping]**](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/implementing/using-cloud-manager/domain-mappings/add-domain-mapping){target=_blank} fields now auto-populate as dropdowns based on the [user's IMS session](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/get-started/permissions#user-permissions-and-ims){target=_blank}.

## v1.2.14

_February 13, 2026_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![Fixed issue](../assets/fix.svg)<!-- Issue ACCS-171 --> Fixed a [custom matcher](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/synchronize/custom-match) issue where the runtime actions dropdown showed unsaved workspace data after page reload.

## v1.2.13

_February 10, 2026_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![New issue](../assets/new.svg)<!-- Issue ACCS-171 --> Added an **[!UICONTROL Adobe I/O Workspace Configuration]** field that simplifies the [custom matching](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank} setup. Merchants can now upload their App Builder `workspace.json` file to automatically populate OAuth credentials and runtime action endpoints.

## v1.2.12

_January 29, 2026_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![Fixed issue](../assets/fix.svg)<!-- Issue ACAP-1206 --> Fixed an issue where stale `no_selection` values in custom attributes for asset roles were not removed during asset sync, causing some images to not display correctly in Edge Delivery Services.

## v1.2.11

_January 15, 2026_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![Fixed issue](../assets/fix.svg)<!-- Issue ACAP-1180 --> Improved the product edit page by hiding file size and dimensions for AEM assets since they are dynamically optimized by CDN. Now, pages prerender correctly when the AEM Assets integration is enabled.

## v1.2.10

_January 12, 2026_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![Fixed issue](../assets/fix.svg)<!-- Issue ACAP-1178 --> Fixed an issue where product custom attributes could not be updated via REST API when the product had an image and the AEM Assets integration was enabled. Now, product custom attributes update correctly via REST API.

![Fixed issue](../assets/fix.svg)<!-- Issue ACAP-1172 --> Fixed an issue where hidden product images were not displayed as hidden in the Admin UI on the product edit page. Now, image visibility status displays correctly.

![Fixed issue](../assets/fix.svg)<!-- Issue ACAP-1170 --> Fixed an issue where product images from AEM Assets were not synchronized to Adobe Commerce due to a deserialization error. Now, all image attributes (`image`, `small_image`, and `swatch_image`) synchronize correctly.

## v1.2.7

_November 6, 2025_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![Fixed issue](../assets/fix.svg)<!-- Issue ACAP-1169 --> Fixed an issue where product thumbnail images were displayed inconsistently after enabling the AEM Assets integration on the **Mini Cart**, **Cart**, and **Checkout** pages. Now, product images render consistently across all pages, even after refreshing the page.

## v1.2.6

_October 24, 2025_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![Fixed issue](../assets/fix.svg)<!-- Issue ACAP-1163 --> Resolved an issue where consecutive bulk product update requests could leave the status tracking flag stuck preventing subsequent updates from processing correctly. Now, status is reset even if an error occurs.

## v1.2.5

_October 22, 2025_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![Fixed issue](../assets/fix.svg)<!-- Issue ACAP-1161 --> Fixed an issue where updating the position of an existing image mapping in the Adobe Commerce Admin resulted in a PHP type error.

## v1.2.4

_October 17, 2025_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![Fixed issue](../assets/fix.svg)<!-- Issue ACAP-1155 --> Improved overall stability of custom attributes. Custom attributes now update correctly when using asynchronous APIs.

![Fixed issue](../assets/fix.svg)<!-- Issue ACAP-1074 --> Now, the [product-asset synchronization](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/site-store/store-urls#configure-the-base-url){target=_blank} does not fail when a base link URL is defined.

## v1.2.3

_October 2, 2025_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![Fixed issue](../assets/fix.svg)<!-- Issue ACAP-1135 --> Fixed an issue with updating product attributes. Product attributes now update as expected, and an appropriate error is returned instead of a 200 response when updates fail.

## v1.2.2

_September 18, 2025_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![Fixed issue](../assets/fix.svg)<!-- Issue ACAP-1110 --> Improved overall image stability on mini cart, cart, and checkout pages. Images on these pages now load properly.

## v1.2.0

_August 7, 2025_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![New issue](../assets/new.svg)<!-- Issue ACAP-1018 --> Now, merchants can choose the source for image and media assets by selecting a [Visualization Owner](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/get-started/setup-synchronization){target=_blank} when configuring the Assets integration from the Admin.

![New issue](../assets/new.svg)<!-- Issue ACAP-1078 --> Updated the [custom automatic matching](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank} endpoints with a new `asset_matches` attribute. This change allows you to implement your own matching logic to return all assets associated with a specific `productSku`.

## v1.1.2

_June 11, 2025_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![New issue](../assets/new.svg)<!-- Issue ACAP-1041 --> Added support for Adobe Commerce 2.4.8 and PHP 8.4.

## v1.1.0

_April 23, 2025_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![New issue](../assets/new.svg)<!-- Issue ACAP-955 --> Now, a [Custom Domain URL](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/get-started/setup-synchronization#optional-configure-the-custom-domain-url) can be used instead of the AEM Delivery URL. If a merchant sets a **Custom Domain Name** in their AEM dashboard, it is necessary to add this **Custom Domain URL** in Commerce.

![Fixed issue](../assets/fix.svg)<!-- Issue ACAP-987 --> Improved overall logs for AEM Assets synchronization processes.

## v1.0.22

_March 12, 2025_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![New issue](../assets/new.svg)<!-- Issue ACAP-xx --> Now, the [Assets selector IMS Client ID](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/get-started/setup-synchronization) is required by the Assets Selector to enable mapping AEM Assets images with product categories and Page Builder generated content.

## v1.0.20

_February 11, 2025_

[!BADGE Supported]{type=Informative tooltip="Supported"} Adobe Commerce version 2.4.5 and later releases.

![New](../assets/new.svg)<!-- Issue ACAP-xx --> General availability release. 
