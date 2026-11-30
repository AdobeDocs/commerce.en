---
title: Integrate Commerce Catalogs with [!DNL Adobe Brand Visibility]
description: Learn how connecting an Adobe Commerce, Adobe Commerce Optimizer, or third-party commerce catalog to [!DNL Adobe Brand Visibility] helps AI assistants find, understand, and recommend your products.
role: Admin, User, Leader, Developer
recommendations: noCatalog
---
# Integrate commerce catalogs with [!DNL Adobe Brand Visibility]

[!DNL Adobe Brand Visibility] is an enterprise solution that helps brands monitor, analyze, and optimize how their content appears in answers from large language models (LLMs) and AI assistants. As shoppers increasingly use AI tools to research and discover products, [!DNL Adobe Brand Visibility] helps ensure that your brand and catalog are cited accurately and surfaced in context.

Connecting a commerce catalog lets [!DNL Adobe Brand Visibility] move from broad content insights to **catalog-aware** recommendations. You can:

- **Identify** gaps and inconsistencies in catalog data, such as titles, descriptions, and structured attributes, that affect how LLMs interpret your products.
- **Review** suggested improvements with supporting context, including justifications and before-and-after comparisons.
- **Deploy** approved optimizations to your catalog and storefront, and roll them back when needed.

Your catalog remains the source of truth. You review and approve every suggestion before it goes live.

>[!NOTE]
>
>This guide covers the Commerce side of the integration. For general information about [!DNL Adobe Brand Visibility], see the [[!DNL Adobe Brand Visibility] documentation](https://experienceleague.adobe.com/en/docs/brand-visibility/using/home).

## Who this guide is for {#who-this-is-for}

- **Digital marketers and merchandisers** who want product data to be accurate and consistent in AI-generated answers and need a controlled way to improve catalog copy at scale.
- **Commerce administrators** who own catalog integrity, Admin processes, and the integrations (API, CSV, PIM) that feed product attributes.
- **Developers** who build the ingestion and sync-back integrations required for a third-party commerce platform.

## Enrichment types {#enrichment-types}

The integration provides two types of optimization. For details, see the [Enrichment overview](enrich-products/overview.md).

| | Product catalog enrichment | Product detail page (PDP) enrichment |
| --- | --- | --- |
| What changes | Product names and descriptions | An AI-facing version of the product page with structured product data |
| Who sees it | Everyone, on every channel that uses your catalog | AI agents only. Shoppers do not see changes to your pages. |
| How it is delivered | Written to your catalog (see the table below) | [Optimize at Edge](https://experienceleague.adobe.com/en/docs/brand-visibility/using/resources/optimize-at-edge/overview), at the content delivery network (CDN) edge |

## Supported catalog sources {#supported-sources}

How approved **catalog** enrichment reaches your catalog depends on where your catalog is managed. PDP enrichment works the same way for every source.

| Catalog source | Where approved catalog enrichment goes | Connection guide |
| --- | --- | --- |
| [!DNL Adobe Commerce] on cloud infrastructure or on-premises | Applied to product fields in the [!DNL Adobe Commerce] catalog. Admin users can override the enriched values. | [Connect an [!DNL Adobe Commerce] catalog](connect-to-abv/cloud-on-prem.md) |
| [!DNL Adobe Commerce Optimizer] (including headless) | Stored in [!DNL Adobe Commerce Optimizer] as a catalog layer named [!DNL Adobe Brand Visibility]. The base catalog is unchanged. | [Connect an [!DNL Adobe Commerce Optimizer] catalog](connect-to-abv/optimizer.md) |
| Third-party commerce platform, such as [!DNL Salesforce B2C Commerce] or [!DNL SAP Commerce] | Stored in [!DNL Adobe Commerce Optimizer] as a layer. Your sync-back integration retrieves the values and writes them to your platform. | [How third-party integration works](connect-to-abv/third-party/overview.md) |

<!-- TBD (SME): Adobe Commerce as a Cloud Service was listed as supported in the previous draft. Confirm whether it is supported and which connection path it uses, then add a row. -->

## How data flows {#data-flow}

![Integration overview](./assets/abv-integration-overview.png)

| Direction | What moves |
| --- | --- |
| **Catalog to [!DNL Adobe Brand Visibility]** | Your connected catalog provides product and URL data that [!DNL Adobe Brand Visibility] uses to generate opportunities and suggestions. |
| **[!DNL Adobe Brand Visibility] to catalog and storefront** | Approved catalog enrichment is written as described in [Supported catalog sources](#supported-sources). Approved PDP enrichment is delivered to AI agents at the storefront through Optimize at Edge. |

## Get started {#get-started}

1. Review the [prerequisites](prerequisites.md).
1. [Choose a connection path](connect-to-abv/overview.md) and connect your catalog.
1. [Review and deploy enrichment opportunities](enrich-products/overview.md).

## Related topics {#related-topics}

- [Limits and boundaries](boundaries-limits.md)
- [Release notes](release-notes.md)
