---
title: Product Detail Page Enrichment
description: Learn how [!DNL Adobe Brand Visibility] uses your connected catalog to find product details hidden from AI agents and delivers enriched product pages at the CDN edge.
feature: Opportunities
autotag-review: '2026-05-15T17:46:41.487Z'
TQID: 'https://experienceleague.adobe.com/l4hTGNNg1NW40ceI00P41KZBSGcqmr-t1RWM-NXtRV4'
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
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
---

# Product detail page enrichment

The product detail page (PDP) enrichment opportunity finds product pages where AI agents cannot access all the product details available in your connected catalog. It compares the storefront content that AI agents can read with your catalog data and surfaces missing attributes, variants, and product characteristics.

When you deploy a PDP optimization, it is delivered through [Optimize at Edge](https://experienceleague.adobe.com/en/docs/brand-visibility/using/resources/optimize-at-edge/overview) at the CDN edge and served only to AI agents. Shoppers see your pages unchanged, and your catalog, storefront code, and commerce backend are not modified.

PDP enrichment works the same way for every [catalog source](../overview.md#supported-sources).

To review and deploy suggestions, see [Enrich product detail pages](https://experienceleague.adobe.com/en/docs/brand-visibility/using/dashboards/opportunities/enrich-product-detail-pages) in the [!DNL Adobe Brand Visibility] documentation.

## Verify a deployed optimization {#verify}

1. In [!DNL Adobe Brand Visibility], open the opportunity and go to **[!UICONTROL Fixed Suggestions]**.
1. Find the page with the **[!UICONTROL Optimized]** status and click **[!UICONTROL View Live]**.
1. Spot-check the shopper-facing product page to confirm that it is unchanged.

<!-- TBD (SME): Confirm what View Live shows (the AI-agent version of the page?), and whether there is a recommended way to check the AI-facing response directly. -->

## Roll back an optimization {#rollback}

Roll back the optimization in [!DNL Adobe Brand Visibility]. The edge stops serving the enriched version, and AI agents receive your original page.
