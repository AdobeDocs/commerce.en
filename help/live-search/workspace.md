---
title: Setting up Live Search
description: The [!DNL Live Search] workspace is used to configure, manage, and monitor search performance.
exl-id: 07c32b26-3fa4-4fae-afba-8a10866857c3
TQID: https://experienceleague.adobe.com/RQ6BKo7AknERkwrXylYHNAuD-FDxLvG74nU1YvuVgwE
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
---
# Setting up Live Search

The workspace is where you configure, manage, and monitor the performance of [!DNL Live Search]. The menu across the top provides access to the tools in each functional area. The available features reflect the current menu selection.

![Workspace](assets/workspace.png)

## Data collection

To ensure that each functional area on the workspace contains the correct data, you need to configure data collection based on the selected storefront implementation:

1. Luma - Data collection is available by default.
1. Headless - Data collection must be configured manually, depending on storefront implementation.

For an introduction to the linked developer resources, see [Adobe Commerce Storefront Events Guide](./developer-documentation.md) in the Adobe Developer documentation. This guide explains storefront events, event collection, and configuration.

To get more information about the required events that you need to add for a headless storefront, refer to the following documentation:

- [Required events](https://developer.adobe.com/commerce/services/shared-services/storefront-events/#live-search) for Live Search dashboard.
- [Storefront events collector](https://developer.adobe.com/commerce/services/shared-services/storefront-events/reference/event-framework/) that needs to be added as a prerequisite.
- [Examples](https://github.com/adobe/commerce-events/tree/main/examples) of the events structure.

### Healthcare customers

If you are a healthcare customer and you installed the [Data Services HIPAA extension](../data-connection/hipaa-readiness.md#installation), which is part of the [Data Connection](../data-connection/overview.md) extension, [!DNL Live Search] no longer captures storefront event data. This is because storefront event data is generated client-side. To continue capturing and sending storefront event data, re-enable event collection for [!DNL Live Search]. To learn more, see [general configuration](https://experienceleague.adobe.com/en/docs/commerce-admin/config/general/general#data-services).

## Set the scope

Initially the [scope](https://experienceleague.adobe.com/en/docs/commerce-admin/start/setup/websites-stores-views#scope-settings) of all [!DNL Live Search] settings is set to `Default Store View`. If your [!DNL Commerce] installation includes multiple store views, set **Scope** to the [store view](https://experienceleague.adobe.com/en/docs/commerce-admin/start/setup/websites-stores-views) where your facet settings apply.

## Menu Options

| Option | Description |
|--- |--- |
| [Performance](performance.md) | Dashboard provides insight into product search performance. |
| [Faceting](facets.md) | High-performance filtering that uses multiple dimensions of attribute values to refine search criteria. |
| [Synonyms](synonyms.md) | Extend the reach of search to include words shoppers might use to find products that differ from those in your catalog. |
| [Search Merchandising](rules.md) | Shape the search experience with logical rules that trigger scheduled actions. Boost, bury, pin, or hide products to calibrate search results to support your business goals. |
| [Category Merchandising](category-merch.md) | Apply rules and Intelligent Merchandising on the Category level. |
| [GraphQL](graphql.md) | Developers who are logged into the Admin of your store can compose and test queries with actual catalog data. To learn more, go to [GraphQL Overview](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/) in the [!DNL Live Search] developer documentation. |
| [Settings](settings.md) | Manage semantic search (enabled by default for [!DNL Adobe Commerce as a Cloud Service]), configure price facet grouping for the storefront, and set the indexing language. |

## Set attributes as searchable

To produce highly-targeted results, review the set of [searchable](https://experienceleague.adobe.com/en/docs/commerce-admin/catalog/product-attributes/product-attributes) (`searchable=true`) product attributes. To ensure relevancy, make attributes searchable only if they contain content that has a clear and concise meaning. Avoid using attributes that contain less precise, lengthy text such as `description`, which although search-enabled by default, can reduce the precision of search results. For example, if a person searches for "shorts" and there are shirts with a description that includes the term "short sleeves," the shirts appear in the search results.

To allow attributes to be searchable, complete the following steps:

1. In the Admin, go to **Stores** > *Attribute* > **Product**.
1. Select the attribute you want to be searchable, such as `color`.
1. Select **Storefront Properties** and set **Use in Search** to `yes`.

[!DNL Live Search] also respects the [weight](https://experienceleague.adobe.com/en/docs/commerce-admin/catalog/catalog/search/search-results#weighted-search) of a product attribute, as set within Adobe Commerce. Attributes with a higher weight appear higher within the search results.

The following attributes are always searchable:

- `sku`
- `name`
- `categories`

>[!TIP]
>
>Choosing which attributes to make searchable has a significant impact on search quality. See [Leverage Product Metadata](best-practice.md#leverage-product-metadata) in the _Best Practices Guide_ for detailed guidance on selecting searchable attributes and avoiding common configuration issues.

### Attribute behavior in complex products

For complex product types (configurable, bundle, and grouped products), [!DNL Live Search] indexes attribute values from both parent and child products, allowing a parent product to be associated with multiple values for the same attribute. This enables variant-based filtering; for example, a configurable shirt appears when filtering by "blue" if any variant is blue, even if the parent product does not have a color set.

This behavior works well for attributes such as color and size, but it can produce unexpected results for attributes that describe the product as a whole, such as `new_arrival`, `product_ranking`, `promotion_label`, and custom prices.

For example, suppose the configurable product (SKU-001) has `new_arrival = true`, while its child variant SKU-001-01 has `new_arrival = false`. When variant values are aggregated for the parent product, SKU-001 is indexed with both `new_arrival = true` and `new_arrival = false`. As a result, the parent product can appear in search results for either value, even though each value applies to a different variant.

### Layered search and expansion of search types

Layered search, or search within a search, is a powerful, attribute-based filtering system that extends the traditional search functionality to include additional search parameters. These additional search parameters allow more precise and flexible product discovery.

>[!NOTE]
>
>Layered search is available in Live Search 4.6.0.

With layered search you can:

- Enable shoppers to search within the search results.
- To refine the results further, use `startsWith` and `contains` search indexation in the second layer of the layered search.

The advanced search capabilities are implemented through the `filter` parameter in the [`productSearch` query](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search) using specific operators:

- **Layered search** - Search within another search context - With this capability, you can perform up to two layers of search for your search queries. For example:

  - **Layer 1 search** - Search for "motor" on `product_attribute_1`.
  - **Layer 2 search** - Search for "part number 123" on `product_attribute_2`. This example searches for "part number 123" within the results for "motor".

  Layered search is available for both `startsWith` search indexation and `contains` search indexation in the second layer of the layered search, as described below:

- **startsWith search indexation** - Search using `startsWith` indexation. This new capability allows:

  - Searching for products where the attribute value starts with a specified string.
  - Configuring an "ends with" search so shoppers can search for products where the attribute value ends with a particular string. To enable an "ends with" search, the product attribute needs to be ingested in reverse and the API call should also be a reversed string. For example, if you want to search for a product name that ends with "pants", you need to send this as "stnap".

- **contains search indexation** - Search an attribute using contains indexation. This new capability allows:

    - Searching for a query within a larger string. For example, if a shopper searches for the product number "PE-123" in the string "HAPE-123".

        >[!NOTE]
        >
        >This search type differs from the existing [phrase search](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search#phrase), which supports autocomplete by matching the beginnings of words. For example, if a product attribute value is "outdoor pants", a phrase search returns results for "out pan" because "out" and "pan" match the beginnings of words in the value. It does not return results for "oor ants" because those strings occur within the words. A contains search matches text anywhere within a word, so it returns results for "oor ants".

These new conditions enhance the search query filtering mechanism to refine search results. These new conditions do not affect the main search query.

#### Implementation

1. To make a product attribute searchable, go to the Admin and [set a product attribute](https://experienceleague.adobe.com/en/docs/commerce-admin/catalog/product-attributes/product-attributes-add#step-5-describe-the-storefront-properties).

    See the list of searchable [attributes](https://experienceleague.adobe.com/en/docs/commerce-admin/catalog/product-attributes/attributes-input-types).

1. Specify the search capability for that attribute, such as **Contains** (default) or **Starts with**. You can specify a maximum of six attributes to be enabled for **Contains** and six attributes to be enabled for **Starts with**. Additionally, for the **Contains** indexation, string length is limited to 50 characters or less.

    ![Specify search capability](./assets/search-filters-admin.png)

1. See the [developer documentation](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search#filtering-using-search-capability) for examples of how to update your [!DNL Live Search] API calls using the new `contains` and `startsWith` search capabilities.

    You can implement these new conditions on your search results page. For example, you can add a new section on the page where the shopper can further refine their search results. You can allow shoppers to select specific product attributes, such as "Manufacturer", "Part Number", and "Description". From there, they search within those attributes using the `contains` or `startsWith` conditions.

### When to use layered search rather than facets

Layered search and facets serve different purposes in product discovery, and choosing between them depends on your specific use case:

**Use layered search when:**

- You need to search within search results using multiple criteria.
- Working with part numbers, SKUs, or technical specifications where users know partial information.
- Shoppers need to narrow down results step-by-step with nested criteria.
- You want to reduce the number of API calls by combining multiple search criteria in a single query.
- You need to implement business-specific search patterns that go beyond standard faceted navigation.

**Use facets when:**

- Providing typical category, price, brand, and attribute filtering
- Offering intuitive filter options that users can easily understand and select
- Showing available options based on current search results
- Displaying filter counts and ranges that help users understand available options
- Working with common product characteristics like color, size, material, and so on.

**Best Practice:** Use layered search for complex, technical searches where users have specific criteria, and use facets for standard e-commerce filtering where users want to explore and narrow down options visually.

## Facets and synonyms

Facets and synonyms are another way you can enhance the search experience for your shoppers.

[Facets](facets.md) are product attributes that are defined in [!DNL Live Search] to be filterable. You can set any filterable attribute as a facet in [!DNL Live Search], but there are [limits](boundaries-limits.md) to how many facets you can search for at one time.

>[!NOTE]
>
>A product attribute is filterable only if it has the required properties: *Use in Search = Yes*, *Use in Search Results Layered Navigation=yes*, and *Use in Layered Navigation=Filterable (with results)*. If these properties are missing or not set correctly, the attribute is not visible in the Facet configuration. For configuration instructions, see [Add a Facet](facets-add.md#step-1-add-a-facet).

[Synonyms](synonyms.md) are terms that you can define to help guide users to the correct product. Users looking for pants might type in "trousers" or "slacks". You can set synonyms so that these search terms get users to the "pants" results.

## Commerce configuration settings

The following section describes the supported and unsupported Commerce configuration settings for [!DNL Live Search].

### Supported configuration values

>[!IMPORTANT]
>
>Adobe recommends that you use the product listing widgets, enabled by default in Live Search 4.0.0. The widgets are targeted to replace adapter implementation in future releases. To learn more, see [enable product listing widgets](install.md#enable-product-listing-widgets).

|Commerce Configuration Setting|Description|Supported by Popover|Supported by Adapter|
|---|---|---|---|
|Stores > Configuration > Catalog > Catalog > Catalog Search > Allow All Products per Page|If set to `Yes`, includes the `ALL` option in the "Show per Page" control.| Yes. Max 100 products|Yes. Max 100 products|
|Stores > Configuration > Catalog > Catalog > Catalog Search > Minimal Query Length|The minimum number of characters allowed in a catalog search.|Yes|Yes|
|Stores > Configuration > Catalog > Catalog > Catalog Search > Products per Page on Grid Allowed Values|Determines the number of products displayed in Grid View.|Yes|Yes|
|Stores > Configuration > Catalog > Catalog > Catalog Search > Products per Page on Grid Default Value|Determines the number of products displayed per page by default in grid view.|Yes. Max 100 products|Yes. Max 100 products|
|Stores > Configuration > Catalog > Inventory > Display Out of Stock Products|Displays products that are out of stock. Not available in the [!DNL Adobe Commerce as a Cloud Service] Admin. See [Manage out-of-stock products](manage-out-of-stock-products.md#api-filter).|Yes|Yes|
|Stores > Configuration > Currency > Default Display Currency|The primary currency used to display prices.|Yes|Yes|
|Stores > Configuration > General > Currency Setup > Currency Options > Base Currency|The primary currency used for all online payment transactions.|Yes|Yes|

Prices in the Widget Product Listing Page and Popover are converted to the Default Display Currency using the configured Currency Rates.

### Unsupported configuration values

|Commerce Configuration Setting|Description|Notes|
|---|---|---|
|Stores > Configuration > Catalog > Storefront > List Mode|Determines the format of the search results list.|Renders correctly, but events are not sent for some page interactions|
|Stores > Configuration > Catalog > Catalog > Catalog Search > Maximum Query Length|The maximum number of characters allowed in a catalog search.|Not implemented; Search Services accepts up to 255 characters|
|Configuration > Sales > Tax > Price Display Settings > Display Product Prices In Catalog|Determines if product prices published in the catalog include or exclude tax, or show two versions of the price; one with, and the other without tax||
|Stores > Configuration > Catalog > Storefront > Product Listing Sort By|Determines the sort order of the search results list.|Does not apply to the [!DNL Live Search] [Product Listing Page Widget](plp-styling.md)|

## Default attribute values

The following product attributes have [storefront properties](https://experienceleague.adobe.com/en/docs/commerce-admin/catalog/product-attributes/product-attributes) that [!DNL Live Search] uses and enables by default.

| Property | Storefront Property | Attribute |
|---|---|---|
| Sortable | Used for Sorting in Product Listing | `price`|
| Searchable | Use in Search | `price` <br />`sku`<br />`name`|
| FilterableInSearch | Use in Layered Navigation - Filterable (with results)| `price`<br />`visibility`<br />`category_name`|

## Default non-system attribute properties

The following table shows the default search and filterable properties of non-system attributes, including those that are specific to the Luma sample data. To make the attribute searchable in both [!DNL Live Search] and native Adobe Commerce, set the *Use in Search* attribute property to `Yes`.

| Attribute Code | Searchable | Use in Layered Navigation |
|--- |--- |--- |
| activity | Yes | Filterable (with results) |
| attributes_brand | Yes | No |
| brand | Yes | No |
| climate | Yes | Filterable (with results) |
| collar | Yes | Filterable (with results) |
| color | Yes | Filterable (with results) |
| cost | Yes | No |
| eco_collection | Yes | Filterable (with results) |
| gender | Yes | Filterable (with results) |
| manufacturer | Yes | Filterable (with results) |
| material | Yes | Filterable (with results) |
| purpose | Yes | Filterable (with results) |
| strap_bags | Yes | Filterable (with results) |
| style_general | Yes | Filterable (with results) |

## Default system attribute properties

The following table shows the default search and filterable properties of system attributes.

| Attribute Code | Searchable | Use in Layered Navigation |
|--- |--- |--- |
| allow_open_amount | Yes | Filterable (with results) |
| description | Yes | No |
| name | Yes | No |
| price | Yes | Filterable (with results) |
| short_description | Yes | No |
| sku | Yes | No |
| status | Yes | No |
| tax_class_id | Yes | No |
| url_key | Yes | No |
| weight | Yes | No |
