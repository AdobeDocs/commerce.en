---
title: How Third-Party Commerce Integration Works
description: "Learn how a third-party commerce catalog connects to [!DNL Adobe Brand Visibility] through [!DNL Adobe Commerce Optimizer], from ingestion to sync-back."
role: Admin, User, Developer
recommendations: noCatalog
---
# How third-party commerce integration works

Merchants on platforms such as [!DNL Salesforce B2C Commerce], [!DNL SAP Commerce], or a homegrown platform can use [!DNL Adobe Brand Visibility] without replatforming. You keep your commerce platform, storefront, and catalog system, and send your product catalog to [!DNL Adobe Commerce Optimizer]. [!DNL Adobe Brand Visibility] uses that catalog to generate [PDP and catalog enrichment](../../enrich-products/overview.md) for you to review and approve.

>[!NOTE]
>
>This capability is available with both [!DNL Adobe Commerce Optimizer] and headless [!DNL Adobe Commerce Optimizer]. This guide uses [!DNL Adobe Commerce Optimizer] to refer to both.

## How data flows {#data-flow}

The following image shows how a third-party commerce catalog is sent to [!DNL Adobe Brand Visibility] through [!DNL Adobe Commerce Optimizer].

![Third-party integration overview](../../assets/abv-integration-overview.png)

