---
title: Extend the Shopper MCP Server with Custom Tools
description: Learn how to build, test, deploy, and register custom tools for Shopper MCP Server with [!DNL Adobe App Builder], including the IMS authentication requirements.
role: Developer
---

# Extend the Shopper MCP Server with Custom Tools

Shopper MCP Server exposes Commerce Merchandising capabilities to artificial intelligence (AI) clients. You can add business-specific tools alongside it by running your own MCP server on [!DNL Adobe App Builder]. This guide shows how to generate the server from the [!DNL Adobe App Builder] template, add custom tools, deploy it to [!DNL Adobe I/O Runtime], and test it.

The template appears in the [!DNL Adobe App Builder] template catalog as `@adobe/generator-app-commerce-merchandising-mcp-custom-tools` with this description: [!DNL Adobe App Builder] template for an IMS-authenticated commerce merchandising MCP server with custom tools.

The template provides:

- An [!DNL Adobe App Builder] application with one Runtime action, `mcp-tool`, that uses stateless Streamable HTTP for MCP. It returns JSON responses and does not use sessions.
- [!DNL Adobe Identity Management Services] (IMS) token validation on every request.
- A `defineTool()` helper to declare tools with a Zod input schema and a handler, plus two example tools.
- Unit tests, lint configuration, and an end-to-end smoke test for the deployed endpoint.

## Prerequisites

- Your organization has installed the Shopper MCP Server and is planning on using it. Custom tools extend an existing Shopper MCP Server setup; they do not provide access to Shopper MCP Server.
- Your organization uses [!DNL Adobe Commerce] on Cloud or on-premises, or [!DNL Adobe Commerce as a Cloud Service]. Support for [!DNL Adobe Commerce Optimizer] is planned.
- [!DNL Node.js] 22 or later is installed.
- You have the [!DNL Adobe I/O CLI] (`aio`), an [!DNL Adobe Developer Console] project with [!DNL Adobe App Builder] access, and a Runtime workspace (Stage or Production).
- You have an MCP-capable client or tool for testing, such as cURL, [!DNL MCP Inspector], [!DNL Cursor], or [!DNL Claude Desktop]. This requirement is optional.
- The [!DNL Catalog Service] module or the `adobe-commerce-module-storefront-mcp-enablement` module is configured.

