---
title: '[!DNL Payment Services] Configuration'
description: After installation, you can configure [!DNL Payment Services] in the Admin at the store configuration.
role: Admin, User
level: Intermediate
exl-id: e1a3269d-bdf9-4b0f-972f-e8a0ef469503
feature: Payments, Checkout, Configuration, Paas, Saas
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
---
# [!DNL Payment Services] Configuration

You can customize [!DNL Payment Services] to your needs with helpful configuration options in the Admin.

When you configure [!DNL Payment Services] for [!DNL Adobe Commerce] and [!DNL Magento Open Source] in the Admin, those configurations apply only to the environment that is set in the _[!UICONTROL Method]_ field of _[!UICONTROL General Configuration]_. Any changes you make in the configuration fields are independent of switching the _[!UICONTROL Method]_ selection---if you switch the method, your selections do not reset.

If you run a single Commerce instance with **multiple websites** (and store views), you may need a **different PayPal merchant account** for some websites. [!DNL Payment Services] lets you complete **website-scoped** PayPal onboarding in the Admin after the instance is set up and onboarded at the **global** (default) scope. See [Connect a different PayPal account for a website](connect-website-account.md) for prerequisites and complete steps to onboard a website-scoped PayPal account.

For stores using Hyvä, see the [Hyvä Themes](hyva-themes.md#configure-payment-methods) and [Hyvä Checkout](hyva-checkout.md#configure-payment-methods) configuration instructions and limitations.

## General configuration

You can enable [!DNL Payment Services] for your store and your  _[!UICONTROL Merchant Location]_, and enable either sandbox testing or live payments in the _[!UICONTROL General Configuration]_ section.

1. On the _Admin_ sidebar, go to **[!UICONTROL Stores]** > _[!UICONTROL Settings]_ > **[!UICONTROL Configuration]**.
1. In the left panel, expand **[!UICONTROL Sales]** and choose **[!UICONTROL Payment Methods]**.
1. Set the _[!UICONTROL Merchant Country]_ field in the _[!UICONTROL Merchant Location]_. If a _[!UICONTROL Merchant Country]_ is not specified, the _[!UICONTROL Default Country]_ from the general configuration is used.
1. Expand the _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_ section to access the _[!UICONTROL [!DNL Payment Services]]_ section.
1. In the _[!UICONTROL [!DNL Payment Services]]_ section, expand the _[!UICONTROL General Configuration]_ section.
1. For **Enable**, set it to `Yes` to enable [!DNL Payment Services] for your store.
1. For **Method**, set it to `Sandbox` if you are still testing [!DNL Payment Services] for your store or `Production` if you are ready to enable live payments.
1. Your **[!UICONTROL Payment Services Sandbox ID]** and **[!UICONTROL Payment Services Production ID]** values are automatically populated once you setup the [Commerce Services Connector](../landing/saas.md){target=_blank} and visit the [!DNL Payment Services] dashboard for the first time. Do this to finish the onboarding for your sandbox and/or production environments. These values associate your SaaS ID to [!DNL Payment Services].

    >[!WARNING]
    >
    > If you need to change your dataspace ID in the Commerce Services Connector, you need to reset your [!DNL Payment Services] ID. Click **Reset Payment Services ID** to reset your Sandbox ID. If you reset your [!DNL Payment Services] Sandbox ID, you must onboard again.

1. Your **[!UICONTROL PayPal Merchant ID]** and **[!UICONTROL PayPal Merchant Status]** values are automatically provided by PayPal once you visit the [!DNL Payment Services] dashboard for the first time.
1. For **Soft Descriptor** (custom values which show on customer transaction bank statements to delineate between stores/brands/catalogs), add your custom text (up to 22 characters) in the text field, replacing `Soft descriptor` or the existing value.
1. For eligible merchants using [!DNL Payment Services] 2.17.0 or later, set **[!UICONTROL Over Capture Enabled]** to `Yes` to enable [overcapture](over-capture.md). A PayPal overcapture agreement is required, and the payment method's **[!UICONTROL Payment Action]** must be set to `Authorize`.
1. Click **[!UICONTROL Save Config]** to save your changes.
1. Navigate to **[!UICONTROL System]** > **[!UICONTROL Cache Management]**, and then click **[!UICONTROL Flush Cache]** to refresh all invalid caches.

### Configuration options

| Field | Scope | Description |
|---|---|---|
| [!UICONTROL Enable] | website | Enable or disable [!DNL Payment Services] for your website. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Over Capture Enabled] | website | Enable or disable [overcapture](over-capture.md) for eligible merchants with a PayPal overcapture agreement. Requires [!DNL Payment Services] 2.17.0 or later and a payment action of `Authorize`. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]`. Default: `[!UICONTROL No]`. |
| [!UICONTROL Method] | store view | Set the method, or environment, for your store. Options: [!UICONTROL Sandbox] / [!UICONTROL Production] |
| [!UICONTROL Payment Services Sandbox ID] | store view | Your sandbox merchant ID, which is auto-generated during sandbox onboarding. |
| [!UICONTROL Payment Services Production ID] | store view | Your production merchant ID, which is auto-generated during production (live) onboarding. |
| [!UICONTROL PayPal Merchant ID] | store view | Your unique PayPal Merchant account ID, generated when you create your PayPal account. |
| [!UICONTROL PayPal Merchant Status] | store view | Status of your PayPal Merchant ID. |
| [!UICONTROL Soft Descriptor] | website or store view | Add a soft descriptor to your website(s) and store view(s) to add information to customer transactions which delineate brands, stores, or product lines. |

## Connect a different PayPal account for a website

If you run a single Commerce instance with **multiple websites** (and store views), you may need a **different PayPal merchant account** for some websites. [!DNL Payment Services] lets you complete **website-scoped** PayPal onboarding in the Admin after the instance is set up and onboarded at the **global** (default) scope.

In earlier releases, website-level PayPal account mapping typically required you to [contact Support](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case) or your Adobe representative. Use the **[!UICONTROL Connect different account]** action when you meet the prerequisites below.

### Prerequisites (global scope)

The **[!UICONTROL Connect different account]** control is only available and enabled on a **website** scope when **all** of the following are already true for the instance at **default/global** configuration:

1. [Commerce Services Connector](../landing/saas.md) setup is complete.

1. [Sandbox and production](connect.md#configure-commerce-services) API keys (public and private) are saved in the Admin.

1. **[!UICONTROL Payment Services Sandbox ID]** and **[!UICONTROL Payment Services Production ID]** are populated in [General configuration](#general-configuration).

1. A **global** PayPal merchant account is **connected** and you have **finished PayPal onboarding** for that default scope (the **[!UICONTROL PayPal Merchant ID]** and related fields are populated for global scope as described in [General configuration](#general-configuration)).

    If global onboarding is not complete, switch the configuration scope to a **[!UICONTROL Website]**, open **[!UICONTROL Payment Services]** in **[!UICONTROL Payment Methods]**, and the **[!UICONTROL Connect different account]** button is **disabled**; complete connector setup and **global** PayPal onboarding first.

## [!UICONTROL Credit Card Fields]

The [!UICONTROL Credit Card Fields] payment options provide a simple and secure checkout for credit card or debit card payment methods.

See [Payments options](payments-options.md#paypal-payment-buttons) for more information.

1. On the _Admin_ sidebar, go to **[!UICONTROL Stores]** > _[!UICONTROL Settings]_ > **[!UICONTROL Configuration]**.
1. In the left panel, expand **[!UICONTROL Sales]** and choose **[!UICONTROL Payment Methods]**.
1. Expand the _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_ section.
1. In the _[!UICONTROL Payment Services]_ section, expand the _[!UICONTROL Credit Card Fields]_ section.
1. For **[!UICONTROL Title]**, enter text (if needed) to change the name of the payment method as shown during checkout.
1. To [set the payment action](production.md#set-payment-services-as-payment-method), select **[!UICONTROL Authorize]** or **Authorize and Capture**.
1. To prioritize a payment method on the checkout page, provide a `Numeric Only` value in the **[!UICONTROL Sort order]** field.
1. For **[!UICONTROL Show on checkout page]**, choose `Yes` to enable credit card fields on the checkout page.
1. For **[!UICONTROL Vault Enabled]**, choose `Yes` to enable credit card vaulting for checkout.
1. For **[!UICONTROL Vault Enabled in Admin]**, choose `Yes` to enable the merchant to create orders for customers using their vaulted credit card.
1. To enable **[!UICONTROL 3D Secure authentication]** (`Off` by default) choose `Always` or `When required`.
1. For **[!UICONTROL Debug Mode]**, choose `Yes` to enable debug mode, or `No` to disable it.
1. Click **[!UICONTROL Save Config]** to save your changes.
1. Navigate to **[!UICONTROL System]** > **[!UICONTROL Cache Management]**, and then click **[!UICONTROL Flush Cache]** to refresh all invalid caches.

### Configuration options

| Field | Scope | Description |
|---|---|---|
| [!UICONTROL Title] | store view | Add the text to display as the title for this payment option in the Payment Method view during checkout. Options: [!UICONTROL text field] |
| [!UICONTROL Payment Action] | website | The [payment action](https://experienceleague.adobe.com/en/docs/commerce-admin/config/sales/payment-methods/payment-methods) for the specified payment method. Options: [!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL Sort order] | store view | The sorting order for the specified payment method on the checkout page. `Numeric Only` value |
| [!UICONTROL Show on checkout page] | website | Enable or disable credit card fields on the checkout page. Options: [!UICONTROL Yes] / [!UICONTROL No] |
| [!UICONTROL Vault enabled] | store view | Enable or disable [credit card vaulting](vaulting.md). Options: [!UICONTROL Yes] / [!UICONTROL No] |
| [!UICONTROL Vault enabled in Admin] | store view | Enable or disable ability for [merchant to complete orders for customers in the Admin](vaulting.md) using a vaulted payment method. Options: [!UICONTROL Yes] / [!UICONTROL No] |
| [!UICONTROL 3D Secure authentication] | website | Enable or disable [3DS Secure authentication](security.md#3ds). Options: [!UICONTROL Always] / [!UICONTROL When Required] / [!UICONTROL Off] |
| [!UICONTROL Debug Mode] | website | Enable or disable Debug Mode. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## [!UICONTROL Fastlane]

[[!DNL Fastlane by PayPal]](https://www.paypal.com/us/cshelp/article/what-is-fastlane-by-paypal-help1096) is a fast and easy way to pay securely online. During a **Guest checkout**, you can securely store your card and shipping details for even faster purchases in the future. 

See [Payment options](payments-options.md#fastlane-button) for more information.

1. On the _Admin_ sidebar, go to **[!UICONTROL Stores]** > _[!UICONTROL Settings]_ > **[!UICONTROL Configuration]**.
1. In the left panel, expand **[!UICONTROL Sales]** and choose **[!UICONTROL Payment Methods]**.
1. Expand the _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_ section.
1. In the _[!UICONTROL Payment Services]_ section, expand the _[!UICONTROL Fastlane]_ section.
1. To enable it, select `Yes` for the **[!UICONTROL Enable Fastlane]** (`No` disables it).

    >[!NOTE]
    >
    > If [!UICONTROL Fastlane] is enabled, the [!UICONTROL Credit Card Fields] payment option is disabled.

1. For **[!UICONTROL Title]**, enter text (if needed) to change the name of the payment method as shown during checkout. The default title is `Credit Card (via Fastlane)`
1. To [set the payment action](production.md#set-payment-services-as-payment-method), select **[!UICONTROL Authorize]** or **Authorize and Capture**.
1. To enable **[!UICONTROL 3D Secure Authentication for Fastlane]** (`Off` by default), choose `When required` to comply with EU regulations, or `Always` to add an extra fraud protection layer.

    >[!NOTE]
    >
    > If the card issuer requires 3D Secure authentication, this step cannot be bypassed, regardless of the [!UICONTROL Payment Services] configuration.

1. To prioritize a payment method on the checkout page, provide a `Numeric Only` value in the **[!UICONTROL Sort order]** field.
1. Specify whether the [!UICONTROL Fastlane] branding is enabled during checkout in Adobe Commerce by setting the **[!UICONTROL Enable messaging]** field to `Yes`.
1. Click **[!UICONTROL Save Config]** to save your changes.
1. Navigate to **[!UICONTROL System]** > **[!UICONTROL Cache Management]**, and then click **[!UICONTROL Flush Cache]** to refresh all invalid caches.

| Field | Scope | Description |
|---|---|---|
| [!UICONTROL Enable Fastlane] | store view | Enable or disable [!DNL Fastlane] on the checkout page. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Title] | store view | Add the text to display as the title for this payment option in the Payment Method view during checkout. The default value is `Credit Card (via Fastlane)`. Options: [!UICONTROL text field] |
| [!UICONTROL Payment Action] | website | The [payment action](https://experienceleague.adobe.com/en/docs/commerce-admin/config/sales/payment-methods/payment-methods) for the specified payment method. Options: [!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL 3D Secure authentication] | store view | Enable or disable [3D Secure Authentication for Fastlane](security.md#3ds). Options: [!UICONTROL Always] / [!UICONTROL When Required] / [!UICONTROL Off] |
| [!UICONTROL Sort order] | store view | The sort order for the specified payment method on the checkout page. `Numeric Only` value |
| [!UICONTROL Enable messaging] | store view | Specify whether the [!UICONTROL Fastlane] branding is enabled during checkout in Adobe Commerce. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |

### Optional. Advanced Style Settings

These optional settings can customize how [!UICONTROL Fastlane] displays on your website.

>[!TIP]
>
>Styles that do not meet accessibility guidelines revert to the default settings.

1. In the _[!UICONTROL Payment Services]_ section, navigate to the _[!UICONTROL Fastlane]_ section.
1. Expand the _[!UICONTROL Advanced Style Settings (optional)]_ section.
1. Modify settings as needed.
1. Click **[!UICONTROL Save Config]** to save your changes.

See [PayPal Developer Docs](https://developer.paypal.com/limited-release/accelerated-checkout-bt/) for more information on customization.

#### Root Settings

These optional settings modify the overall [!UICONTROL Fastlane] checkout component.

| Field | Scope | Description |
|---|---|---|
| [!UICONTROL Background Color] | store view | Defines the background color of the component. Only `RGB` values |
| [!UICONTROL Border Color] | store view | Defines the border color of the component. Only `RGB` values |
| [!UICONTROL Font Family] | store view | Sets the font of the component. Only fonts available in your theme are displayed |
| [!UICONTROL Font Size Base] | store view | Defines the size of the font. Only `px` (pixel) values |
| [!UICONTROL Padding] | store view | Sets the padding in the component. Only `px` (pixel) values |
| [!UICONTROL Primary Color] | store view | Defines the main color of the component. Only `RGB` values |
| [!UICONTROL Text Color] | store view | Defines the main color of the text in the component. Only `RGB` values |

#### Input Settings

These optional settings apply to the customer input fields of your [!UICONTROL Fastlane] component.

| Field | Scope | Description |
|---|---|---|
| [!UICONTROL Background Color] | store view | Defines the background color of the component. Only `RGB` values |
| [!UICONTROL Border Color] | store view | Defines the border color of the component. Only `RGB` values |
| [!UICONTROL Border Radius] | store view | Defines the radius of the border. Only `px` (pixel) values  |
| [!UICONTROL Border Width] | store view | Defines the width of the border. Only `px` (pixel) values |
| [!UICONTROL Focus Border Color] | store view | Defines the focus border color of the component. Only `RGB` values |
| [!UICONTROL Text Color Base] | store view | Defines the main color of the text in the component. Only `RGB` values |

## [!UICONTROL Apple Pay]

With [!DNL Apple Pay], merchants can offer a secure, fast, and seamless checkout experience—supporting up to 99 domains per merchant account. In **Safari** (macOS and iOS), the [!DNL Apple Pay] button automatically populates payment, contact, and shipping information from the customer's device, both at the start of checkout (express) and on the final checkout page. In **Chrome, Firefox, or Microsoft Edge**, [!DNL Apple Pay] is available both during **express checkout** and at the **final checkout step**; on desktop, a QR code and an **iPhone** (iOS 18 or later) allow the shopper to finish payment in the Apple Pay sheet. Ensure **[!UICONTROL Show Apple Pay on product detail page]** or other placements are enabled where you want express checkout.

>[!IMPORTANT]
>
> Apple rejects payments from unverified domains. Merchants must verify any domains where Apple Pay buttons are used. Country restrictions apply. See the [Apple Pay documentation](https://developer.apple.com/documentation/apple_pay_on_the_web) for more information about domain verification requirements.

See [Payments options](payments-options.md#apple-pay-button) for more information.

1. On the _Admin_ sidebar, go to **[!UICONTROL Stores]** > _[!UICONTROL Settings]_ > **[!UICONTROL Configuration]**.
1. In the left panel, expand **[!UICONTROL Sales]** and choose **[!UICONTROL Payment Methods]**.
1. Expand the _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_ section.
1. In the _[!UICONTROL [!DNL Payment Services]]_ section, expand the _[!UICONTROL Apple Pay]_ section.
1. For **[!UICONTROL Title]**, enter text (if needed) to change the name of the payment method as shown during checkout.
1. To [set the payment action](production.md#set-payment-services-as-payment-method), select **[!UICONTROL Authorize]** or **[!UICONTROL Authorize and Capture]**.
1. Specify where the [!DNL Apple Pay] option is enabled in Adobe Commerce by selecting `Yes` in the following options as needed:
    * **[!UICONTROL Show Apple Pay on checkout page]**
    * **[!UICONTROL Show Apple Pay at start of checkout]**
    * **[!UICONTROL Show Apple Pay on product detail page]**
    * **[!UICONTROL Show Apple Pay in mini cart preview]**
    * **[!UICONTROL Show Apple Pay on cart page]**
1. To enable debug mode, select `Yes` for the **[!UICONTROL Debug Mode]** (`No` disables it).
1. To save your changes, click **[!UICONTROL Save Config]** .
1. Navigate to **[!UICONTROL System]** > **[!UICONTROL Cache Management]**, and then click **[!UICONTROL Flush Cache]** to refresh all invalid caches.

### Configuration options

| Field | Scope | Description |
|---|---|---|
| [!UICONTROL Title] | store view | Add the text to display as the title for this payment option in the Payment Method view during checkout. Options: [!UICONTROL text field] |
| [!UICONTROL Payment Action] | website | The [payment action](https://experienceleague.adobe.com/en/docs/commerce-admin/config/sales/payment-methods/payment-methods) for the specified payment method. Options: [!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL Show Apple Pay on checkout page] | website | Enable or disable [!DNL Apple Pay] on the checkout page. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Apple Pay at start of checkout] | store view | Enable or disable [!DNL Apple Pay] at the start of the checkout flow. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Sort order] | store view | The sort order for the specified payment method on the checkout page. `Numeric Only` value |
| [!UICONTROL Show Apple Pay on product detail page] | store view | Enable or disable [!DNL Apple Pay] on the product detail page. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Apple Pay in mini cart preview] | store view | Enable or disable [!DNL Apple Pay] in the mini cart preview. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Apple Pay on cart page] | store view | Enable or disable [!DNL Apple Pay] in on the cart page. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Debug Mode] | website | Enable or disable Debug Mode. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## [!UICONTROL Google Pay]

The [!UICONTROL Google Pay] payment option allows the merchant to offer Google Pay to their shoppers, who can use the Google Wallet on their devices to make purchases.

See [Payments options](payments-options.md#google-pay-button) for more information.

1. On the _Admin_ sidebar, go to **[!UICONTROL Stores]** > _[!UICONTROL Settings]_ > **[!UICONTROL Configuration]**.
1. In the left panel, expand **[!UICONTROL Sales]** and choose **[!UICONTROL Payment Methods]**.
1. Expand the _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_ section.
1. In the _[!UICONTROL [!DNL Payment Services]]_ section, expand the _[!UICONTROL Google Pay]_ section.
1. (Optional) Change the name of the payment method shown during checkout by entering the new name in the **[!UICONTROL Title]** field.
1. [Set the payment action](production.md#set-payment-services-as-payment-method) by selecting **[!UICONTROL Authorize]** or **[!UICONTROL Authorize and Capture]**.
1. Specify where the [!DNL Google Pay] option is enabled in Adobe Commerce by selecting `Yes` in the following options as needed:
    * **[!UICONTROL Show Google Pay on checkout page]**
    * **[!UICONTROL Show Google Pay at start of checkout]**
    * **[!UICONTROL Show Google Pay on product detail page]**
    * **[!UICONTROL Show Google Pay in mini cart preview]**
    * **[!UICONTROL Show Google Pay on cart page]**
1. To choose whether shoppers see a separate **Google Pay review** page after the Google Pay pay sheet, set **[!UICONTROL Skip Review]** to `Yes` or `No`. When set to `Yes`, supported express flows show **shipping methods in the Google Pay sheet** (client-side shipping callbacks) and may complete without the extra review step. When set to `No`, shoppers can confirm shipping and totals on the review page before paying.
1. To enable **[!UICONTROL 3D Secure authentication]** (`Off` by default) choose `Always` or `When required`.
1. To enable debug mode, select `Yes` for the **[!UICONTROL Debug Mode]** (`No` disables it).
1. Configure the appearance of the _[!UICONTROL Google Pay]_ button by selecting the **[!UICONTROL Button Color]**, **[!UICONTROL Button Type]**, and **[!UICONTROL Button Style]** as needed.
1. To set the height, use the default value for height defined in **[!UICONTROL Button Style]**.
1. To save your changes, click **[!UICONTROL Save Config]** .
1. Navigate to **[!UICONTROL System]** > **[!UICONTROL Cache Management]**, and then click **[!UICONTROL Flush Cache]** to refresh all invalid caches.

### Configuration options

| Field | Scope | Description |
|---|---|---|
| [!UICONTROL Title] | store view | Specifies the text label that displays for this payment option in the Payment Method view during checkout. Options: `[!UICONTROL text field]` |
| [!UICONTROL Payment Action] | website | The [payment action](https://experienceleague.adobe.com/en/docs/commerce-admin/config/sales/payment-methods/payment-methods) for the specified payment method. Options: `[!UICONTROL Authorize]` / `[!UICONTROL Authorize and Capture]` |
| [!UICONTROL Show Google Pay on checkout page] | website | Enable or disable [!DNL Google Pay] on the checkout page. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Google Pay at start of checkout] | store view | Enable or disable [!DNL Google Pay] at the start of the checkout flow. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Sort order] | store view | The sort order for the specified payment method on the checkout page. `Numeric Only` value |
| [!UICONTROL Show Google Pay on product detail page] | store view | Enable or disable [!DNL Google Pay] on the product detail page. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Google Pay in mini cart preview] | store view | Enable or disable [!DNL Google Pay] in the mini cart preview. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Google Pay on cart page] | store view | Enable or disable [!DNL Google Pay] on the cart page. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Skip Review] | store view | When set to `[!UICONTROL Yes]`, eligible [!DNL Google Pay] express flows can omit the separate review page after the pay sheet; shipping methods appear in the Google Pay sheet. When set to `[!UICONTROL No]`, shoppers proceed to the review page to confirm shipping and totals. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL 3D Secure authentication] | store view | Enable or disable [3D Secure authentication](security.md#3ds). Options: [!UICONTROL Always] / [!UICONTROL When Required] / [!UICONTROL Off] |
| [!UICONTROL Debug Mode] | website | Enable or disable Debug Mode. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Button Color] | Store View | Define color of the [!DNL Google Pay] button. Options: `[!UICONTROL Default]` / `[!UICONTROL Black]` / `[!UICONTROL White]` |
| [!UICONTROL Button Type] | Store View | Define type of the [!DNL Google Pay] button. Options: `[!UICONTROL buy]` / `[!UICONTROL checkout]` / `[!UICONTROL order]` / `[!UICONTROL pay]` / `[!UICONTROL plain]` |

See [Google Pay API request object options](https://developers.google.com/pay/api/web/reference/request-objects) documentation for more information.

## [!DNL PayPal Payment Buttons]

The [!DNL PayPal payment buttons] payment options provide a simple, fast, and secure checkout process for your customer.

See [Payments options](payments-options.md#paypal-payment-buttons) for more information.

Configure [!DNL PayPal payment buttons]

You can enable and configure the PayPal payment buttons payment options within the Admin:

In [!DNL Payment Services] 2.17.0 or later, **[!UICONTROL Skip Review]** controls whether PayPal Express checkout includes a merchant review page after the shopper leaves the PayPal payment modal. This review page is separate from the PayPal payment modal. See [PayPal Express review page](payments-options.md#paypal-express-review-page) for more information.

1. On the _Admin_ sidebar, go to **[!UICONTROL Stores]** > _[!UICONTROL Settings]_ > **[!UICONTROL Configuration]**.
1. In the left panel, expand **[!UICONTROL Sales]** and choose **[!UICONTROL Payment Methods]**.
1. Expand the _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_ section.
1. In the _[!UICONTROL Payment Services]_ section, expand the _[!UICONTROL PayPal payment buttons]_ section.
1. To change the name of the payment method as shown during checkout, edit the _[!UICONTROL Title]_ field.
1. To [set the payment action](production.md#set-payment-services-as-payment-method), select **[!UICONTROL Authorize]** or **[!UICONTROL Authorize and Capture]**.
1. For PayPal Express checkout, set **[!UICONTROL Skip Review]** to `No` to show the merchant review page before the shopper places the order, or `Yes` to skip it.
1. To prioritize a payment method on the checkout page, provide a `Numeric Only` value in the **[!UICONTROL Sort order]** field.
1. To enable/disable the [Pay Later messaging](payments-options.md#pay-later-button), select `Yes`/`No` for **[!UICONTROL Display Pay Later Message]**.

   * If you enable the [Pay Later messaging](payments-options.md#pay-later-button), a **[!UICONTROL Configure Messaging]** modal button is displayed so you can set the styles for the **[!UICONTROL PayPal Pay Later messaging]**.

1. Specify where the PayPal payment buttons are enabled in Adobe Commerce by selecting `Yes` in the following options as needed:
    * **[!UICONTROL Show buttons on checkout page]**
    * **[!UICONTROL Show buttons at start of checkout]**
    * **[!UICONTROL Show buttons on product detail page]**
    * **[!UICONTROL Show buttons in mini cart preview]**
    * **[!UICONTROL Show buttons on cart page]**
1. To enable Venmo as a payment option, select `Yes` for **[!UICONTROL Venmo Enabled]**.
1. To enable credit and debit cards as a payment option (PayPal Smart button), select `Yes` for **[!UICONTROL Credit and Debit Card Enabled]**.
1. To enable/disable the [PayPal Pay Later](payments-options.md#pay-later-button) payment option, select `Yes`/`No` for **[!UICONTROL PayPal Pay Later Enabled]**.
1. To enable debug mode, select `Yes` for the **[!UICONTROL Debug Mode]** (`No` disables it).
1. To save your changes, click **[!UICONTROL Save Config]** .
1. Navigate to **[!UICONTROL System]** > **[!UICONTROL Cache Management]**, and then click **[!UICONTROL Flush Cache]** to refresh all invalid caches.

### Configuration options

| Field | Scope | Description |
|---|---|---|
| [!UICONTROL Title] | store view | Add the text to be displayed as the title for this payment option in the Payment Method view during checkout. Options: text field |
| [!UICONTROL Payment Action] | website | The [payment action](https://experienceleague.adobe.com/en/docs/commerce-admin/config/sales/payment-methods/payment-methods#payment-actions){target="_blank"} for the specified payment method. Options: [!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL Skip Review] | store view | In [!DNL Payment Services] 2.17.0 or later, control the merchant review page for PayPal Express checkout. Set to `[!UICONTROL No]` to show the page after the PayPal payment modal, or `[!UICONTROL Yes]` to skip it. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]`. Default: `[!UICONTROL Yes]`. |
| [!UICONTROL Display Pay Later Message] | website | Enable or disable the PayPal Pay Later messaging in the shopping cart, product page, mini cart, and during the checkout flow. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Configure Messaging] | store view | Modify the PayPal Pay Later Messaging styles. Options: `[!UICONTROL Product page]` / `[!UICONTROL Cart]` |
| [!UICONTROL Show buttons on checkout page] | store view | Enable or disable [!DNL PayPal payment buttons] on the checkout page. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show buttons at start of checkout] | store view | Enable or disable [!DNL PayPal payment buttons] at the start of the checkout flow. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Sort order] | store view | The sort order for the specified payment method on the checkout page. `Numeric Only` value |
| [!UICONTROL Show buttons on product detail page] | store view | Enable or disable [!DNL PayPal payment buttons] on the product detail page. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show buttons in mini cart preview] | store view | Enable or disable [!DNL PayPal payment buttons] in the mini cart preview. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show buttons on cart page] | store view | Enable or disable [!DNL PayPal payment buttons] in on the cart page. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL App Switch] | store view | This option applies to **US** merchants and buyers only. When enabled all Express PayPal payments will try to go through the PayPal mobile app when available. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Contact Preference] | store view | This option applies to **US** merchants and buyers only. If set to **yes**, buyers email and telephone number will display in the PayPal Payment Modal. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Venmo Enabled] | store view | Enable or disable the Venmo payment option where payment buttons are displayed. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Credit and Debit Card Enabled] | store view | Enable or disable the Credit and Debit card options where payment buttons are displayed. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL PayPal Pay Later Enabled] | store view | Enable or disable PayPal Pay Later payment option appearance where payment buttons are displayed. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Debug Mode] | website | Enable or disable Debug Mode. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## Local Payment Methods

