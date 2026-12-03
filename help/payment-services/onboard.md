---
title: Onboarding [!DNL Payment Services] flow
description: Connect your instance to [!DNL Payment Services] by completing onboarding for your Adobe Commerce deployment, with sandbox and production steps for PaaS, on-premises, and SaaS.
role: User
level: Intermediate
exl-id: 1ee8c660-0941-4378-a1d7-ae45de3de211
feature: Payments, Checkout, Integration, Paas, Saas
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
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
---
# Onboarding [!DNL Payment Services] flow

To get started using [!DNL Payment Services], you must complete a few onboarding steps. For guidance, select the Adobe Commerce option below that best aligns with your organization's instance and version.

This flow diagram shows the general process for onboarding [!DNL Payment Services] in all versions:

![Onboarding flow](assets/flow-payment-services.png){width="700" zoomable="yes"}

See below for your specific Adobe Commerce version to onboard with [!DNL Payment Services].

## Hyvä implementation

If your store uses Hyvä, complete [!DNL Payment Services] installation, onboarding, and configuration before installing the compatibility module. See [Hyvä Themes](hyva-themes.md) and [Hyvä Checkout](hyva-checkout.md) for requirements and installation instructions.

## Identify your instance and version

### Adobe Commerce or Magento Open Source | v2.4.7+

These flow diagrams show the general process for onboarding [!DNL Payment Services] with an Adobe Commerce or Magento Open Source newer than v2.4.7.

>[!BEGINTABS]

>[!TAB Sandbox]

This flow diagram shows the onboarding sandbox process with an Adobe Commerce or Magento Open Source newer than v2.4.7, where [!DNL Payment Services] is included with Adobe Commerce.

![Onboarding flow](assets/flow-sandbox-configuration-onboarding-2.4.7.png){width="700" zoomable="yes"}

**Onboarding steps for versions v2.4.7+ Part 1: Sandbox**

1. [Connect your instance](connect.md#configure-commerce-services) to Commerce Services. This connection must be completed only once per Commerce instance. [!BADGE PaaS only]{type=Informative tooltip="Applies to Adobe Commerce on Cloud projects only (Adobe-managed PaaS infrastructure)."}
1. [Set up the sandbox service](sandbox.md#sandbox-onboarding)
1. Test Payments in a [sandbox](sandbox.md#test-in-sandbox-environment) environment.

[![learn more](assets/learn-more-button.svg)](https://helpx.adobe.com/legal/product-descriptions/payment-services-for-Adobe-Commerce-and-Magento-Open-Source-On-demand-Services.html)

>[!TAB Production]

This flow diagram shows the production steps needed to enable [!DNL Payment Services].

![Onboarding flow](assets/flow-production-payment-services.png){width="700" zoomable="yes"}

**Onboarding steps for versions v2.4.7+ Part 2: Production**

1. To start processing test payments, [set [!DNL Payment Services] as your payment method](production.md#set-payment-services-as-payment-method) in sandbox mode.
1. [Request payments entitlement](production.md#request-payments-entitlement-from-adobe) to enable live onboarding.
1. [Complete merchant onboarding](production.md#complete-merchant-onboarding) to enable live payments for your Commerce websites.
1. [Get your [!DNL Payment Services] Merchant ID](production.md#configure-pricing-tier) and provide it to Sales to configure the correct pricing tier.
1. [Enable [!DNL Payment Services] in live mode](production.md#enable-live-payments) to begin processing live payments.
1. Test Payments in both [sandbox](sandbox.md#test-in-sandbox-environment) and [production](production.md#test-in-production) environments.

[![learn more](assets/learn-more-button.svg)](production.md)

>[!ENDTABS]

### Adobe Commerce or Magento Open Source | v2.4.0-2.4.6 [!BADGE PaaS only]{type=Informative tooltip="Applies to Adobe Commerce on Cloud projects only (Adobe-managed PaaS infrastructure)."}

These flow diagrams show the general process for onboarding [!DNL Payment Services] with Adobe Commerce or Magento Open Source versions 2.4.0 to 2.4.6. To begin onboarding, download and install [!DNL Payment Services].

>[!BEGINTABS]

>[!TAB Sandbox]

This flow diagram shows the sandbox steps required for onboarding [!DNL Payment Services] with Adobe Commerce or Magento Open Source versions 2.4.0 to 2.4.6.

![Onboarding flow](assets/flow-sandbox-installation-configuration-onboarding-2.4.0.png){width="700" zoomable="yes"}

**Onboarding steps for versions v2.4.0-2.4.6 Part 1: Sandbox**

1. [Install the [!DNL Payment Services] extension](install.md#get-payment-services) if necessary.
1. [Obtain API credentials](connect.md#obtain-api-credentials).
1. [Connect your instance](connect.md#configure-commerce-services) to Commerce Services. This connection must be completed only once per Commerce instance.
1. [Set up the sandbox service](sandbox.md#sandbox-onboarding)
1. Test Payments in a [sandbox](sandbox.md#test-in-sandbox-environment) environment.

[![learn more](assets/learn-more-button.svg)](https://helpx.adobe.com/legal/product-descriptions/payment-services-for-Adobe-Commerce-and-Magento-Open-Source-On-demand-Services.html)

>[!TAB Production]

This flow diagram shows the general process for enabling [!DNL Payment Services] in a production environment with Adobe Commerce or Magento Open Source versions 2.4.0 to 2.4.6.

![Onboarding flow](assets/flow-production-payment-services.png){width="700" zoomable="yes"}

**Onboarding steps for versions v2.4.0-2.4.6 Part 2: Production**

1. To start processing test payments, [set [!DNL Payment Services] as your payment method](production.md#set-payment-services-as-payment-method) in sandbox mode.
1. [Request payments entitlement](production.md#request-payments-entitlement-from-adobe) to enable live onboarding.
1. [Complete merchant onboarding](production.md#complete-merchant-onboarding) to enable live payments for your Commerce websites.
1. [Get your [!DNL Payment Services] Merchant ID](production.md#configure-pricing-tier) and provide it to Sales to configure the correct pricing tier.
1. [Enable [!DNL Payment Services] in live mode](production.md#enable-live-payments) to begin processing live payments.
1. Test Payments, in both [sandbox](sandbox.md#test-in-sandbox-environment) and [production](production.md#test-in-production) environments.

[![learn more](assets/learn-more-button.svg)](onboard.md)

>[!ENDTABS]

>[!NOTE]
>
>If you do not configure your Commerce Services in the Admin (Part 1), you cannot set up sandbox or live payments.

>[!MORELIKETHIS]
>
> * [Troubleshoot [!DNL Payment Services] installation](https://experienceleague.adobe.com/en/docs/experience-cloud-kcs/kbarticles/ka-26826)
> * [PayPal sandbox account not verified](https://experienceleague.adobe.com/en/docs/experience-cloud-kcs/kbarticles/ka-26836)
> * [Delayed [!DNL Payment Services] report data](https://experienceleague.adobe.com/en/docs/experience-cloud-kcs/kbarticles/ka-26837)
> * [Test credit card fails with PayPal when processing payments in a Sandbox environment](https://experienceleague.adobe.com/en/docs/experience-cloud-kcs/kbarticles/ka-26825)
> * [Disable the [!DNL Payment Services] extension](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/configure-store/extensions#manage-extensions-1)