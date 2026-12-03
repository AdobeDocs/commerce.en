---
title: Create a Custom Tools Server
description: Generate, configure, test, and deploy an IMS-authenticated MCP server for Shopper MCP Server custom tools with the [!DNL Adobe App Builder] template.
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
---

# Create a custom tools server

Custom tools add business-specific functionality to Shopper MCP Server when your needs go beyond the [default tools](../tools-reference.md). You build them in your own MCP server on [!DNL Adobe App Builder], deploy it to [!DNL Adobe I/O Runtime], and then [register it](register.md) so Shopper MCP Server lists your tools alongside its own.

This page guides you through generating the server from the [!DNL Adobe App Builder] template, configuring authentication, and deploying it with the example tools. To add your own tools, see [Define custom tools](define-tools.md).

Custom tools support is in [early access](../early-access.md) for [!DNL Adobe Commerce] on cloud infrastructure and on-premises and [!DNL Adobe Commerce as a Cloud Service]. Support for [!DNL Adobe Commerce Optimizer] is planned.

<!-- TBD (SME): Confirm current Adobe Commerce Optimizer support for custom tools with Codrina. The previous draft said "planned for the first half of 2027," which might come from an outdated wiki page. -->

## What the template provides {#template}

The template is available in the [!DNL Adobe App Builder] template catalog as `@adobe/generator-app-commerce-merchandising-mcp-custom-tools`. It provides:

- An [!DNL Adobe App Builder] application with one Runtime action, `mcp-tool`, that uses stateless Streamable HTTP for MCP. It returns JSON responses and does not use sessions.
- [!DNL Adobe Identity Management Services] (IMS) token validation on every request.
- A `defineTool()` helper to declare tools with a Zod input schema and a handler, plus two example tools.
- Unit tests, lint configuration, and an end-to-end smoke test for the deployed endpoint.

## Prerequisites {#prerequisites}

