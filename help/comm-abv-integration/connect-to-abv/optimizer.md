---
title: Connect an [!DNL Adobe Commerce Optimizer] Catalog to [!DNL Adobe Brand Visibility]
description: Connect an Adobe Commerce Optimizer catalog, including one that holds a third-party commerce catalog, to [!DNL Adobe Brand Visibility].
role: Admin, User
recommendations: noCatalog
---
# Connect an [!DNL Adobe Commerce Optimizer] catalog to [!DNL Adobe Brand Visibility]

Add a store view in [!DNL Adobe Brand Visibility], then work with your Technical Account Manager to connect your [!DNL Adobe Commerce Optimizer] tenant. Approved catalog enrichment is stored in [!DNL Adobe Commerce Optimizer] as a layer named [!DNL Adobe Brand Visibility]. Your base catalog is unchanged.

>[!IMPORTANT]
>
>If your catalog comes from a third-party commerce platform, this is the final step of the [third-party setup](third-party/overview.md#implementation-lifecycle). Complete [Step 1: Ingest the catalog](third-party/ingest-catalog.md) and [Step 2: Sync enriched data back](third-party/sync-back.md) first.

## Before you begin {#before-you-begin}

- Complete the [prerequisites](../prerequisites.md).
- Confirm that the catalog is available and synchronized in [!DNL Adobe Commerce Optimizer].
- Have your [!DNL Adobe Commerce Optimizer] tenant ID, region, and environment type (sandbox or production) from [!DNL Commerce Cloud Manager].

<!-- TBD (SME): Confirm whether the catalog view ID is entered anywhere in Adobe Brand Visibility or provided to the Technical Account Manager. -->

## Add a store view {#add-store-view}

1. In [!DNL Adobe Brand Visibility], on the left rail, go to **[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**.
1. Find the brand that you want to configure, then click its pencil icon.

   ![Brand card in Brands management with the pencil edit icon highlighted](../assets/brand-management-edit-icon.png)

1. Click **[!UICONTROL Manage connections]**.
1. Select the **[!UICONTROL Commerce]** tab, then click **[!UICONTROL Add Store View]**.

   ![Commerce configuration form](../assets/abv-commerce-config.png)

1. Complete the fields. See [Field descriptions](#field-descriptions).
1. Click **[!UICONTROL Save]**.

To remove a store view configuration, open its entry and click **[!UICONTROL Delete]**.

## Connect your tenant {#connect-tenant}

1. Work with your Technical Account Manager to connect the [!DNL Adobe Commerce Optimizer] catalog to your [!DNL Adobe Brand Visibility] tenant.
1. Wait for the initial sync or validation job to finish before you rely on catalog or audit results for the store view.
1. Verify that catalog and storefront data are available in [!DNL Adobe Brand Visibility].

<!-- TBD (SME): Describe how Adobe Brand Visibility shows that the connection is active. -->

## Field descriptions {#field-descriptions}

| Field | Required | Description |
| --- | --- | --- |
| [!UICONTROL Store View URL] | Yes | Storefront URL for the store view, including any locale or path prefix, such as `https://brand.example.com/` or `https://brand.example.com/fr/`. [!DNL Adobe Brand Visibility] treats this URL as in scope for catalog and audit workflows. |
| [!UICONTROL Environment ID] | Yes | Identifies the [!DNL Adobe Commerce Optimizer] environment that [!DNL Adobe Brand Visibility] connects to. |
| [!UICONTROL Limit maximum characters for product name] | No | Maximum character count for generated product name suggestions. |
| [!UICONTROL Limit maximum characters for product description] | No | Maximum character count for generated product description suggestions. |

<!-- TBD (SME): Confirm that Environment ID here refers to the Adobe Commerce Optimizer environment (the previous draft said "Adobe Commerce on Cloud or on-premises"). Also confirm whether the character-limit options are available only for Adobe Commerce Optimizer. -->

## Next step {#next-steps}

[Review enrichment opportunities](../enrich-products/overview.md).
