---
title: Prepare the Luma Storefront Sign-in Page
description: Let shoppers sign in for AI agents on a Luma storefront with an [!DNL Adobe Commerce] sign-in page and consent screen.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
---

# Prepare the Luma storefront sign-in page

[!BADGE PaaS only]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applies to Adobe Commerce on Cloud projects (Adobe-managed PaaS infrastructure) and on-premises projects only."}

On a Luma storefront, the shopper signs in on an [!DNL Adobe Commerce] page, so the sign-in uses the [!DNL Adobe Commerce] customer session:

1. In the [storefront settings](../authentication.md#storefront-settings), keep the suggested **[!UICONTROL Sign-in URL]**, the native login page (`customer/account/login`), or enter another sign-in page of your Luma storefront. The page must sign the shopper in to the [!DNL Adobe Commerce] customer session.

1. After sign-in, the shopper returns to the authorization request and approves the requested access on a consent screen. The consent screen is not shown again for scopes that the shopper already approved for the client.

## Next step {#next-step}

Return to [Set up shopper authentication](../authentication.md#activate) and activate Shopper MCP.