For general information, see the [[!DNL Adobe App Builder] overview](https://developer.adobe.com/app-builder/docs/intro_and_overview/) and the [[!DNL Adobe App Builder] getting started guide](https://developer.adobe.com/app-builder/docs/get_started/app_builder_get_started/app-builder-intro).

## Create the project

Sign in and create or select your [!DNL Adobe App Builder] project and workspace:

```bash
aio login
mkdir my-commerce-tools
cd my-commerce-tools
```

Initialize the application. When prompted for a template, choose `@adobe/generator-app-commerce-merchandising-mcp-custom-tools`. You can also specify the template directly:

```bash
aio app init --template @adobe/generator-app-commerce-merchandising-mcp-custom-tools
```

Answer the generator prompts. The following table shows the default:

| Prompt | CLI option | Default |
|---|---|---|
| Project / MCP server name | `--project-name` | `commerce-merchandising-mcp` |

The project name must contain 1–64 lowercase letters, digits, or hyphens, and must start with a letter or digit. Choose the IMS environment that matches the environment that issues your tokens.

Install dependencies and create your local environment file:

```bash
npm install
cp .env.example .env
aio app use
```

The `aio app use` command links the project to your Runtime workspace.

### Generate a standalone project

To generate a standalone project without `aio app init`, install the package and Yeoman, then run:

```bash
npm install -g yo @adobe/generator-app-commerce-merchandising-mcp-custom-tools
yo @adobe/app-commerce-merchandising-mcp-custom-tools --skip-prompt \
  --project-name my-commerce-tools --ims-env prod
```

The `--skip-prompt` option uses the values that you supply instead of prompting. You can also add the template to an existing [!DNL Adobe App Builder] project. The generator merges dependencies and adds `mcp-tool` to the first Runtime package, while keeping your other actions and configuration. If an `mcp-tool` action already exists, the generator rejects the request instead of replacing it. The generator supports the [!DNL Adobe App Builder] action-folder, config-path, and full-key-to-manifest options.

### Review generated files

The generator creates the following files:

```text
actions/mcp-tool/       MCP HTTP action, tool definitions, server, optional
actions/middleware/    CORS, IMS authentication, middleware chain
actions/utils.js       Shared action utilities
test/                  Action and middleware unit tests
e2e/                   Deployed-endpoint smoke tests
app.config.yaml        Runtime web action configuration (nodejs:22, raw-http)
.env.example           Environment variable names and selected IMS defaults; no credentials
README.md              Deployment, client configuration, and custom-tool guide
```

The `actions/mcp-tool/` directory contains:

| File | Responsibility |
|---|---|
| `index.js` | HTTP routing, I/O Runtime to Web Request/Response conversion, and middleware chain |
| `server.js` | `createMcpServer()`, which registers tools |
| `tools.js` | Tool definitions (`defineTool()`) and `registerTools()` |

The server uses the official MCP TypeScript SDK (`McpServer` with `WebStandardStreamableHTTPServerTransport`). It is stateless: each request creates a new server and transport, and responses are always JSON. The server does not use SSE streams or sessions. The action is deployed with `raw-http: true`, so the request body reaches the transport unchanged.

The server supports these methods:

| Method | Behavior | Authentication |
|---|---|---|
| `POST` | Handles an MCP JSON-RPC message or batch through the SDK. | IMS token required |
| `GET` | Returns a health check, such as `{ "status": "healthy", ... }`. A request with `Accept: text/event-stream` returns `405`. The server does not use SSE streams. | None |
| `OPTIONS` | Handles a CORS preflight request and returns `204`. | None |
| `DELETE` | Returns `200`. There is no session to terminate. | IMS token required |

## Configure authentication

Every MCP `POST` request includes an `Authorization` header with an IMS access token. Only the `GET` health check and `OPTIONS` preflight request are public. Configure the following value in `.env`:

```bash
IMS_ENV=prod
```

Set `IMS_ENV` to `prod` in all cases. Token validation is cached for up to 5 minutes, so a revoked token might remain accepted briefly. The server always rejects expired tokens.

## Add custom tools

Define each tool with its schema and handler, then add it to the `TOOLS` array.

### Define a tool

The following table describes the tool definition schema fields:

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes | Name used by `tools/call`. |
| `title`, `description` | string | No | Shown to the AI model and client. A clear description helps the model choose the tool. |
| `inputSchema` | Zod raw shape | No | Tool arguments. The SDK validates the schema and publishes it as JSON Schema. |
| `annotations` | object | No | Standard MCP hints, such as `readOnlyHint`. |
| `authenticated` | boolean | No (defaults to `false`) | When `true`, the handler receives the caller's `{ token, clientId, scopes }` as `auth`. |
| `handler` | function | Yes | `({ args, auth, logger }) => CallToolResult` |

### Call a custom backend

The following tool looks up a custom business attribute for a product SKU. Replace the backend call with your own logic.

```js
const { z } = require('zod')

const getCustomAttribute = defineTool({
  name: 'getCustomAttribute',
  title: 'Get custom product attribute',
  description: 'Returns our custom loyalty-tier eligibility for a product SKU.',
  inputSchema: {
    sku: z.string().describe('Product SKU')
  },
  annotations: { readOnlyHint: true, openWorldHint: true },
  authenticated: true,
  handler: async ({ args, auth, logger }) => {
    // auth.token is the caller's IMS access token. Never log or return it.
    const res = await fetch(`https://api.example.com/skus/${encodeURIComponent(args.sku)}`, {
      headers: { Authorization: `Bearer ${auth.token}` }
    })
    if (!res.ok) {
      logger.warn(`lookup failed: ${res.status}`)
      return textResult('Lookup failed.', true)
    }
    return textResult(JSON.stringify(await res.json()))
  }
})

