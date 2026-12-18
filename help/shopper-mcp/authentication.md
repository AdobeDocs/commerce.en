---
title: Set Up Shopper Authentication
description: Let shoppers sign in to their [!DNL Adobe Commerce] account from an AI agent so that Shopper MCP Server can manage their cart, orders, and profile on their behalf.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
---

# Set up shopper authentication

Shopper authentication lets a shopper sign in to their [!DNL Adobe Commerce] account from an AI agent, so the agent can send requests to the Shopper MCP Server as the signed-in shopper.

[!DNL Adobe Commerce] acts as the OAuth 2.0 authorization server. The shopper always signs in on your storefront, so the agent never sees the shopper's password:

1. The agent sends the shopper to your storefront sign-in page.
1. The shopper signs in, or creates an account.
1. [!DNL Adobe Commerce] returns a one-time authorization code to the agent.
1. The agent exchanges the code for an access token and a refresh token.
1. Shopper MCP Server calls the [!DNL Adobe Commerce] GraphQL API with the access token. The token can call only the GraphQL operations covered by its scopes.

The flow uses the OAuth 2.0 authorization code grant with PKCE (Proof Key for Code Exchange). Product discovery does not require shopper authentication.

>[!NOTE]
>
>On [!DNL Adobe Commerce Optimizer], shoppers sign in on your own OAuth 2.0 authorization server, and only your custom tools receive the shopper's token. See [Set up shopper authentication for Adobe Commerce Optimizer](authentication/aco-merchant.md) and, for agent builders, [Set up an AI agent for shopper authentication](authentication/aco-agent.md).

## Before you begin {#before-you-begin}

- Verify that your deployment meets the [prerequisites](prerequisites.md).
- Make sure that your storefront and your [!DNL Adobe Commerce] instance are served over HTTPS.
- [!BADGE PaaS only]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applies to Adobe Commerce on Cloud projects (Adobe-managed PaaS infrastructure) and on-premises projects only."} [Install the Shopper MCP Authentication enablement module](authentication/install-module.md).
- Make sure that your Admin role can access the Shopper MCP pages. Roles with access to all resources, such as **[!UICONTROL Administrators]**, already have access. Custom roles do not receive the new resources automatically. See [Admin permissions](#admin-permissions).

## Admin permissions {#admin-permissions}

Shopper MCP adds an **[!UICONTROL Agentic Commerce]** resource at the top level of the role resource tree. To grant it to a custom role, go to **[!UICONTROL System]** > _[!UICONTROL Permissions]_ > **[!UICONTROL User Roles]**, open the role, and select the resources on the **[!UICONTROL Role Resources]** tab. See [User roles](https://experienceleague.adobe.com/en/docs/commerce-admin/systems/user-accounts/permissions-user-roles).

>[!NOTE]
>
>[!BADGE SaaS only]{type=Positive url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applies to Adobe Commerce as a Cloud Service projects only (Adobe-managed SaaS infrastructure)."} Each instance includes default roles. **[!UICONTROL Administrators (Default)]** and **[!UICONTROL Integrations (Default)]** have access to all resources, including **[!UICONTROL Agentic Commerce]**. **[!UICONTROL Developers (Default)]** and **[!UICONTROL Users (Default)]** do not include the **[!UICONTROL Agentic Commerce]** resources. You cannot rename or delete the default roles, but you can edit their resources in the same way. Before you click **[!UICONTROL Save Role]**, open the **[!UICONTROL Role Info]** tab and click **[!UICONTROL Confirm Identity]** next to **[!UICONTROL Verify Identity with Adobe IMS]**. The role is not saved until your Adobe identity is verified.

| Resource | Grants access to | Resource ID |
| --- | --- | --- |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL OAuth 2.0 Clients]** | The **[!UICONTROL OAuth 2.0 Clients]** page | `AdobeCommerce_Oauth2Server::clients` |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** | The **[!UICONTROL Shopper MCP]** page and **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL Shopper MCP]** | `AdobeCommerce_ShopperMcpEnablement::shopper_mcp` |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Configuration]** | **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL OAuth2]** | `AdobeCommerce_Oauth2Server::config` |

The **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** and **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Configuration]** resources show the Shopper MCP and OAuth2 sections on the Commerce configuration page, but they don't grant access to the page itself. To open the configuration page (**[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]**), the role also needs the core resource of the same name. Select both in the role resource tree.

Role changes take effect the next time a user signs in. After you change a role, ask users with that role to sign out and sign in again.

The pages are in different menus, depending on the Admin UI:

