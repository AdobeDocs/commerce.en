---
title: Prepare Your Catalog Data
description: Plan how to map third-party product data to the [!DNL Adobe Commerce Optimizer] catalog so [!DNL Adobe Brand Visibility] can generate high-quality enrichment.
role: Developer, User
recommendations: noCatalog
---
# Prepare your catalog data

[!DNL Adobe Brand Visibility] can use only the data that you send. A complete catalog in [!DNL Adobe Commerce Optimizer] produces better enrichment and helps AI agents match products to shopper requests. Send as much product data as you have, not only the required fields.

## Map three kinds of product information {#map-information}

AI agents look for three kinds of product information. Plan your mapping to cover each:

| Kind | What it covers | Examples | [!DNL Adobe Commerce Optimizer] fields |
| --- | --- | --- | --- |
| Core | Basic facts | Name, price, availability, description, brand, category | `name`, `description`, `shortDescription`, `prices`, `routes`, `attributes` |
| Meaning and intent | What the product is like and who it is for | Audience, material, color, fit, care, compatibility, use cases | `attributes` (one per characteristic), `description` |
| Relationships | How products relate | Variants, similar products, accessories, bundles | `configurations`, `links`, `bundles` |

Start with one locale and a limited set of products in an [!DNL Adobe Commerce Optimizer] sandbox, then expand.

<!-- TBD: The previous draft referenced a mapping worksheet in "Appendix A," which does not exist. Add the worksheet or a link to it. -->

## How [!DNL Adobe Commerce Optimizer] organizes catalog data {#how-aco-organizes-data}

- All product and price data is stored in one base catalog.
- Each product is sent once per catalog source, identified by `source.locale`, such as `en-US`. If you sell in several languages, send one version of each product per locale.
- Before you send products, define the attributes for each locale, including the code, label, data type, and search and listing behavior.
- Categories, price books, and prices are sent separately from products.
- Catalog views and policies, created in the [!DNL Adobe Commerce Optimizer] user interface, control which catalog source, layers, and subsets of data are returned when the catalog is read.
- Ingestion is asynchronous. The API accepts your request (`{"status": "ACCEPTED", "acceptedCount": n}`) and processes it in the background. Use the [!UICONTROL Data Sync] page to confirm that the data arrived.

>[!IMPORTANT]
>
>Send entities in this order: attribute metadata, categories, products, price books, and prices. Products reference attributes and categories. Prices reference price books.

For details, see the [[!DNL Adobe Commerce Optimizer] Data Ingestion API documentation](https://developer.adobe.com/commerce/services/optimizer/data-ingestion/using-the-api).

## Next step {#next-step}

[Step 1: Ingest the catalog](ingest-catalog.md)
