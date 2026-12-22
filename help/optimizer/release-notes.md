---
title: Adobe Commerce Optimizer Release Notes
description: Monthly release information for [!DNL Adobe Commerce Optimizer], including updates to the data ingestion REST API and GraphQL API for storefront catalog data retrieval.
feature: Release Notes
role: Admin, Developer, User, Leader
recommendations: noCatalog
badgeSaas: label="SaaS only" type="Positive" url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applies to Adobe Commerce as a Cloud Service and [!DNL Adobe Commerce Optimizer] projects only (Adobe-managed SaaS infrastructure)."
exl-id: e420d461-9ea2-4e32-aa37-230b14a297d7
TQID: 'https://experienceleague.adobe.com/apcpxN0AOniRcHDCa5MMAVWysxRO5mTcudXXXjET-Lo'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Release notes

The following release notes contain updates to [!DNL Adobe Commerce Optimizer], including:

* New features and improvements to [[!DNL Adobe Commerce Optimizer Studio]](overview.md#quick-tour).
* Updates to the [data ingestion REST API](https://developer.adobe.com/commerce/services/reference/rest/) and [GraphQL API for storefront catalog data retrieval](https://developer.adobe.com/commerce/services/reference/graphql/).

{{aco-api-updates-and-dropins}}

## December 2026

>[!BEGINSHADEBOX]

_December 22, 2026_

![New](../assets/new.svg) **Query product attribute data types**—The Catalog Service GraphQL API for CCDM now includes a `dataType` (`String`) field on the `ProductViewAttribute` type, so storefront consumers can identify an attributes's stored data type and choose how to parse and format its values. The type is not inferred from the attribute value. The field returns `UNKNOWN_DATA_TYPE` when type metadata is missing or unknown, so include a fallback in your code. <!--DATA-7208-->

{{aco-release}}

>[!ENDSHADEBOX]

## November 2026

>[!BEGINSHADEBOX]

_November 2, 2026_

![Fix](../assets/fix.svg) **Recommendation filter locale**—Clarified that the attribute list uses the catalog source associated with the first catalog view when you select **[!UICONTROL All Views]**. See [Recommendation filters](./merchandising/recommendations/filters.md).

_November 6, 2026_

![New](../assets/new.svg) **Third-party cart and checkout integrations**—Added guidance about integrating third-party cart and checkout services with [!DNL Adobe Commerce Optimizer]. See [Integrations](./integrations/integrations-overview.md#third-party-cart-and-checkout-integration).

![Fix](../assets/fix.svg) **Product Visuals storage**—Clarified that you can expand storage capacity for [!DNL Product Visuals] by upgrading your [!DNL AEM Assets] license. See [Limits and boundaries](./boundaries-limits.md#product-visuals-limits).

![Fix](../assets/fix.svg) **AEM Assets setup guidance**—Removed the standalone [!DNL Adobe Commerce Optimizer] setup flow for [!DNL AEM Assets] and directed setup guidance to the general [!DNL AEM Assets] configuration documentation. See [Integrations](./integrations/integrations-overview.md#product-visuals), [Catalog layers](./setup/catalog-layer.md), and [Product Visuals](./setup/product-visuals.md).

![New](../assets/new.svg) **Recommendation reference key**—Documented **[!UICONTROL Reference Key]** as an alternative to the recommendation ID when you configure a storefront recommendations block. See [Create and manage recommendations](./merchandising/recommendations/create.md#get-the-storefront-reference-key).

_November 16, 2026_

![New](../assets/new.svg) **Facet capacity**—Documented that you can increase the facet limit through a customer support request. See [Limits and boundaries](./boundaries-limits.md#catalog-views-and-policies).

{{aco-release}}

>[!ENDSHADEBOX]

## October 2026

>[!BEGINSHADEBOX]

_October 1, 2026_

![New](../assets/new.svg) **B2B shared catalog views**—Documented how B2B shared catalogs can be provisioned automatically as private catalog views, alongside the manual setup option for other use cases. Also clarified that restricted access key rotation is not automated. See [Private catalog views](./setup/private-catalog-view.md), [Restricted access keys](./setup/restricted-access-keys.md), [Data sync](./setup/data-sync.md), and the [launch checklist](./launch/launch-checklist.md).

_October 12, 2026_

![New](../assets/new.svg) **Out-of-stock recommendation filter**—Added the out-of-stock exclusion filter, which lets you prevent out-of-stock products from appearing in recommendation units. See [Recommendation filters](./merchandising/recommendations/filters.md#out-of-stock).

_October 14, 2026_

![Fix](../assets/fix.svg) **Intelligent Ranking Boost values**—Corrected the documented default value to `50` and the maximum value to `1000`. See [Create and manage merchandising rules](./merchandising/rules/add.md#intelligent-ranking-boost).

_October 16, 2026_

![Fix](../assets/fix.svg) **Default search rule name**—Updated the merchandising rule name from [!UICONTROL All product listings] to [!UICONTROL Default search rule] to match the Admin interface. See [Merchandising rules overview](./merchandising/rules/overview.md) and [Create and manage merchandising rules](./merchandising/rules/add.md).

_October 21, 2026_

![Fix](../assets/fix.svg) **Restricted access key limits**—Removed the per-environment restricted access key count from the documented limits. See [Limits and boundaries](./boundaries-limits.md#catalog-views-and-policies).

_October 22, 2026_

![New](../assets/new.svg) **Recommendation attribute filters**—Added guidance for enabling attribute filters through the Metadata API. See [Recommendation filters](./merchandising/recommendations/filters.md#attributes).

{{aco-release}}

>[!ENDSHADEBOX]

## September 2026

>[!BEGINSHADEBOX]

_September 3, 2026_

### Attribute ranking (beta)

[!DNL Adobe Commerce Optimizer] merchandising rules now support [**attribute ranking**](./merchandising/rules/add.md#attribute-ranking) for the **Default search rule**, **Category rule**, and **Search rule**. Automatically apply a **[!UICONTROL Boost]**, **[!UICONTROL Bury]**, or **[!UICONTROL Hide]** action to every product that matches one or more attribute conditions, such as brand or category, without selecting individual SKUs. Attribute ranking is in beta. [Learn more](./merchandising/rules/add.md#attribute-ranking).

_September 9, 2026_

![New](../assets/new.svg) **Multi-value HTTP header trigger policies**—Trigger policies using the `HTTP_HEADER` transport type can now receive multiple comma-separated values in a single header (for example, `AC-Policy-Vehicle: UNIVERSAL,veh-bolt-mammoth-limited-2025`). Policy filters using `IN` evaluate the values with `OR` semantics. Filters using `EQUALS`, `GREATER_THAN_EQUAL`, or `LESS_THAN_EQUAL` reject the request with a validation error if the header contains multiple values. This behavior applies only to trigger policies using the `HTTP_HEADER` transport. [Learn more](./setup/policies.md#multi-value-http-header-triggers).
<!--COMOPT-2439-->

{{aco-release}}

>[!ENDSHADEBOX]

## August 2026

>[!BEGINSHADEBOX]

_August 7, 2026_

![New](../assets/new.svg) **New `externalIds` field**—Added `externalIds` to Catalog Service GraphQL, exposing the external data source associated with a product so storefront and integration consumers can identify the originating data source. See [Return externalIds for a product](https://developer.adobe.com/commerce/services/optimizer/merchandising-services/use-cases#return-external-ids-for-a-product){target="_blank"}
<!--DATA-7307-->

![Fix](../assets/fix.svg) **Correct `refineProduct` response for configurable products**—Fixed an issue where the `refineProduct` query returned `priceRange: null` and `roles: ["hidden"]` for specific configurable products, ensuring accurate pricing and visibility information for storefront consumers.
<!--COMOPT-2367-->

{{aco-release}}

>[!ENDSHADEBOX]

## July 2026

>[!BEGINSHADEBOX]

_July 20, 2026_

![Fix](../assets/fix.svg) **Category navigation performance**—Applied performance optimizations to the category service, resulting in higher throughput and lower P99 latency for the `CategoryNavigation` query, improving service responsiveness and overall user experience under high load.
<!--DATA-7131 DATA-7250-->

{{aco-release}}

>[!ENDSHADEBOX]

## June 2026

>[!BEGINSHADEBOX]

_June 24, 2026_

<!-- v1.3 -->

![New](../assets/new.svg) **New `canEditQuantity` field**—Added `canEditQuantity` to `ProductViewOptionValueProduct` in Catalog Service GraphQL. It exposes the optional **User Defined** quantity setting for bundle selections from the Commerce Admin, so storefront consumers can determine whether a bundle selection's quantity is editable.
<!--COMOPT-2050-->

### Semantic search

[!DNL Adobe Commerce Optimizer] now supports **[semantic search]** on the [**Advanced search**](./settings.md#advanced-search) tab in **[!UICONTROL Settings]**. Semantic search uses AI to match products by meaning and context alongside keyword search, reducing empty search pages for natural-language queries. It is enabled by default for eligible English catalogs. You can optionally tune **[!UICONTROL Semantic boost]**, **[!UICONTROL Similarity threshold]**, and **[!UICONTROL Fuzzy search]** on the same tab. No attribute setup or storefront changes are required. [Learn more](./setup/semantic-search.md).

### Recommendation price filters (beta)

Product recommendation units now support [**price filters**](./merchandising/recommendations/filters.md#price) on the **[!UICONTROL Filter products]** step. Include or exclude candidates using **static** minimum and maximum ranges or **dynamic** rules on the product detail page that compare recommended products to the currently viewed product's **final computed price** from the storefront's active price book. Price rules filter the candidate set. They do not re-rank products. [Learn more](./merchandising/recommendations/filters.md#price).

{{aco-release}}

>[!ENDSHADEBOX]

## May 2026

>[!BEGINSHADEBOX]

### Intelligent Ranking Boost

[Merchandising rules](./merchandising/rules/add.md#intelligent-ranking-boost) for search, default product listings, and [category pages](./merchandising/rules/add.md#rule-types) now include **[!UICONTROL Intelligent Ranking Boost]**. You can adjust how strongly strategies such as **Most viewed** or **Trending** influence product order relative to textual relevance on search and behavioral signals on category listings. The rule preview reflects your setting. The boost is applied at query time, so you do not need a catalog resync when you change it.

### API updates

_May 28, 2026_

<!-- v1.2 -->

![Fix](../assets/fix.svg) **Complete navigation trees**—Tagged descendant categories are now correctly included in family-filtered `navigation` trees when an untagged intermediate node exists in the path. This fix ensures that shoppers see all relevant categories in the navigation, making it easier to browse and discover items.
<!--DATA-7183-->

![Fix](../assets/fix.svg) **Empty slug handling in `categoryTree` requests**—Fixed an issue where the [`categoryTree`](https://developer.adobe.com/commerce/services/reference/graphql/#categorytree) query returned an internal server error when the `slugs` argument included an empty string. Empty slug values are now ignored, so storefronts and integrations continue to resolve category data without failed requests.
<!--DATA-7184-->

![Fix](../assets/fix.svg) **`searchCategory` requests return case-insensitive, alphabetized results**—The `searchCategory` query now sorts search results alphabetically without case sensitivity, ensuring consistent and predictable ordering. Categories with shorter prefixes appear first when names are otherwise identical.
<!--COMOPT-2142-->

_May 4, 2026_

<!--v1.53-->

**Correct currency display**—Storefront product prices now display the correct currency code (for example, USD) for all product types. Previously, some products showed `NONE` instead of the expected currency, resulting in missing prices.

<!--DATA-7115-->

{{aco-release}}

>[!ENDSHADEBOX]

## April 2026

**Release date**: April 7, 2026

>[!BEGINSHADEBOX]

### Catalog rules

[Category rules](./merchandising/rules/add.md) extend merchandising rules so you can target categories and control product order on category pages with the same ranking and actions (pin, boost, bury) as search.

### Price filter (beta)

Recommendation filters now include a [price range filter](./merchandising/recommendations/filters.md#price) (minimum and maximum).

### API updates

_April 29, 2026_

<!--v1.52 release-->

**Request batching required** — The GraphQL API now enforces a maximum of 100 SKUs per request when you retrieve catalog data. See [documented limits and boundaries](https://experienceleague.adobe.com/en/docs/commerce/optimizer/boundaries-limits#product-discovery).

<!--DATA-7156-->

_April 17, 2026_

<!--v1.51 release-->

**Find categories by name with GraphQL** — The new [`searchCategory`](https://developer.adobe.com/commerce/services/reference/graphql/) query returns matching categories with pagination for storefronts and integrations. See the API reference for parameters and response fields. <!--COMOPT-1819-->

_April 7, 2026_

<!--v1.50 release-->

**Simpler category lookups** — The [categoryTree](https://developer.adobe.com/commerce/services/reference/graphql/#categorytree) query treats `family` as optional, so you can resolve categories by slug without supplying a family.

{{aco-release}}

>[!ENDSHADEBOX]

## March 2026

There were no [[!DNL Adobe Commerce Optimizer Studio]](overview.md#quick-tour) releases this month. See API updates below.

>[!BEGINSHADEBOX]

### API updates

_March 24, 2026_

Dynamic bundles now return a computed price range. <!--DATA-7014-->

{{aco-release}}

>[!ENDSHADEBOX]

## February 2026

**Release date**: February 19, 2026

>[!BEGINSHADEBOX]

### Catalog view for merchandising rules and recommendations

You can now specify a catalog view when you [create recommendation units](./merchandising/recommendations/create.md) or [merchandising rules](./merchandising/rules/add.md).

### API updates

_February 19, 2026_

<!--v1.48-->

**Richer category content for storefronts** — The [categoryTree](https://developer.adobe.com/commerce/services/reference/graphql/#categorytree) query now returns descriptions, images, and SEO meta tags so storefronts can render richer category pages.<!--DATA-6933-->

_February 12, 2026_

<!--v1.49-->

**Enhanced product data by category** — The GraphQL API adds the [`CategoryProductView`](https://developer.adobe.com/commerce/services/reference/graphql/#categoryproductview){target="blank"} type so you can query and filter products by category with fewer round trips.

{{aco-release}}

>[!ENDSHADEBOX]

## January 2026

There were no [[!DNL Adobe Commerce Optimizer Studio]](overview.md#quick-tour) releases this month. See API updates below.

>[!BEGINSHADEBOX]

### API updates

_January 19, 2026_

* **Richer categories support with the REST API** — [Categories API](https://developer.adobe.com/commerce/services/reference/rest/#operation/createCategories) operations now accept optional `metaTags`, `images`, and `description` values in addition to `families`, so you can provide richer merchandising and SEO detail for categories.

{{aco-release}}

>[!ENDSHADEBOX]

## December 2025

**Release date**: December 10, 2025

>[!BEGINSHADEBOX]

### Opportunities

Merchandisers can now get AI-powered recommendations through [Adobe Sites Optimizer](./manage-results/opportunities.md) to detect site issues and suggest performance fixes.

### Catalog layers

Merchandisers can now use [Catalog layers](./setup/catalog-layer.md) to overlay product data without editing the source catalog, manage layer priority, and use Adobe Sites Optimizer auto-fix.

{{aco-release}}

>[!ENDSHADEBOX]

## November 2025

There were no [[!DNL Adobe Commerce Optimizer Studio]](overview.md#quick-tour) releases this month. See API updates below.

>[!BEGINSHADEBOX]

### API updates

_November 21, 2025_

**Updated authentication instructions for the data ingestion REST API** — The instructions now reference OAuth access tokens and the correct Developer Console credential scopes for the data ingestion service. If your credential scopes are outdated, regenerate them to keep access.

_November 3, 2025_

<!-- v1.43 -->

**Layered, localized product content in GraphQL** — You can now deliver channel-specific, locale-aware product content from [!DNL Adobe Commerce Optimizer].

* Tailor product content by customer segment
* Apply locale-specific overrides without duplicating base catalog data
* Control field-level overrides with Layer Masks
* Use premium, seasonal, and mobile-optimized content layers

No GraphQL API schema change: layers apply through the existing `products` query and request headers. See [Catalog layer](./setup/catalog-layer.md).

{{aco-release}}

>[!ENDSHADEBOX]

## October 2025

**Release date**: October 14, 2025

>[!BEGINSHADEBOX]

### Commerce Optimizer Salesforce Commerce Connector

The [!DNL Commerce Optimizer Salesforce Commerce Connector] is a new App Builder starter kit that syncs Salesforce B2C Commerce catalog data into [!DNL Commerce Optimizer].<!--COMOPT-536-->

**For Admins:**

* Salesforce catalog changes (products, prices, metadata, price books) sync to [!DNL Commerce Optimizer] automatically.
* Runs outside [!DNL Adobe Commerce] for fewer integration touch points.
* Scheduled updates keep [!DNL Commerce Optimizer] data current for merchandising and recommendations.

**For Developers:**

* Extensible framework for ingesting Salesforce catalog into SaaS Merchandising Services.
* Reference implementations, design docs, and code samples for faster builds and troubleshooting.

### Layered search

* **Layered search (GA)** — Product search now supports `startsWith` and `contains` matching. See [Layered search and expanded search types](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search/#layered-search-and-expansion-of-search-types).

### API updates

* _October 17, 2025_

  **Add REST API support to ingest product layers** — Use the [Catalog layers API](https://developer.adobe.com/commerce/services/reference/rest/#tag/Product-Layers) to customize and override base product data for specific contexts, locales, or business requirements. After you create layers, you can apply and manage them from [Adobe Commerce Optimizer Studio](./setup/catalog-layer.md).<!--DATA-6632-->

* _October 14, 2025_

  **Programmatic category trees** — Create, update, and manage category trees for navigation and grouping via REST (global or channel-specific), at scale—up to 10,000 trees and 500 categories per tree. See [Categories](https://developer.adobe.com/commerce/services/reference/rest/#tag/Categories){target="blank"} in the _Catalog data ingestion REST API Reference_.<!--DCAT-2649-->

* _October 8, 2025_

  **Clearer category mapping for data ingestion** — New guidelines explain category slug format and hierarchy rules, and clarify that product `routes.path` values must match an existing category slug (for example, `men/clothing`).

{{aco-release}}

>[!ENDSHADEBOX]

## September 2025

There were no [[!DNL Adobe Commerce Optimizer Studio]](overview.md#quick-tour) releases this month. See API updates below.

>[!BEGINSHADEBOX]

### API updates

_September 23, 2025_

* **Manage categories using the REST API** — Use the [Categories API](https://developer.adobe.com/commerce/services/reference/rest/#operation/createCategories) to create and manage categories. Categories organize products into logical groups and support nested hierarchies through slug-based paths. After you assign categories to products, retrieve them with the GraphQL `[navigation](https://developer.adobe.com/commerce/services/reference/graphql/#navigation)` and `[categoryTree](https://developer.adobe.com/commerce/services/reference/graphql/#categorytree)` queries to render storefront menus and category trees.<!--DCAT-2626-->

{{aco-release}}

>[!ENDSHADEBOX]

## August 2025

**Release date**: August 28, 2025

>[!BEGINSHADEBOX]

### EU region now available

EU production region (**eu1**) is available for IMS organizations. When you [add a [!DNL Commerce Optimizer] instance](./get-started.md#step-1-create-an-instance) in Cloud Manager, choose **[!UICONTROL European Union]** as the **[!UICONTROL Region]** (production only).

The base production URLs for the European Union region are:

* Admin: `https://eu1.admin.commerce.adobe.com`
* REST and GraphQL: `https://eu1.api.commerce.adobe.com`

![Cloud Manager create instance dialog with Region field](./assets/create-instance.png){width="600" align="center" zoomable="yes"}

{{aco-release}}

>[!ENDSHADEBOX]
