---
title: "Connect [!DNL Adobe Brand Concierge] to Commerce"
description: "Connect [!DNL Adobe Brand Concierge] to your [!DNL Adobe Commerce] store in the composer UI, review the preconfigured Commerce skills, and test the results in the preview."
role: Admin, Developer
feature: Integration
recommendations: noCatalog
---

# Connect [!DNL Adobe Brand Concierge] to Commerce

Connect [!DNL Adobe Brand Concierge] to the [!DNL Adobe Commerce] Shopper MCP Server in the [!DNL Adobe Brand Concierge] composer UI. Then review the Commerce skills and test them in the preview.

>[!IMPORTANT]
>
>The [!DNL Adobe Brand Concierge] composer UI can configure the connection only for [!DNL Adobe Commerce] on cloud infrastructure or on-premises. If you use [!DNL Adobe Commerce as a Cloud Service] or [!DNL Adobe Commerce Optimizer], do not configure the connection yourself. Contact your [!DNL Adobe Commerce] account manager, and the Adobe implementation team configures the connection for you.

## Prerequisites {#prerequisites}

- Your organization is provisioned for [!DNL Adobe Brand Concierge]. To get access, contact your Adobe account team. See the [[!DNL Adobe Brand Concierge] documentation](https://experienceleague.adobe.com/en/docs/brand-concierge/content/home).
- Your Commerce deployment meets the [Shopper MCP Server prerequisites](/help/shopper-mcp/prerequisites.md), including a configured [!DNL Catalog Service] and [!DNL Live Search].
- A Commerce administrator can provide the environment ID and the public Commerce Services Connector API key for the environment that you want to connect. See [Identify your environment](/help/shopper-mcp/connect.md#identify-environment).

## Choose your configuration path {#deployment}

Check your deployment before you continue:

- **[!DNL Adobe Commerce] on cloud infrastructure or on-premises:** Continue to [Connect to Shopper MCP Server](#connect).
- **[!DNL Adobe Commerce as a Cloud Service] or [!DNL Adobe Commerce Optimizer]:** Do not configure the connection in the composer UI. Contact your [!DNL Adobe Commerce] account manager, and the Adobe implementation team configures the connection for you. After the connection is configured, continue to [Review the Commerce skills](#review-skills).

## Connect to Shopper MCP Server {#connect}

1. In the [!DNL Adobe Brand Concierge] composer UI, open **[!UICONTROL Browse integrations]**.

   <!-- TBD (SME): Add the navigation path to Browse integrations in the composer UI. -->

1. Click the **[!UICONTROL Commerce MCP]** card.

   The **[!UICONTROL Commerce MCP]** configuration panel opens.

   ![Commerce MCP configuration panel in the Browse integrations page of the composer UI](assets/cfg-comm-bc.png){width="600" zoomable="yes"}

   <!-- TBD: Replace this screenshot with a sharper capture from the demo environment (Poornima). -->

1. Complete the fields, then click **[!UICONTROL Done]**. See [Connection fields](#fields).

### Connection fields {#fields}

| Field | Required | Description |
| --- | --- | --- |
| [!UICONTROL Instance name] | Yes | A name that identifies this Commerce connection in [!DNL Adobe Brand Concierge], such as `Commerce MCP`. |
| [!UICONTROL Environment ID] | Yes | The Commerce environment ID. After you enter it, click **[!UICONTROL Fetch details]** to load the website, store, and store view options. |
| [!UICONTROL Website code] | Yes | The website to connect. Select it from the list. |
| [!UICONTROL Store code] | Yes | The store to connect. Select it from the list. |
| [!UICONTROL Store view code] | Yes | The store view to connect. It determines the locale and related data that shoppers see. Select it from the list. |
| [!UICONTROL API key] | Yes | The public Commerce Services Connector API key for the same environment. Do not enter the private key. |
| [!UICONTROL Magento endpoint] | No | The Commerce GraphQL URL, typically the store base URL plus `/graphql`. |

<!-- TBD (SME): Confirm the definition of Instance name and when Magento endpoint is needed for Brand Concierge (it is used for cart and checkout requests in Shopper MCP Server, which Brand Concierge does not use yet). -->

## Review the Commerce skills {#review-skills}

After you connect, [!DNL Adobe Brand Concierge] adds the two Commerce skills, already configured from templates. In most cases, you only need to review and accept each skill.

![Adobe Commerce Catalog Discovery and Adobe Commerce Product Comparison skill cards on the Browse skills page](assets/commerce-skills.png){width="600" zoomable="yes"}

<!-- TBD: Replace this screenshot with sharper captures of the two skill cards from the demo environment (Poornima). -->

### Review the Catalog Discovery skill {#catalog-discovery}

1. On the **[!UICONTROL Browse skills]** page, click **[!UICONTROL Adobe Commerce Catalog Discovery]**.
1. Review the skill's description and instructions, and edit them if your experience needs different behavior.
1. Accept the configuration.

### Review the Product Comparison skill {#product-comparison}

1. On the **[!UICONTROL Browse skills]** page, click **[!UICONTROL Adobe Commerce Product Comparison]**.
1. Review the skill's description and instructions, and edit them if your experience needs different behavior.
1. Accept the configuration.

<!-- TBD (SME): Add the exact label of the accept action, and note any skill settings that merchants commonly change. -->

## Test the integration {#test}

Use the preview to confirm that [!DNL Adobe Brand Concierge] returns the right products from your catalog.

1. Open the preview.
1. Enter a product question, such as `Show me running shoes under $100`.
1. Confirm that the returned products exist in the connected store view, and that their names and prices are correct.

<!-- TBD (SME, Codrina): Confirm the preview workflow and labels, and add screenshots when the demo environment is ready. -->

If the results are missing or wrong, check the connection fields and the [Shopper MCP Server troubleshooting](/help/shopper-mcp/troubleshooting.md) checks for search and store data.

## Related topics {#related}

- [[!DNL Adobe Brand Concierge] integration overview](overview.md)
- [Shopper MCP Server overview](/help/shopper-mcp/overview.md)
- [[!DNL Adobe Brand Concierge] documentation](https://experienceleague.adobe.com/en/docs/brand-concierge/content/home)