Local Payment Methods (LPMs) provide support for region-specific and local payment methods, such as bank transfers and localized payment solutions, alongside existing card-based options. Merchants can enable or disable available LPMs directly within the Commerce configuration. See [Payment options](payments-options.md#local-payment-methods) for more information about available methods.

1. On the _Admin_ sidebar, go to **[!UICONTROL Stores]** > _[!UICONTROL Settings]_ > **[!UICONTROL Configuration]**.
1. In the left panel, expand **[!UICONTROL Sales]** and choose **[!UICONTROL Payment Methods]**.
1. Expand the _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_ section.
1. In the _[!UICONTROL Payment Services]_ section, expand the _[!UICONTROL Local Payment Methods]_ section.
1. For **[!UICONTROL Active]**, select `Yes` to enable LPMs or `No` to disable them.
1. For **[!UICONTROL Title]**, enter the text to display as the payment method name during checkout. This title also appears in the sales order grid.
1. For **[!UICONTROL Allowed Payment Methods]**, select the payment methods you want to offer. Available methods depend on the buyer's billing address and the website's base currency.
1. For **[!UICONTROL Sort Order]**, enter a numeric value to determine the display position of LPMs within the list of available payment methods.
1. To save your changes, click **[!UICONTROL Save Config]**.
1. Navigate to **[!UICONTROL System]** > **[!UICONTROL Cache Management]**, and then click **[!UICONTROL Flush Cache]** to refresh all invalid caches.

### Configuration options

| Field | Scope | Description |
|---|---|---|
| [!UICONTROL Active] | website | Enable or disable Local Payment Methods. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Title] | store view | The payment method name displayed during checkout and in the sales order grid. Options: [!UICONTROL text field] |
| [!UICONTROL Allowed Payment Methods] | website | Select which LPMs to offer. Methods are only visible to customers whose billing address and website currency match the method's requirements. Options: `Bancontact` / `BLIK` / `eps` / `iDEAL` / `MyBank` / `Przelewy24` |
| [!UICONTROL Sort Order] | store view | The display position of the LPM group within the list of available payment methods. This setting applies to all LPMs as a group; individual LPMs cannot be sorted independently. `Numeric Only` value |

