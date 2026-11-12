---
title: Product Discovery for Third-Party Commerce
description: "Learn how to prepare a third-party commerce catalog for AI discovery with [!DNL Adobe Brand Visibility] and [!DNL Adobe Commerce Optimizer], from enrichment to sync-back."
role: Admin, User
recommendations: noCatalog
---

# Product discovery for LLMs on third-party commerce platforms

The following sections explain the solution, its capabilities, and its benefits.

## Product discovery for LLMs

Shoppers increasingly discover products by asking artificial intelligence (AI) assistants such as [!DNL ChatGPT], [!DNL Gemini], and [!DNL Perplexity]. Large language models (LLMs) need product information to recommend products. They need to understand what a product is, who it is for, what it costs, whether it is available, and how it compares with alternatives. This information might already exist in your catalog, but AI agents often cannot see it on your storefront. Product descriptions might also use technical terms that do not match shoppers' questions.

Product discovery for LLMs combines [!DNL Adobe Brand Visibility] and [!DNL Adobe Commerce Optimizer]. This solution helps merchants on commerce platforms such as [!DNL Salesforce B2C Commerce], [!DNL SAP Commerce], or a homegrown platform make products easier for AI agents to find, understand, and recommend.

You keep your existing commerce platform and storefront. You send your product catalog to [!DNL Adobe Commerce Optimizer]. [!DNL Adobe Brand Visibility] uses the catalog to generate two types of optimizations for you to review and approve:

- Product detail page (PDP) enrichment adds structured, machine-readable product information to your product pages. It is delivered at the content delivery network (CDN) edge and served only to AI agents. Shoppers see your pages unchanged.
- Catalog enrichment improves product names and descriptions so AI agents can understand each product's value. You sync the enriched catalog back to your catalog system so every sales channel can use it.

>[!NOTE]
>
>This capability is available with both [!DNL Adobe Commerce Optimizer] and headless [!DNL Adobe Commerce Optimizer]. This article uses [!DNL Adobe Commerce Optimizer] to refer to both.

### Included capabilities

| Capability | What it does | Where it is applied | What shoppers see |
| --- | --- | --- | --- |
| All [!DNL Adobe Brand Visibility] capabilities | Supports generative engine optimization workflows. Shows how your brand appears in AI answers, tracks agentic traffic, and generates optimizations for you to review and deploy. | [!DNL Adobe Brand Visibility] | Not applicable |
| PDP enrichment | Adds structured, machine-readable product information, including details, variants, use cases, and related products, to product pages for AI agents. | CDN edge, through [!DNL Optimize at Edge] | No change. Enriched content is served only to AI agents. |
| Catalog enrichment | Rewrites product names and descriptions to add shopper-relevant characteristics and use cases. | Stored in [!DNL Adobe Commerce Optimizer], then written back to your catalog source by you | Enriched names and descriptions appear on every channel that uses your catalog after you sync them back. |

### Benefits

- Keep your commerce platform, storefront, and catalog system. [!DNL Adobe Commerce Optimizer] works alongside them so you can support AI product discovery without replatforming.
- Give AI agents more context about products. Enrichment adds use cases, characteristics, and relationships that help agents match products to shopper questions.
- Apply catalog enrichment once and use it across channels. After you sync it back, the improved content reaches your storefront, marketplaces, advertising feeds, and other channels that use your catalog.
- Keep the shopper experience unchanged. PDP enrichment is delivered at the CDN edge and served only to AI agents, so you do not need to change storefront code or templates.
- Keep control of optimizations. Review and approve every suggestion in [!DNL Adobe Brand Visibility] before it goes live. You can roll back at any time.
- Use one feed for both optimizations. A single catalog feed to [!DNL Adobe Commerce Optimizer] powers PDP enrichment and catalog enrichment.

## Key concepts

If you are new to [!DNL Adobe Brand Visibility] or [!DNL Adobe Commerce Optimizer], review these terms before you start.

