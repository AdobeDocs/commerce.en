---
title: Line items for [!DNL Payment Services]
description: Learn about line items for [!DNL Payment Services] and how to view line items in the merchant dashboard.
feature: Payments, Paas, Saas
role: User
exl-id: f690ff94-f83d-4525-9d52-1dea25a71060
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# Line items for [!DNL Payment Services]

Line items for [!DNL Payment Services] are the items included in an order. These line items provide information such as:

* Product details
* Quantity
* Price (including taxes, discounts, and other relevant information)
 
This information is useful for customer service, order management, and proper billing.

## Configure line items

Line items are enabled by default for [!DNL Payment Services]. To configure:

1. On the _Admin_ sidebar, navigate to **[!UICONTROL Stores]** > _[!UICONTROL Settings]_ > **[!UICONTROL Configuration]**.

1. Go to **[!UICONTROL Sales]** and select **[!UICONTROL Payment Methods]**.

1. Expand the _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_ section.

1. In the _[!UICONTROL Payment Services]_ section, expand the _[!UICONTROL Line Items]_ section.

1. For **[!UICONTROL Line Items Enabled]**, select `Yes` to enable (default) or `No` to disable line items.

1. Click **[!UICONTROL Save Config]** to save your changes.

>[!IMPORTANT]
>
> If you have third-party extensions that add custom fees (such as handling fees) to your orders, you may need to disable line items. [!DNL Payment Services] calculates line items based on standard Commerce order components (items, tax, shipping, and discounts). Third-party fees that are not recognized by [!DNL Payment Services] can cause a mismatch between the line item total and the order total, which may prevent checkout from completing.

## View line items

To view line items:

1. Navigate to your [PayPal merchant dashboard](https://www.paypal.com/merchant/){target=_blank}.

1. Click **Activity** > **All transactions**.

1. Select the desired order and view its line items:

    > Example of line items in the shopper dashboard view

    ![Line items view](assets/paypal-shopper-dashboard-line-items-view.png){width="500" zoomable="yes"}

## Line items attributes

Line items are generated when the order is placed through Adobe Commerce and information is sent to PayPal, with the following attributes:

| Attribute |  Data Type | Description |
| --- | --- | --- |
| `name` | String! | The item name. If an item has more than one line due to multiple quantities or a tax rounding issue, the item name remains the same for all lines, but the displayed price may vary slightly due to rounding. |
| `unit_amount` | Object! | The item price or rate per unit. Includes the following attributes: `currency_code` and `value`. |
| `tax` | Object | The item tax for each unit. Includes the following attributes: `currency_code` and `value`. |
| `quantity` | String! | The item quantity. Will be a whole number. |
| `description` | String | The detailed item description. |
| `sku` | String | The stock keeping unit (or SKU) for the item. |
| `url` | String | The `URL` to the item being purchased. Visible to buyer and used in buyer experiences. |
| `upc` | Object | The Universal Product Code (or UPC) of the item. |
| `category` | String | The item category type. |

### `unit_amount` attributes

The `unit_amount` object contains the following attributes:

| Attribute |  Data Type | Description |
| --- | --- | --- |
| `currency_code` | String! | The [three-character ISO-4217 currency code](https://developer.paypal.com/api/rest/reference/currency-codes/) that identifies the currency. |
| `value` | String! | Indicates the value of the item. The `currency_code` determines the required number of decimal places, if any. |

### `tax` attributes

The `tax` object contains the following attributes:

| Attribute |  Data Type | Description |
| --- | --- | --- |
| `currency_code` | String! | The [three-character ISO-4217 currency code](https://developer.paypal.com/api/rest/reference/currency-codes/) that identifies the currency. |
| `value` | String! | Indicates the value of the item. Depends on each `currency_code` for the required number of decimal places. |

### `upc` attributes

The `upc` object contains the following attributes:

| Attribute |  Data Type | Description |
| --- | --- | --- |
| `type` | string! | The UPC type. |
| `code` | string! | The UPC product code of the item. |

+++Line items example

```json
{
    "name": "Crown Summit Backpack - 1",
    "unit_amount": {
        "currency_code": "USD",
        "value": "38.50"
    },
    "tax": {
        "currency_code": "USD"
        "value": "3.13"
    },
    "quantity": "1",
    "description": "The Crown Summit Backpack is equally at home in a gym locker, study cube or a pup tent, so be sure yours is packed with books,",
    "sku": "24-MB03",
    "url": "https://magento.test/crown-summit-backpack.html",
    "upc": {
        "type": "UPC-A",
        "code": "000003"
    },
    "category": "PHYSICAL_GOODS"
},
{
    "name": "Crown Summit Backpack - 2",
    "unit_amount": {
        "currency_code": "USD",
        "value": "38.50"
    },
    "tax": {
        "currency_code": "USD",
        "value": "3.14"
    },
    "quantity": "1",
    "description": "The Crown Summit Backpack is equally at home in a gym locker, study cube or a pup tent, so be sure yours is packed with books,",
    "sku": "24-MB03",
    "url": "https://magento.test/crown-summit-backpack.html",
    "upc": {
        "type": "UPC-A",
        "code": "000003"
    },
    "category": "PHYSICAL_GOODS"
}
```

+++

See [PayPal developer documentation about line items](https://developer.paypal.com/docs/api/orders/v2/#definition-line_item){target=_blank} for more information about these fields and their limitations.

## Manage line items

Adobe Commerce [calculates tax based on the total amount for each row](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/site-store/taxes/taxes#warning-messages){target=_blank}, which can cause rounding issues if multiple quantities of the same item are ordered or if tax-inclusive prices are displayed in the catalog. In such cases, the total quantity may be split into two lines, but the quantity will equal the total items ordered.

> Example of line items with rounding issues in the merchant dashboard view

![Line items view](assets/line-items-example.png){width="600" zoomable="yes"}

+++How Adobe Commerce calculates a rounding issue in line items

Line items for [!DNL Payment Services] balances this rounding issue so that the the `unit_amount` or `unit_tax` value corresponds with the total amount for the order. An item may be split into two lines to resolve this rounding issue:

* When the rounding issue appears on the `unit_amount`, merchant should see a difference on the price on this additional line.
* When the rounding issue appears on the `unit_tax`, no difference will be seen on the individual line items because the `tax` is not displayed in the grid, but only as a total at the bottom.

+++