// Register the tool.
const TOOLS = [currentDate, whoAmI, getCustomAttribute]
```

### Use the authenticated flag

The `authenticated` field is an additive field on the tool definition, alongside `inputSchema`. The server publishes it as `_meta.authenticated` in `tools/list`. The MCP SDK reserves `_meta` for custom data, so SDK clients such as `client.listTools()` retain the field.

Tools that omit `authenticated` are treated as unauthenticated (`false`), and the server does not forward authentication context to them. The server rejects any non-boolean value when it loads the definition.

The server always includes `_meta.authenticated` in `tools/list`, with a value of `true` or `false`. This lets the platform know which tools need the caller's authorization header forwarded.

Inside your action, the server passes the caller's `{ token, clientId, scopes }` to the handler as `auth` only for tools with `authenticated: true`.

### Review the example tools

The generated `tools.js` file includes two examples that you can use as models and smoke-test targets:

| Tool | `authenticated` | Description |
|---|---|---|
| `currentDate` | `false` | Returns the current date and time from the Runtime clock, optionally formatted for an IANA timezone such as `Europe/Bucharest`. The default timezone is UTC. |
| `whoAmI` | `true` | Returns the caller's IMS client ID, user ID, token type, and expiry. It never returns the token itself. This tool is included when examples are enabled. |

### Inspect the tools/list response

After you add a tool to the `TOOLS` array, `tools/list` publishes it in this format:

```json
{
  "name": "getCustomAttribute",
  "description": "...",
  "inputSchema": {
    "type": "object",
    "properties": { "sku": { "type": "string", "description": "Product SKU" } },
    "required": ["sku"]
  },
  "_meta": { "authenticated": true }
}
```

### Protect another action

To apply the same IMS protection to another action in your project, wrap its handler with the middleware chain:

```js
const { withMiddleware } = require('../middleware')
const { cors } = require('../middleware/cors')
const { imsAuth } = require('../middleware/ims-auth')

async function handler (params, ctx) { /* ... */ }

exports.main = withMiddleware(handler, [cors(), imsAuth()])
```

### Follow tool guidelines

- Set `authenticated: true` only for tools that need the caller's identity, such as tools that forward `auth.token` to another API. Tools that omit it receive no authentication context. Setting `authenticated: false` does not make the endpoint public; IMS authentication applies to all `POST` requests.
- The server publishes the flag in `tools/list` as `_meta.authenticated`, which is always present and has a value of `true` or `false`.
- To use a Runtime-side secret in a handler, add it as an action input in `app.config.yaml` and read it from the action parameters.

## Test locally

Write a unit test for your tool in `test/`. Use the generated tests as a model, then run:

```bash
npm test
npm run lint
```

The `npm test` command runs the action and middleware unit tests and writes coverage for `actions/` to `coverage/` in text summary and LCOV formats. The `npm run lint` command runs ESLint.

You can optionally run the action locally:

```bash
aio app dev
# or
aio app run
```

The local server runs on `localhost:9080` by default. With `aio app run`, the UI runs locally, but actions are deployed and served from [!DNL Adobe I/O Runtime]. With `aio app dev`, actions run locally. For details, see [aio app dev vs. aio app run](https://developer.adobe.com/app-builder/docs/guides/development/#aio-app-dev-vs-aio-app-run) and [debugging in [!DNL Visual Studio Code]](https://developer.adobe.com/app-builder/docs/guides/development/#debugging). You can debug both modes in [!DNL Visual Studio Code].

## Deploy

Build and deploy the application:

```bash
aio app build
aio app deploy
```

The deploy output lists the web action URL. The MCP endpoint has this format:

```text
https://<namespace>.adobeioruntime.net/api/v1/web/<runtime-package>/mcp-tool
```

The `aio app deploy` command builds and deploys all actions to [!DNL Adobe I/O Runtime] and any static files to the CDN. To remove the deployment later, run:

```bash
aio app undeploy
```

## Register your server

After you deploy your server, register its MCP endpoint with Shopper MCP Server by using the Adobe-provided `bin/onboard-custom-tools` script. This script registers your [!DNL Adobe App Builder] MCP endpoint (the custom tools Runtime) for the [!DNL Adobe Commerce] instance in the Commerce Shopper MCP Server Registry. After registration, Shopper MCP Server lists your tools alongside its default tools and invokes your endpoint when a custom tool is used.

Upload the onboarding script to the Adobe Commerce instance under `root/bin`.

### Review the prerequisites

- Run the script as a CLI command from the Adobe Commerce root folder.
- Requests are signed with an [!DNL Adobe Commerce] JWT (`Magento_JWT` mode). If the connector uses IMS technical-account credentials, the script warns that the registry might reject the request.
- Deploy the MCP endpoint before registering it. The endpoint must use HTTPS on `<namespace>.adobeioruntime.net` or `runtime.adobe.io`. The script rejects other hosts.

### Register the Runtime

Run the following command from the Adobe Commerce root folder to register the deployed MCP endpoint in production:

```bash
php bin/onboard-custom-tools onboard --env=production \
  --runtime-url=https://1172492-customtoolspoc-stage.adobeioruntime.net/api/v1/web/custom-tools-poc/mcp-tool \
  --created-by="developer"
