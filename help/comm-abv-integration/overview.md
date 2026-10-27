---
title: Integrate commerce catalogs with [!DNL Adobe Brand Visibility]
description: Learn how to connect Adobe Commerce or a third-party commerce catalog to [!DNL Adobe Brand Visibility] and deploy approved optimizations.
role: Admin, User, Leader
recommendations: noCatalog
---
# Integrate commerce catalogs with [!DNL Adobe Brand Visibility]

>[!IMPORTANT]
>
>Access to this integration is restricted. Contact your Technical Account Manager for details.

[!DNL Adobe Brand Visibility] is an enterprise solution that helps brands monitor, analyze, and optimize how their content appears in answers from large language models (LLMs) and AI assistants. As shoppers increasingly use AI tools for research and product discovery, [!DNL Adobe Brand Visibility] helps ensure that your brand and catalog are cited accurately and surfaced in context.

## Supported products {#supported-products}

The [!DNL Adobe Brand Visibility] integration supports these product configurations:

- [!DNL Adobe Commerce] PaaS
- [!DNL Adobe Commerce Optimizer]
- Headless [!DNL Adobe Commerce Optimizer]

You can connect an [!DNL Adobe Commerce] catalog, an [!DNL Adobe Commerce Optimizer] catalog, or ingest a third-party commerce catalog into [!DNL Adobe Commerce Optimizer]. This catalog data is then sent to [!DNL Adobe Brand Visibility] for analysis. Your catalog, however, remains the source of truth.

