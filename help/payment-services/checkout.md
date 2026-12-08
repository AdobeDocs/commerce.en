---
title: Checkout in [!DNL Payment Services]
description: Customize [!DNL Payment Services] checkout to fit your customer's needs.
feature: Payments, Checkout, Paas, Saas
exl-id: 47df165f-2145-4e0e-b272-54b8e768cf19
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
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---

# Checkout in [!DNL Payment Services]

You can configure checkout for Adobe Commerce [!DNL Payment Services] to best suit your shoppers. Functionality such as [order auto-voiding](#order-auto-voided-if-error) and [credit card vaulting](#credit-card-vaulting) ensure your shoppers have a smooth user experience.

If your store uses Hyvä Checkout, see [Install [!DNL Payment Services] for Hyvä Checkout](hyva-checkout.md) for compatibility module requirements and setup.

## Order auto-voided if error

If an error occurs during checkout, [!DNL Payment Services] automatically voids/cancels the order.

An error message displays on the checkout page for the shopper. The message may vary.

![Error while checking](assets/user-checkout-error.png "Error while checking out"){width="600" zoomable="yes"}

A comment regarding the canceled order also displays in the Admin for a specific [order](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/order-management/orders/orders?lang=en).

![Canceled order comment in Admin for order](assets/admin-checkout-error.png "Canceled order comment in Admin for order"){width="600" zoomable="yes"}

If a shopper gets authorization for an order, but the order was not created and converted into a `Capture`, the order is auto-voided. This process ensures no credit is reserved on the shopper's credit card and avoids the payment provider fee that occurs when the authorization is voided at the end of the standard 29 day period.

>[!NOTE]
>
>Order auto-voiding only occurs when the customer uses a payment method that is set to `Authorize` mode, not `Authorize and Capture` mode.

## Checkout from product page

When a customer checks out directly from the product page, using the PayPal or [!DNL Pay Later] buttons, only the item represented on the current product page is purchased. Items already residing in the customer's cart are not added to the checkout flow and are not purchased.

This function allows the customer to quickly purchase the item they are currently viewing, while retaining items previously added to their cart.
If the customer cancels the order, the item in the current product page is added to the customer's cart. 

When a customer enters the checkout flow from the product page, the checkout page is simplified---the view only shows order-related data and options.

## Credit card vaulting

Shoppers can vault---or "save"---their credit card information for future purchases on the website level (any store within the same merchant's account).

See [Credit card vaulting](vaulting.md) for more information
