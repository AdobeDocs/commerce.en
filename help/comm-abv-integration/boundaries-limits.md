---
title: Integration Limits and Boundaries
description: Learn limits for connecting Adobe Commerce Cloud or on-premises or third-party catalogs to [!DNL Adobe Brand Visibility] through [!DNL Adobe Commerce Optimizer].
role: Admin, User, Leader
recommendations: noCatalog
---
# Integration limits and boundaries

Use this topic to understand what the [!DNL Adobe Brand Visibility] integration can automate for Adobe Commerce Cloud or on-premises and third-party catalogs, and where your team remains responsible.

## Third-party catalog workflow {#third-party-catalog}

When a third-party commerce platform is the catalog system of record, [!DNL Adobe Commerce Optimizer] acts as an intermediary:

- Send the product catalog from the third-party platform to [!DNL Adobe Commerce Optimizer] so [!DNL Adobe Brand Visibility] can analyze it and surface opportunities.
- When you deploy catalog enrichments, [!DNL Adobe Commerce Optimizer] stores the optimized values and emits update events. It does not write those updates directly to the third-party platform.
- Configure the third-party integration to receive events from [!DNL Adobe Commerce Optimizer], retrieve the optimized catalog data, and synchronize it to the source platform. The storefront reflects catalog enrichments after that synchronization.

When [!DNL Adobe Commerce Cloud] or on-premises is the catalog source, approved catalog enrichments can be applied to the Commerce catalog. For details, see the [Commerce enrichment overview](/help/comm-abv-integration/enrich-products/overview.md).

## Scale and technical limits {#scale-limits}

Large catalogs and high URL counts can stress crawling, analysis, and edge-deploy patterns.

## Crawling and bot readability {#crawling}

Meaningful catalog and PDP insights assume that LLM-relevant **bots can access** the URLs you care about and that pages are structured so automated analysis is reliable. Robots rules, authentication, geo-blocking, and heavy personalization can reduce coverage.

## Related topics

- [Integration overview](overview.md)
- [Connect a commerce catalog to [!DNL Adobe Brand Visibility]](/help/comm-abv-integration/connect-to-abv/overview.md)
- [Commerce enrichment overview](/help/comm-abv-integration/enrich-products/overview.md)