| Admin UI | OAuth 2.0 Clients | Shopper MCP |
| --- | --- | --- |
| Unified Shell UI [!BADGE SaaS only]{type=Positive tooltip="Applies to Adobe Commerce as a Cloud Service and Adobe Commerce Optimizer projects only (Adobe-managed SaaS infrastructure)."} | **[!UICONTROL System]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL System]** > **[!UICONTROL Shopper MCP]** |
| Classic UI | **[!UICONTROL System]** > **[!UICONTROL Agentic Commerce]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL System]** > **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** |

## Step 1: Register an OAuth 2.0 client {#register-client}

An OAuth 2.0 client identifies the application that requests access for the shopper.

1. In the Commerce Admin, open the **[!UICONTROL OAuth 2.0 Clients]** page. See [Admin permissions](#admin-permissions) for the menu path.

1. Click **[!UICONTROL New Client]**.

1. Enter a **[!UICONTROL Name]**. New clients are active.

1. In **[!UICONTROL Redirect URIs]**, enter one URI per line. The redirect URI of each request must match one of these values exactly.

   Each URI must be absolute and have no fragment (`#`). Use `https`, `http` on `localhost`, `127.0.0.1`, or `[::1]` for local testing, or a private-use scheme such as `com.example.app:` for native apps.

1. In **[!UICONTROL Allowed Scopes]**, select the scopes that the client can request. See [Scopes](#scopes).

1. Click **[!UICONTROL Save Client]**.

   ![OAuth 2.0 client form](assets/oauth2-client-form.png){width="500" zoomable="yes"}

1. Copy the **[!UICONTROL Client ID]** and the client secret from the confirmation message.

>[!WARNING]
>
>The client secret is shown only once. Store it in a secrets manager. Never put it in storefront code, MCP request headers, or source control.

>[!IMPORTANT]
>
>Shoppers are not asked to approve the client on a consent screen when they sign in through a headless storefront. Registering a client approves it for every shopper who signs in. Register only clients that you trust, and grant only the scopes they need.

<!-- TBD (SME): How the client ID, client secret, and redirect URI are provided to Shopper MCP Server (MCP Registry), and which redirect URI Shopper MCP Server requires. -->

### Scopes {#scopes}

| Scope | Allows the agent to |
| --- | --- |
| `cart_read` | Read the shopper's cart |
| `cart_write` | Add, update, and remove cart items, and check out |
| `customer_orders_read` | Read the shopper's orders |
| `customer_profile_read` | Read the shopper's account information |
| `customer_profile_write` | Update the shopper's account information |
| `customer_addresses_read` | Read the shopper's addresses |
| `customer_addresses_write` | Add, update, and delete the shopper's addresses |
| `wishlist_read` | Read the shopper's wish list |

An access token can call only the GraphQL operations bound to its scopes. Every other operation is refused with a `graphql-authorization` error. Catalog, store, and CMS queries do not need a scope.

## Step 2: Configure the storefront settings {#storefront-settings}

Shopper MCP Server receives the storefront URL and the policy URLs for each store view. Commerce uses the sign-in URL to send shoppers to the right sign-in page.

1. In the Commerce Admin, go to **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL Shopper MCP]**.

1. Select the store view in the **[!UICONTROL Scope]** selector.

1. Expand the **[!UICONTROL Storefront]** section and review the values. Empty fields show a suggested value.

   | Field | Description |
   | --- | --- |
   | **[!UICONTROL Storefront URL]** | Home page of the storefront where shoppers continue their cart. |
   | **[!UICONTROL Sign-in URL]** | Storefront page where shoppers sign in to link their account with an AI agent. See [Step 3](#sign-in-page). [!BADGE PaaS only]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applies to Adobe Commerce on Cloud projects (Adobe-managed PaaS infrastructure) and on-premises projects only."} The suggested value is the native login page (`customer/account/login`), or `customer/login` when the [!DNL Fastly] CDN module is configured with a service ID and API token and the [!DNL Fastly] service routes to [!DNL Edge Delivery Services]. |
   | **[!UICONTROL Privacy Policy URL]** | Privacy policy page of the storefront. |
   | **[!UICONTROL Terms of Service URL]** | Terms of service page of the storefront. |

   All values must be absolute `https` URLs.

   ![Shopper MCP storefront settings](assets/shopper-mcp-storefront-settings.png){width="500" zoomable="yes"}

1. Click **[!UICONTROL Save Config]**. 

   Until you save, the storefront URL and the sign-in URL use the suggested values. The privacy policy and terms of service URLs are published only after you save.

## Step 3: Prepare the sign-in page {#sign-in-page}

The sign-in page is where the agent sends the shopper. The page receives the OAuth 2.0 request parameters (`response_type`, `client_id`, `redirect_uri`, `scope`, `state`, `code_challenge`, `code_challenge_method`) in its query string.

Follow the guide for your storefront:

| Storefront | Guide |
| --- | --- |
| Commerce Storefront powered by [!DNL Edge Delivery Services] | [Prepare the Commerce Storefront sign-in page](authentication/eds-storefront.md) |
| Other headless storefront | [Prepare a headless storefront sign-in page](authentication/headless-storefront.md) |
| Luma storefront [!BADGE PaaS only]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applies to Adobe Commerce on Cloud projects (Adobe-managed PaaS infrastructure) and on-premises projects only."} | [Prepare the Luma storefront sign-in page](authentication/luma-storefront.md) |

### Route the OAuth 2.0 paths in [!DNL Fastly] {#fastly}

[!BADGE PaaS only]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applies to Adobe Commerce on Cloud projects (Adobe-managed PaaS infrastructure) and on-premises projects only."}

You can set the authorization server's issuer in **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL OAuth2]** > **[!UICONTROL Issuer]**. If you leave the field blank, the server uses the store view's secure base URL.

If [!DNL Fastly] serves both your [!DNL Edge Delivery Services] storefront and [!DNL Adobe Commerce] on the same domain, configure Fastly to route requests for the following paths to [!DNL Adobe Commerce]:

- `/oauth2ac/*`: authorization endpoint
- `/rest/V1/oauth2ac/*`: token, revocation, and introspection endpoints
- `/.well-known/oauth-authorization-server`: authorization server metadata
- `/.well-known/oauth2ac/jwks`: signing keys

If [!DNL Adobe Commerce] runs on a different domain than the storefront, set **[!UICONTROL Issuer]** to the storefront domain and route the same paths from the storefront CDN to [!DNL Adobe Commerce]. The metadata builds every endpoint from the issuer.

Keep the cache headers that [!DNL Adobe Commerce] sends: token responses are not cacheable, and the metadata and signing keys are cacheable for a short time.

## Step 4: Activate Shopper MCP {#activate}

Activation registers your store with the Shopper MCP Server, so that AI agents can find your storefronts and sign in your shoppers.

1. In the Commerce Admin, open the **[!UICONTROL Shopper MCP]** page. See [Admin permissions](#admin-permissions) for the menu path.

1. Click **[!UICONTROL Activate]**.

   **[!UICONTROL Status]** changes to **[!UICONTROL Active]**, and **[!UICONTROL Last published]** shows the date and time of activation. The **[!UICONTROL Registry entry]** lists the published endpoints and store views.

   ![Shopper MCP page](assets/shopper-mcp-activate.png){width="500" zoomable="yes"}

To apply updates after you add or change store views or change the storefront settings, click **[!UICONTROL Republish]**.

To deactivate the Shopper MCP, click **[!UICONTROL Deactivate]**.  Deactivating does not remove your store from the registry.

The Commerce Services Connector environment determines the registry: production keys publish to production, and sandbox keys publish to sandbox. For the registry endpoints, see [Endpoints by region and environment](connect.md#endpoints).

## Step 5: Verify the setup {#verify}

1. Open the authorization server metadata and confirm that it returns `200` with your issuer, endpoints, and scopes:

   | Deployment | Metadata URL |
   | --- | --- |
   | [!DNL Adobe Commerce] on cloud infrastructure or on-premises [!BADGE PaaS only]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applies to Adobe Commerce on Cloud projects (Adobe-managed PaaS infrastructure) and on-premises projects only."} | `https://<store-domain>/.well-known/oauth-authorization-server` |
   | [!DNL Adobe Commerce as a Cloud Service] [!BADGE SaaS only]{type=Positive url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applies to Adobe Commerce as a Cloud Service projects only (Adobe-managed SaaS infrastructure)."} | `https://<tenant-base-url>/public/oauth2ac/metadata` |

   <!-- TBD (SME): Confirm the production public endpoint pattern for Adobe Commerce as a Cloud Service. -->

1. Confirm that the Shopper MCP page shows **[!UICONTROL Active]**.

1. In a non-production environment, connect an AI agent, ask it to show your cart, and sign in when it sends you to the storefront. Confirm that the agent then returns your cart.

The metadata lists the token, revocation, and introspection endpoints, the signing keys (JWKS), and the supported client authentication methods (`client_secret_basic`, `client_secret_post`).

## Next step {#next-step}

[Connect to Shopper MCP Server](connect.md)