>[!NOTE]
>
>Each Local Payment Method (LPM) has specific country and currency requirements. A payment method appears only when the customer's billing‑address country and the website's base currency match those requirements. For example, Bancontact appears only for customers with a Belgian billing address when the base currency is EUR.

## Line Items

Line items send detailed order information to PayPal, including product details, quantities, and prices. This feature is enabled by default. See [Line Items](line-items.md) for more information.

### Configuration options

| Field | Scope | Description |
|---|---|---|
| [!UICONTROL Line Items Enabled] | website | Enable or disable sending line items and amount breakdown to PayPal. Disable this setting if you use third-party extensions that add custom fees not supported by [!DNL Payment Services]. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## Button style

You can also configure the _[!UICONTROL Button style]_ options of the payment buttons:

1. On the _Admin_ sidebar, go to **[!UICONTROL Stores]** > _[!UICONTROL Settings]_ > **[!UICONTROL Configuration]**.
1. In the left panel, expand **[!UICONTROL Sales]** and choose **[!UICONTROL Payment Methods]**.
1. Expand the _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_ section.
1. In the _[!UICONTROL [!DNL Payment Services]]_ section, expand the _[!UICONTROL PayPal Smart Button Styling]_ section.
1. To set the layout, select `Vertical` or `Horizontal` for **[!UICONTROL Layout]**
1. To set the color, select from the available colors in **[!UICONTROL Color]**.
1. To set the shape, select `Rectangular` or `Pill` for **[!UICONTROL Shape]**.
1. To use the default height, select `Yes` or `No` for **[!UICONTROL Use Default Height]**.
1. To set the custom height, add desired pixel height for **[!UICONTROL Height]**.
1. To set the tagline, select `Yes` or `No` for **[!UICONTROL Tagline]**.
1. To save your changes, click **[!UICONTROL Save Config]** .
1. Navigate to **[!UICONTROL System]** > **[!UICONTROL Cache Management]**, and then click **[!UICONTROL Flush Cache]** to refresh all invalid caches.