>[!NOTE]
>
>[!DNL Adobe Brand Visibility] is a standalone Adobe solution. Catalog deploy behavior depends on your source: approved updates can be applied to an [!DNL Adobe Commerce] catalog or stored in [!DNL Adobe Commerce Optimizer] for a third-party platform to retrieve. PDP optimizations are delivered to the storefront using the [Optimize at Edge](https://experienceleague.adobe.com/en/docs/brand-visibility/using/resources/optimize-at-edge/overview) feature in [!DNL Adobe Brand Visibility].

## What the integration enables {#what-integration-enables}

Connecting a commerce catalog to [!DNL Adobe Brand Visibility] lets you move from broad content insights to **catalog-aware** recommendations:

- **Identify** gaps and inconsistencies in catalog data–such as titles, descriptions, and structured signals–that affect how LLMs interpret your products.
- **Review** suggested improvements with supporting context, including justifications and before-and-after comparisons.
- **Deploy** selected catalog optimizations to the connected catalog workflow. Updates for an [!DNL Adobe Commerce] source can be applied to its catalog; updates for a third-party source are stored in [!DNL Adobe Commerce Optimizer] for synchronization to that platform.

When [!DNL Adobe Commerce] is the catalog source, approved catalog updates can be applied to the Commerce catalog. For a third-party source, [!DNL Adobe Commerce Optimizer] is the intermediary: it receives the catalog feed and stores approved catalog enrichments, which your platform retrieves and synchronizes. See [Integration limits and boundaries](boundaries-limits.md).

## Who this is for {#who-this-is-for}

- **Digital marketers and merchandisers** who want product data to be accurate and consistent in LLM-driven answers and who need a controlled way to improve catalog copy at scale.
- **Commerce administrators** who own catalog integrity, Admin processes, and integrations (API, CSV, PIM) that feed product attributes.

## Prerequisites {#prerequisites}

The following prerequisites apply when you have **access** to the commerce catalog integration with [!DNL Adobe Brand Visibility]. Contact your Technical Account Manager for details.

- Your storefront can be crawled by LLM-oriented and agentic bots where this crawl capability is part of your [!DNL Adobe Brand Visibility] measurement and optimization strategy (a general prerequisite for catalog-aware insights).
- For an [!DNL Adobe Commerce] catalog, required Commerce services and catalog connectivity must be enabled and healthy. For a third-party catalog, configure a feed to [!DNL Adobe Commerce Optimizer] and an integration that can retrieve and synchronize catalog updates. See the [third-party commerce workflow](#third-party-commerce-workflow) and [connection instructions](get-started/connect-to-abv.md) for the applicable setup.

You should also understand how data moves between systems:

### High-level data flow {#high-level-data-flow}

Conceptually, catalog optimizations follow two patterns (your project may use one or both, depending on capability):

| Direction | Purpose |
| --- | --- |
| **Commerce catalog -> [!DNL Adobe Brand Visibility]** | An [!DNL Adobe Commerce] catalog or a third-party catalog feed through [!DNL Adobe Commerce Optimizer] provides product and URL data for opportunities and suggestions. |
| **[!DNL Adobe Brand Visibility] -> catalog and storefront** | Approved catalog updates can be applied to an [!DNL Adobe Commerce] catalog or stored in [!DNL Adobe Commerce Optimizer] for a third-party platform to retrieve. Optimize at Edge delivers PDP optimizations to AI agents at the storefront. |

### [!DNL Adobe Commerce] compared with third-party catalogs {#commerce-vs-third-party}

| Catalog source | Typical [!DNL Adobe Brand Visibility] coverage |
| --- | --- |
| **[!DNL Adobe Commerce]** | Strong support for identification and suggestions, plus deploy of approved catalog field updates you configure. |
| **Third-party commerce** | [!DNL Adobe Commerce Optimizer] receives the catalog feed and stores approved catalog enrichments. The third-party platform retrieves the optimized data from [!DNL Adobe Commerce Optimizer] and synchronizes it to its source catalog. |

### Third-party commerce workflow {#third-party-commerce-workflow}

When a third-party commerce platform is the source of truth, [!DNL Adobe Commerce Optimizer] can receive a product catalog feed and provide a path for reviewing and synchronizing catalog optimizations:

1. Send the product catalog from the third-party platform to [!DNL Adobe Commerce Optimizer]. It stores the ingested catalog data and makes catalog and PDP opportunities available in [!DNL Adobe Brand Visibility]. The third-party platform remains the catalog system of record.
1. Review and deploy the opportunities in [!DNL Adobe Brand Visibility]. Optimize at Edge delivers PDP optimizations to AI agents at the merchant's storefront. Catalog optimizations are stored in [!DNL Adobe Commerce Optimizer], not written directly to the third-party platform.
1. Configure the third-party platform to subscribe to update events from [!DNL Adobe Commerce Optimizer] and retrieve optimized catalog data when it emits an event for a catalog optimization.
1. Sync the retrieved catalog updates to the third-party platform so the storefront can display the optimized catalog data.

This flow requires an integration that can receive events from [!DNL Adobe Commerce Optimizer] and retrieve catalog updates. The third-party platform remains the source of truth for its storefront catalog.

## Catalog Agent, Storefront MCP, and [!DNL Adobe Brand Visibility]{#catalog-agent-and-mcp}

For an [!DNL Adobe Commerce] integration, the Commerce catalog is the system of record for product data. For a third-party integration, the third-party platform remains the system of record and sends catalog data to [!DNL Adobe Commerce Optimizer]. The **Adobe Commerce Storefront MCP** (Model Context Protocol) provides a structured interface to Commerce catalog data for Adobe AI experiences.

**Catalog Agent** enables [!DNL Adobe Brand Visibility] to query catalog and PDP context, identify gaps, and propose improvements. Approved catalog enrichments follow the connected catalog workflow: they can be applied to [!DNL Adobe Commerce] or stored in [!DNL Adobe Commerce Optimizer] for a third-party platform to retrieve. These capabilities are described in [Use [!DNL Adobe Brand Visibility] with a commerce catalog](get-started/use-abv-with-commerce.md).

## How Catalog Agent improves catalog data for LLMs {#catalog-agent-optimizations}

Catalog Agent addresses discoverability through two complementary optimizations: product detail page enrichment and product catalog enrichment.

### Product detail page enrichment {#pdp-enrichment-overview}

**Product detail page (PDP) enrichment** suggests refinements to product page content so your merchandise reads more clearly when shoppers discover products through AI assistants and similar tools. The goal is to improve clarity and consistency without changing the storefront layout your team already merchandised. You review suggestions in [!DNL Adobe Brand Visibility] and deploy when you are ready.

After you deploy, spot-check the live product page to confirm the shopping experience still looks as you expect.

### Product catalog enrichment {#catalog-enrichment-overview}

**Product catalog enrichment** suggests clearer **product names** and **product descriptions** where copy is thin, vague, or inconsistent. Each suggestion includes context so your team can decide what to change. Approved updates are applied to an [!DNL Adobe Commerce] catalog or stored in [!DNL Adobe Commerce Optimizer] for a third-party commerce platform to retrieve and synchronize.

After updates reach the source catalog, every channel that reads those product fields can use the improved content. For third-party catalogs, this depends on how and when your platform retrieves updates from [!DNL Adobe Commerce Optimizer].

## Related topics {#related-topics}

- [Connect Adobe Commerce to Adobe Brand Visibility](get-started/connect-to-abv.md)
- [Use [!DNL Adobe Brand Visibility] with a commerce catalog](get-started/use-abv-with-commerce.md)
- [Integration limits and boundaries](boundaries-limits.md)
