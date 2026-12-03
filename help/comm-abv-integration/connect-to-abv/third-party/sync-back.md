---
title: "Step 2: Sync Enriched Data Back"
description: Build a sync-back application that listens for [!DNL Adobe Commerce Optimizer] catalog events and writes enriched product names and descriptions to your third-party platform.
role: Developer
recommendations: noCatalog
---
# Step 2: Sync enriched data back

When you approve catalog enrichment in [!DNL Adobe Brand Visibility], it is written to [!DNL Adobe Commerce Optimizer] in a layer named [!DNL Adobe Brand Visibility]. Your base catalog is unchanged. A sync-back application, an [!DNL Adobe I/O Runtime] action in [!DNL Adobe App Builder], listens for catalog events, reads the enriched product, and writes changed fields to your platform.

![Catalog sync-back application pattern](../../assets/third-party-commerce-sync-back-app.png){width="100%" zoomable="yes"}

## Decide where enriched data goes {#decide-destination}

Answer these questions before you build:

| Question | Why it matters |
| --- | --- |
| Which field receives the enriched description? | Many platforms have short, long, and meta descriptions. Choose the field that your storefront displays on the product page. |
| How are locales stored, and does an update replace or merge them? | Determines whether you must send back all locales on every write. |

## Build the sync-back application {#build-sync-back-app}

1. **Subscribe to catalog events.** In your [!DNL Adobe Developer Console] project, in the same workspace as your Runtime action, add an event registration:

   - Event provider: `Commerce SaaS Catalog Events`
   - Event: `Product Events ACO/CCDM` (`com.adobe.commerce.storefront.events.product.ccdm`)
   - Delivery method: Runtime action that points to your sync-back action

   The event is a notification only. It identifies the SKU, catalog source, and type of change, but does not contain product content.

1. **Filter events.** The feed covers every product change on your tenant, not only enrichment. Process an event only when `instanceId` matches your tenant ID and the layer is [!DNL Adobe Brand Visibility]. Ignore all others.

1. **Read the enriched product.** Query the [!DNL Adobe Commerce Optimizer] Merchandising GraphQL API through your catalog view. The `AC-View-ID` header selects the view, which determines the locale and layers returned:

   ```http
   POST https://<region>[-sandbox].api.commerce.adobe.com/<tenantId>/graphql
   Content-Type: application/json
   AC-View-ID: <catalog-view-id>

   {"query": "query { products(skus: [\"<sku>\"]) { sku name description } }"}
   ```

1. **Map, compare, and write.**

   - Map the [!DNL Adobe Commerce Optimizer] locale and fields to the platform locale and fields you chose.
   - Read the current values from your platform. Write only fields that differ. If nothing differs, do nothing.
   - Write only the affected locale. If your platform API replaces an entire localized field on update, send back every other locale value unchanged so they are not deleted.
   - Escape or format the text as your platform expects, such as HTML in description fields.

## Handle rollback {#handle-rollback}

When you roll back enrichment in [!DNL Adobe Brand Visibility], [!DNL Adobe Commerce Optimizer] removes the layer and sends a delete event. Treat it like an update: read the product through the catalog view again, which now returns your original base values, and write those values back.

## Next step {#next-step}

[Step 3: Connect [!DNL Adobe Commerce Optimizer] to [!DNL Adobe Brand Visibility]](../optimizer.md)
