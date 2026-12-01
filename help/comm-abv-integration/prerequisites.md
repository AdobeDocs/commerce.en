---
title: Prerequisites for the [!DNL Adobe Brand Visibility] Integration
description: Review the access, environment, and storefront requirements for connecting a commerce catalog to [!DNL Adobe Brand Visibility].
role: Admin, Developer
recommendations: noCatalog
---
# Prerequisites for the [!DNL Adobe Brand Visibility] integration

Confirm these requirements before you connect a catalog. For access to the commerce catalog integration, contact your Technical Account Manager.

## All catalog sources {#all-sources}

- **Provisioning:** Your organization is provisioned for [!DNL Adobe Brand Visibility], and you have permission to manage brand connections.
- **Scope:** You know which brand and store view to connect, including the storefront URL and any locale or path prefix.
- **Environment:** You know whether you are configuring a sandbox or production environment. Do not connect sandbox projects to production Commerce data unless that is intentional.
- **Roles:** User roles in [!DNL Adobe Experience Cloud] and Commerce give the people who approve deployments the permissions they need in both systems.
- **Crawlability:** LLM-oriented and agentic bots can crawl the storefront URLs you want analyzed. Robots rules, authentication, geo-blocking, and heavy personalization can reduce coverage. See [Limits and boundaries](boundaries-limits.md#crawling).

## Source-specific requirements {#source-specific}

| Catalog source | Additional requirements |
| --- | --- |
| [!DNL Adobe Commerce] on cloud infrastructure or on-premises, or [!DNL Adobe Commerce as a Cloud Service] | Required Commerce services and catalog connectivity are enabled and healthy. A Commerce administrator can provide the environment ID, website, store, and store view codes, and an API key. |
| [!DNL Adobe Commerce Optimizer] | The catalog is available and synchronized in [!DNL Adobe Commerce Optimizer]. Your Technical Account Manager is available to complete the tenant connection. |
| Third-party commerce platform | An [!DNL Adobe Commerce Optimizer] tenant, an [!DNL Adobe Developer Console] project, and the required API services. See [third-party prerequisites](connect-to-abv/third-party/overview.md#prerequisites). |

## Next step {#next-step}

[Choose a connection path](connect-to-abv/overview.md).
