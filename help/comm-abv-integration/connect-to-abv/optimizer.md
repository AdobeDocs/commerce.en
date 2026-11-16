---
title: Connect your Commerce Catalog to [!DNL Adobe Brand Visibility]
description: Connect Adobe Commerce Cloud or on-premises, Adobe Commerce Optimizer, or a third-party commerce catalog to [!DNL Adobe Brand Visibility] before reviewing opportunities or deploying updates.
role: Admin, User
recommendations: noCatalog
---
# Connect your commerce catalog to [!DNL Adobe Brand Visibility]

First open the Commerce configuration and add a store view. Then follow the tab that matches your catalog source. For third-party commerce, the third-party platform remains the source of truth, and [!DNL Adobe Commerce Optimizer] provides the intermediary catalog used by [!DNL Adobe Brand Visibility].

>[!NOTE]
>
>This article focuses on the Commerce side of the integration. For general information about [!DNL Adobe Brand Visibility], see the [[!DNL Adobe Brand Visibility] product documentation](https://experienceleague.adobe.com/en/docs/brand-visibility/using/home).

## Open the Commerce configuration {#open-commerce-configuration}

Use these steps for [!DNL Adobe Commerce Optimizer].

1. In [!DNL Adobe Brand Visibility], on the left rail, go to **[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**.
1. Find the brand that you want to configure, then click its pencil icon.

   ![Brand card in Brands management with the pencil edit icon highlighted](../assets/brand-management-edit-icon.png)

1. Click **[!UICONTROL Manage connections]**.
1. Select the **[!UICONTROL Commerce]** tab, then click **[!UICONTROL Add Store View]**.

   ![Commerce Configuration](../assets/abv-commerce-config.png)

1. Enter the **[!UICONTROL Store View URL]** (required).

    Use the storefront URL for that store view, including any locale or path prefix (for example, `https://brand.example.com/` or `https://brand.example.com/fr/`).

1. Enter the **[!UICONTROL Environment ID]** (required), which identifies the [!DNL Adobe Commerce] on Cloud or on-premises environment that [!DNL Adobe Brand Visibility] should connect to.
1. Optional: Set a maximum character count for product names or descriptions by selecting either or both **[!UICONTROL Limit maximum characters for product name]** and **[!UICONTROL Limit maximum characters for product description]**, then entering the limits.

1. Click **[!UICONTROL Save]** to store the configuration.

After you save, wait for any **initial sync** or validation job to complete before relying on catalog or audit results for that store view.

To remove a store view configuration, open that entry and click **[!UICONTROL Delete]**.

### Field descriptions

| Field | Description |
| --- | --- |
| [!UICONTROL Store View URL] | Public URL of the store view [!DNL Adobe Brand Visibility] should treat as in scope for catalog and audit workflows. |
| [!UICONTROL Environment ID] | Unique identifier for the [!DNL Adobe Commerce] environment that the connection accesses. |
| Product name character limit | Optional maximum character count for generated product name suggestions. |
| Product description character limit | Optional maximum character count for generated product description suggestions. |

## Confirm tenant and environment readiness

- Verify that connected **sandbox** projects are not mixed with **production** Commerce data, unless  this is intentional.
- Align **user roles** in Experience Cloud and Commerce so the people who approve deploy actions have the right permissions on both sides.

1. Confirm that the catalog is available and synchronized in [!DNL Adobe Commerce Optimizer].
1. Enter the **[!UICONTROL Store View URL]** for the storefront and click **[!UICONTROL Save]**.
1. Work with your Technical Account Manager to connect the [!DNL Adobe Commerce Optimizer] catalog to your [!DNL Adobe Brand Visibility] tenant, then verify that catalog and storefront data are available.

Approved catalog enrichments are stored in [!DNL Adobe Commerce Optimizer] as a layer. Optimize at Edge delivers PDP optimizations to AI agents at the storefront.

## Next steps {#next-steps}

[Commerce enrichment overview](/help/comm-abv-integration/enrich-products/overview.md) explains how to review opportunities and deploy catalog updates.
