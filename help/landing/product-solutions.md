---
title: Commerce product solutions
description: Learn how to use badges to identify documentation that applies to different Adobe Commerce solutions (SaaS, PaaS, on-premises).
feature: Paas, Saas
recommendations: noDisplay, noCatalog
hide: true
exl-id: 5ba1fa65-391f-4af7-8c40-d8314ec9d3e5
TQID: 'https://experienceleague.adobe.com/oZhTlFfL9a27vwbBhbSVS2NYptl13DDkYJZcuV0cM5U'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
---
# Adobe Commerce product solutions

Adobe offers several solutions to meet the requirements of your ecommerce business. The Adobe Commerce documentation on [Experience League](https://experienceleague.adobe.com/en/docs/commerce) and the [Adobe Developer](https://developer.adobe.com/commerce/docs/) site provides customers with self-service resources that support all solutions. However, navigating such a large volume of content can be challenging without guidance.

>[!NOTE]
>
>For more information on available features in [!DNL Adobe Commerce as a Cloud Service] (SaaS) and how those features align with other versions of Adobe Commerce, such as [!DNL Adobe Commerce on Cloud] and [!DNL Adobe Commerce on Premises] (PaaS), see the [Feature comparison](../cloud-service/feature-comparison.md).

## Badges

Badges help you quickly identify the relevance of Commerce documentation to your specific product solution. This badge system is especially helpful when the content applies to only one solution.

If a badge is displayed, it means that the content applies to the specified solution only. If no badges are displayed, it means that the content applies to all Adobe Commerce solutions.

For example, if you're using Adobe Commerce as a Cloud Service, you should ignore content about [installing](../product-recommendations/install-configure.md#install-product-recommendations) the Product Recommendations extension and [configuring](../product-recommendations/install-configure.md#configure-product-recommendations) the Commerce Services Connector. Adobe automatically completes these steps when you create an instance.

### Definitions

The following table defines the badges that display across Adobe Commerce documentation:

>[!BEGINSHADEBOX]

![info](../cloud-service/assets/Smock_InfoOutline_18_N.svg) The badges described here apply specifically to Adobe Commerce documentation. They do not represent how badges are used in the documentation for other Adobe Experience Cloud products.

>[!ENDSHADEBOX]

#### [!BADGE SaaS only]{type=Positive tooltip="Applies to Adobe Commerce as a Cloud Service and Adobe Commerce Optimizer projects only (Adobe-managed SaaS infrastructure)."}

This badge identifies documentation for [Adobe Commerce as a Cloud Service](../cloud-service/overview.md) and [Adobe Commerce Optimizer](../optimizer/overview.md) projects only. These projects run on a fully managed SaaS platform, with Adobe handling updates, security, and scalability so customers can focus on their business.

#### [!BADGE PaaS only]{type=Informative tooltip="Applies to Adobe Commerce on Cloud projects (Adobe-managed PaaS infrastructure) and on-premises projects only."}

This badge identifies documentation related to [Adobe Commerce on Cloud](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/overview) and on-premises projects only. Adobe Commerce on Cloud projects are hosted on a cloud‑native, fully managed platform-as-a-service (PaaS) solution with all Adobe Commerce's core features in a pre‑provisioned environment. On-premises projects are hosted on customer-managed infrastructure.

>[!NOTE]
>
>Unless otherwise noted, this definition also includes self-hosted projects based on the Magento Open Source code base.

#### [!BADGE Roadmap]{type=Neutral tooltip="Coming soon"}

This badge identifies documentation for features that are planned for future release. These features are currently in development or planning stages and are not yet available for general use. The roadmap badge helps customers understand what capabilities are coming and plan accordingly for future implementations.

### Rules

Use these rules to understand what content applies to each Adobe Commerce solution:

- **Page-level badges**: These badges are displayed at the top of a page (above the page title). They indicate that _all_ content on the page applies to the specified solution only.

- **Section-level badges**: These badges are displayed immediately below all other headings on a page (except the page title). They indicate that the content in that section applies only to the specified solution.

- **Inline badges**: These badges are displayed within all non-heading page elements, such as tables, paragraphs, and lists. They indicate that the content in that element applies to the specified solution only.

>[!NOTE]
>
>Badges are intended to be mutually exclusive. That means you won't see more than one page- or section-level badge on the same page or section. However, multiple inline badges on the same page or in the same section are possible.
