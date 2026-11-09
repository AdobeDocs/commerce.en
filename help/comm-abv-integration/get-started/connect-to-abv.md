---
title: Connect your Commerce Catalog to [!DNL Adobe Brand Visibility]
description: Connect Adobe Commerce Cloud (PaaS), Adobe Commerce Optimizer, or a third-party commerce catalog to [!DNL Adobe Brand Visibility] before reviewing opportunities or deploying updates.
role: Admin, User
recommendations: noCatalog
---
# Connect your commerce catalog to [!DNL Adobe Brand Visibility]

Choose the tab that matches your catalog source. For third-party commerce, the third-party platform remains the source of truth, and [!DNL Adobe Commerce Optimizer] provides the intermediary catalog used by [!DNL Adobe Brand Visibility].

>[!NOTE]
>
>This article focuses on the Commerce side of the integration. For general information about [!DNL Adobe Brand Visibility], see the [[!DNL Adobe Brand Visibility] product documentation](https://experienceleague.adobe.com/en/docs/brand-visibility/using/home).

>[!BEGINTABS]

>[!TAB Adobe Commerce Cloud (PaaS)]

Use this tab when [!DNL Adobe Commerce Cloud (PaaS)] PaaS is the catalog source.

## Enable required Commerce services

Work with your Commerce administrator or implementation partner to ensure the following:

- Catalog data that [!DNL Adobe Brand Visibility] must read is **exported or synchronized** according to your architecture (including any SaaS data exporter or connector in your deployment).
- API access, credentials, and environment URLs (sandbox vs production) match the **tenant** you intend to use in [!DNL Adobe Brand Visibility].

## Configure the Commerce connection in [!DNL Adobe Brand Visibility]

**To configure the Commerce connection:**

1. In the [!DNL Adobe Brand Visibility] UI, open **Customer Configuration**, then select the **[!UICONTROL Commerce]** tab.

   ![Commerce configuration on the Customer Configuration tab](../assets/llmo-commerce-config.png)

1. Click **[!UICONTROL Add Store View]** to create a new row, or expand an existing store view entry to edit it.
1. Enter the **[!UICONTROL Store View URL]** (required).

    Use the storefront URL for that store view, including any locale or path prefix (for example, `https://brand.example.com/` or `https://brand.example.com/fr/`).

1. Enter the **[!UICONTROL Environment ID]** (required)—the identifier for the Adobe Commerce Cloud (PaaS) environment that [!DNL Adobe Brand Visibility] should connect to.
1. Enter **[!UICONTROL Website Code]**, **[!UICONTROL Store Code]**, and **[!UICONTROL Store View Code]** (required).

    These values must match the codes in your Commerce Admin for the website, store, and store view you connect.

1. Optional: Enter **[!UICONTROL Host Name]** with the hostname of your Commerce instance (for example, `www.example.com`) if that value is different from the URL.
1. Enter the **[!UICONTROL Adobe Commerce Cloud (PaaS) Endpoint]**—the base URL of your Adobe Commerce Cloud (PaaS) instance used for API access.
1. Enter or paste the **[!UICONTROL API Key]** used to authenticate requests to Commerce APIs.

    Click **[!UICONTROL Copy]** next to the field if you need to copy the key elsewhere securely.

1. Click **[!UICONTROL Save]** to store the configuration.

After you save, wait for any **initial sync** or validation job to complete before relying on catalog or audit results for that store view.

To remove a store view configuration, open that entry and click **[!UICONTROL Delete]**.

### Field descriptions

| Field | Description |
| --- | --- |
| Store View URL | Public URL of the store view [!DNL Adobe Brand Visibility] should treat as in scope for catalog and audit workflows. |
| Environment ID | Commerce environment identifier (from your cloud or deployment documentation, or Admin where applicable). |
| Website code | Commerce **[!UICONTROL Website Code]** for the website that owns the catalog. |
| Store code | Commerce **[!UICONTROL Store Code]** for the store under that website. |
| Store view code | Commerce **[!UICONTROL Store View Code]** for the store view (for example, `default`). |
| Host name | Hostname of the Commerce storefront or instance when the form asks for it in addition to other URLs. |
| Adobe Commerce Cloud (PaaS) Endpoint | Instance URL [!DNL Adobe Brand Visibility] uses to reach Commerce APIs. |
| API key | Secret key for API authentication; treat it like any production credential. |

## Confirm tenant and environment readiness

- Verify that connected **sandbox** projects are not mixed with **production** Commerce data, unless  this is intentional.
- Align **user roles** in Experience Cloud and Commerce so the people who approve deploy actions have the right permissions on both sides.

>[!TAB Adobe Commerce Optimizer]

Use this tab when [!DNL Adobe Commerce Optimizer] is the catalog source.

1. Confirm that the catalog is available and synchronized in [!DNL Adobe Commerce Optimizer].
1. In the [!DNL Adobe Brand Visibility] UI, open **Customer Configuration**, select the **[!UICONTROL Commerce]** tab, and add a store view for the storefront that uses the catalog.
1. Enter the public storefront URL for the store view and save the configuration.
1. Work with your Technical Account Manager to connect the [!DNL Adobe Commerce Optimizer] catalog to your [!DNL Adobe Brand Visibility] tenant, then verify that catalog and storefront data are available.

Approved catalog enrichments are stored in [!DNL Adobe Commerce Optimizer]. Optimize at Edge delivers PDP optimizations to AI agents at the storefront.

>[!TAB Third-party commerce catalog]

Use this tab when a third-party commerce platform is the catalog system of record. [!DNL Adobe Commerce Optimizer] provides the intermediary catalog used by [!DNL Adobe Brand Visibility].

1. Configure a feed that sends the third-party catalog to [!DNL Adobe Commerce Optimizer]. See the [Salesforce Commerce connector](../../optimizer/developer/salesforce-connector.md) to learn more.
1. In the [!DNL Adobe Brand Visibility] UI, open **Customer Configuration**, select the **[!UICONTROL Commerce]** tab, and add a store view for the third-party storefront.
1. Enter the public storefront URL and save the configuration.
1. Work with your Technical Account Manager to connect the ingested catalog in [!DNL Adobe Commerce Optimizer] to the store view in your [!DNL Adobe Brand Visibility] tenant, then verify that catalog and storefront data are available.
1. Configure the third-party platform to receive update events from [!DNL Adobe Commerce Optimizer], retrieve optimized catalog data, and synchronize it to the source catalog.

Catalog enrichments are stored in [!DNL Adobe Commerce Optimizer], not written directly to the third-party platform. Optimize at Edge delivers PDP optimizations to AI agents at the storefront. Do not configure the third-party platform as an [!DNL Adobe Commerce Cloud (PaaS)] instance or enter its API endpoint as an Adobe Commerce Cloud (PaaS) endpoint. For more information, see the [third-party commerce workflow](../overview.md#third-party-commerce-workflow).

>[!ENDTABS]

## Next steps {#next-steps}

[Use [!DNL Adobe Brand Visibility] with a commerce catalog](use-abv-with-commerce.md) to review opportunities and deploy catalog updates.