| Term | Definition |
| --- | --- |
| [!DNL Adobe Brand Visibility] | An Adobe application for generative engine optimization. It shows how your brand appears in AI answers, tracks agentic traffic, and generates optimizations for you to review and deploy. |
| [!DNL Adobe Commerce Optimizer] | An Adobe software as a service (SaaS) catalog and merchandising service. In this solution, [!DNL Adobe Commerce Optimizer] stores your product catalog and its enriched version. |
| Catalog source of truth | The system where your product data is managed today, such as your commerce platform or product information management (PIM) system. It remains your source of truth. |
| Base catalog | The unchanged product data that you send to [!DNL Adobe Commerce Optimizer]. |
| Catalog source | A locale-specific set of product data in [!DNL Adobe Commerce Optimizer], such as `en-US`. You send each product for each catalog source. |
| Catalog layer | A set of overrides stored on top of the base catalog without changing it. [!DNL Adobe Brand Visibility] writes catalog enrichment to a layer named [!DNL Adobe Brand Visibility]. |
| Catalog view | A configured view of your [!DNL Adobe Commerce Optimizer] catalog that defines which catalog source and layers are returned. Reading a product through a catalog view returns the base catalog with layers merged in. |
| [!DNL Adobe App Builder] | An Adobe framework for building and hosting custom integrations. You use it to run the applications that move catalog data between your platform and [!DNL Adobe Commerce Optimizer]. |
| [!DNL Adobe I/O Events] | An Adobe eventing service. [!DNL Adobe Commerce Optimizer] publishes catalog events through it, and your Runtime action subscribes to them. |
| Data Ingestion API (application programming interface) | The [!DNL Adobe Commerce Optimizer] Representational State Transfer (REST) API for sending products, attribute metadata, categories, price books, and prices. |

## How it works

The following sections show how catalog data moves between your commerce platform, [!DNL Adobe Commerce Optimizer], and [!DNL Adobe Brand Visibility], and how approved enrichment reaches AI agents or returns to your catalog.

### Architecture overview

The solution sends catalog data from your commerce platform to [!DNL Adobe Commerce Optimizer]. [!DNL Adobe Brand Visibility] generates optimizations for your review. Approved PDP optimizations are delivered to AI agents at the CDN edge, and approved catalog optimizations can be synced back to your catalog source.

![Third-party Commerce Architecture](/help/comm-abv-integration/assets/third-party-commerce-architecture.png){width="100%" zoomable="yes"}

1. Send your catalog to [!DNL Adobe Commerce Optimizer]. An integration that runs in [!DNL Adobe App Builder] reads product data from your commerce platform and sends it to [!DNL Adobe Commerce Optimizer]. Use a prebuilt connector where one exists, or build your own.
1. Review suggestions in [!DNL Adobe Brand Visibility]. [!DNL Adobe Brand Visibility] analyzes your catalog and product pages, then generates PDP and catalog enrichment suggestions. You review, edit, and approve the suggestions in the [!DNL Adobe Brand Visibility] user interface.
1. Deploy approved optimizations.
   - PDP enrichment (3a): [!DNL Adobe Brand Visibility] deploys approved PDP optimizations to your CDN edge through [!DNL Optimize at Edge]. AI agents receive the enriched page. Shoppers receive your original page.
   - Catalog enrichment (3b): [!DNL Adobe Brand Visibility] writes approved catalog optimizations to [!DNL Adobe Commerce Optimizer] as a layer. Your base catalog in [!DNL Adobe Commerce Optimizer] remains unchanged.
1. Pull the optimized catalog back. [!DNL Adobe Commerce Optimizer] emits an event when a product is optimized. A second App Builder integration listens for the event, reads the optimized product from [!DNL Adobe Commerce Optimizer], and writes it to your catalog source of truth. Your storefront and other channels then use the enriched content.

### PDP and catalog enrichment

| Dimension | PDP enrichment | Catalog enrichment |
| --- | --- | --- |
| What changes | An AI-facing version of the product page with structured product data | Product name and description |
| Where the change lives | At the CDN edge | In [!DNL Adobe Commerce Optimizer] as the [!DNL Adobe Brand Visibility] layer, then in your catalog after you sync it back |
| Who sees it | AI agents only | Everyone on every channel that uses your catalog |
| Changes to your catalog or commerce backend | None | Only when your sync-back integration writes the changes |
| Developer work | Catalog ingestion to [!DNL Adobe Commerce Optimizer] | Catalog ingestion to [!DNL Adobe Commerce Optimizer] and a sync-back integration to your host system |
| Rollback | Roll back in [!DNL Adobe Brand Visibility]. The edge stops serving the optimization. | Roll back in [!DNL Adobe Brand Visibility]. [!DNL Adobe Commerce Optimizer] removes the layer, and your sync-back integration restores the original values. |

### What Adobe changes

- PDP enrichment does not change your catalog in [!DNL Adobe Commerce Optimizer], your own catalog, your storefront code, or your commerce backend.
- Catalog enrichment is stored in [!DNL Adobe Commerce Optimizer] as a separate layer. [!DNL Adobe Commerce Optimizer] preserves your base catalog so you can return to the original values.
- Adobe does not write directly to your commerce platform. Your sync-back integration determines what is written, when it is written, and which fields are updated.

