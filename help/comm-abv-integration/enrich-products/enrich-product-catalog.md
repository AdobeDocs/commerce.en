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

LLMs attempt to connect product attributes to real-world value, use cases, and shopper intent. When product names and descriptions fail to communicate that value clearly, your products are less likely to be cited, recommended, or surfaced in AI-driven discovery. That is because, AI agents reason through relationships, not raw data fields. A product listing with a name like "Coffee Grinder X200" and a description listing technical specs (motor wattage, grind settings etc.) gives an LLM very little to work with when a shopper asks for 'the best espresso grinder for a home barista'.

The Product Catalog Enrichment opportunity identifies products in the catalog connected to [!DNL Adobe Brand Visibility] where names and descriptions are too generic, too technical, or too ambiguous for large language models (LLMs) to interpret. Catalog Agent uses product data available through [!DNL Adobe Commerce Optimizer] to generate clearer, intent-rich suggestions. When you deploy an enrichment, it is applied to an [!DNL Adobe Commerce Cloud] or on-premises catalog or stored in [!DNL Adobe Commerce Optimizer] for a third-party commerce platform to retrieve and synchronize.

The opportunity displays this type-specific metric:

- **URLs** — A list of Product Detail Pages (products in your catalog) that have been evaluated for enrichment quality.

Both enrichment types also show Agentic Traffic. For its definition, see [opportunity metrics](./overview.md#understand-opportunity-metrics). For the shared suggestion views, see [suggestion states](./overview.md#understand-suggestion-states).

>[!NOTE]
>
>This opportunity is currently in beta. Contact your Account Manager to confirm access for your catalog integration.

## How it works

Catalog Agent reads product data available through [!DNL Adobe Commerce Optimizer] and analyzes each SKU, including its technical attributes, category context, variants, and existing name and description. It identifies products where the current name or description fails to communicate shopper-relevant value, then generates an alternative that translates technical details into clear, intent-aligned language.

For example, a product named *"Coffee Grinder X200"* with a description listing "18 grind settings, 450W motor" may be enriched to explain that 'The X200 delivers café-level espresso consistency because its 18-step grind system pairs with a high-torque motor for repeatable results at home'. Attributes like price and inventory are intentionally excluded from enrichment — the Catalog Agent focuses on value-driving attributes that explain what the product is, how it is used and why it matters to a shopper.

Products with enrichment suggestions are surfaced in the **URLs with suggestions** table, prioritized by enrichment impact. For each identified product, [!DNL Adobe Brand Visibility] provides:

- **Current Name** — The existing product name in the connected catalog.
- **Updated Name** — The AI-generated, value-driven product name that communicates shopper-relevant context and intent to LLMs.
- **Current Description** — The existing product description in the connected catalog.
- **Suggested Description** -  The AI-generated description that translates your product's technical attributes into a narrative that helps LLMs understand what the product is, the narrative value, and why it matters.

## Products with suggestions

The **URLs with suggestions** table lists all products with enrichment opportunities. For each product you can:

- **Expand the row** to view the AI Analysis and the proposed enrichment.
- **Edit** the proposed product name or description before applying, to align with your brand voice and merchandising guidelines.
- **Deploy the Optimization** for the products you want to enrich. The update is applied to the connected [!DNL Adobe Commerce Cloud] or on-premises catalog or stored in [!DNL Adobe Commerce Optimizer] for a third-party platform to retrieve.
- **Mark as Fixed** once the enrichment has been reviewed and applied.
- **Ignore** suggestions that are not relevant to your catalog strategy.

Suggestions use the shared **[!UICONTROL Current Suggestions]**, **[!UICONTROL Fixed Suggestions]**, and **[!UICONTROL Ignored Suggestions]** views described in the [Commerce enrichment overview](./overview.md#understand-suggestion-states). After deployment, a catalog enrichment moves to **[!UICONTROL Fixed Suggestions]** with an **[!UICONTROL Applied]** status. You can roll back an applied enrichment to restore the original product name and description in the connected catalog workflow.

## Deploying the optimization

After you review and optionally edit suggestions, click **Deploy Optimizations** to apply the updated product name and description. For an [!DNL Adobe Commerce Cloud] or on-premises catalog, the updates are applied to Commerce. For a third-party catalog, [!DNL Adobe Commerce Optimizer] stores the updates for your platform to retrieve. A confirmation dialog shows the selected products and proposed changes, and a results screen reports which products were updated.

When enrichments reach your source catalog, channels that use those product fields can display the updated names and descriptions. For a third-party catalog, this happens after your platform retrieves the updates from [!DNL Adobe Commerce Optimizer] and synchronizes them.

>[!NOTE]
>
>Catalog Enrichment requires a catalog connection to [!DNL Adobe Brand Visibility]. For a third-party catalog, configure the feed to [!DNL Adobe Commerce Optimizer] and the integration that retrieves deployed updates. See the [integration overview](../overview.md).

## Verify catalog updates {#verify-catalog-updates}

After you deploy an enrichment, verify the product in the connected catalog. For a third-party catalog, confirm that your integration retrieved the optimized data from [!DNL Adobe Commerce Optimizer] and synchronized it to your commerce platform.

### Verify an Adobe Commerce Cloud catalog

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

## Frequently asked questions

**Why do generic product names and descriptions hurt AI discoverability?**

LLMs do not match products to shopper queries by looking for keyword overlap. They reason about relationships, connecting what a shopper intends to find with what a product actually does, who it is for, and how it compares to alternatives. A product name or description that lists technical specifications without communicating real-world value gives an LLM very little context to work with. The result is that your product is less likely to be cited when a shopper asks a relevant question, even if your product is the best match for their need.

**Which product attributes does the Catalog Agent use to generate enrichments?**

Catalog Agent uses value-driving attributes in the catalog data available through [!DNL Adobe Commerce Optimizer] to help LLMs understand what a product is, how it is used, and why it matters. These attributes include product features, use cases, material properties, category context, and compatibility details. Price and inventory are excluded because they do not contribute to semantic product understanding and can change frequently.

**Can I edit the AI-generated enrichment before applying it?**

Yes. Every suggestion includes an editable preview of the proposed product name and description. You can modify the enrichment to align with your brand voice, correct any inaccuracies or incorporate additional context before applying it to your catalog.

**Will the enrichment change what human visitors see on my storefront?**

Yes. Catalog enrichments update product names and descriptions for human visitors as well as AI agents. With an [!DNL Adobe Commerce Cloud] or on-premises catalog, the updates are applied to Commerce. With a third-party catalog, visitors see the updates after your platform retrieves them from [!DNL Adobe Commerce Optimizer] and synchronizes them.

**What happens across my other sales channels when I apply an enrichment?**

Channels that read from the source catalog can use the updated product data after synchronization. For a third-party catalog, configure your platform to retrieve the optimized values from [!DNL Adobe Commerce Optimizer] before expecting them to propagate to storefronts, advertising feeds, or other channels.

**Can I roll back an enrichment if I am not satisfied with the result?**

Yes. You can roll back applied enrichments from the Fixed Suggestions view. For a third-party catalog, retrieve and synchronize the reverted values from [!DNL Adobe Commerce Optimizer] to restore the original product name and description in your platform.
