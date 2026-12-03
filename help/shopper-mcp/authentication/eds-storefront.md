---
title: Prepare the Commerce Storefront Sign-in Page
description: Add the OAuth 2.0 handoff for AI agents to the sign-in and create-account blocks of Commerce Storefront powered by [!DNL Edge Delivery Services].
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
---

# Prepare the Commerce Storefront sign-in page

The sign-in page is where the agent sends the shopper. The page receives the OAuth 2.0 request parameters (`response_type`, `client_id`, `redirect_uri`, `scope`, `state`, `code_challenge`, `code_challenge_method`) in its query string.

On Commerce Storefront powered by [!DNL Edge Delivery Services], the OAuth 2.0 handoff runs in the `commerce-login` and `commerce-create-account` blocks. If your storefront is built on the [Commerce boilerplate](https://github.com/hlxsites/aem-boilerplate-commerce/tree/agentcom-2491), follow [Sign in or create an account for AI agents with OAuth 2.0](https://experienceleague.adobe.com/en/tools/commerce-storefront/how-tos/sign-in-or-create-account-for-ai-agents/) to update these blocks.

## Next step {#next-step}

Return to [Set up shopper authentication](../authentication.md#activate) and activate Shopper MCP.
