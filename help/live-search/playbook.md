---
title: "[!DNL Live Search] Playbook"
description: Troubleshoot common [!DNL Live Search] issues, including ranking, duplicate results, error codes, facets, and pricing, with step-by-step fixes.
role: Admin, Developer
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
# Playbook

This guide walks through the scenarios merchants run into most often with [!DNL Live Search], why they happen, and how to resolve them. Use it alongside [Best Practices](best-practice.md) when investigating a relevance concern, and [Search rules](best-practice.md#search-rules) for merchandising-specific configuration.

## Search relevance and ranking

### A primary product ranks below its own accessories

A shopper searches for a specific product (often by SKU or model name), but related accessories or lower-value variants rank above it.

**Example**: A merchant sells a flagship LED light bar under model number `LH2569`. Searching `LH2569` returns a light bar cover, then a different light bar model, before the `LH2569` itself.

**Why this happens**

[!DNL Live Search] [!DNL Live Search] Ranks by default on keyword-based text relevancy, not shopper intent. A few factors commonly combine to cause this:

- **Field-length normalization** - shorter product names (typical of accessories) can score comparably or higher than longer, descriptive names, even when the longer name is the better match.
- **Keyword frequency** - if the search term appears more often across accessory names/descriptions than on the primary product, frequency-based scoring favors the accessory.
- **Thin behavioral data** - if intelligent ranking signals ("Most Purchased," "Most Viewed") haven't accumulated for the primary SKU yet, there's nothing to counteract the text-relevancy skew.
- **No attribute distinguishing primary products from accessories** - without a boost, rule, or dedicated attribute, [!DNL Live Search] lacks a signal to prefer one over the other.

**How to resolve it**

1. Run the query with `debugOptions`/explain output enabled to see the score breakdown for the top results.
1. Reduce keyword duplication - make sure accessory names/descriptions don't unnecessarily repeat the parent product's model number.
1. Create a targeted [search merchandising rule](best-practice.md#search-rules) to pin or boost the primary SKU for its own query.
1. Confirm intelligent ranking and eventing are configured correctly so behavioral signals can accumulate. See [Leverage product metadata](best-practice.md#leverage-product-metadata) and [[!DNL Live Search] events](https://developer.adobe.com/commerce/services/shared-services/storefront-events/#live-search).
1. Re-test with **Test your rule** and monitor **Average Click Position** in the [Performance workspace](performance.md).
1. Add a dedicated, highly-weighted attribute to distinguish primary products from accessories (for example, `product_type = main_product` vs. `accessory`). Attribute events allow you to boost main products on top of accessories. This functionality is in implementation and will be announced as beta once available.

### Compound or multi-part search terms return loosely related results

[!DNL Live Search] breaks compound words into parts to support partial matches, which can surface unrelated products.

**Example**: Searching for a compound term like "icecream" returns products containing only "ice" or only "cream," even if they aren't ice cream products.

**How to resolve it**

- Where a specific term consistently misfires, a [synonym](synonyms-add.md) mapping the split and combined forms together can help.
- If the issue is affecting a high-value search term, open a support ticket with the exact query and current compared to expected results - this issue can sometimes be resolved with a targeted stemming adjustment for that term.

### Word-form variations (stemming) return unexpected products

[!DNL Live Search] Stems words to their root form so that, for example, "walking" and "walks" both match "walk." Occasionally a word stems in a way that causes an unrelated match - for example, a word stemming to a short fragment that also matches an unrelated product.

**How to resolve it**

- Confirm the behavior with the exact search term and affected products.
- Open a support ticket describing the term and the unexpected match - stemming exceptions can be applied for specific terms.
- As an interim step, a search rule or synonym adjustment can reduce the impact while the exception is reviewed.

### Unexpected search results caused by product name and model number variations

Product searches return irrelevant results when shoppers enter model names or identifiers in a different format from the catalog data. If keyword search finds no match, [!DNL Live Search] falls back to broader semantic results.

**Example**: A shopper searches for `1855pro2`, but the product is stored as `18-55 Pro II`. Differences in spacing, punctuation, and Roman numerals prevent a keyword match.

**How to resolve it**

- Add [synonyms](synonyms-add.md) mapping the different formats together, for example `1855pro2` to `18-55 Pro II`.
- Create a new searchable product attribute containing common aliases, such as `1855pro2`, `18-55 Pro II`, and `18 55 Pro 2`. A product-level alias attribute is more scalable when many products require variations.
   - Under **Storefront Properties** for that attribute, set **Use in Search** to **Yes**.
   - On the relevant products, add the additional search terms you want matched.
   - Wait for the next sync/index cycle.
   - The product now surfaces for the additional term.

## Search results accuracy

### Duplicate results for the same product

The same product appears more than once in results.

**How to resolve it**

Modifying a SKU on an already-enabled product most commonly causes this behavior. To fix it:

1. Go to the product and set the SKU back to its original value.
1. Disable the product and save.
1. Wait until the product no longer appears in search results.
1. Update the SKU to the new value.
1. Re-enable the product and save.

Always disable a product before changing its SKU, wait for the sync, then update and re-enable it.

### Products are missing from search results, category pages, or listing pages

Fewer products appear than expected - for example, a page size of 12 returns only 11.

**Common causes and fixes**

- **Out-of-stock configuration mismatch** - if **[!DNL Live Search] > Storefront Features > Enable Product Listing Widgets** is set to **No** and **Catalog > Inventory > Display Out of Stock Products** is set to **No**, out-of-stock products returned by the [!DNL Live Search] API filter out on render. Confirm stock status changes have synced, and flush the [!DNL Commerce] page cache (results are also cached for up to 15 minutes). See [Manage out-of-stock products](manage-out-of-stock-products.md).
- **A SKU was changed without disabling the product first** - see [Duplicate results](#duplicate-results-for-the-same-product) above.

To troubleshoot, run a direct GraphQL query against the catalog index and compare it to what renders on the storefront page.

### The popover and the full results page return different results for the same query

The autocomplete/popover and the search results page sometimes don't match.

**Why this happens**: Different configurations, caches, or (in hybrid/custom deployments) different search technologies power the popover and results page. See [Storefront Widgets](storefront-widgets.md) for how the popover and Product Listing Page widget source their data.

**How to resolve it**

Confirm both surfaces are calling [!DNL Live Search] consistently, and that no legacy or fallback search implementation is still partially active.

## Errors when querying

### Error code 1001 (index not found)

**What it means**

The product index for the query hasn't been created yet, or entitlement/sync hasn't completed.

**How to resolve it**

- Confirm your account entitlement is active.
- Confirm catalog and attribute metadata have synced successfully.
- If the issue persists after a reasonable sync window, contact support with the environment ID and the exact query.

### Error code 1002 (search execution error)

**What it means**

This is caused by a mismatch between attribute metadata and the facet configuration for that attribute (for example, a data type or filter type that doesn't match).

**How to resolve it**

1. In Commerce Admin, go to **Marketing** > *SEO & Search* > **[!DNL Live Search]** > **Faceting**.
1. Compare the facet configuration against the attribute metadata for the attributes involved.
1. If you find a mismatch (numeric, multiselect, frontend input, or data type), remove the attribute from facets, re-add it, and publish.
1. Allow at least 15 minutes before re-querying.
1. Repeat for each store view if the issue is scoped to specific views.

### "Client ID is invalid" or API key errors

**What it means**

The API key (`x-api-key`) being used doesn't match the environment you're calling.

**How to resolve it**

- For the production endpoint (`catalog-service.adobe.io/graphql`), use your **Production Public Key** from Services Connector.
- For the sandbox endpoint (`catalog-service-sandbox.adobe.io/graphql`), use the **Sandbox Public Key**.
- Confirm the key matches the environment before re-testing.

## Facets and filtering

### An attribute doesn't show up in the facet list

**How to resolve it**

- Confirm the attribute has **Use in Layered Navigation** (`filterableInSearch`) enabled.
- Confirm the attribute's metadata has synced successfully to the catalog service.

### A facet query returns no facets

**How to resolve it**

- Confirm facets are configured for the store view in question.
- Confirm the attribute metadata has synced to the indexing service.

### Facet options are capped

**What to know**

By default, a facet returns up to 100 options. This limit can be increased on a case-by-case basis - open a support ticket describing your catalog size and use case so the team can evaluate any performance impact before increasing it for your environment. See [Boundaries and Limits](boundaries-limits.md#facets).

## Product and catalog type coverage

### Bundle and Group products aren't appearing correctly

**What to know**

Bundle and Group product types are supported, but require `commerce-data-export` version v101.3.1 or higher. Confirm your module version before troubleshooting further.

## Configuration changes and sync timing

### A change was just made, but isn't reflected in search results yet

**Common reasons**

- Search results are cached for up to 15 minutes.
- Product attribute changes require the search index to be rebuilt.
- Synonym changes also require a rebuild.

**To bypass the cache while testing**

- In [!DNL Live Search] Admin, use **Add rule** > **Test your rule**, or
- Pass the HTTP header Magento-Is-Preview: true.

### General sync timing to expect

See [Indexing](indexing.md) for the full indexing pipeline. In general:

- Initial connection: allow 30+ minutes for the index to be created and results to start returning.
- One-off product updates: typically indexed within a few minutes.
- Product/attribute export indices are invalidated roughly every 4-7 minutes on the standard schedule; reindex and submission jobs run on a 1-minute cycle.

## Merchandising and synonym limits

### You've reached a merchandising rule or attribute limit

**What to know**

[!DNL Live Search] [!DNL Live Search] enforces default limits on merchandising rules, manual ranking events per rule, sortable/filterable/searchable attributes, and facet values to protect performance at scale. If your catalog size or use case requires a higher limit, open a support ticket describing your catalog and configuration - increases are evaluated case by case. See [Boundaries and Limits](boundaries-limits.md).

## Quick answers

**Can I combine an intelligent ranking strategy (like Most Purchased) with a manual sort option?**

No - intelligent ranking strategies can't be combined with regular sorting options.

**Can I create a manual sort order on an attribute (for example, showing top brands first instead of alphabetically)?**

This is in our roadmap, targeted to be delivered within the next 3 months.

**Can I disable [!DNL Live Search] on category pages and use it only for the search page?**

Not currently - [!DNL Live Search] applies category merchandising by default wherever it's enabled. See [Category Merchandising](category-merch.md).

**Does [!DNL Live Search] support multi-source inventory (MSI)?**

Yes, as of [!DNL Live Search] 3.0.1, provided `commerce-data-export` is updated to 102.2.0 or higher. See [Release Notes](release-notes.md).

**Are the PLP and Popover widgets both using the same data source?**

The Popover uses the Search Service directly. The PLP widget uses the Catalog Storefront Service, which provides additional data points (like category names and variant info) at the cost of a small amount of extra latency. See [Storefront Widgets](storefront-widgets.md).

**How long does it take for intelligent ranking (Most Purchased/Most Viewed) to reflect new behavior?**

These signals depend on shopper activity accumulating via eventing, and a data pipeline that runs several times a day processes them - allow several days to weeks of representative traffic before evaluating impact.