| Direction | What moves |
| --- | --- |
| **External catalog to [!DNL Adobe Brand Visibility]** | Your connected catalog provides product and URL data that [!DNL Adobe Brand Visibility] uses to generate opportunities and suggestions. |
| **[!DNL Adobe Brand Visibility] to catalog and storefront** | Approved catalog enrichment is written as described in [Supported catalog sources](../../overview.md#supported-catalog-sources). Approved PDP enrichment is delivered to AI agents at the storefront through Optimize at Edge. |

The following video demonstrates the integration between Adobe Brand Visibility and Adobe Commerce Optimizer using a Salesforce Commerce Cloud storefront.

>[!VIDEO](https://video.tv.adobe.com/v/3509183)

## Benefits {#benefits}

- **No replatforming.** [!DNL Adobe Commerce Optimizer] works alongside your existing platform, storefront, and catalog system.
- **One feed for both optimizations.** A single catalog feed to [!DNL Adobe Commerce Optimizer] powers PDP enrichment and catalog enrichment.
- **Enrich once, use everywhere.** After you sync catalog enrichment back, it reaches your storefront, marketplaces, advertising feeds, and other channels that use your catalog.
- **No storefront changes for PDP enrichment.** It is served only to AI agents at the CDN edge, so you do not change storefront code or templates.
- **You stay in control.** Review and approve every suggestion before it goes live, and roll back at any time. Adobe never writes directly to your commerce platform.

## Architecture {#architecture}

![Third-party commerce architecture](../../assets/third-party-commerce-architecture.png){width="100%" zoomable="yes"}

1. **Send your catalog to [!DNL Adobe Commerce Optimizer].** An integration that runs in [!DNL Adobe App Builder] reads product data from your platform and sends it to [!DNL Adobe Commerce Optimizer].
1. **Review suggestions in [!DNL Adobe Brand Visibility].** [!DNL Adobe Brand Visibility] analyzes your catalog and product pages and generates PDP and catalog enrichment suggestions. You review, edit, and approve them.
1. **Deploy approved optimizations.**
   - **PDP enrichment (3a):** [!DNL Adobe Brand Visibility] deploys approved PDP optimizations to your CDN edge through Optimize at Edge. AI agents receive the enriched page. Shoppers receive your original page.
   - **Catalog enrichment (3b):** [!DNL Adobe Brand Visibility] writes approved catalog optimizations to [!DNL Adobe Commerce Optimizer] as a layer. Your base catalog in [!DNL Adobe Commerce Optimizer] is unchanged.
1. **Pull the optimized catalog back.** [!DNL Adobe Commerce Optimizer] emits an event when a product is optimized. A second App Builder integration listens for the event, reads the optimized product, and writes it to your catalog source of truth.

### What changes and where {#what-changes}

| | PDP enrichment | Catalog enrichment |
| --- | --- | --- |
| What changes | An AI-facing version of the product page with structured product data | Product name and description |
| Where the change lives | At the CDN edge | In [!DNL Adobe Commerce Optimizer] as the [!DNL Adobe Brand Visibility] layer, then in your catalog after you sync it back |
| Who sees it | AI agents only | Everyone, on every channel that uses your catalog |
| Changes to your catalog or commerce backend | None | Only what your sync-back integration writes |
| Developer work | Catalog ingestion | Catalog ingestion and a sync-back integration |
| Rollback | Roll back in [!DNL Adobe Brand Visibility]. The edge stops serving the optimization. | Roll back in [!DNL Adobe Brand Visibility]. [!DNL Adobe Commerce Optimizer] removes the layer, and your sync-back integration restores the original values. |

## Key concepts {#key-concepts}

| Term | Definition |
| --- | --- |
| Catalog source of truth | The system where your product data is managed today, such as your commerce platform or product information management (PIM) system. |
| Base catalog | The unchanged product data that you send to [!DNL Adobe Commerce Optimizer]. |
| Catalog source | A locale-specific set of product data in [!DNL Adobe Commerce Optimizer], such as `en-US`. You send each product once per catalog source. |
| Catalog layer | A set of overrides stored on top of the base catalog without changing it. [!DNL Adobe Brand Visibility] writes catalog enrichment to a layer named [!DNL Adobe Brand Visibility]. |
| Catalog view | A configured view of your [!DNL Adobe Commerce Optimizer] catalog that defines which catalog source and layers are returned. Reading a product through a catalog view returns the base catalog with layers merged in. |

## Adobe technologies {#adobe-technologies}

| Technology | Role in this solution |
| --- | --- |
| [!DNL Adobe Brand Visibility] | Provides AI visibility insights. Generates, deploys, and rolls back PDP and catalog optimizations. |
| [!DNL Adobe Commerce Optimizer] | Software as a service (SaaS) catalog and merchandising service. Stores your base catalog and the [!DNL Adobe Brand Visibility] layer, and provides the [!UICONTROL Data Sync] page, catalog views, and catalog events. |
| [!DNL Commerce Cloud Manager] | Provides your [!DNL Adobe Commerce Optimizer] tenant ID, region, and environment type. |
| [!DNL Adobe Commerce Optimizer] Data Ingestion API and SDKs | REST API and TypeScript/JavaScript and Java SDKs for sending products, attribute metadata, categories, price books, and prices. |
| [!DNL Adobe Commerce Optimizer] Merchandising GraphQL API | Reads the optimized product through a catalog view. |
| [!DNL Adobe Developer Console] | Creates the project, credentials, API services, and event registrations for your integrations. |
| [!DNL Adobe App Builder] and [!DNL Adobe I/O Runtime] | Host the ingestion and sync-back integrations as Runtime actions, with scheduling and application state storage. |
| [!DNL Adobe I/O Events] | Delivers [!DNL Adobe Commerce Optimizer] catalog events to your sync-back Runtime action. |

## Prerequisites {#prerequisites}

In addition to the [general prerequisites](../../prerequisites.md), you need:

| What you need | Why | Where to get it |
| --- | --- | --- |
| [!DNL Adobe Commerce Optimizer] tenant (start with a sandbox) | Stores your catalog and the optimized catalog. | [!DNL Commerce Cloud Manager]. Note the tenant ID, region (such as `na1`), and environment type. |
| [!DNL Adobe Developer Console] project in the same Adobe organization, created from the [!DNL Adobe App Builder] template | Hosts your ingestion and sync-back applications. | [!DNL Adobe Developer Console] |
| API services: [!DNL Adobe Commerce Optimizer Ingestion], [!DNL I/O Events], and [!DNL I/O Management API] | Let your applications send data to [!DNL Adobe Commerce Optimizer] and subscribe to its events. | [!DNL Adobe Developer Console] > [!UICONTROL Add service] |

## Implementation lifecycle {#implementation-lifecycle}

![Implementation lifecycle](../../assets/third-party-commerce-lifecycle.png){width="100%" zoomable="yes"}

| Step | What you set up | Owner | Done when |
| --- | --- | --- | --- |
| Before you start: [Prepare your catalog data](prepare-catalog-data.md) | A field mapping between your platform and [!DNL Adobe Commerce Optimizer] | Developer and merchandiser | The mapping covers core, intent, and relationship data. |
| [Step 1: Ingest the catalog](ingest-catalog.md) | An ingestion application and a catalog view | Developer | Products appear on the [!UICONTROL Data Sync] page and can be read through the catalog view. |
| [Step 2: Sync enriched data back](sync-back.md) | A sync-back application that writes enriched names and descriptions to your platform | Developer | The application is deployed and subscribed to [!DNL Adobe Commerce Optimizer] catalog events. |
| [Step 3: Connect [!DNL Adobe Commerce Optimizer]](../optimizer.md) | The connection between [!DNL Adobe Brand Visibility] and your tenant | [!DNL Adobe Brand Visibility] admin | [!DNL Adobe Brand Visibility] shows the connection as active. |

After you complete these steps, [!DNL Adobe Brand Visibility] reads your catalog from [!DNL Adobe Commerce Optimizer], and approved catalog enrichment flows back to your catalog source of truth automatically.
