---
title: Connect your Adobe Commerce Cloud or on-premises catalog to [!DNL Adobe Brand Visibility]
description: Connect Adobe Commerce Cloud or on-premises to [!DNL Adobe Brand Visibility] before reviewing opportunities or deploying updates.
role: Admin, User
recommendations: noCatalog
---
# Connect your Adobe Commerce Cloud or on-premises catalog to [!DNL Adobe Brand Visibility]

Configure a store view connection so [!DNL Adobe Brand Visibility] can access your [!DNL Adobe Commerce] catalog. Have the store view URL, environment ID, website code, store code, and store view code ready.

1. In [!DNL Adobe Brand Visibility], on the left rail, go to **[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**.
1. Find the brand that you want to configure, then click its pencil icon.

   ![Brand card in Brands management with the pencil edit icon highlighted](../assets/brand-management-edit-icon.png)

1. Click **[!UICONTROL Manage connections]**.
1. Select the **[!UICONTROL Commerce]** tab, then click **[!UICONTROL Add Store View]**.

   ![Commerce configuration form with required Store View URL, Environment ID, Website Code, Store Code, and Store View Code fields](../assets/abv-commerce-paas-config.png)

1. Enter the required **[!UICONTROL Store View URL]**.

   Use the URL for the store view. Include any locale or path prefix, such as `https://brand.example.com/fr/`.

1. Enter the required **[!UICONTROL Environment ID]**, which identifies the [!DNL Adobe Commerce] environment that [!DNL Adobe Brand Visibility] connects to.

1. Enter the required **[!UICONTROL Website Code]**, **[!UICONTROL Store Code]**, and **[!UICONTROL Store View Code]**.

   Use the codes for the website, store, and store view that you want to connect.

1. If needed, enter the **[!UICONTROL Host Name]** for your [!DNL Adobe Commerce] instance.

1. If needed, enter the **[!UICONTROL Adobe Commerce Endpoint]**, which is the URL of your [!DNL Adobe Commerce] instance.

1. Enter the **[!UICONTROL API Key]** used to authenticate requests to [!DNL Adobe Commerce] APIs.

   To copy the key, click **[!UICONTROL Copy]**.

1. Click **[!UICONTROL Save]**.

## Field descriptions {#commerce-connection-fields}

| Field | Description |
| --- | --- |
| [!UICONTROL Store View URL] | Required. URL corresponding to the store view, including any locale or path prefix. |
| [!UICONTROL Environment ID] | Required. Unique identifier for the [!DNL Adobe Commerce] environment that the connection accesses. |
| [!UICONTROL Website Code] | Required. Code for the [!DNL Adobe Commerce] website. |
| [!UICONTROL Store Code] | Required. Code for the [!DNL Adobe Commerce] store. |
| [!UICONTROL Store View Code] | Required. Code for the [!DNL Adobe Commerce] store view. |
| [!UICONTROL Host Name] | Host name of your [!DNL Adobe Commerce] instance. |
| [!UICONTROL Adobe Commerce Endpoint] | URL of your [!DNL Adobe Commerce] instance. |
| [!UICONTROL API Key] | Authentication key used to access [!DNL Adobe Commerce] APIs. |

To remove a store view configuration, open its entry and click **[!UICONTROL Delete]**.

## Confirm tenant and environment readiness

- Verify that connected **sandbox** projects are not mixed with **production** Commerce data, unless  this is intentional.
- Align **user roles** in Experience Cloud and Commerce so the people who approve deploy actions have the right permissions on both sides.

Approved catalog enrichments are stored in [!DNL Adobe Commerce Optimizer] as a layer. Optimize at Edge delivers PDP optimizations to AI agents at the storefront.

## Next steps {#next-steps}

[Commerce enrichment overview](/help/comm-abv-integration/enrich-products/overview.md) explains how to review opportunities and deploy catalog updates.