### Adobe technologies

| Technology | Role in this solution |
| --- | --- |
| [!DNL Adobe Brand Visibility] | Provides AI visibility insights. Generates, reviews, deploys, and rolls back PDP and catalog optimizations. |
| [!DNL Adobe Commerce Optimizer] | Stores your base catalog and the [!DNL Adobe Brand Visibility] layer. Provides the [!UICONTROL Data Sync] page, catalog views, and catalog events. |
| [!DNL Commerce Cloud Manager] | Provides your [!DNL Adobe Commerce Optimizer] tenant ID, region, and environment type. |
| [!DNL Adobe Commerce Optimizer] Data Ingestion API and software development kits (SDKs) | Send catalog data to [!DNL Adobe Commerce Optimizer]. SDKs are available for TypeScript/JavaScript and Java. |
| [!DNL Adobe Commerce Optimizer] Merchandising GraphQL API | Reads the optimized product through a catalog view. |
| [!DNL Adobe Developer Console] | Creates the project, credentials, API services, and event registrations for your integrations. |
| [!DNL Adobe App Builder] and [!DNL Adobe I/O Runtime] | Host the ingestion and sync-back integrations as Runtime actions. They include scheduling and application state storage. |
| [!DNL Adobe I/O Events] | Delivers [!DNL Adobe Commerce Optimizer] catalog events to your sync-back Runtime action. |

## Prerequisites

Gather the tenant, project, and API services that you need before you set up the connection.

### Accounts and access

| What you need | Why you need it | Where to get it |
| --- | --- | --- |
| [!DNL Adobe Commerce Optimizer] tenant (start with a sandbox) | Stores your catalog and the optimized catalog. | [!DNL Commerce Cloud Manager]. Note the tenant ID, region, such as `na1`, and environment type, either sandbox or production. |
| [!DNL Adobe Developer Console] project in the same Adobe organization, created from the [!DNL Adobe App Builder] template | Hosts your ingestion and sync-back applications. | [!DNL Adobe Developer Console] |
| API services added to the project: [!DNL Adobe Commerce Optimizer Ingestion], [!DNL I/O Events], and [!DNL I/O Management API] | Lets your applications send data to [!DNL Adobe Commerce Optimizer] and subscribe to [!DNL Adobe Commerce Optimizer] events. | [!DNL Adobe Developer Console] > [!UICONTROL Add service] |

## Prepare your catalog data

Use this guidance to map complete product information to the [!DNL Adobe Commerce Optimizer] catalog.

### Why completeness matters

