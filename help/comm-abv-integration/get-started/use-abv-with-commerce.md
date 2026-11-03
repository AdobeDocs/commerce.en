---
title: Use [!DNL Adobe Brand Visibility] with a commerce catalog
description: Learn how to review [!DNL Adobe Brand Visibility] opportunities, deploy catalog enrichments through Adobe Commerce Cloud (PaaS) or Adobe Commerce Optimizer, and verify updates in your commerce system.
role: Admin, User
recommendations: noCatalog
---
# Use [!DNL Adobe Brand Visibility] with a commerce catalog

After you connect your catalog, use the **[!DNL Adobe Brand Visibility]** UI to review and deploy opportunities. You can use [!DNL Adobe Commerce Cloud (PaaS)] as the catalog source or send a third-party catalog to [!DNL Adobe Commerce Optimizer]. For third-party catalogs, [!DNL Adobe Commerce Optimizer] stores approved catalog enrichments for your platform to retrieve and synchronize. Optimize at Edge delivers PDP enrichments to AI agents at the storefront. For setup details, see the [integration overview](../overview.md).

## Understand Commerce optimizations in [!DNL Adobe Brand Visibility] {#understand-optimizations}

For Commerce-backed catalogs, [!DNL Adobe Brand Visibility] offers **[!UICONTROL Product Detail Page Enrichment]** and **[!UICONTROL Product Catalog Enrichment]**.

| Focus | What it is for |
| --- | --- |
| **[!UICONTROL Product Detail Page Enrichment]** (PDP enrichment) | Suggestions that improve how a product page reads for AI-driven discovery, without replacing your storefront layout. |
| **[!UICONTROL Product Catalog Enrichment]** | Suggested **product name** and **product description** updates that you can review and edit before deploying to the connected catalog workflow. |

Use **[!UICONTROL Opportunities]** to open the list of products or URLs and work through suggestions for the type you selected.

## Navigate Commerce opportunities {#navigate-commerce-opportunities}

**To open Commerce-related opportunities:**

1. In the left rail, click **[!UICONTROL Opportunities]**.
1. Click **[!UICONTROL Commerce Opportunity]** to show optimization types for the catalog connected to [!DNL Adobe Brand Visibility].
1. Select **[!UICONTROL Product Catalog Enrichment]** or **[!UICONTROL Product Detail Page Enrichment]**, depending on what you want to work on.

![Commerce opportunities filter and optimization types](../assets/llmo-opportunities.png)

### Understand opportunity metrics {#opportunity-metrics}

Each opportunity view summarizes impact so you can prioritize work:

- **Product Pages** or **URLs**: The pages or products evaluated for that optimization type.
- **Agentic Traffic**: Visits and interactions initiated by AI agents that can help you prioritize high-impact opportunities first.

### Understand suggestion states {#suggestion-states}

Both enrichment types use the same workflow views:

- **[!UICONTROL Current Suggestions]**: New or active items to review.
- **[!UICONTROL Fixed Suggestions]**: Items you already deployed or resolved.
- **[!UICONTROL Ignored Suggestions]**: Items you intentionally excluded from action.

### Review and deploy PDP enrichment {#review-deploy-pdp}

PDP enrichment is for teams that want clearer product page messaging in AI-driven discovery while keeping the storefront experience your merchandisers designed.

**To review and deploy PDP enrichment:**

1. Open **[!UICONTROL Product Detail Page Enrichment]** from **[!UICONTROL Opportunities]**.
1. In the **[!UICONTROL URLs with Suggestions]** table, select **[!UICONTROL Current Suggestions]**.
1. For a URL or SKU, click **[!UICONTROL Preview]** to review the AI analysis and proposed enrichment.
1. Optional: Click **[!UICONTROL Copy]** to paste the content into an external editor, or click **[!UICONTROL Edit suggestion]** to edit in place.
1. Optional: If a suggestion does not match your strategy, move it to **[!UICONTROL Ignored Suggestions]**.
1. Once reviewed and approved, select the row for the URL or SKU to update, then click **[!UICONTROL Deploy optimizations]**, and confirm.

After deployment, suggestions move to **[!UICONTROL Fixed Suggestions]** with an optimization status in [!DNL Adobe Brand Visibility].

>[!NOTE]
>
>PDP enrichment deployment requires completed **Optimize at Edge** onboarding in [!DNL Adobe Brand Visibility]. If onboarding is incomplete, the UI prompts you to finish setup before deployment.

### Review and deploy product catalog enrichment {#review-deploy-catalog}

Catalog enrichment helps you improve product names and descriptions using suggestions you can review before deployment. The destination depends on your catalog source: updates can be applied to [!DNL Adobe Commerce Cloud (PaaS)] or stored in [!DNL Adobe Commerce Optimizer] for a third-party platform to retrieve.

**To review and deploy product catalog enrichment:**

1. Open **[!UICONTROL Product Catalog Enrichment]** from **[!UICONTROL Opportunities]**.
1. In the **[!UICONTROL URLs with Suggestions]** table, select **[!UICONTROL Current Suggestions]**.
1. Click the expand control for the URL or SKU row to show the proposed **Product Name** and **Product Description** updates.
1. Optional: Click the edit icon to adjust the proposed name or description before you deploy.
1. Optional: If a suggestion does not match your strategy, move it to **[!UICONTROL Ignored Suggestions]**.
1. Once reviewed and approved, select the row for the URL or SKU to update, then click **[!UICONTROL Deploy optimizations]**, and confirm.

Approved name and description changes are applied to the connected catalog workflow. For an [!DNL Adobe Commerce Cloud (PaaS)] source, changes are saved to the Commerce catalog. For a third-party source, changes are stored in [!DNL Adobe Commerce Optimizer] until your integration retrieves and synchronizes them.

