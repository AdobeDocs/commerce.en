---
title: Use [!DNL Adobe Brand Visibility] with [!DNL Adobe Commerce]
description: Navigate Commerce opportunities in Adobe Brand Visibility, review PDP and catalog enrichment, deploy updates to [!DNL Adobe Commerce], verify in the Admin and storefront, and learn how overrides and ingestion mark opportunities stale.
role: Admin, User
recommendations: noCatalog
badgePaas: label="PaaS only" type="Informative" url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applies to Adobe Commerce on Cloud projects (Adobe-managed PaaS infrastructure) and on-premises projects only."
---
# Use [!DNL Adobe Brand Visibility] with [!DNL Adobe Commerce]

>[!IMPORTANT]
>
>Access to this integration is restricted. Contact your Technical Account Manager for details.

After [connecting Commerce to Adobe Brand Visibility](connect-to-llmo.md), you work primarily in the **[!DNL Adobe Brand Visibility]** UI to review opportunities and push approved changes into the catalog when you are ready. This article describes the two Commerce-focused optimization types, how to use **[!UICONTROL Opportunities]**, how deploy actions behave in [!DNL Adobe Commerce], and how external updates interact with Adobe Brand Visibility suggestions. For a broader picture of the integration, see the [integration overview](../overview.md).

## Understand Commerce optimizations in Adobe Brand Visibility {#understand-optimizations}

For Commerce-backed catalogs, Adobe Brand Visibility offers **[!UICONTROL Product Detail Page Enrichment]** and **[!UICONTROL Product Catalog Enrichment]**.

| Focus | What it is for |
| --- | --- |
| **[!UICONTROL Product Detail Page Enrichment]** (PDP enrichment) | Suggestions that improve how a product page reads for AI-driven discovery, without replacing your storefront layout. |
| **[!UICONTROL Product Catalog Enrichment]** | Suggested **product name** and **product description** updates for specific products that you can review, edit if needed, and apply to your Commerce catalog. |

Use **[!UICONTROL Opportunities]** to open the list of products or URLs and work through suggestions for the type you selected.

## Navigate Commerce opportunities {#navigate-commerce-opportunities}

**To open Commerce-related opportunities:**

1. In the left rail, click **[!UICONTROL Opportunities]**.
1. Click **[!UICONTROL Commerce Opportunity]** to show optimization types that target your [!DNL Adobe Commerce] catalog.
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

After deployment, suggestions move to **[!UICONTROL Fixed Suggestions]** with an optimization status in Adobe Brand Visibility. 

>[!NOTE]
>
>PDP enrichment deployment requires completed **Optimize at Edge** onboarding in Adobe Brand Visibility. If onboarding is incomplete, the UI prompts you to finish setup before deployment.

### Review and deploy product catalog enrichment {#review-deploy-catalog}

Catalog enrichment is for teams that want to tighten product names and long descriptions directly in Commerce, with suggestions you can review before anything is saved.

**To review and deploy product catalog enrichment:**

1. Open **[!UICONTROL Product Catalog Enrichment]** from **[!UICONTROL Opportunities]**.
1. In the **[!UICONTROL URLs with Suggestions]** table, select **[!UICONTROL Current Suggestions]**.
1. Click the expand control for the URL or SKU row to show the proposed **Product Name** and **Product Description** updates.
1. Optional: Click the edit icon to adjust the proposed name or description before you deploy.
1. Optional: If a suggestion does not match your strategy, move it to **[!UICONTROL Ignored Suggestions]**.
1. Once reviewed and approved, select the row for the URL or SKU to update, then click **[!UICONTROL Deploy optimizations]**, and confirm.

Approved name and description changes are saved to your [!DNL Adobe Commerce] catalog like other product updates.

>[!IMPORTANT]
>
>Treat deploy as a production catalog change. Use your normal change-control, staging, and QA practices. Deploy only after merchandising and SEO stakeholders agree on the final copy.

After deployment, suggestions move to **[!UICONTROL Fixed Suggestions]** with an **Applied** status. 

## Verify updates in the Commerce Admin {#verify-in-admin}

**To verify deployed catalog enrichment:**