- Your organization is connected to Shopper MCP Server and has early access to custom tools. Custom tools extend an existing connection. They do not provide access to the Shopper MCP Server. See [Early access](../early-access.md#request).
- Catalog data is available through [!DNL Catalog Service] or the [Shopper MCP Catalog enablement module](../install-enablement-module.md).
- [!DNL Node.js] 22 or later is installed.
- You have the [!DNL Adobe I/O CLI] (`aio`), an [!DNL Adobe Developer Console] project with [!DNL Adobe App Builder] access, and a Runtime workspace (Stage or Production).
- Optional: an MCP-capable client for testing, such as cURL, [!DNL MCP Inspector], [!DNL Cursor], or [!DNL Claude Desktop].

For general information, see the [[!DNL Adobe App Builder] overview](https://developer.adobe.com/app-builder/docs/intro_and_overview/) and [getting started guide](https://developer.adobe.com/app-builder/docs/get_started/app_builder_get_started/app-builder-intro).

## Create the project {#create-project}

1. Sign in and create a project folder:

   ```bash
   aio login
   mkdir my-commerce-tools
   cd my-commerce-tools
   ```

1. Initialize the application from the template:

   ```bash
   aio app init --template @adobe/generator-app-commerce-merchandising-mcp-custom-tools
   ```

1. Answer the generator prompts.

   The project name (`--project-name`, default `commerce-merchandising-mcp`) must contain 1–64 lowercase letters, digits, or hyphens, and must start with a letter or digit.

1. Install dependencies; create your local environment file, and link the project to your Runtime workspace:

   ```bash
   npm install
   cp .env.example .env
   aio app use
   ```

### Generate a standalone project {#standalone}

To generate a project without `aio app init`, install the package and [Yeoman](https://yeoman.io/learning/){target="_blank"}, and then run the generator:

```bash
npm install -g yo @adobe/generator-app-commerce-merchandising-mcp-custom-tools
yo @adobe/app-commerce-merchandising-mcp-custom-tools --skip-prompt \
  --project-name my-commerce-tools --ims-env prod
```

The `--skip-prompt` option uses the values that you supply instead of prompting.

### Add the template to an existing project {#existing-project}

You can also add the template to an existing [!DNL Adobe App Builder] project. The template adds the `mcp-tool`runtime action, which handles MCP requests and serves as the server endpoint. It merges the required dependencies into the project and preserves your existing actions and configuration. If an action named `mcp-tool` already exists, the generator stops rather than replacing it. The generator also supports the [!DNL Adobe App Builder] action-folder, config-path, and full-key-to-manifest options.


## Review the generated files {#generated-files}

```text
actions/mcp-tool/      MCP HTTP action, tool definitions, server
actions/middleware/    CORS, IMS authentication, middleware chain
actions/utils.js       Shared action utilities
test/                  Action and middleware unit tests
e2e/                   Deployed-endpoint smoke tests
app.config.yaml        Runtime web action configuration (nodejs:22, raw-http)
.env.example           Environment variable names and IMS defaults; no credentials
README.md              Deployment, client configuration, and custom-tool guide
```

The `actions/mcp-tool/` directory contains:

| File | Responsibility |
| --- | --- |
| `index.js` | HTTP routing, I/O Runtime to Web Request/Response conversion, and the middleware chain |
| `server.js` | `createMcpServer()`, which registers tools |
| `tools.js` | Tool definitions (`defineTool()`) and `registerTools()` |

### How the server handles requests {#server-behavior}

The server uses the official MCP TypeScript SDK (`McpServer` with `WebStandardStreamableHTTPServerTransport`). It is stateless: each request creates a new server and transport, responses are always JSON, and the server does not use SSE streams or sessions. The action is deployed with `raw-http: true`, so the request body reaches the transport unchanged.

| Method | Behavior | Authentication |
| --- | --- | --- |
| `POST` | Handles an MCP JSON-RPC message or batch through the SDK. | IMS token required |
| `GET` | Returns a health check, such as `{ "status": "healthy", ... }`. A request with `Accept: text/event-stream` returns `405`. | None |
| `OPTIONS` | Handles a CORS preflight request and returns `204`. | None |
| `DELETE` | Returns `200`. There is no session to end. | IMS token required |

Because the server is stateless, do not rely on in-memory state between calls.

## Configure authentication {#authentication}

Every MCP `POST` request must include an `Authorization` header with an IMS access token. Only the `GET` health check and `OPTIONS` preflight request are public.

Set the IMS environment in `.env`:

```bash
IMS_ENV=prod
```

<!-- TBD (SME): The previous draft said both "Choose the IMS environment that matches the environment that issues your tokens" and "Set IMS_ENV to prod in all cases." Confirm whether any other value is ever valid. -->

The server caches token validation results for up to 5 minutes. It may still accept a revoked token while its validation result is cached. The server always rejects expired tokens.

## Test locally {#test}

Run the unit tests and linter:

```bash
npm test
npm run lint
```

`npm test` runs the action and middleware unit tests and writes coverage for `actions/` to `coverage/` in text summary and LCOV formats. `npm run lint` runs ESLint.

Optionally, run the action locally:

```bash
aio app dev
```

With `aio app dev`, actions run locally on `localhost:9080` by default. With `aio app run`, actions are deployed and served from [!DNL Adobe I/O Runtime] while the UI runs locally. For details, see [aio app dev vs. aio app run](https://developer.adobe.com/app-builder/docs/guides/development/#aio-app-dev-vs-aio-app-run) and [debugging in [!DNL Visual Studio Code]](https://developer.adobe.com/app-builder/docs/guides/development/#debugging).

## Deploy {#deploy}

Build and deploy the application:

```bash
aio app build
aio app deploy
```

`aio app deploy` deploys all actions to [!DNL Adobe I/O Runtime] and any static files to the CDN. The output lists the web action URL, which is your MCP endpoint:

```text
https://<namespace>.adobeioruntime.net/api/v1/web/<runtime-package>/mcp-tool
```

Save this URL. You need it to [register your server](register.md).

To remove the deployment later, run `aio app undeploy`.

## Next step {#next-step}

[Define custom tools](define-tools.md)

## References {#references}

- [Template source](https://github.com/adobe/commerce-merchandising-mcp-custom-tools-template)
- [Model Context Protocol TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
