---
title: Troubleshoot [!DNL Live Search]
description: Troubleshoot common [!DNL Live Search] issues, including ranking, duplicate results, error codes, facets, and sync timing.
role: Admin, Developer
feature: Services, Search
mini-toc-levels: 3
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
---
# Troubleshoot [!DNL Live Search]

This topic covers the issues that merchants run into most often with [!DNL Live Search], why they happen, and how to resolve them. Use it with [Best Practices](best-practice.md) when you investigate a relevance concern, and with [Add rules](rules-add.md) for merchandising configuration.

Each issue follows the same pattern: the symptom, its cause, and how to resolve it.

## Search relevance and ranking {#relevance}

These issues occur when search returns the right products in the wrong order, or returns loosely related products.

### A primary product ranks below its own accessories {#primary-below-accessories}

**Symptom:** A shopper searches for a specific product, often by SKU or model name, but related accessories or lower-value variants rank above it.

**Example:** A merchant sells a flagship LED light bar under model number `LH2569`. Searching `LH2569` returns a light bar cover, then a different light bar model, before the `LH2569` itself.

**Cause:** By default, [!DNL Live Search] ranks by keyword-based text relevance, not shopper intent. Several factors commonly combine to cause this:

- **Field-length normalization:** Shorter product names, which are typical of accessories, can score as high as or higher than longer, descriptive names, even when the longer name is the better match.
- **Keyword frequency:** If the search term appears more often in accessory names and descriptions than on the primary product, frequency-based scoring favors the accessory.
- **Thin behavioral data:** If intelligent ranking signals, such as *Most Purchased* and *Most Viewed*, have not accumulated for the primary SKU yet, nothing counteracts the text relevance.
- **No attribute that distinguishes primary products from accessories:** Without a boost, rule, or dedicated attribute, [!DNL Live Search] has no signal to prefer one over the other.