1. Log in to the [!DNL Adobe Commerce] **Admin**.
1. Go to **[!UICONTROL Catalog]** > **[!UICONTROL Products]**.
1. Use filters and the **store view** selector as needed (for example, **[!UICONTROL Default Store View]**), then search for the **SKU**.
1. Open the product in edit mode.

   The product form shows the enriched **product name**.

   ![Product name field after Adobe Brand Visibility enrichment](../assets/llmo-admin-name.png)

1. Optional: Select **[!UICONTROL Override Adobe Brand Visibility provided Product Name]** if you want to keep a manually entered name instead.

  Manual overrides affect how opportunities stay in sync with the catalog; see [Manual override in the Admin](#manual-override-in-the-admin).

1. Expand the **[!UICONTROL Content]** section and locate the **description** field.

   The enriched description appears when you deployed description changes.

   ![Description field after Adobe Brand Visibility enrichment](../assets/llmo-admin-description.png)

1. Optional: Select **[!UICONTROL Override Adobe Brand Visibility provided Description]** if you want to keep a manually entered description instead.

## Verify updates on the storefront {#verify-storefront}

Search for the SKU on your storefront and open the PDP. Confirm that the **name** and any regions that surface the long **description** reflect what you approved. Also confirm any downstream channels that consume the same catalog attributes, where relevant to your rollout.

<!--
## PDP enrichment rollback {#pdp-rollback}

If your project includes PDP enrichment opportunities, **rollback** behavior may support **bulk** or **per-URL** actions, depending on your Adobe Brand Visibility release. Follow the in-product options for rollback. For **[!UICONTROL Product Catalog Enrichment]**, undoing a name or description in Commerce is effectively a new catalog edit or a follow-up opportunity, not a separate undo control in the Admin unless your team implements one.
-->

## Overrides, ingestion, and stale opportunities {#overrides-ingestion}

After Adobe Brand Visibility updates a product's name or description, other ingestion systems, such as REST API calls,  CSV imports, PIM feeds, or similar processes may change the same fields. The following sections describe what happens in this case.

### Ingestion sends the original catalog value again

If an external process writes the original name or description (the value that existed before Adobe Brand Visibility's deploy), Commerce continues to honor the Adobe Brand Visibility-deployed value for that field according to the integration rules. The opportunity may not revert automatically based on that ingestion alone.

### Ingestion sends a new value

If the external process sends a new value that is not merely a repeat of the pre-Adobe Brand Visibility text—for example, renaming "Red Shoes" to "Iconic Red Shoes"—that new catalog value is honored, and the related Adobe Brand Visibility opportunity is typically marked as *Stale* in Adobe Brand Visibility because the live catalog no longer matches the suggestion context.

### Manual override in the Admin {#manual-override-in-the-admin}

If you manually edit the product name or description in the [!DNL Adobe Commerce] *Admin*:

- The *Admin* value wins as the system of record for that manual change.
- The Adobe Brand Visibility opportunity is marked *Stale*.
- In Adobe Brand Visibility, the UI moves back toward the original state for that opportunity so you can re-baseline or accept a new suggestion if analysis runs again.

These rules help you know whether Adobe Brand Visibility, ingestion feeds, or *Admin* edits are authoritative when multiple channels touch the same SKU.

## Best practices

- **Document system ownership** for product name and description so that PIM or feed jobs do not unintentionally conflict with Adobe Brand Visibility expectations.
- **Coordinate with SEO and brand teams** before bulk deploying titles or descriptions.
- **Re-sync** or **re-analyze** after major catalog imports so that opportunities reflect the current catalog state.

## Try it in the demo

Use the Frescopa demo environment to see both Commerce opportunity types in action:

- [View Product Catalog Enrichment demo](https://play.llmo.now/org/demo-org/opportunities/commerce-product-catalog-enrichment/e5f2a854-7477-421c-820f-74d5dd595647?siteId=9ae8877a-bbf3-407d-9adb-d6a72ce3c5e3)
- [View Product Detail Page Enrichment demo](https://play.llmo.now/org/demo-org/opportunities/commerce-product-page-enrichment/4e8b0428-0893-4864-a00e-fc1d77fb3372?siteId=9ae8877a-bbf3-407d-9adb-d6a72ce3c5e3)

## Related topics

- [Connect Adobe Commerce to Adobe Brand Visibility](connect-to-llmo.md)
- [Integration overview](../overview.md)
- [Integration limits and boundaries](../boundaries-limits.md)