[!DNL Adobe Brand Visibility] can use only the data that you send. A richer, more complete catalog in [!DNL Adobe Commerce Optimizer] supports better enrichment and helps AI agents match products to shopper requests. Send as much product data as you have, not only the minimum required fields. For details, see the [[!DNL Adobe Commerce Optimizer] Data Ingestion API documentation](https://developer.adobe.com/commerce/services/optimizer/data-ingestion/using-the-api).

AI agents look for three kinds of product information. Plan your data mapping to cover each kind:

| Layer | What it covers | Examples | [!DNL Adobe Commerce Optimizer] fields that carry it |
| --- | --- | --- | --- |
| Core | Basic facts | Name, price, availability, description, brand, and category | `name`, `description`, `shortDescription`, `prices`, `routes`, `attributes` |
| Meaning and intent | What the product is like and who it is for | Audience, material, color, fit, care, compatibility, and use cases | `attributes` (one per characteristic), `description` |
| Relationships | How products relate | Variant of, similar to, accessories, and bundles | `configurations`, `links`, `bundles` |

### How [!DNL Adobe Commerce Optimizer] organizes catalog data

- [!DNL Adobe Commerce Optimizer] stores all product and price data in one base catalog.
- Each product is sent for each catalog source, identified by `source.locale`, such as `en-US`. If you sell in several languages, send one version of each product per locale.
- Before you send products, define the attributes you use for each locale, including the code, label, data type, and search and listing behavior.
- Send categories, price books, and prices separately from products.
- Create catalog views and policies in the [!DNL Adobe Commerce Optimizer] user interface. They control which catalog source, layers, and subsets of data are returned when the catalog is read.
- Ingestion is asynchronous. The API accepts your request (`{"status": "ACCEPTED", "acceptedCount": n}`) and processes it in the background. Use the [!UICONTROL Data Sync] page in [!DNL Adobe Commerce Optimizer] to confirm that the data arrived.

>[!IMPORTANT]
>
>Send entities in this order: attribute metadata, categories, products, price books, and prices. Products reference attributes and categories. Prices reference price books.

## Implementation lifecycle

Set up the connection in three steps:

1. Ingest a catalog into [!DNL Adobe Commerce Optimizer].
1. Sync enriched data back to the source system.
1. Configure the [!DNL Adobe Commerce Optimizer] connection in [!DNL Adobe Brand Visibility].

After you complete them, [!DNL Adobe Brand Visibility] can read your catalog from [!DNL Adobe Commerce Optimizer], and approved catalog enrichment flows back to your catalog source of truth automatically.

![Implementation Lifecycle](/help/comm-abv-integration/assets/third-party-commerce-lifecycle.png){width="100%" zoomable="yes"}

| Step | What you set up | Main owner | Done when |
| --- | --- | --- | --- |
| 1. Ingest catalog into [!DNL Adobe Commerce Optimizer] | An ingestion application that sends your catalog to [!DNL Adobe Commerce Optimizer] and a catalog view. | Developer | Products appear on the [!DNL Adobe Commerce Optimizer] [!UICONTROL Data Sync] page and can be read through the catalog view. |
| 2. Sync enriched data back | A sync-back application that writes enriched names and descriptions to your platform. | Developer | The application is deployed and subscribed to [!DNL Adobe Commerce Optimizer] catalog events. |
| 3. Configure [!DNL Adobe Commerce Optimizer] in [!DNL Adobe Brand Visibility] | The connection between [!DNL Adobe Brand Visibility] and your [!DNL Adobe Commerce Optimizer] tenant. | [!DNL Adobe Brand Visibility] admin | [!DNL Adobe Brand Visibility] shows the [!DNL Adobe Commerce Optimizer] connection as active. |

### Step 1: Ingest the catalog

Build or deploy an ingestion application that reads product data from your platform and sends it to [!DNL Adobe Commerce Optimizer]. The application runs in [!DNL Adobe App Builder]. Then create a catalog view that [!DNL Adobe Brand Visibility] and your sync-back application use to read the catalog.

![Catalog ingestion application pattern](/help/comm-abv-integration/assets/third-party-commerce-ingestion-app.png){width="100%" zoomable="yes"}

#### Choose your approach

| Your platform | Approach |
| --- | --- |
| [!DNL Salesforce B2C Commerce] | Use the [!DNL Adobe Commerce Optimizer] SFCC Starter Kit and the [!DNL Adobe Commerce Optimizer] SFCC cartridge. Both are available on GitHub. |
| [!DNL SAP Commerce] | A prebuilt connector is planned for early December 2026. [TBD: link when available.] |
| Any other platform | Build your own ingestion application in App Builder with the [!DNL Adobe Commerce Optimizer] SDK. Use the [!DNL Adobe Commerce Optimizer] SFCC Starter Kit as a reference. |

#### Map your data

Draft your field mapping between your platform and [!DNL Adobe Commerce Optimizer] using the worksheet in Appendix A and the data guidance in [Prepare your catalog data](#prepare-your-catalog-data). Start with one locale and a limited set of products in an [!DNL Adobe Commerce Optimizer] sandbox, then expand.

#### Build an ingestion application

- Use the TypeScript SDK (`@adobe-commerce/aco-ts-sdk`) or the Java SDK. Configure the client with your credential, tenant ID, region, and environment. The SDK provides create, update, and delete methods for products, product metadata, categories, price books, and prices.
- Send attribute metadata first, then categories, products, price books, and prices.
- Most ingestion applications provide three types of sync:
  - Full sync loads the entire catalog the first time or rebuilds it.
  - Delta sync sends only what changed since the last run. Schedule it with an App Builder alarm trigger. The Salesforce reference runs it hourly at 15 minutes past the hour. Match the schedule to how often your catalog changes.
  - On-demand sync sends a specific list of stock keeping units (SKUs), which is useful for testing and fixes.
- Delta sync needs a way to find changes in your platform, such as last-modified timestamps, a change-tracking job, an export file, or webhooks. The Salesforce reference uses a cartridge that tracks changed objects and exposes them through a custom API.
- Map your platform data to the [!DNL Adobe Commerce Optimizer] schema, including fields, custom attributes, image roles, variants and `variantReferenceId`, category routes, and locales. Keep this mapping in one place in your code so it is easy to update.

#### Verify ingestion in [!DNL Adobe Commerce Optimizer]

1. In [!DNL Adobe Commerce Optimizer], go to **[!UICONTROL Setup]** > **[!UICONTROL Data sync]**.
1. Select the catalog source (locale) that you sent.
1. Check the total number of products in the catalog and the products received recently.
1. Search for a SKU and open its JavaScript Object Notation (JSON) data to confirm that the fields and attributes arrived as expected.

#### Create a catalog view

In the [!DNL Adobe Commerce Optimizer] user interface, create a catalog view for the catalog source that you sent. Include the [!DNL Adobe Brand Visibility] layer so that reading a product through the view returns the enriched name and description. Note the catalog view ID. You need it in Steps 2 and 3.

### Step 2: Sync enriched data back

When you approve catalog enrichment in [!DNL Adobe Brand Visibility], [!DNL Adobe Brand Visibility] writes it to [!DNL Adobe Commerce Optimizer] in a layer named [!DNL Adobe Brand Visibility]. [!DNL Adobe Commerce Optimizer] does not change your base catalog. The sync-back application is an [!DNL Adobe I/O Runtime] action in [!DNL Adobe App Builder] that listens for [!DNL Adobe Commerce Optimizer] catalog events, reads the enriched product, and writes changed fields to your platform. Your storefront and other channels can then use the enriched content.

![Catalog sync-back application pattern](/help/comm-abv-integration/assets/third-party-commerce-sync-back-app.png){width="100%" zoomable="yes"}

#### Decide where enriched data goes

| Question | Why it matters |
| --- | --- |
| Which field receives the enriched description? | Many platforms have short, long, and meta descriptions. Choose the field that your storefront displays on the product page. |
| How are locales stored, and does an update replace or merge them? | This determines whether you must send back all locales on every write. |

#### Build the sync-back application

1. Subscribe to [!DNL Adobe Commerce Optimizer] catalog events. In your [!DNL Adobe Developer Console] project, in the same workspace as your Runtime action, add an event registration:
   - Event provider: `Commerce SaaS Catalog Events`
   - Event: `Product Events ACO/CCDM` (`com.adobe.commerce.storefront.events.product.ccdm`)
   - Delivery method: Runtime action that points to your sync-back action.
1. Understand the event. The event is a notification only. It tells you which SKU changed, in which source, and how. It does not contain product content.
1. Filter events. The event feed covers every product change on your [!DNL Adobe Commerce Optimizer] tenant, not only enrichment. Process an item only when `instanceId` matches your tenant ID and the layer is [!DNL Adobe Brand Visibility]. Ignore all other events.
1. Read the enriched product. Query the [!DNL Adobe Commerce Optimizer] Merchandising GraphQL API through your catalog view. The `AC-View-ID` header selects the view, which determines the locale and layers returned:

   ```http
   POST https://<region>[-sandbox].api.commerce.adobe.com/<tenantId>/graphql
   Content-Type: application/json
   AC-View-ID: <catalog-view-id>

   {"query": "query { products(skus: [\"<sku>\"]) { sku name description } }"}
   ```

1. Map, compare, and write:
   - Map the [!DNL Adobe Commerce Optimizer] locale to your platform locale, and map the [!DNL Adobe Commerce Optimizer] fields to the fields you chose.
   - Read the current values from your platform and compare them. Write only fields that differ. If nothing differs, do nothing.
   - Write only the affected locale. Some platform APIs replace an entire localized field during an update. Send back every existing locale value unchanged to avoid deleting them.
   - Escape or format the text as your platform expects, such as HTML in description fields.
1. Handle rollback. When you roll back enrichment in [!DNL Adobe Brand Visibility], [!DNL Adobe Commerce Optimizer] removes the layer and sends a delete event. Treat it like an update: read the product through the catalog view again, which now returns your original base values, and write those values back.

### Step 3: Configure [!DNL Adobe Commerce Optimizer] in [!DNL Adobe Brand Visibility]

Connect [!DNL Adobe Brand Visibility] to your [!DNL Adobe Commerce Optimizer] tenant so [!DNL Adobe Brand Visibility] can read your catalog and write approved catalog enrichment back to [!DNL Adobe Commerce Optimizer].

1. Sign in to [!DNL Adobe Brand Visibility] and open the site you onboarded. **[TBD: exact navigation path.]**
1. Connect your [!DNL Adobe Commerce Optimizer] tenant. Have your [!DNL Adobe Commerce Optimizer] tenant ID, region, and environment type ready from [!DNL Commerce Cloud Manager]. **[TBD: fields required and whether the catalog view ID is entered here.]**
1. Click **[!UICONTROL Save]** and confirm that the connection is active. **[TBD: how [!DNL Adobe Brand Visibility] shows connection status.]**
