---
title: Install [!DNL Payment Services] for Hyvä Checkout
description: Install and configure the Payment Services compatibility module for Hyvä Checkout.
role: Admin, Developer
feature: Payments, Checkout, Install, Paas
badgePaas: label="PaaS only" type="Informative" url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applies to Adobe Commerce on Cloud projects (Adobe-managed PaaS infrastructure) and on-premises projects only."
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
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
---

# Install [!DNL Payment Services] for Hyvä Checkout

Install the [!DNL Payment Services] compatibility module to use [!DNL Payment Services] with Hyvä Checkout on [!DNL Adobe Commerce] or [!DNL Magento Open Source].

## Requirements

| Component | Required version |
|---|---|
| [!DNL Adobe Commerce] or [!DNL Magento Open Source] | 2.4.6 or later |
| [!DNL Payment Services] (`magento/payment-services`) | 2.17.0 or later |
| Hyvä Checkout | 1.3.6 or later |
| PHP | A version supported by your installed Commerce version |

Before installing the compatibility module:

* [Install [!DNL Payment Services]](install.md), complete [onboarding](onboard.md), and [configure the extension](configure-admin.md).
* Verify that Hyvä Checkout is active.
* Verify that you have Composer access to the Magento and Hyvä repositories.

## Install the module

Run the following commands from your Commerce project root.

For [!DNL Adobe Commerce] on cloud infrastructure, incorporate these changes into your project's build and deployment workflow. See [Install the [!DNL Payment Services] extension](install.md) for the cloud and on-premises installation conventions.

1. Install the package:

   ```bash
   composer require magento/hyva-checkout-adobe-payment-services
   ```

1. Enable the module and update the database:

   ```bash
   bin/magento module:enable Magento_PaymentServicesHyvaCheckout
   bin/magento setup:upgrade
   ```

1. In production mode only, compile dependency injection and deploy static content:

   ```bash
   bin/magento setup:di:compile
   bin/magento setup:static-content:deploy en_GB
   ```

   Replace `en_GB` with the locale or locales used by your deployment.

1. Clear the cache:

   ```bash
   bin/magento cache:clean
   ```

## Configure payment methods

1. On the _Admin_ sidebar, go to **[!UICONTROL Stores]** > _[!UICONTROL Settings]_ > **[!UICONTROL Configuration]**.
1. In the left panel, expand **[!UICONTROL Sales]** and choose **[!UICONTROL Payment Methods]**.
1. Expand **[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]**, and then expand **[!UICONTROL Payment Services]**.
1. Configure the payment methods and placements that you want to offer on the product page, mini-cart, and cart page. See [Apple Pay](configure-admin.md#apple-pay), [Google Pay](configure-admin.md#google-pay), and [PayPal payment buttons](configure-admin.md#paypal-payment-buttons), including Pay Later and Venmo.
1. Click **[!UICONTROL Save Config]** to save your changes.
1. Navigate to **[!UICONTROL System]** > **[!UICONTROL Cache Management]**, and then click **[!UICONTROL Flush Cache]** to refresh all invalid caches.

You can also adjust **[!UICONTROL Hyvä Checkout Messages]** if needed. By default, all messages are enabled and the message duration is 5 seconds.

## Availability and limitations

* Fastlane is not supported by the Hyvä compatibility modules and is automatically hidden from Hyvä Checkout.
* Wallet buttons appear only when the shopper's device, browser, country, and wallet are eligible.
* Apple Pay requires verification of each domain where its buttons are used. See [Apple Pay configuration](configure-admin.md#apple-pay).

To validate your payment setup, see [Test and validate](test-validate.md).
