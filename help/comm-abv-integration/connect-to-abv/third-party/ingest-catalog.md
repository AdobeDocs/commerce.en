---
title: "Step 1: Ingest the Catalog"
description: Build or deploy an ingestion application that sends a third-party commerce catalog to [!DNL Adobe Commerce Optimizer], then create a catalog view.
role: Developer
recommendations: noCatalog
---
# Step 1: Ingest the catalog

Build or deploy an ingestion application in [!DNL Adobe App Builder] that reads product data from your platform and sends it to [!DNL Adobe Commerce Optimizer]. Then create a catalog view that [!DNL Adobe Brand Visibility] and your sync-back application use to read the catalog.

Before you start, [prepare your catalog data](prepare-catalog-data.md).

![Catalog ingestion application pattern](../../assets/third-party-commerce-ingestion-app.png){width="100%" zoomable="yes"}

## Choose your approach {#choose-approach}

| Your platform | Approach |
| --- | --- |
| [!DNL Salesforce B2C Commerce] | Use the [!DNL Adobe Commerce Optimizer] SFCC Starter Kit ([Github](https://github.com/adobe-commerce/aco-sfcc-starter-kit)) and the [!DNL Adobe Commerce Optimizer] SFCC cartridge ([Github](https://github.com/adobe-commerce/aco-sfcc-cartridges)), both available on GitHub. |
| [!DNL SAP Commerce] | A prebuilt connector is planned for early December 2026. |
| Any other platform | Build your own ingestion application in App Builder with the [!DNL Adobe Commerce Optimizer] SDK. Use the SFCC Starter Kit as a reference. |

<!-- TBD: Add GitHub links for the SFCC Starter Kit and cartridge, and the SAP Commerce connector link when available. -->

## Build an ingestion application {#build-ingestion-app}

1. **Configure the SDK.** Use the TypeScript SDK (`@adobe-commerce/aco-ts-sdk`) or the Java SDK. Configure the client with your credential, tenant ID, region, and environment. The SDK provides create, update, and delete methods for products, product metadata, categories, price books, and prices.
1. **Map your data.** Map platform data to the [!DNL Adobe Commerce Optimizer] schema, including fields, custom attributes, image roles, variants and `variantReferenceId`, category routes, and locales. Keep the mapping in one place in your code so it is easy to update.
1. **Send entities in order:** attribute metadata, categories, products, price books, and prices.
1. **Implement sync modes.** Most ingestion applications provide three:

   | Mode | Use it to |
   | --- | --- |
   | Full sync | Load the entire catalog the first time, or rebuild it. |
   | Delta sync | Send only what changed since the last run. Schedule it with an App Builder alarm trigger, matched to how often your catalog changes. The Salesforce reference runs hourly at 15 minutes past the hour. |
   | On-demand sync | Send a specific list of SKUs, for testing and fixes. |

1. **Detect changes for delta sync.** Use last-modified timestamps, a change-tracking job, an export file, or webhooks. The Salesforce reference uses a cartridge that tracks changed objects and exposes them through a custom API.

## Verify ingestion {#verify-ingestion}

1. In [!DNL Adobe Commerce Optimizer], go to **[!UICONTROL Store setup]** > **[!UICONTROL Data Sync]**.
1. Select the catalog source (locale) that you sent.
1. Check the total number of products and the products received recently.
1. Search for a SKU and open its JSON data to confirm that the fields and attributes arrived as expected.

## Create a catalog view {#create-catalog-view}

In the [!DNL Adobe Commerce Optimizer] user interface, create a catalog view for the catalog source that you sent. Include the [!DNL Adobe Brand Visibility] layer so that reading a product through the view returns the enriched name and description.

Note the catalog view ID. You need it in Step 2 and Step 3.

## Next step {#next-step}

[Step 2: Sync enriched data back](sync-back.md)