>[!IMPORTANT]
>
>Treat deploy as a production catalog change. Use your normal change-control, staging, and QA practices. Deploy only after merchandising and SEO stakeholders agree on the final copy.

After deployment, suggestions move to **[!UICONTROL Fixed Suggestions]** with an **Applied** status. 

## Verify catalog updates {#verify-in-admin}

The verification steps depend on your catalog source. For a third-party catalog, confirm that your integration retrieved the optimized data from [!DNL Adobe Commerce Optimizer] and synchronized it to your commerce platform, then verify the updated product in that platform.

### Verify an Adobe Commerce Cloud (PaaS) catalog

**To verify deployed catalog enrichment:**

1. Log in to the [!DNL Adobe Commerce Cloud (PaaS)] **Admin**.
1. Go to **[!UICONTROL Catalog]** > **[!UICONTROL Products]**.
1. Use filters and the **store view** selector as needed (for example, **[!UICONTROL Default Store View]**), then search for the **SKU**.
1. Open the product in edit mode.

   The product form shows the enriched **product name**.

   ![Product name field after [!DNL Adobe Brand Visibility] enrichment](../assets/llmo-admin-name.png)

1. Optional: Select **[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Product Name]** if you want to keep a manually entered name instead.

  Manual overrides affect how opportunities stay in sync with the catalog; see [Manual override in the Admin](#manual-override-in-the-admin).

1. Expand the **[!UICONTROL Content]** section and locate the **description** field.

   The enriched description appears when you deployed description changes.

   ![Description field after [!DNL Adobe Brand Visibility] enrichment](../assets/llmo-admin-description.png)

1. Optional: Select **[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Description]** if you want to keep a manually entered description instead.

## Verify updates on the storefront {#verify-storefront}

Search for the SKU on your storefront and open the PDP. Confirm that the **name** and any regions that surface the long **description** reflect what you approved. Also confirm any downstream channels that consume the same catalog attributes, where relevant to your rollout.

<!--
## PDP enrichment rollback {#pdp-rollback}

If your project includes PDP enrichment opportunities, **rollback** behavior may support **bulk** or **per-URL** actions, depending on your [!DNL Adobe Brand Visibility] release. Follow the in-product options for rollback. For **[!UICONTROL Product Catalog Enrichment]**, undoing a name or description in Commerce is effectively a new catalog edit or a follow-up opportunity, not a separate undo control in the Admin unless your team implements one.
-->

## Adobe Commerce Cloud (PaaS) overrides and ingestion {#overrides-ingestion}

The following behavior applies when [!DNL Adobe Commerce Cloud (PaaS)] is the catalog source. For a third-party source, the platform remains the system of record; coordinate catalog feeds to [!DNL Adobe Commerce Optimizer] and update-event handling with your integration owner.

After [!DNL Adobe Brand Visibility] updates a product's name or description, other ingestion systems, such as REST API calls,  CSV imports, PIM feeds, or similar processes may change the same fields. The following sections describe what happens in this case.

### Ingestion sends the original catalog value again

If an external process writes the original name or description (the value that existed before deployment by [!DNL Adobe Brand Visibility]), Commerce continues to honor the value deployed through [!DNL Adobe Brand Visibility] for that field according to the integration rules. The opportunity may not revert automatically based on that ingestion alone.

### Ingestion sends a new value

If the external process sends a new value that is not merely a repeat of the text that existed before deployment by [!DNL Adobe Brand Visibility]—for example, renaming "Red Shoes" to "Iconic Red Shoes"—that new catalog value is honored, and the related [!DNL Adobe Brand Visibility] opportunity is typically marked as *Stale* in [!DNL Adobe Brand Visibility] because the live catalog no longer matches the suggestion context.

### Manual override in the Admin {#manual-override-in-the-admin}

If you manually edit the product name or description in the [!DNL Adobe Commerce Cloud (PaaS)] *Admin*:

- The *Admin* value wins as the system of record for that manual change.
- The [!DNL Adobe Brand Visibility] opportunity is marked *Stale*.
- In [!DNL Adobe Brand Visibility], the UI moves back toward the original state for that opportunity so you can re-baseline or accept a new suggestion if analysis runs again.

These rules help you know whether [!DNL Adobe Brand Visibility], ingestion feeds, or *Admin* edits are authoritative when multiple channels touch the same SKU.

## Best practices

- **Document system ownership** for product name and description so that PIM or feed jobs do not unintentionally conflict with [!DNL Adobe Brand Visibility] expectations.
- **Coordinate with SEO and brand teams** before bulk deploying titles or descriptions.
- **Re-sync** or **re-analyze** after major catalog imports so that opportunities reflect the current catalog state.

## Try it in the demo

Use the Frescopa demo environment to see both Commerce opportunity types in action:

- [View Product Catalog Enrichment demo](https://play.bv.now/org/demo-org/opportunities/commerce-product-catalog-enrichment/e5f2a854-7477-421c-820f-74d5dd595647?siteId=9ae8877a-bbf3-407d-9adb-d6a72ce3c5e3)
- [View Product Detail Page Enrichment demo](https://play.bv.now/org/demo-org/opportunities/commerce-product-page-enrichment/4e8b0428-0893-4864-a00e-fc1d77fb3372?siteId=9ae8877a-bbf3-407d-9adb-d6a72ce3c5e3)

## Related topics

- [Connect Adobe Commerce Cloud (PaaS) to [!DNL Adobe Brand Visibility]](connect-to-abv.md)
- [Integration overview](../overview.md)
- [Integration limits and boundaries](../boundaries-limits.md)
