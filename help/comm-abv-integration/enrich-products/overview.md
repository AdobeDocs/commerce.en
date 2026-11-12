---
title: Commerce Enrichment Overview
description: Learn how [!DNL Adobe Brand Visibility] opportunities share navigation, metrics, and statuses, and compare product catalog and product detail page enrichment.
role: Admin, User
recommendations: noCatalog
---

# Commerce enrichment overview

After you [connect a commerce catalog to [!DNL Adobe Brand Visibility]](/help/comm-abv-integration/connect-to-abv/overview.md), use this overview to navigate shared workflows, understand common metrics and statuses, and choose an enrichment topic for details.

## Choose an enrichment type

| Opportunity | Purpose | Result |
| --- | --- | --- |
| [Product Catalog Enrichment](./enrich-product-catalog.md) | Suggests clearer product names and descriptions. | Approved updates are applied to an [!DNL Adobe Commerce Cloud] or on-premises catalog or stored in [!DNL Adobe Commerce Optimizer] for a third-party platform to retrieve and synchronize. |
| [Product Detail Page Enrichment](./enrich-product-detail-pages.md) | Identifies product details that AI agents cannot access on the storefront. | [Optimize at Edge](https://experienceleague.adobe.com/en/docs/llm-optimizer/using/resources/optimize-at-edge/overview) delivers optimized page content to AI agents without changing the human-facing storefront. |

## Open Commerce opportunities

Use the Commerce opportunities view to find either enrichment type for your connected catalog.

1. In the left rail of [!DNL Adobe Brand Visibility], click **[!UICONTROL Opportunities]**.
1. Click **[!UICONTROL Commerce Opportunity]**.
1. Select **[!UICONTROL Product Catalog Enrichment]** or **[!UICONTROL Product Detail Page Enrichment]**.

![Commerce opportunities filter and optimization types](../assets/abv-opportunities.png)

## Understand opportunity metrics

The metrics depend on the opportunity type. Product Catalog Enrichment lists URLs evaluated for enrichment quality. Product Detail Page Enrichment lists product pages with catalog data visibility gaps. Both views include **Agentic Traffic**, which reports visits and interactions initiated by AI agents.

## Understand suggestion states

Both enrichment types organize suggestions into these shared views:

- **[!UICONTROL Current Suggestions]** contains new or active items to review.
- **[!UICONTROL Fixed Suggestions]** contains items that you deployed or resolved. Product Catalog Enrichment uses the **[!UICONTROL Applied]** status. Product Detail Page Enrichment uses the **[!UICONTROL Optimized]** status and provides a **[!UICONTROL View Live]** action.
- **[!UICONTROL Ignored Suggestions]** contains items that you chose not to address.

For review, deployment, verification, and rollback steps, see [Product Catalog Enrichment](./enrich-product-catalog.md) or [Product Detail Page Enrichment](./enrich-product-detail-pages.md).
