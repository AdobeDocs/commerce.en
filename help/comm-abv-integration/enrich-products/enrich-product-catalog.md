---
title: Product Catalog Enrichment
description: Learn how [!DNL Adobe Brand Visibility] enriches product names and descriptions from Adobe Commerce Cloud or on-premises or third-party catalogs connected through [!DNL Adobe Commerce Optimizer].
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

# Enrich Product Catalog

The Product Catalog Enrichment opportunity identifies products in the catalog connected to [!DNL Adobe Brand Visibility] where names and descriptions are too generic, too technical, or too ambiguous for large language models (LLMs) to interpret. Catalog Agent uses product data available through [!DNL Adobe Commerce Optimizer] to generate clearer, intent-rich suggestions. When you deploy an enrichment, it is applied to an [!DNL Adobe Commerce Cloud] or on-premises catalog or stored in [!DNL Adobe Commerce Optimizer] for a third-party commerce platform to retrieve and synchronize.

See the [[!DNL Adobe Brand Visibility]](https://experienceleague.adobe.com/en/docs/brand-visibility/using/dashboards/opportunities/enrich-product-catalog) documentation to learn more about the catalog enrichment opportunity. In that documentation, you learn how to navigate the [!DNL Brand Visibility] interface and how to review and deploy approved optimizations. When you deploy those optimizations to your Commerce catalog, this documentation will show how you can view the optimizations, edit them if needed, and publish them to your storefront.

## Verify catalog updates {#verify-catalog-updates}

After you deploy an enrichment Adobe Brand Visibility, you return to your Commerce instance to verify the product in the connected catalog. For a [third-party catalog](../third-party-commerce.md), confirm that your integration retrieved the optimized data from [!DNL Adobe Commerce Optimizer] and synchronized it to your commerce platform.

### Verify an Adobe Commerce on Cloud catalog

1. Sign in to the [!DNL Adobe Commerce Cloud] or on-premises Admin.
1. Go to **[!UICONTROL Catalog]** > **[!UICONTROL Products]**.
1. Search for the SKU, using filters and the store view selector as needed.
1. Open the product in edit mode.

   The product form shows the enriched product name.

   ![Product name field after [!DNL Adobe Brand Visibility] enrichment](../assets/abv-admin-name.png)

1. If you want to keep a manually entered name, select **[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Product Name]**.
1. Expand **[!UICONTROL Content]** and locate the description field.

   The enriched description appears if you deployed description changes.

   ![Description field after [!DNL Adobe Brand Visibility] enrichment](../assets/abv-admin-description.png)

1. If you want to keep a manually entered description, select **[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Description]**.

### Verify an Adobe Commerce Optimizer catalog

Catalog updates in Commerce Optimizer are surfaced as layers in the catalog layer section.

THIS WHOLE SECTION NEEDS UPDATING FOR ACO


1. Sign in to the [!DNL Adobe Commerce Cloud] or on-premises Admin.
1. Go to **[!UICONTROL Catalog]** > **[!UICONTROL Products]**.
1. Search for the SKU, using filters and the store view selector as needed.
1. Open the product in edit mode.

   The product form shows the enriched product name.

   ![Product name field after [!DNL Adobe Brand Visibility] enrichment](../assets/abv-admin-name.png)

1. If you want to keep a manually entered name, select **[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Product Name]**.
1. Expand **[!UICONTROL Content]** and locate the description field.

   The enriched description appears if you deployed description changes.

   ![Description field after [!DNL Adobe Brand Visibility] enrichment](../assets/abv-admin-description.png)

1. If you want to keep a manually entered description, select **[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Description]**.

### Verify storefront updates

Search for the SKU on your storefront and open its product detail page. Confirm that the name and description match the approved enrichment. Also verify downstream channels that use the same catalog attributes.

## Catalog overrides and ingestion {#overrides-ingestion}

When [!DNL Adobe Commerce Cloud] or on-premises is the catalog source, other ingestion systems, such as REST API calls, CSV imports, and PIM feeds, can update the same product fields as [!DNL Adobe Brand Visibility].

### Ingestion sends the original value

If an external process sends the name or description that existed before deployment, the value deployed through [!DNL Adobe Brand Visibility] remains in effect for that field according to the integration rules. The opportunity might not revert automatically.

### Ingestion sends a new value

If an external process sends a new name or description, [!DNL Adobe Commerce] accepts that value. [!DNL Adobe Brand Visibility] typically marks the related opportunity as *Stale* because the live catalog no longer matches the suggestion context.

### Manual overrides in Admin {#manual-override-in-the-admin}

If you manually edit the product name or description in Admin, the Admin value takes precedence for that change. [!DNL Adobe Brand Visibility] marks the opportunity as *Stale*. If analysis runs again, you can re-baseline the opportunity or accept a new suggestion.

## Catalog enrichment best practices

- Document system ownership for product names and descriptions to prevent conflicts with PIM or feed jobs.
- Coordinate bulk deployments with SEO and brand teams.
- Re-sync or re-analyze after major catalog imports so that opportunities reflect the current catalog state.

## Try it in the demo

See the Enrich Product Catalog opportunity in action using the Frescopa demo environment.

[View Enrich Product Catalog in the Frescopa demo](https://play.llmo.now/org/demo-org/opportunities/commerce-product-catalog-enrichment/e5f2a854-7477-421c-820f-74d5dd595647?siteId=9ae8877a-bbf3-407d-9adb-d6a72ce3c5e3)
