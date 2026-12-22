---
title: Connect an [!DNL Adobe Commerce] Catalog to [!DNL Adobe Brand Visibility]
description: Connect an Adobe Commerce catalog on cloud infrastructure, on-premises, or Adobe Commerce as a Cloud Service to [!DNL Adobe Brand Visibility] before you review opportunities.
role: Admin, User
recommendations: noCatalog
---
# Connect an [!DNL Adobe Commerce] catalog to [!DNL Adobe Brand Visibility]

Configure a store view connection so [!DNL Adobe Brand Visibility] can access your [!DNL Adobe Commerce] catalog. Approved catalog enrichment is applied to product fields in this catalog.

These steps are the same for [!DNL Adobe Commerce] on cloud infrastructure or on-premises and for [!DNL Adobe Commerce as a Cloud Service].

<!-- TBD (SME): Confirm which values Adobe Commerce as a Cloud Service users enter for Environment ID (for example, the tenant ID), API Key, Host Name, and Adobe Commerce Endpoint, and where they find them. -->

<!-- TBD (SME): The previous draft of this page said approved catalog enrichments are "stored in Adobe Commerce Optimizer as a layer" for this source. Other pages say they are applied to the Commerce catalog. Confirm which is correct. -->

## Before you begin {#before-you-begin}

Complete the [prerequisites](../prerequisites.md), and get the following from your Commerce administrator:

- Store view URL
- Environment ID
- Website code, store code, and store view code
- API key
- Host name and [!DNL Adobe Commerce] endpoint, if your environment requires them

<!-- TBD (SME): Explain when Host Name and Adobe Commerce Endpoint are required, and where an administrator creates or finds the API key. -->

## Add a store view {#add-store-view}

1. In [!DNL Adobe Brand Visibility], on the left rail, go to **[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**.
1. Find the brand that you want to configure, then click its pencil icon.

   ![Brand card in Brands management with the pencil edit icon highlighted](../assets/brand-management-edit-icon.png)

1. Click **[!UICONTROL Manage connections]**.
1. Select the **[!UICONTROL Commerce]** tab, then click **[!UICONTROL Add Store View]**.

   ![Commerce configuration form with required Store View URL, Environment ID, Website Code, Store Code, and Store View Code fields](../assets/abv-commerce-paas-config.png)

1. Complete the fields. See [Field descriptions](#commerce-connection-fields).
1. Click **[!UICONTROL Save]**.

To remove a store view configuration, open its entry and click **[!UICONTROL Delete]**.

## Field descriptions {#commerce-connection-fields}

| Field | Required | Description |
| --- | --- | --- |
| [!UICONTROL Store View URL] | Yes | Storefront URL for the store view, including any locale or path prefix, such as `https://brand.example.com/fr/`. |
| [!UICONTROL Environment ID] | Yes | Identifies the [!DNL Adobe Commerce] environment that [!DNL Adobe Brand Visibility] connects to. |
| [!UICONTROL Website Code] | Yes | Code for the [!DNL Adobe Commerce] website. |
| [!UICONTROL Store Code] | Yes | Code for the [!DNL Adobe Commerce] store. |
| [!UICONTROL Store View Code] | Yes | Code for the [!DNL Adobe Commerce] store view. |
| [!UICONTROL Host Name] | No | Host name of your [!DNL Adobe Commerce] instance. |
| [!UICONTROL Adobe Commerce Endpoint] | No | URL of your [!DNL Adobe Commerce] instance. |
| [!UICONTROL API Key] | Yes | Authenticates requests to [!DNL Adobe Commerce] APIs. Click **[!UICONTROL Copy]** to copy the saved key. |

## Next step {#next-steps}

[Review enrichment opportunities](../enrich-products/overview.md).
