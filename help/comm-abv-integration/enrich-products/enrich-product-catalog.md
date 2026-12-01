---
title: Product Catalog Enrichment
description: Learn how [!DNL Adobe Brand Visibility] enriches product names and descriptions, how to verify the updates in your catalog, and how other ingestion processes interact with them.
feature: Opportunities
autotag-review: '2026-05-15T17:45:51.619Z'
TQID: 'https://experienceleague.adobe.com/5ihGQ8L-37uWsZSDo4TVCUPBPqsqqQ5waGbH3VKPIig'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Adobe Brand Visibility
feature_v2:
  - id: c0713b97-4af8-4c41-b742-5afcc6ced468
    internal-label: Insights
subfeature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
---

# Product catalog enrichment

The product catalog enrichment opportunity finds products whose names and descriptions are too generic, too technical, or too ambiguous for large language models (LLMs) to interpret. [!DNL Adobe Brand Visibility] uses your connected catalog data to generate clearer, intent-rich suggestions.

<!-- TBD (SME): The previous draft said "Catalog Agent uses product data available through Adobe Commerce Optimizer." Confirm whether "Catalog Agent" is a user-facing name worth introducing, and whether the data source is Adobe Commerce Optimizer for all catalog sources. -->

To review and deploy suggestions, see [Enrich product catalog](https://experienceleague.adobe.com/en/docs/brand-visibility/using/dashboards/opportunities/enrich-product-catalog) in the [!DNL Adobe Brand Visibility] documentation. This page explains what happens in your catalog after you deploy.

## Where deployed enrichment goes {#where-enrichment-goes}

| Catalog source | Result |
| --- | --- |
| [!DNL Adobe Commerce] on cloud infrastructure or on-premises, or [!DNL Adobe Commerce as a Cloud Service] | The enriched name and description are applied to the product in the [!DNL Adobe Commerce] catalog. |
| [!DNL Adobe Commerce Optimizer] | The enriched values are stored in the [!DNL Adobe Brand Visibility] layer. The base catalog is unchanged. |
| Third-party commerce platform | The enriched values are stored in the [!DNL Adobe Brand Visibility] layer in [!DNL Adobe Commerce Optimizer]. Your [sync-back integration](../connect-to-abv/third-party/sync-back.md) writes them to your platform. |

## Verify catalog updates {#verify-catalog-updates}

After you deploy an enrichment in [!DNL Adobe Brand Visibility], verify the product in your catalog.

### [!DNL Adobe Commerce] catalog {#verify-commerce}

These steps apply to [!DNL Adobe Commerce] on cloud infrastructure or on-premises and to [!DNL Adobe Commerce as a Cloud Service].

1. Sign in to the [!DNL Adobe Commerce] Admin.
1. Go to **[!UICONTROL Catalog]** > **[!UICONTROL Products]**.
1. Search for the SKU, using filters and the store view selector as needed.
1. Open the product in edit mode.

   The product form shows the enriched product name.

   ![Product name field after [!DNL Adobe Brand Visibility] enrichment](../assets/abv-admin-name.png)

1. Expand **[!UICONTROL Content]** and locate the description field.

   If you deployed description changes, the enriched description appears.

   ![Description field after [!DNL Adobe Brand Visibility] enrichment](../assets/abv-admin-description.png)

To keep a manually entered value instead of the enrichment, select **[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Product Name]** or **[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Description]**.

### [!DNL Adobe Commerce Optimizer] {#verify-optimizer}

Read the product through a catalog view that includes the [!DNL Adobe Brand Visibility] layer. The response returns the base catalog with the enriched name and description merged in. For an example query, see [Read the enriched product](../connect-to-abv/third-party/sync-back.md#build-sync-back-app).

<!-- TBD (SME): Add steps for viewing the Adobe Brand Visibility layer in the Adobe Commerce Optimizer user interface. The previous draft had a placeholder copy of the Commerce Admin steps here. -->

### Third-party commerce platform {#verify-third-party}

1. Verify the enriched values in [!DNL Adobe Commerce Optimizer], as described in the previous section.
1. Confirm that your sync-back integration received the catalog event and wrote the enriched values to the field you chose on your platform.

### Storefront {#verify-storefront}

Search for the SKU on your storefront and open its product detail page. Confirm that the name and description match the approved enrichment. Also check downstream channels that use the same catalog fields.

## Roll back an enrichment {#rollback}

Roll back the enrichment in [!DNL Adobe Brand Visibility].

- **[!DNL Adobe Commerce Optimizer] and third-party:** [!DNL Adobe Commerce Optimizer] removes the layer value, so the catalog view returns the original base value. For a third-party platform, your sync-back integration writes the original value back. See [Handle rollback](../connect-to-abv/third-party/sync-back.md#handle-rollback).
- **[!DNL Adobe Commerce] on cloud infrastructure or on-premises, or [!DNL Adobe Commerce as a Cloud Service]:** <!-- TBD (SME): Describe what happens to the product fields in the Commerce catalog on rollback. -->

## Catalog overrides and ingestion {#overrides-ingestion}

For an [!DNL Adobe Commerce] catalog, other processes, such as REST API calls, CSV imports, PIM feeds, and manual edits in the Admin, can update the same product fields as [!DNL Adobe Brand Visibility].

| What happens | Result |
| --- | --- |
| An external process sends the value that existed **before** deployment | The value deployed through [!DNL Adobe Brand Visibility] stays in effect. The opportunity is not reverted automatically. |
| An external process sends a **new** value | [!DNL Adobe Commerce] accepts the new value. [!DNL Adobe Brand Visibility] typically marks the opportunity as **[!UICONTROL Stale]**. |
| Someone edits the value manually in the Admin | The Admin value takes precedence. [!DNL Adobe Brand Visibility] marks the opportunity as **[!UICONTROL Stale]**. When analysis runs again, you can re-baseline the opportunity or accept a new suggestion. |

<!-- TBD (SME): The previous draft said the deployed value stays in effect "according to the integration rules." Confirm the rule (for example, whether ingestion of the original value is ignored only when it exactly matches the pre-deployment value). -->

## Best practices {#best-practices}

- Document which system owns product names and descriptions to prevent conflicts with PIM or feed jobs.
- Coordinate bulk deployments with SEO and brand teams.
- Re-sync or re-analyze after major catalog imports so that opportunities reflect the current catalog.

## Try it in the demo {#demo}

See the product catalog enrichment opportunity in the [Frescopa demo environment](https://play.llmo.now/org/demo-org/opportunities/commerce-product-catalog-enrichment/e5f2a854-7477-421c-820f-74d5dd595647?siteId=9ae8877a-bbf3-407d-9adb-d6a72ce3c5e3).

<!-- TBD: Confirm that the play.llmo.now demo link is intended for public documentation. -->
