---
title: Add Custom Tools to Storefront MCP
description: Learn to build, test, deploy, and register custom Storefront MCP tools with [!DNL Adobe App Builder]. Review prerequisites, authentication, and access.
role: Developer
---

# Add custom tools for Storefront MCP

Use the [!DNL Adobe App Builder] template to build a separate MCP server with custom tools, then deploy it to [!DNL Adobe I/O Runtime] and register its endpoint with Storefront MCP. Custom tools extend an existing Storefront MCP deployment when its available tools do not meet your business needs or your Commerce implementation requires custom functionality. They do not provide Storefront MCP access by themselves.

Custom tool support is in early access for PaaS and [!DNL Adobe Commerce as a Cloud Service]. Support for [!DNL Adobe Commerce Optimizer] is planned for the first half of 2027. Contact your [!DNL Adobe Commerce] representative to confirm availability for your deployment. For connection prerequisites and standard tools, see [Connect to Storefront MCP](./storefront-mcp.md).

## Prerequisites

- Your organization is allowlisted for Storefront MCP and actively uses it.
- Your deployment uses [!DNL Adobe Commerce] on cloud infrastructure or on-premises (PaaS), or [!DNL Adobe Commerce as a Cloud Service].
- Node.js 22 or later is installed.
- You have the [!DNL Adobe I/O CLI], an [!DNL Adobe Developer Console] project with [!DNL Adobe App Builder] access, and a Runtime workspace.
- For PaaS deployments, [!DNL Catalog Service] or the MCP enablement module is configured. For [!DNL Adobe Commerce as a Cloud Service], catalog services are built in.

To test the endpoint, use an MCP client such as MCP Inspector. You can also use cURL.

## Build and deploy the server

1. Sign in to the [!DNL Adobe I/O CLI], create a project directory, and initialize it with the custom tools template.

   ```bash
   aio login
   mkdir my-commerce-tools
   cd my-commerce-tools
   aio app init --template @adobe/generator-app-commerce-merchandising-mcp-custom-tools
   ```

1. Install dependencies, create the local environment file, and link the project to your Runtime workspace.

   ```bash
   npm install
   cp .env.example .env
   aio app use
   ```

   Set `IMS_ENV=prod` in `.env`.

1. In `actions/mcp-tool/tools.js`, define each tool with `defineTool()`. Specify its name, description, input schema, and handler, then add it to the `TOOLS` array.

1. Set `authenticated: true` only for tools that need the caller's identity. Those handlers receive the caller's token, client ID, and scopes. All MCP POST requests require an [!DNL Adobe Identity Management Services] (IMS) access token, regardless of this setting. Setting the value to `false` does not make the endpoint public. Never log or return the token. Configure backend secrets as action inputs in `app.config.yaml`.

1. Run the tests and lint checks, then build and deploy the app.

   ```bash
   npm test
   npm run lint
   aio app build
   aio app deploy
   ```

   The deploy output includes an HTTPS endpoint in this format: `https://<namespace>.adobeioruntime.net/api/v1/web/<runtime-package>/mcp-tool`.

## Register the server

Register the deployed endpoint from the [!DNL Adobe Commerce] application root with the Adobe-provided `bin/onboard-custom-tools` script. Registration requests use [!DNL Adobe Commerce] JWT authentication. IMS technical-account credentials might not be accepted.

1. Preview the registration request without sending it.

   ```bash
   php bin/onboard-custom-tools onboard --dry-run \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<runtime-package>/mcp-tool
   ```

1. Register the endpoint using the URL from your deployment.

   ```bash
   php bin/onboard-custom-tools onboard \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<runtime-package>/mcp-tool
   ```

   Register the exact endpoint URL. The script does not append `/mcp`.

1. Confirm the registration and discovered tools.

   ```bash
   php bin/onboard-custom-tools get
   ```

After you deploy tool changes, run `php bin/onboard-custom-tools refresh` to update the registered tool definitions. To remove the registration, run `php bin/onboard-custom-tools delete`.
