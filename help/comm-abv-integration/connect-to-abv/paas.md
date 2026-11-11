---
title: Connect your Commerce Catalog to [!DNL Adobe Brand Visibility]
description: Connect Adobe Commerce Cloud (PaaS), Adobe Commerce Optimizer, or a third-party commerce catalog to [!DNL Adobe Brand Visibility] before reviewing opportunities or deploying updates.
role: Admin, User
recommendations: noCatalog
---
# Connect your commerce catalog to [!DNL Adobe Brand Visibility]

First open the Commerce configuration and add a store view. Then follow the tab that matches your catalog source. For third-party commerce, the third-party platform remains the source of truth, and [!DNL Adobe Commerce Optimizer] provides the intermediary catalog used by [!DNL Adobe Brand Visibility].

>[!NOTE]
>
>This article focuses on the Commerce side of the integration. For general information about [!DNL Adobe Brand Visibility], see the [[!DNL Adobe Brand Visibility] product documentation](https://experienceleague.adobe.com/en/docs/brand-visibility/using/home).

## Open the Commerce configuration {#open-commerce-configuration}

Use these steps for PaaS, [!DNL Adobe Commerce Optimizer], and third-party catalog sources.

1. In the left rail, go to **[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**.
1. Find the brand that you want to configure, then click its pencil icon.

   ![Brand card in Brands management with the pencil edit icon highlighted](../assets/brand-management-edit-icon.png)

1. Click **[!UICONTROL Manage connections]**.
1. Select the **[!UICONTROL Commerce]** tab, then click **[!UICONTROL Add Store View]**.

   ![Commerce configuration in Manage connections with Store View URL, Environment ID, and catalog field limits](../assets/abv-commerce-config.png)

>[!BEGINTABS]

>[!TAB Adobe Commerce Cloud (PaaS)]

Use this tab when [!DNL Adobe Commerce Cloud (PaaS)] PaaS is the catalog source.

## Enable required Commerce services

Work with your Commerce administrator or implementation partner to ensure the following:

- Catalog data that [!DNL Adobe Brand Visibility] must read is **exported or synchronized** according to your architecture (including any SaaS data exporter or connector in your deployment).
- API access, credentials, and environment URLs (sandbox vs production) match the **tenant** you intend to use in [!DNL Adobe Brand Visibility].

## Configure the PaaS store view

1. Enter the **[!UICONTROL Store View URL]** (required).

    Use the storefront URL for that store view, including any locale or path prefix (for example, `https://brand.example.com/` or `https://brand.example.com/fr/`).

1. Enter the **[!UICONTROL Environment ID]** (required), which identifies the [!DNL Adobe Commerce] PaaS environment that [!DNL Adobe Brand Visibility] should connect to.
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

>[!TAB Adobe Commerce Optimizer]

Use this tab when [!DNL Adobe Commerce Optimizer] is the catalog source.

1. Confirm that the catalog is available and synchronized in [!DNL Adobe Commerce Optimizer].
1. Enter the **[!UICONTROL Store View URL]** for the storefront and click **[!UICONTROL Save]**.
1. Work with your Technical Account Manager to connect the [!DNL Adobe Commerce Optimizer] catalog to your [!DNL Adobe Brand Visibility] tenant, then verify that catalog and storefront data are available.

Approved catalog enrichments are stored in [!DNL Adobe Commerce Optimizer]. Optimize at Edge delivers PDP optimizations to AI agents at the storefront.

>[!TAB Third-party commerce catalog]

Use this tab when a third-party commerce platform is the catalog system of record. [!DNL Adobe Commerce Optimizer] provides the intermediary catalog used by [!DNL Adobe Brand Visibility].

1. Configure a feed that sends the third-party catalog to [!DNL Adobe Commerce Optimizer]. See the [Salesforce Commerce connector](../../optimizer/developer/salesforce-connector.md) to learn more.
1. Enter the **[!UICONTROL Store View URL]** for the third-party storefront and click **[!UICONTROL Save]**.
1. Work with your Technical Account Manager to connect the ingested catalog in [!DNL Adobe Commerce Optimizer] to the store view in your [!DNL Adobe Brand Visibility] tenant, then verify that catalog and storefront data are available.
1. Configure the third-party platform to receive update events from [!DNL Adobe Commerce Optimizer], retrieve optimized catalog data, and synchronize it to the source catalog.

Catalog enrichments are stored in [!DNL Adobe Commerce Optimizer], not written directly to the third-party platform. Optimize at Edge delivers PDP optimizations to AI agents at the storefront. Do not configure the third-party platform as an [!DNL Adobe Commerce Cloud (PaaS)] instance or enter its API endpoint as an Adobe Commerce Cloud (PaaS) endpoint. For more information, see the [third-party commerce workflow](../overview.md#third-party-commerce-workflow).

>[!ENDTABS]

## Next steps {#next-steps}

[Use [!DNL Adobe Brand Visibility] with a commerce catalog](use-abv-with-commerce.md) to review opportunities and deploy catalog updates.
