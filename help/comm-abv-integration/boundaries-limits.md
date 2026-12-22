---
title: Limits and Boundaries
description: Learn what the [!DNL Adobe Brand Visibility] integration automates for each catalog source, where your team remains responsible, and what limits coverage.
role: Admin, User, Leader
recommendations: noCatalog
---
# Limits and boundaries

Use this page to understand what the [!DNL Adobe Brand Visibility] integration automates and where your team remains responsible.

## What Adobe does and does not change {#responsibilities}

| Catalog source | Adobe handles | Your team handles |
| --- | --- | --- |
| [!DNL Adobe Commerce] on cloud infrastructure or on-premises, or [!DNL Adobe Commerce as a Cloud Service] | Applies approved catalog enrichment to product fields. | Resolving conflicts with other ingestion processes. See [Catalog overrides and ingestion](enrich-products/enrich-product-catalog.md#overrides-ingestion). |
| [!DNL Adobe Commerce Optimizer] | Stores approved catalog enrichment as a layer. The base catalog is unchanged. | Configuring catalog views that include the [!DNL Adobe Brand Visibility] layer. |
| Third-party commerce platform | Stores approved catalog enrichment in [!DNL Adobe Commerce Optimizer] and emits update events. Adobe never writes directly to your platform. | Ingesting the catalog into [!DNL Adobe Commerce Optimizer], and building the sync-back integration that decides what is written, when, and to which fields. |

For every source, PDP enrichment is served only to AI agents at the CDN edge and does not change your catalog, storefront code, or commerce backend.

## Crawling and bot readability {#crawling}

Catalog and PDP insights assume that LLM-relevant bots can access the URLs you care about, and that pages are structured so automated analysis is reliable. These factors can reduce coverage:

- Robots rules that block AI crawlers
- Authentication or login walls
- Geo-blocking
- Heavy personalization

## Scale {#scale-limits}

Large catalogs and high URL counts can stress crawling, analysis, and edge deployment.

<!-- TBD (SME): Add specific limits, such as maximum SKUs, URLs per store view, store views per brand, or ingestion rate limits. If none apply, remove this section. -->

## Related topics {#related-topics}

- [Integration overview](overview.md)
- [Prerequisites](prerequisites.md)
- [Enrichment overview](enrich-products/overview.md)