Text relevance often dominates ranking because its score is unbounded, while behavioral influence is capped. See [Intelligent ranking boost](rules-add.md#intelligent-ranking-boost).

**Resolution:**

1. Run the query in the **[!UICONTROL Test your rule]** pane to see how the top results rank. See [Add rules](rules-add.md).

   <!-- TBD (SME): The previous draft started with "Run the query with debugOptions/explain output enabled to see the score breakdown." Document how merchants enable debugOptions (or link to the developer documentation), then restore this step. -->

1. Reduce keyword duplication. Make sure accessory names and descriptions do not repeat the parent product's model number unnecessarily.
1. Create a targeted [search merchandising rule](rules-add.md) to pin or boost the primary SKU for its own query.
1. Confirm that intelligent ranking and eventing are configured correctly, so behavioral signals can accumulate. See [Leverage product metadata](best-practice.md#leverage-product-metadata) and [[!DNL Live Search] events](https://developer.adobe.com/commerce/services/shared-services/storefront-events/#live-search).
1. Test again in the **[!UICONTROL Test your rule]** pane, and monitor **[!UICONTROL Avg. click position]** in the [Performance workspace](performance.md).

### Partial-word and stemming matches return loosely related products {#partial-word-stemming}

**Symptom:** Searches return products that match only part of a word, or a different form of the word.

**Examples:**

- **Compound terms:** Searching for "icecream" returns products that contain only "ice" or only "cream," even if they are not ice cream products.
- **Stemming:** [!DNL Live Search] reduces words to their root form, so that "walking" and "walks" both match "walk." Occasionally a word stems to a short fragment that also matches an unrelated product.

**Cause:** [!DNL Live Search] breaks compound words into parts and stems words to their root form to support partial matches. For some terms, this surfaces unrelated products.

**Resolution:**

1. Confirm the behavior with the exact search term and the affected products.
1. Where a specific term consistently misfires, add a [synonym](synonyms-add.md) that maps the split and combined forms, or adjust a search rule, to reduce the impact.
1. If the issue affects a high-value search term, open a support ticket with the exact query and the current and expected results. Support can apply a targeted stemming exception for specific terms.

### Model name and number variations return unexpected results {#model-variations}

**Symptom:** Searches return irrelevant results when shoppers enter model names or identifiers in a different format from the catalog data.

**Example:** A shopper searches for `1855pro2`, but the product is stored as `18-55 Pro II`.

**Cause:** Differences in spacing, punctuation, and Roman numerals can prevent the query from matching the identifier as it appears in the catalog. As a result, search may return unrelated products or omit the intended product.

**Resolution:**

- Add [synonyms](synonyms-add.md) that map the formats, for example `1855pro2` to `18-55 Pro II`.
- When many products need variations, create a searchable product attribute that contains common aliases, such as `1855pro2`, `18-55 Pro II`, and `18 55 Pro 2`:

   1. Under **[!UICONTROL Storefront Properties]** for the attribute, set **[!UICONTROL Use in Search]** to **[!UICONTROL Yes]**.
   1. On the relevant products, add the search terms that you want to match.
   1. Wait for the next sync and index cycle.

   The product now appears for the additional terms.

## Search results accuracy {#accuracy}

These issues occur when results include duplicate products, leave out products, or differ between storefront surfaces.

### The same product appears more than once {#duplicate-results}

**Symptom:** The same product appears more than once in results.

**Cause:** Most commonly, the SKU of a product was changed while the product was enabled.

**Resolution:**

1. Set the SKU back to its original value.
1. Disable the product, and save it.
1. Wait until the product no longer appears in search results.
1. Update the SKU to the new value.
1. Enable the product again, and save it.

To prevent this, always disable a product before you change its SKU, wait for the sync, then update and enable it.

### Products are missing from search, category, or listing pages {#missing-products}

**Symptom:** Fewer products appear than expected. For example, a page size of 12 returns only 11 products.

**Causes and resolutions:**

- **Out-of-stock configuration mismatch:** If **[!UICONTROL Enable Product Listing Widgets]** is set to **[!UICONTROL No]** and **[!UICONTROL Display Out of Stock Products]** is set to **[!UICONTROL No]**, the [!DNL Live Search] API returns out-of-stock products, but the storefront removes them when it renders the page. Confirm that stock status changes have synced, and flush the Commerce page cache. Results are also cached for up to 15 minutes. **[!UICONTROL Display Out of Stock Products]** is not available in the [!DNL Adobe Commerce as a Cloud Service] Admin. See [Manage out-of-stock products](manage-out-of-stock-products.md).
- **A SKU was changed without disabling the product first:** See [The same product appears more than once](#duplicate-results).

To troubleshoot, run a GraphQL query directly against the catalog index, and compare the results with what the storefront page shows. See [GraphQL](graphql.md).

### The popover and the results page show different results {#popover-mismatch}

**Symptom:** The popover and the search results page return different results for the same query.

**Cause:** The popover and the results page use different configurations or caches. In hybrid or custom deployments, they might also use different search technologies. See [Storefront widgets](storefront-widgets.md).

**Resolution:** Confirm that both call [!DNL Live Search] in the same way, and that no legacy or fallback search implementation is still partially active.

## Errors when querying {#errors}

These errors are returned when you query [!DNL Live Search], from the storefront or directly through the API.

### Error code 1001: index not found {#error-1001}

**Cause:** The product index for the query has not been created yet, or entitlement or sync has not completed.

**Resolution:**

1. Confirm that your account entitlement is active.
1. Confirm that catalog data and attribute metadata synced successfully.
1. If the issue persists after the expected sync time, contact support with the environment ID and the exact query. For sync times, see [Indexing](indexing.md).

### Error code 1002: search execution error {#error-1002}

**Cause:** The attribute metadata does not match the facet configuration for that attribute. For example, the data type or filter type differs.

**Resolution:**

1. In the Admin, go to **[!UICONTROL Marketing]** > _[!UICONTROL SEO & Search]_ > **[!UICONTROL Live Search]** > **[!UICONTROL Faceting]**.
1. Compare the facet configuration with the attribute metadata for the attributes involved.
1. If you find a mismatch, such as numeric, multiselect, frontend input, or data type, remove the attribute from the facets, add it again, and publish.
1. Wait at least 15 minutes before you query again.
1. If the issue affects specific store views, repeat these steps for each store view.

### "Client ID is invalid" or API key errors {#api-key-errors}

**Cause:** The API key (`x-api-key`) does not match the environment that you are calling.

**Resolution:**

- For the production endpoint (`catalog-service.adobe.io/graphql`), use your **[!UICONTROL Production Public Key]** from the Commerce Services Connector.
- For the sandbox endpoint (`catalog-service-sandbox.adobe.io/graphql`), use the **[!UICONTROL Sandbox Public Key]**.

Confirm that the key matches the environment, then test again.

## Facets and filtering {#facets}

These issues affect which facets appear and how many options they return.

### An attribute does not appear in the facet list {#attribute-missing-from-facets}

**Cause:** The attribute is not filterable, or its metadata has not synced.

**Resolution:**

- Confirm that the attribute has the following storefront properties. For instructions,
  see [Add a facet](facets-add.md).
  - **[!UICONTROL Use in Search]**: `Yes`
  - **[!UICONTROL Use in Layered Navigation]**: `Filterable (with results)`
  - **[!UICONTROL Use in Search Results Layered Navigation]**: `Yes`
- Confirm that the attribute metadata synced successfully to [!DNL Catalog Service].

### A facet query returns no facets {#no-facets}

**Cause:** Facets are not configured for the store view, or attribute metadata has not synced.

**Resolution:**

- Confirm that facets are configured for the store view.
- Confirm that the attribute metadata synced to the indexing service.

### Facet options are capped at 100 {#facet-cap}

**Cause:** By default, a facet returns up to 100 options.

**Resolution:** To increase the limit, open a support ticket that describes your catalog size and use case. Adobe evaluates the performance impact before increasing it for your environment. See [Boundaries and limits](boundaries-limits.md#facets).

## Product types {#product-types}

Some product types require a minimum version of the data export module.

### Bundle and grouped products do not appear correctly {#bundle-grouped}

**Cause:** Bundle and grouped products are supported, but require `commerce-data-export` version 101.3.1 or later.

**Resolution:** Confirm your module version, and update it if needed, before you troubleshoot further.

## Configuration changes and sync timing {#sync-timing}

Changes in the Admin or the catalog take time to reach search results. Use this section when a change does not appear as expected.

### A change is not reflected in search results yet {#change-not-reflected}

**Cause:**

- Search results are cached for up to 15 minutes.
- Changes to product attribute metadata, such as searchable, sortable, or filterable settings, and changes to synonyms require a reindex.

For how long each type of change takes, see [Indexing](indexing.md).

**Resolution:** To bypass the cache while you test, do one of the following:

- In the [!DNL Live Search] Admin, use the **[!UICONTROL Test your rule]** pane when you add a rule.
- Pass the HTTP header `Magento-Is-Preview: true`.

## Merchandising and synonym limits {#limits}

[!DNL Live Search] limits the number of rules, synonyms, and attributes that you can configure.

### You reached a merchandising, synonym, or attribute limit {#limit-reached}

**Cause:** [!DNL Live Search] enforces default limits to protect performance at scale, for example 50 search merchandising rules and 200 synonyms per store view. Other limits apply to manual ranking events per rule, to sortable, filterable, and searchable attributes, and to facet values.

**Resolution:** If your catalog size or use case requires a higher limit, open a support ticket that describes your catalog and configuration. Adobe evaluates increases case by case. See [Boundaries and limits](boundaries-limits.md).

## Frequently asked questions {#faq}

+++Can I combine an intelligent ranking strategy, such as Most Purchased, with a manual sort option?

No. Intelligent ranking strategies cannot be combined with regular sort options.

+++

+++Can I create a manual sort order on an attribute, for example to show top brands first instead of alphabetically?

No. Manual sort order on an attribute is not currently supported.

+++

+++Can I disable [!DNL Live Search] on category pages and use it only for the search page?

No. [!DNL Live Search] applies category merchandising by default wherever it is enabled. See [Category merchandising](category-merch.md).

+++

+++Does [!DNL Live Search] support multi-source inventory?

Yes. [!DNL Live Search] 4.0.0 and later support Inventory Management (formerly known as Multi-Source Inventory, or MSI) when `commerce-data-export` is version 102.2.0 or later. See [Release notes](release-notes.md).

+++

+++Do the PLP widget and the popover use the same data source?

No. The popover uses the search service directly. The PLP widget uses the Catalog Storefront Service, which provides more data, such as category names and variant information, at the cost of slightly higher latency. See [Storefront widgets](storefront-widgets.md).

+++

+++How long does intelligent ranking take to reflect new shopper behavior?

Intelligent ranking signals, such as *Most Purchased* and *Most Viewed*, depend on shopper activity that is collected through eventing and processed several times a day. Allow several days to weeks of representative traffic before you evaluate the impact.

+++

## More help {#more-help}

For more troubleshooting, see the following knowledge base articles:

- [[!DNL Live Search] catalog not synchronized](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-catalog-data-sync)
- [[!DNL Live Search] dashboard and search result ranking is incorrect](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-dashboard-ranking-incorrect)
- [[!DNL Live Search] facets are not alphabetically sorted](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-facets-not-sorted)

If you need more help, contact [Adobe Commerce Support](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide).
