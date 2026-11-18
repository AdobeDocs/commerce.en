---
title: Enrichment Overview
description: Learn how to find Commerce opportunities in [!DNL Adobe Brand Visibility], read their metrics and suggestion states, and compare product catalog and product detail page enrichment.
role: Admin, User
recommendations: noCatalog
---
# Enrichment overview

After you [connect a commerce catalog](../connect-to-abv/overview.md), [!DNL Adobe Brand Visibility] provides two Commerce opportunities:

| Opportunity | What it does | Where approved changes go |
| --- | --- | --- |
| [Product catalog enrichment](enrich-product-catalog.md) | Suggests clearer product names and descriptions where copy is thin, vague, or inconsistent. | Your catalog. The destination depends on your [catalog source](../overview.md#supported-sources). |
| [Product detail page enrichment](enrich-product-detail-pages.md) | Identifies product details that AI agents cannot access on the storefront. | Served to AI agents at the CDN edge through [Optimize at Edge](https://experienceleague.adobe.com/en/docs/brand-visibility/using/resources/optimize-at-edge/overview). The shopper-facing storefront is unchanged. |

## Open Commerce opportunities {#open-opportunities}

1. In the left rail of [!DNL Adobe Brand Visibility], click **[!UICONTROL Opportunities]**.
1. Click **[!UICONTROL Commerce Opportunity]**.
1. Select **[!UICONTROL Product Catalog Enrichment]** or **[!UICONTROL Product Detail Page Enrichment]**.

![Commerce opportunities filter and optimization types](../assets/abv-opportunities.png)

## Opportunity metrics {#metrics}

| Opportunity | What is listed |
| --- | --- |
| Product catalog enrichment | URLs evaluated for enrichment quality |
| Product detail page enrichment | Product pages with catalog data visibility gaps |

Both views include **Agentic Traffic**, which reports visits and interactions initiated by AI agents.

## Suggestion states {#suggestion-states}

Both opportunities organize suggestions into these views:

| View | Contains |
| --- | --- |
| [!UICONTROL Current Suggestions] | New or active items to review. |
| [!UICONTROL Fixed Suggestions] | Items that you deployed or resolved. Product catalog enrichment shows the **[!UICONTROL Applied]** status. Product detail page enrichment shows the **[!UICONTROL Optimized]** status and a **[!UICONTROL View Live]** action. |
| [!UICONTROL Ignored Suggestions] | Items that you chose not to address. |

A deployed catalog suggestion is marked **[!UICONTROL Stale]** when the live catalog value no longer matches the suggestion, for example after an import or a manual edit in the Admin. See [Catalog overrides and ingestion](enrich-product-catalog.md#overrides-ingestion).

<!-- TBD (SME): Confirm which view Stale suggestions appear in, and whether Stale also applies to PDP enrichment. -->

For review, deployment, and rollback steps in the [!DNL Adobe Brand Visibility] interface, see the [[!DNL Adobe Brand Visibility] opportunities documentation](https://experienceleague.adobe.com/en/docs/brand-visibility/using/dashboards/opportunities/enrich-product-catalog).