### Configuration options

|Field|Scope|Description|
|--- |--- |--- |
|[!UICONTROL Layout]|Store View|Define style of layout for Paypal payment buttons. Options: `[!UICONTROL Vertical]` / `[!UICONTROL Horizontal]`|
|[!UICONTROL Color]|Store View|Define color of the Paypal payment buttons. Options: [!UICONTROL Blue] / `[!UICONTROL Gold]` / `[!UICONTROL Silver]` / `[!UICONTROL White]` / `[!UICONTROL Black]`|
|[!UICONTROL Shape]|Store View|Define shape of the Paypal payment buttons. Options: `[!UICONTROL Rectangular]` / `[!UICONTROL Pill]`|
|[!UICONTROL Use Default Height]|Store View|Defines if PayPal payment buttons use a default height. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]`|
|[!UICONTROL Height]|Store View|Define height of the PayPal payment buttons. Default value: none|
|[!UICONTROL Label]|Store View|Define label that appears in the PayPal payment buttons. Options: `[!UICONTROL PayPal]` / `[!UICONTROL Checkout]` / `[!UICONTROL Buynow]` / `[!UICONTROL Pay]` / `[!UICONTROL Installment]`|
|[!UICONTROL Tagline]|Store View|Enables tagline. Options: `[!UICONTROL Yes]` / `[!UICONTROL No]`|

## Flush the cache

 If you change the configuration in _Settings_, for example toggling the Apple Pay, Venmo, or PayPal PayLater buttons, manually flush the cache so that your store shows the latest configurations.

 1. On the _Admin_ sidebar, go to **[!UICONTROL System]** > **[!UICONTROL Cache Management]**.
 1. Click **[!UICONTROL Flush Cache]** to refresh all invalid caches.

If any Cache Type in the Cache Management table has an `INVALIDATED` status, your store might not show the most recent configuration for that item. Flush the cache to update your store to show the latest configuration.

To ensure that your store is showing the correct configuration, periodically [flush the cache](https://experienceleague.adobe.com/en/docs/commerce-admin/systems/tools/cache-management).

## Configure roles

To ensure that Admin users can create and manage orders in the Commerce Admin, enable [!DNL Payment Services]-specific resources to user roles.

See [User roles](https://experienceleague.adobe.com/en/docs/commerce-admin/systems/user-accounts/permissions-user-roles) to learn how to manage roles.

When assigning resources to the role, you must select:

* **Pay with [!DNL Payment Services]**---This resource ensures that when you create an order in the Admin, [!DNL Payment Services] credit cards are available as a payment method. If you select the **Actions** parent resource, this resource will also be selected.

* **[!DNL Payment Services]**---This resource includes the **Dashboard** and **SaaS Services Proxy** resources, which must also be selected. They ensure that [!DNL Payment Services] appears in the _Sales_ menu.

   ![Payment Services resources](assets/roles-payments.png){width="400" zoomable="yes"}


## Card vaulting

You can enable functionality that allows your customers to vault---or "save"---their credit card information in their My Account to use for future purchases.

You can also use card vaulting in the Admin to complete subsequent orders for existing customers.

Enable or disable card vaulting in the [Credit card field settings](#credit-card-fields).

See [Credit card vaulting](vaulting.md) for more information.

## 3DS

3DS protects customers and merchants from fraudulent activity in their stores, and enables compliance with European Union (EU) standards.

Enable or disable 3DS in the [Credit card field settings](#credit-card-fields).

See [3DS in Security](security.md#3ds) for more information.

## Use multiple PayPal accounts

In [!UICONTROL Payment Services], you can use multiple PayPal accounts within **one** merchant account on the website level. For instance, if you are operating your store(s) in multiple countries (which use different [currencies](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/site-store/currency/currency)) or want to use Adobe Commerce for some parts of your business but not _all_, you can set up your merchant account to use multiple PayPal accounts.

See [Site, Store, and View Scope](https://experienceleague.adobe.com/en/docs/commerce-admin/start/setup/websites-stores-views) for more information about the hierarchy of websites, stores, and store views.

To connect a **different PayPal account to an individual website** from the Admin after **global** Commerce Services and PayPal onboarding is complete, use **[!UICONTROL Connect different account]** at **[!UICONTROL Website]** scope. See [Connect a different PayPal account for a website](#connect-a-different-paypal-account-for-a-website).

See [Command-line configuration](configure-cli.md#configure-scope-via-cli) for more information on configuring scopes for multiple PayPal accounts via CLI.