```

Use the endpoint URL from your own deployment when you register another Runtime. The registry uses the exact URL that you supply and does not append `/mcp`.

### Review available commands

| Command | Description |
|---|---|
| `onboard` | Registers or replaces the Runtime URL and fetches its tools. Requires `--runtime-url`. |
| `refresh` | Fetches updated tool definitions from the registered Runtime after deployment changes. |
| `get` | Displays the current registration and stored tools. |
| `delete` | Removes the registration. |

### Review configuration options

| Option | Description |
|---|---|
| `--env=production\|sandbox` | Selects Services Connector keys and registry. Defaults to `magento_saas/environment`, then `production`. |
| `--runtime-url=<url>` | Full MCP endpoint URL used by `onboard`. The script does not append `/mcp`. |
| `--created-by=<text>` | Optional author name stored with the registration. |
| `--tenant-id=<id>` | Overrides the tenant ID. The default is the Services Connector environment ID. |
| `--registry-url=<url>` | Overrides the registry GraphQL endpoint. |
| `--dry-run` | Displays the endpoint, payload, and masked headers without sending a request. |
| `-h`, `--help` | Displays usage. |

### Review registry endpoints

| Environment | GraphQL endpoint |
|---|---|
| Production | `https://commerce-storefront.adobe.io/mcp-registry/graphql` |
| Sandbox | `https://commerce-storefront-sandbox.adobe.io/mcp-registry/graphql` |

### Follow the registration workflow

1. Preview the registration request without sending it:

   ```bash
   php bin/onboard-custom-tools onboard --dry-run \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<package>/mcp-tool
   ```

1. Register the deployed Runtime:

   ```bash
   php bin/onboard-custom-tools onboard --created-by=jdoe \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<package>/mcp-tool
   ```

1. Inspect the registration and discovered tools:

   ```bash
   php bin/onboard-custom-tools get
   ```

1. Refresh tool definitions after you deploy tool changes:

   ```bash
   php bin/onboard-custom-tools refresh
   ```

1. Remove the registration when it is no longer required:

   ```bash
   php bin/onboard-custom-tools delete
   ```

## Troubleshoot

Use the following table to troubleshoot common response statuses:

| Status | Meaning | What to check |
|---|---|---|
| `401` | Missing or malformed bearer token, or an invalid or expired token. | Token freshness. |
| `503` | IMS could not be reached. | Retry and check network or IMS status. |
| `500` | Unexpected server error. | Inspect the logs below. |

View action logs for an activation. The server logs the IMS rejection reason at the `info` level:

```bash
aio rt activation list
aio rt activation logs <activation-id>
```

If you change `.env` or tool code, run `aio app deploy` again. The server is stateless: each request creates a new MCP server instance, so do not rely on in-memory state between calls.

## References

- [App Builder overview](https://developer.adobe.com/app-builder/docs/intro_and_overview/)
- [Template source](https://github.com/adobe/commerce-merchandising-mcp-custom-tools-template)
- [Model Context Protocol TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
