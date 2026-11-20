---
title: Shopper MCP Server Tools Reference
description: Review the product discovery, cart management, and checkout tools that Shopper MCP Server provides, with the dependencies and call order for each.
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
---

# Tools reference

Shopper MCP Server provides tools for product discovery, cart management, and checkout. Which tools are available depends on your deployment. See [Availability by deployment](overview.md#availability). The live `tools/list` response for your connection is authoritative.

## Product discovery {#product-discovery}

| Tool | Purpose | Dependency or note |
| --- | --- | --- |
| `product_search` | Search products using a phrase, filters, sorting, and pagination. | Requires [!DNL Live Search] on [!DNL Adobe Commerce] on cloud infrastructure or on-premises. |
| `searchable_attributes` | List attribute codes available for filtering and sorting. | Requires [!DNL Live Search] on [!DNL Adobe Commerce] on cloud infrastructure or on-premises. Use these attribute codes in search filters. |
| `product_facets` | Return available filter values and counts for a search context. | Requires [!DNL Live Search] on [!DNL Adobe Commerce] on cloud infrastructure or on-premises. |
| `search_categories` | Find candidate categories for a phrase. | Requires [!DNL Live Search] on [!DNL Adobe Commerce] on cloud infrastructure or on-premises. |
| `product_data` | Retrieve product details by exact SKU. | Catalog data must be available. Search first if you need to find the SKU. |
| `product_variants` | Retrieve variants and option combinations for a configurable product. | Catalog data must be available. |
| `categories_data` | Retrieve a category and up to three levels of descendants by category ID. | Uses Commerce category data. |
| `product_recommendations` | Retrieve recommendation units for a product and page context. | Requires [!DNL Product Recommendations] on [!DNL Adobe Commerce] on cloud infrastructure or on-premises. |

## Cart management {#cart-management}

| Tool | Purpose | Dependency or note |
| --- | --- | --- |
| `add_to_cart` | Create a guest cart if needed, and add products. | Save the returned cart ID for later operations. |
| `get_cart` | Retrieve cart contents, item details, and totals. | Requires the cart ID. |
| `remove_from_cart` | Remove a cart item by its item UID. | Requires the cart ID and item UID. |
| `update_cart_items` | Change quantities of existing cart items. A quantity of `0` removes the item. | Available on [!DNL Adobe Commerce] on cloud infrastructure or on-premises only. |

<!-- TBD (SME): The previous draft said update_cart_items was "documented for" cloud or on-premises only. Confirm whether it is unavailable on Adobe Commerce as a Cloud Service or only undocumented. -->

## Checkout {#checkout}

Checkout tools are in [early access](early-access.md).

| Tool | Purpose | Dependency or note |
| --- | --- | --- |
| `set_guest_email` | Set the email address on a guest cart. | Used for guest checkout. |
| `set_shipping_address` | Set the shipping address for the cart. | Required before you retrieve shipping methods. |
| `get_available_shipping_methods` | Retrieve shipping methods for the cart. | Set the shipping address first. |
| `set_shipping_method` | Select a shipping method. | Use a method returned by `get_available_shipping_methods`. |
| `set_billing_address` | Set the billing address, or indicate that it matches the shipping address. | Required before you retrieve payment methods and place an order. |
| `get_available_payment_methods` | Retrieve payment methods available for the cart. | Set the billing address first. |
| `set_payment_method` | Select a payment method. | Use a method configured for the Commerce store. |
| `place_order` | Submit the cart as an order. | Irreversible. Requires cart items, a billing address, and a payment method. Unless the cart is virtual, also requires a shipping address and shipping method. |
| `guest_order` | Retrieve guest order details by order number, email, and billing last name. | The details must match the order. |

The payment tools select a payment method that is already configured for the Commerce store. For requirements beyond that, such as separate payment-processor integrations, contact your [!DNL Adobe Commerce] representative.

### Call order for guest checkout {#guest-checkout}

1. Set the guest email with `set_guest_email`.
1. Set the shipping address with `set_shipping_address`.
1. Retrieve shipping methods with `get_available_shipping_methods`, then select one with `set_shipping_method`.
1. Set the billing address with `set_billing_address`.
1. Retrieve payment methods with `get_available_payment_methods`, then select one with `set_payment_method`.
1. Review the cart with the shopper and get their confirmation.
1. Submit the order with `place_order`.

>[!CAUTION]
>
>`place_order` is irreversible. Always get the shopper's confirmation before you call it.

## Custom tools {#custom-tools}

Custom tools that you register appear in `tools/list` alongside the default tools. See [Create a custom tools server](custom-tools/create-server.md).
