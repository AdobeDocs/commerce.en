---
title: Security and Compliance
description: Review security and compliance requirements for your site.
exl-id: 083c5a12-1d78-48b5-b9e3-612b104ce7e0
feature: Payments, Checkout, Compliance
redirect_from: https://experienceleague.adobe.com/docs/commerce-merchant-services/payment-services/security.html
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
  - id: b5f00040-57a0-4a6d-a39e-383b1936c2c9
    internal-label: Compliance
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# Security and Compliance

Security is of the utmost concern in [!DNL Payment Services] and no private or Payment Card Industry (PCI) regulated information is passed across your [!DNL Payment Services].

## Commerce security

[!DNL Adobe Commerce] and [!DNL Magento Open Source] include support for several security features.

See [Security](https://experienceleague.adobe.com/en/docs/commerce-admin/systems/security/security){target="_blank"} in the core user guide to review security best practices, and learn how to manage Admin sessions and credentials, implement CAPTCHA, and manage website restrictions.

## PCI compliance

The Payment Card Industry (PCI) established a set of requirements for businesses that accept payment by credit card over the Internet. In addition to maintaining a secure environment, merchants who handle customer credit card information are responsible for meeting some standard guidelines.

See [PCI Compliance Guidelines](https://experienceleague.adobe.com/en/docs/commerce-admin/start/compliance/payments/compliance-pci){target="_blank"} for more information.

Merchants can complete a [self-assessment questionnaire (SAQ)](https://www.pcisecuritystandards.org/pci_security/completing_self_assessment){target="_blank"}, which is a self-validation tool to assess security for cardholder data.

### Credit Card Fields

With Credit Card Fields, no PCI-regulated data is passed across your services. You don't have to store or maintain that data, which vastly reduces PCI compliance concerns.

### 3DS

PCI 3-D Secure (3DS) enables buyer authentication with their credit card issuer when making online credit card purchases. This additional layer of security helps prevent online fraud and is required as part of European Union (EU) compliance regulations.

[!UICONTROL Payment Services] provides 3DS functionality to enable merchants to comply with EU regulations and to protect customers and merchants from fraudulent activity in their stores.

If you are a merchant within the EU or Britain where 3DS compliance is required, you must manually turn on 3DS (it is `Off` by default) in the [Configuration Admin](configure-admin.md#credit-card-fields).

3DS is supported for both **[Credit Card Fields](configure-admin.md#credit-card-fields)** and **[[!DNL Google Pay]](configure-admin.md#google-pay)**. Each payment method has its own 3D Secure authentication setting in the Admin, which can be set to `Always`, `When required`, or `Off`.

In [!DNL Payment Services] 2.17.0 or later, shoppers paying with a [saved credit card](vaulting.md) can also complete issuer-required 3DS authentication challenges. A saved card does not exempt a payment from authentication required by the card issuer.

>[!IMPORTANT]
>
>The 3DS requirement applies to transactions where the business and cardholder's bank are located in the [European Economic Area](https://www.efta.int/eea) (EEA) and Britain. United States merchants do not require 3DS, but can enable it for their transactions if desired.

Orders placed for the buyer by the merchant or store personnel are not configured with 3DS compliance measures. However, if the card issuer requires 3DS, this step cannot be bypassed, regardless of the [!UICONTROL Payment Services] configuration.

>[!MORELIKETHIS]
>
> * See [3DS in settings](configure-admin.md#3ds) for more information.
> * See [test cards](https://developer.paypal.com/docs/checkout/advanced/customize/3d-secure/test/) in the PayPal developer documentation for more information on specific credit cards for 3DS testing.

### Card vaulting

When a shopper [vaults---or "saves"---their credit card information](vaulting.md) for future purchases in your stores, minimal credit card information is shared with the shopper (last four digits, card expiration date, and brand of card). Credit card information is stored with the payment provider. When a card expires, or they no longer need the information saved, they can delete that token so that the information is no longer stored by the payment provider.

See [Credit card vaulting](vaulting.md) for more information.

### PayPal payment buttons

With PayPal payment buttons, no PCI-regulated data is passed across your services. You don't have to store or maintain that data, which vastly reduces PCI compliance concerns.

For security reasons, PayPal does not pass the billing address during checkout---country, email, and name is the only billing information used. You can optionally enable your site's PayPal checkout to return the complete billing address by contacting PayPal and completing a vetting process.

PayPal also has integrated fraud protection that uses machine learning to help you fight fraud. See PayPal's [Seller Protection documentation](https://www.paypal.com/us/webapps/mpp/security/seller-protection) for more information.

## Fraud protection

You can enable automated fraud protection for Payment Services with the [Signifyd extension](https://commercemarketplace.adobe.com/signifyd-module-connect.html). See [Signifyd fraud protection](fraud-protection.md) for more information.

PayPal provides other options for [fraud protection](https://www.paypal.com/us/cshelp/article/what-is-fraud-protection-help1014){target=_blank} in their developer documentation:

* See [Fraud protection advanced](https://www.paypal.com/us/enterprise/fraud-protection-advanced#fraud-protection-advanced){target=_blank} for more information.
* See [Chargeback protection](https://www.paypal.com/us/cshelp/article/what-is-chargeback-protection-help608){target=_blank} for more information.
