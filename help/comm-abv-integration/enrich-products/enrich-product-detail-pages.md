---
title: Product Detail Page Enrichment
description: Learn how [!DNL Adobe Brand Visibility] uses catalog data connected through [!DNL Adobe Commerce Optimizer] to identify product page details hidden from AI agents and deliver edge-based optimizations.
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

# Enrich Product Detail Pages

AI agents can only recommend products they can fully understand. On most commerce storefronts, product pages are designed for human shoppers. As such, these products rely on JavaScript-rendered tabs, expandable panels, shopping wizards, interactive modals and links to surface product variants, specifications and features. AI agents do not parse through the depths of the Product Detail Page, which means this rich product data is never seen by the LLM crawlers that power AI-driven discovery,even when it is fully visible to human visitors.

The Enrich Product Detail Pages opportunity identifies product pages where AI agents cannot access all the product details available in the connected catalog. Catalog data can come from [!DNL Adobe Commerce Cloud (PaaS)] or a third-party commerce platform through [!DNL Adobe Commerce Optimizer]. The opportunity compares the storefront content available to AI agents with the catalog data and surfaces missing attributes, variants, and product characteristics.

It surfaces the following key metrics at a glance:

- **Product Pages** — The list of all product detail pages identified with a catalog data visibility gap.
- **Agentic Traffic** — The total visits and interactions on a site that are initiated and driven by autonomous AI agents (such as LLM-powered assistants or bots) acting on behalf of users to discover, retrieve or engage with content.

<!--![Enrich Product Detail Pages dashboard](/help/dashboards/opportunities/assets/enrich-product-detail-pages-overview.png)-->

This opportunity can be optimized by using [Optimize at Edge](https://experienceleague.adobe.com/en/docs/llm-optimizer/using/resources/optimize-at-edge/overview#what-is-optimize-at-edge). Optimizations are delivered exclusively to AI agents with no impact on human visitors (bot-only delivery), applied at the CDN layer with no CMS or catalog changes required, and can take effect in minutes with no developer engagement — making it a fast, low-risk deployment path for large product catalogs.

## How it works

Catalog Agent reads the product data available through [!DNL Adobe Commerce Optimizer], including variants, product relationships, attributes, facets, category metadata, and other product characteristics. It compares this data with what AI agents can access on the corresponding storefront PDP. Pages with catalog data hidden from AI crawlers appear in the **URLs with suggestions** table, prioritized by agentic traffic volume.

For each affected product page, [!DNL Adobe Brand Visibility] provides:

- **AI Analysis preview** — A full lis of the which catalog information which is missing from the AI agent view and why they matter for LLM-driven product discovery, including a list of recoverable data points such as product variants, size options, material specifications, and compatibility details among others.

The fix uses [Optimize at Edge](https://experienceleague.adobe.com/en/docs/llm-optimizer/using/resources/optimize-at-edge/overview#what-is-optimize-at-edge), Adobe's edge-based deployment capability. It serves a pre-rendered, AI-friendly HTML snapshot to LLM user agents at the CDN layer, without changing the source catalog or the storefront experience for human visitors.

<!--![URLs with suggestions table](/help/dashboards/opportunities/assets/enrich-product-detail-pages-suggestions.png)-->

## URLs with suggestions

The **URLs with suggestions** table lists all identified product pages which benefit from an optimization. For each product URL you can:

- **Preview** to view the AI Analysis, including which catalog information is missing and why they matter for AI-driven discoverability
- **Mark as Fixed** once the optimization has been deployed and validated
- **Ignore** suggestions that are not relevant to your merchandising strategy

Suggestions are organized into three views: **Current Suggestions**, **Fixed Suggestions**, and **Ignored Suggestions**. Once a suggestion is deployed, it moves to Fixed Suggestions with a status of **Optimized** and a **View Live** action to verify that the enrichment is live for agentic traffic. Fixed suggestions can be rolled back at any time.

## Deploying the optimization

Once you have reviewed the suggestions and selected the product pages to optimize, click **Deploy optimizations** to publish the enrichment at the CDN edge. A **Deploy to Edge** confirmation dialog shows the selected product URLs, the optimization type and the enrichment being applied. After deployment, a confirmation screen confirms which product pages were successfully optimized.

The optimization is delivered exclusively to AI user agents via the CDN edge layer. Human visitors continue to see your existing storefront experience exactly as before with no changes to your PDP design, page performance, or brand experience.

>[!NOTE]
>
>Deploying optimizations requires a catalog connection and completed Optimize at Edge onboarding. Connect an [!DNL Adobe Commerce Cloud (PaaS)] catalog through its integration setup. For a third-party catalog, send the catalog to [!DNL Adobe Commerce Optimizer] as described in the [integration overview](../overview.md#third-party-commerce-workflow).

If the catalog connection is not configured, the UI directs you to complete setup before you deploy enrichments.

If you have not yet onboarded, clicking **Deploy optimizations** will direct you to the onboarding process. For full details on how Optimize at Edge works, supported CDN providers, and the onboarding process, see the [Optimize at Edge](https://experienceleague.adobe.com/en/docs/llm-optimizer/using/resources/optimize-at-edge/overview#what-is-optimize-at-edge) page.

<!--![Deploy to Edge dialog](/help/dashboards/opportunities/assets/enrich-product-detail-pages-deploy.png)-->

## Try it in the demo

See the Enrich Product Detail Pages opportunity in action using the Frescopa demo environment.

[View Enrich Product Detail Pages in the Frescopa demo](https://play.llmo.now/org/demo-org/opportunities/commerce-product-page-enrichment/4e8b0428-0893-4864-a00e-fc1d77fb3372?siteId=9ae8877a-bbf3-407d-9adb-d6a72ce3c5e3)

## Frequently asked questions

**Why is my product catalog data hidden from AI agents?**

Commerce storefronts are built for human shoppers. Product characteristics, variants, size options, material details and other technical specifications are often surfaced through JavaScript-driven interactions like tabs, collapsible panels, pop-up modals, links and shopping wizards. AI agents do not parse through the depths of the Product Detail Page, so all of this data is invisible to LLM crawlers even when it is fully present in your product catalog. The result is that AI agents make product recommendations based on a fraction of the actual product information available.

**What types of product data does this optimization recover?**

Catalog Agent identifies product information available through [!DNL Adobe Commerce Optimizer] that AI agents cannot access on the storefront. This can include product relationships, variants (such as sizes, colors, and configurations), technical specifications, compatibility details, category metadata, and facet values.

**Will this optimization affect my human visitors, SEO bots or storefront performance?**

No. Optimize at Edge targets only AI user agents. Human visitors and SEO bots receive the original product page exactly as before, with no changes to their experience,page load performance or storefront design.

**Do I need to change my Commerce catalog, CMS, or involve developers?**

No. PDP enrichment is applied at the CDN edge and does not change your source catalog or storefront experience for human visitors. After Optimize at Edge onboarding, you can deploy and roll back these optimizations from the [!DNL Adobe Brand Visibility] interface.

**What happens if my product data changes after I deploy?**

For the Enrich Product Detail Pages opportunity, [!DNL Adobe Brand Visibility] uses low cache time-to-live (TTL) settings. Product updates become available to the optimization after the connected catalog data is refreshed through [!DNL Adobe Commerce Optimizer]. The refresh timing depends on your catalog synchronization workflow.
