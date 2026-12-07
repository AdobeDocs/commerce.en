---
title: Connect Your Instance
description: Connect your Commerce instance using an API key and a private key, and specify the data space in the configuration.
exl-id: 5038fd31-bac5-419e-a172-66919a9b5272
feature: Payments, Checkout, Configuration, Paas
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
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---

# Connect Your Instance

You connect your Commerce instance using an API key and a private key, and specify the data space in the configuration using the [Commerce Services Connector](../landing/saas.md). **You set up this connection only once.**

>[!VIDEO](https://video.tv.adobe.com/v/3447835)

>[!INFO]
>
> See our [[!DNL Adobe Commerce] Services Connector](https://experienceleague.adobe.com/en/docs/commerce-learn/tutorials/cloud-infrastructure-and-self-hosted/store-administration/adobe-commerce-services/configure-adobe-commerce-services-connector) video for additional information.

* If you have *already connected your instance*, by obtaining and using your API credentials and configuring Commerce Services, you can proceed to [setting up your testing sandbox](sandbox.md).
* If you still *need to connect your instance*, see the information in this topic about [obtaining API credentials](#obtain-api-credentials) and [configuring Commerce Services](#configure-commerce-services).
* If you are *unsure whether your instance is connected*, navigate to **System** > Services > **Commerce Services Connector** and view the public and private API key values in the [!UICONTROL Sandbox Keys] and [!UICONTROL Production Keys] sections, and the *Project* and *Data Space* fields in the [!UICONTROL SaaS Identifier] section. If those values are present, then your instance is connected.

>[!NOTE]
>
>All merchants entitled for Payment Services can use one production data space and two testing data spaces.

## Obtain API credentials

To consume a Commerce SaaS service, you must use your instance's API keys (Commerce public API key and a private key) for both sandbox and production, which are created and managed in your [My Account Dashboard](https://account.magento.com/customer/account/login). [The key pair](https://experienceleague.adobe.com/en/docs/commerce-admin/config/services/saas) can be created for a Commerce account---one for sandbox and one for production---though only one pair can be actively used at a time.

>[!NOTE]
>
>Need help with accessing your [!UICONTROL My Account] dashboard? See [Create a Commerce account](https://experienceleague.adobe.com/en/docs/commerce-admin/start/commerce-account/commerce-account-create).

A public API key, once created, is always available in your My Account Dashboard. It can be copied or deleted as needed. The private API key becomes visible when you create a public API key for either sandbox or production; it is only available for copying or saving from the ensuing dialog box and cannot be accessed later.

A given API key pair is valid for all Commerce Services in an environment, so if you already have Commerce Services configured for your instance, your API key pair is already present in the Commerce Services Connector.

If your API key is lost, a new API key pair must be [generated](../landing/saas.md#genapikey) and [applied](../landing/saas.md#createsaasenv) to the Commerce Services Connector configuration in the Admin. If the wrong keys are configured or none exist in the config, an account verification error dialog appears in Payment Services notifying you that the account was not verified.

See a [list of available Commerce Services that use the API](../landing/saas.md#availableservices).

To learn how to generate an API key for either sandbox or production environments, see [Credentials](../landing/saas.md#apikey).

>[!IMPORTANT]
>
>It is recommended that you do not regenerate an API key pair *and* change the SaaS identifier and/or data space on an active production instance. You will lose data for your instance if they are modified.

## Configure Commerce Services

The same API key can be used across instances, but each instance must have its own [SaaS Data Space](../landing/saas.md#saasenv).

>[!NOTE]
>
>Merchants must use the same keys generated for the MageID for their Payment entitlements.

Now that you have obtained your credentials, you can configure your SaaS project and Saas Data Space.

1. On the _Admin_ sidebar, go to **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]**.
1. Click **[!UICONTROL Configure Commerce Services]**.

   This option is visible if you have not yet configured Commerce Services for your account.

   You are directed to the configuration area in the Admin, **[!UICONTROL Stores]** > _[!UICONTROL Settings]_ > **[!UICONTROL Configuration]** > **[!UICONTROL Commerce Services Connector]**, to configure your Commerce Services Connector.

1. To configure your Commerce Services, follow the steps described in [SaaS configuration](../landing/saas.md#saasenv).

   >[!INFO]
   >
   > See our [[!DNL Adobe Commerce] Services Connector](https://experienceleague.adobe.com/en/docs/commerce-learn/tutorials/cloud-infrastructure-and-self-hosted/store-administration/adobe-commerce-services/configure-adobe-commerce-services-connector#configuration-faqs) video for additional information.

## Endpoint

[!DNL Payment Services] uses the [Commerce Services Connector](../landing/saas.md) to connect to Commerce Services and deploy as SaaS. This [!DNL Commerce Services Connector] communicates through the endpoint at:

* `commerce-beta.adobe.io` for sandbox environments.
* `commerce.adobe.io for` for live environments.
