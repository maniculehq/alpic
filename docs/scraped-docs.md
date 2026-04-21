# Alpic — Scraped Documentation

**Source:** https://alpic.ai
**Pages scraped:** 15
**Total characters:** 39995

---

## 

**URL:** https://docs.alpic.ai/cli/overview.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.alpic.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# Alpic CLI
> Deploy and manage your MCP servers from the command line
## Installing Alpic CLI
Install the CLI globally with npm or pnpm:
```bash theme={null}
npm install -g alpic
# or
pnpm add -g alpic
```
Run it without installing via npx:
```bash theme={null}
npx alpic
```
## Authentication
The CLI supports two authentication methods: browser-based login and API key.
### Browser login (recommended)
```bash theme={null}
alpic login
```
Opens a browser window to authenticate. Tokens are stored locally and reused across sessions.
### API key
Set the `ALPIC_API_KEY` environment variable to authenticate without a browser:
In the [Alpic dashboard](https://app.alpic.ai), open your team and go to **API Keys** in the sidebar. Click **New API key**, name it, and copy the key.
Export the key in your shell or add it to your CI/CD secrets:
```bash theme={null}
export ALPIC_API_KEY=your_api_key_here
```
If both OAuth login credentials and `ALPIC_API_KEY` are present, the CLI uses `ALPIC_API_KEY`.
Keep your API key secure and never commit it to version control. If exposed, revoke it in the dashboard and create a
new one.
## Checking the version
```bash theme={null}
alpic --version
```
Prints the installed CLI version.
## Available Commands
| Command                            | What it does                                                              | Full reference                                     |
| ---------------------------------- | ------------------------------------------------------------------------- | -------------------------------------------------- |
| `team list`                        | List teams for the current user                                           | [View docs](/cli/team-list)                        |
| `team inspect`                     | Show details of a team and its projects                                   | [View docs](/cli/team-inspect)                     |
| `project list`                     | List projects                                                             | [View docs](/cli/project-list)                     |
| `project inspect`                  | Show details of a project and its environments                            | [View docs](/cli/project-inspect)                  |
| `environment list`                 | List environments for a project                                           | [View docs](/cli/environment-list)                 |
| `environment inspect`              | Show details of an environment                                            | [View docs](/cli/environment-inspect)              |
| `audit`                            | Run a beacon audit on an MCP server                                       | [View docs](/cli/audit)                            |
| `link`                             | Link the current directory to an Alpic project                            | [View docs](/cli/link)                             |
| `deploy`                           | Deploy a project from the current directory or a specified path           | [View docs](/cli/deploy)                           |
| `publish`                          | Publish an MCP server to the MCP registry                                 | [View docs](/cli/publish)                          |
| `deployment list`                  | List deployments for the current project                                  | [View docs](/cli/deployment-list)                  |
| `deployment inspect`               | Show details of a specific deployment                                     | [View docs](/cli/deployment-inspect)               |
| `deployment logs`                  | Retrieve build logs for a deployment                                      | [View docs](/cli/deployment-logs)                  |
| `login`                            | Authenticate via browser OAuth                                            | [View docs](/cli/login)                            |
| `logout`                           | Remove stored OAuth credentials                                           | [View docs](/cli/logout)                           |
| `whoami`                           | Show the current authenticated identity                                   | [View docs](/cli/whoami)                           |
| `logs`                             | Stream runtime logs for an Alpic environment                              | [View docs](/cli/logs)                             |
| `git connect`                      | Link a project to a git remote repository                                 | [View docs](/cli/git-connect)                      |
| `git disconnect`                   | Unlink a project from its git remote repository                           | [View docs](/cli/git-disconnect)                   |
| `environment-variable add`         | Add one or more environment variables to an Alpic environment             | [View docs](/cli/environment-variable-add)         |
| `environment-variable list`        | List all environment variables for an Alpic environment                   | [View docs](/cli/environment-variable-list)        |
| `environment-variable remove`      | Remove an environment variable from an Alpic environment                  | [View docs](/cli/environment-variable-remove)      |
| `environment-variable update`      | Update the value and/or secret status of an existing environment variable | [View docs](/cli/environment-variable-update)      |
| `playground enable`                | Enable the playground for an environment                                  | [View docs](/cli/playground-enable)                |
| `playground disable`               | Disable the playground for an environment                                 | [View docs](/cli/playground-disable)               |
| `playground status`                | Show playground configuration for an environment                          | [View docs](/cli/playground-status)                |
| `playground configure`             | Set the playground server name and description                            | [View docs](/cli/playground-configure)             |
| `playground example-prompt add`    | Add an example prompt to the playground (max 3)                           | [View docs](/cli/playground-example-prompt-add)    |
| `playground example-prompt list`   | List playground example prompts for an environment                        | [View docs](/cli/playground-example-prompt-list)   |
| `playground example-prompt remove` | Remove an example prompt from the playground                              | [View docs](/cli/playground-example-prompt-remove) |
| `playground headers add`           | Add a header to the playground configuration                              | [View docs](/cli/playground-headers-add)           |
| `playground headers list`          | List playground headers for an environment                                | [View docs](/cli/playground-headers-list)          |
| `playground headers remove`        | Remove a playground header                                                | [View docs](/cli/playground-headers-remove)        |
| `telemetry enable`                 | Opt this machine into anonymous CLI usage reporting                       | [View docs](/cli/telemetry-enable)                 |
| `telemetry disable`                | Opt this machine out of anonymous CLI usage reporting                     | [View docs](/cli/telemetry-disable)                |
| `telemetry status`                 | Show the current telemetry setting and anonymous machine ID               | [View docs](/cli/telemetry-status)                 |
| `tunnel`                           | Expose a local server to the internet through an Alpic tunnel             | [View docs](/cli/tunnel)                           |

---

## 

**URL:** https://docs.alpic.ai/quickstart.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.alpic.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# Quickstart
> Deploy your first MCP server on Alpic in minutes!
## Creating your first deployment
1. Go to [app.alpic.ai](https://app.alpic.ai).
2. Click on **Sign in with GitHub**.
3. Authorize **Alpic AI** to access your GitHub account.
1. Click on **New Project**.
2. You'll be asked to add the Alpic AI app to your GitHub organization. This connection enables seamless sync between deployments and your git workflow.
3. Click on **Add Github Account**.
4. Select the organization and repositories you want Alpic to access.
5. Click on **Install**.
You can link several organizations to your Alpic account.
1. Choose the organization and repository containing your MCP server.
2. Click **Import**.
If you don't have an existing MCP server repository yet, you can get started with one of our templates: - [Typescript
template](https://app.alpic.ai/new/clone?repositoryUrl=https://github.com/alpic-ai/mcp-server-template-nodejs). -
[Python
template](https://app.alpic.ai/new/clone?repositoryUrl=https://github.com/alpic-ai/mcp-server-template-python). -
[ChatGPT App template](https://app.alpic.ai/new/clone?repositoryUrl=https://github.com/alpic-ai/apps-sdk-template).
1. Choose which branch to sync with your main production environment. Alpic deploys a new version of your MCP server each time you push changes to this branch.
2. Specify the environment variables your MCP server needs. You can edit these later in your project settings.
3. Confirm the build commands used to build your MCP server. We automatically detect your MCP framework and build commands from your repository metadata, but you can customize them if needed:
* **Build command:** Command to build your MCP server.
* **Output directory:** Directory where the built files are located.
* **Install command:** Dependencies installation command.
4. Click **Deploy** and you're done! 🚀
## Your MCP server is deployed! What's next?
Now that your MCP server is deployed, you can start using and testing it in your favorite MCP client. To learn more about how to test and distribute your MCP server, check out our guides:
Learn how to host your ChatGPT App on Alpic.
Test and debug your MCP server with the MCP inspector and connect it different MCP clients.
Learn how to distribute your MCP server to your users.
Learn about the Alpic internal endpoints and URLs exposed by your server.
Also take a look at our additional features, like Authentication, Analytics, Custom Domains, and more.
Track how your MCP servers are performing and get insights on your users.
Enable secure authentication with Dynamic Client Registration.
Set up staging and development environments to preview and test new versions of your server.
Use your own domain to access your MCP servers.
Make your server discoverable in the official MCP ecosystem.
Use Alpic's REST API to programmatically manage your MCP servers, teams, and projects.
Collaborate with your team and create new MCP server projects.

---

## 

**URL:** https://docs.alpic.ai/secure/auth/overview.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.alpic.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# Overview
> Secure your MCP servers with flexible authentication options on Alpic
Alpic supports many different authentication options for your MCP servers, from simple public access to enterprise-grade OAuth integration.
By default, servers deployed on Alpic are **public** and accessible to anyone with the server URL.
## Authentication Options
If you want to protect your server with authentication, you have two main options:
Integrate with identity providers using OAuth.
Protect your server with API keys via custom headers.
Alpic itself is not an authentication provider or IdP, but is compatible with all authentication options above. You
implement authentication in your MCP server code, and Alpic will host and serve your protected server.

---

## 

**URL:** https://docs.alpic.ai/api-reference.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.alpic.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# Using the REST API
> Learn how to use Alpic's REST API to programmatically manage your MCP servers, teams, and projects
## Who is this API for?
Alpic's REST API is designed for developers who want to automate deployment workflows and manage MCP server projects programmatically. The API supports:
* **Teams** — list teams available to the authenticated user
* **Projects** — create, list, retrieve, update, and delete MCP server projects
* **Environments** — create and retrieve environments, deploy them, and fetch runtime logs
* **Environment Variables** — list, add, update, and delete environment variables per environment
* **Deployments** — upload artifacts, list deployments, inspect deployment details, and retrieve deployment logs
* **Analytics and Tunnels** — fetch project analytics and generate tunnel tickets
* **Distribution** — publish to the MCP Registry ([Publishing docs](/distribution/publishing))
* **Beacon** — check a MCP server readiness for chatGPT and Claude
Use the API to integrate Alpic into your development workflow, automate deployments, and operate your MCP servers end to end.
## Getting Started
### Get Your API Key
To use the REST API, you'll need an API key. Here's how to get one:
Navigate to [https://app.alpic.ai](https://app.alpic.ai) and sign in to your account.
Click on your team name in the top left corner of the screen, then select the **API Keys** tab on the left sidebar.
Click **New API key** and give it a name (e.g., "CI/CD Pipeline").
Copy the API key immediately—you won't be able to see it again. Store it securely in your environment variables or secrets manager.
Keep your API keys secure and never commit them to version control. Treat them like passwords—if exposed, revoke them
immediately and generate new ones.
## Alpic teams structure
Understanding the hierarchy of Alpic's resources is important when working with the API:
* **API Key**: Each API key is associated with a specific team. The API key grants access to resources within that team.
* **Team**: A team can contain multiple projects and is the top-level organizational unit.
* **Project**: Each project represents an MCP server and can have multiple environments.
* **Environment**: Environments represent different deployment environments (e.g., production, staging, development) for your MCP server, linked to a specific branch of your git repository. Learn more about [environments here](/build-deploy/environments).
```mermaid theme={null}
flowchart LR
A[API Key] <--> B[Team]
B --> C1[Project 1]
B --> C2[Project N]
C1 --> D1[Env: production]
C1 --> D2[Env: staging]
C2 --> D3[Env: production]
C2 --> D4[Env: dev]
```
When making API requests, you'll work with resources at the project and environment levels, all scoped to the team associated with your API key.
## Authentication
All API requests require authentication using your API key. Include it in the `Authorization` header as a Bearer token:
```bash theme={null}
Authorization: Bearer YOUR_API_KEY
```
## Base URL
All API requests should be made to:
```
https://api.alpic.ai
```
## API Versioning
The API uses versioning in the URL path. The current version is `v1`, so all endpoints are prefixed with `/v1/`.
Example:
```
https://api.alpic.ai/v1/projects
```
## Response Format
All API responses are returned in JSON format. Successful responses use standard HTTP status codes (200, 201, etc.), while errors return appropriate error codes (400, 401, 404, 500, etc.) with error details in the response body.

---

## 

**URL:** https://docs.alpic.ai/build-deploy/assets.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.alpic.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# Hosting Assets
> Learn how to host complete ChatGPT Apps on Alpic
## Overview
[ChatGPT Apps](https://openai.com/index/introducing-apps-in-chatgpt/) are a new way for ChatGPT users to interact with your services directly from the ChatGPT interface. In practice, ChatGPT Apps are MCP servers exposing tools and MCP resources linking to UI components.
Alpic allows you to host complete ChatGPT Apps with zero-configuration, by hosting both the MCP server and the UI assets used by your ChatGPT App.
To learn more in detail about how OpenAI ChatGPT Apps work, read our blog post: [Inside OpenAI’s Apps SDK: How to
Build Interactive ChatGPT Apps with
MCP](https://alpic.ai/blog/inside-openai-s-apps-sdk-how-to-build-interactive-chatgpt-apps-with-mcp).
## Building your ChatGPT App
Alpic provides a minimal starter kit in TypeScript to help you bootstrap your ChatGPT App.
To get started, fork the [Alpic Apps SDK starter kit](https://github.com/alpic-ai/apps-sdk-template) or simply use the following link to clone the repository and deploy it on Alpic:
[![Deploy on Alpic](https://assets.alpic.ai/button.svg)](https://app.alpic.ai/new/clone?repositoryUrl=https%3A%2F%2Fgithub.com%2Falpic-ai%2Fapps-sdk-template)
Alpic supports ChatGPT apps written in any language and framework. You can of course use your favorite framework to
build your ChatGPT App.
## Hosting your ChatGPT App assets on Alpic
Alpic provides the `/assets` endpoint on all deployed servers. This allows you to serve static files like images, JavaScript, and CSS files used by your ChatGPT App.
The `/assets` endpoint is populated in the following way:
* We look for assets in the `/assets` folder at the project root location (your repository root by default)
* We look for assets built during deployment and stored in the `/assets` folder in the build **output directory** specified in your Settings. By default, this is the `dist` folder, so we look for assets in the `dist/assets` folder by default
* If both folders contain assets, a merge is done, with priority given to freshly built assets in case of conflict
You can access your assets in your MCP server tools and resources code by using the relative path `/assets`.
Note that OpenAI heavily caches ChatGPT Apps assets. In development mode, you can go to **Settings** > **Apps & Connectors**, then select your app and click on "**Refresh**" to clear the cache.

---

## 

**URL:** https://docs.alpic.ai/build-deploy/builds.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.alpic.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# Builds
> Learn how Alpic builds and configures your MCP server during deployment
When you deploy your MCP server to Alpic, the platform automatically analyzes your project to detect configuration and build requirements. This ensures your server is configured correctly without any manual setup.
## Build Configuration
Alpic automatically detects your MCP framework, build commands, and transport type from your repository. You can customize build settings if needed.
Alpic detects configuration from your project source code. Most projects work out of the box without additional
configuration.
### Configuration hierarchy
1. **alpic.json**: Branch-specific configuration located in your project's repository root directory.
2. **Project settings**: Set in the Alpic UI and applied to all environments.
3. **Default configuration**: Automatically detected by Alpic.
### Configuring projects with alpic.json
This file should be created in your project's root directory and allows you to set:
* [`$schema`](#schema-autocomplete)
* [`buildCommand`](#buildcommand)
* [`buildOutputDir`](#buildoutputdir)
* [`installCommand`](#installcommand)
* [`startCommand`](#startcommand)
#### Schema Autocomplete
To enable autocompletion, type checking, and schema validation to your alpic.json file, add the following to the top of your file:
```json theme={null}
{
"$schema": "https://assets.alpic.ai/alpic.json"
}
```
#### buildCommand
**Type**: `string`
Use `buildCommand` to override the **Build Command** in the Project Settings dashboard.
```json theme={null}
{
"$schema": "https://assets.alpic.ai/alpic.json",
"buildCommand": "npm run build"
}
```
#### buildOutputDir
**Type**: `string`
Use `buildOutputDir` to override the **Output Directory** in the Project Settings dashboard.
```json theme={null}
{
"$schema": "https://assets.alpic.ai/alpic.json",
"buildOutputDir": "server/dist"
}
```
#### installCommand
**Type**: `string`
Use `installCommand` to override the **Install Command** in the Project Settings dashboard.
```json theme={null}
{
"$schema": "https://assets.alpic.ai/alpic.json",
"installCommand": "npm ci"
}
```
#### startCommand
**Type**: `string`
Use `startCommand` to override the **Start Command** in the Project Settings dashboard.
```json theme={null}
{
"$schema": "https://assets.alpic.ai/alpic.json",
"startCommand": "npm run --silent start"
}
```
## Transport Sourcing During Deployment
Alpic automatically detects which transport type your MCP server uses by analyzing your project source code. Detection follows a priority order, using the first match found:
### xmcp.config.ts configuration file (highest priority)
If `xmcp.config.ts` exists:
* `http:` → streamablehttp
* `stdio:` → stdio
### TypeScript imports
Searches for imports from `@modelcontextprotocol/sdk/server/`:
* `stdio` → stdio
* `sse` → sse
* `streamableHttp` → streamablehttp
### Python mcp.run() or mcp.http\_app() calls
Searches for explicit transport parameters:
* `transport="stdio"` → stdio
* `transport="sse"` → sse
* `transport="streamable-http"` → streamable-http
* `transport="http"` → http
### Python mcp.run() fallback (lowest priority)
If `mcp.run()` is found without an explicit transport → defaults to stdio
## Python Project Setup
Alpic uses [uv](https://docs.astral.sh/uv/) as the default Python package manager. By default, Alpic expects your Python project to use a **uv project** structure with a `pyproject.toml` file. If your project follows this convention, no additional configuration is needed — Alpic will automatically detect and install your dependencies.
### Using `requirements.txt` instead of `pyproject.toml`
If your project uses a simple `main.py` file with a `requirements.txt` for dependencies, you need to override the install command either in your **Project Settings** or in your `alpic.json`:
```json theme={null}
{
"$schema": "https://assets.alpic.ai/alpic.json",
"installCommand": "uv venv && uv pip install -r requirements.txt"
}
```
The default start command (`uv run main.py`) works as-is, so you don't need to override `startCommand`.
We recommend migrating to a `pyproject.toml`-based uv project for the best experience. You can initialize one by
running `uv init` in your project directory.
## Troubleshooting
### Build Fails: "No MCP transport found"
If Alpic cannot detect a transport type, the build will fail. To resolve:
1. Create an `xmcp.config.ts` file with your transport type
2. Ensure you're importing from the correct MCP SDK path (TypeScript)
3. Add an explicit transport parameter to `mcp.run()` (Python)
Make sure your project uses one of the supported MCP frameworks. Alpic automatically detects transport for projects
using the official MCP SDKs.

---

## 

**URL:** https://docs.alpic.ai/build-deploy/endpoints.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.alpic.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# Alpic Endpoints
> Learn about the endpoints and assets exposed by Alpic
## Alpic architecture overview
To allow zero-configuration deployments of MCP servers and Apps that scale with your users, Alpic uses a serverless architecture. Alpic exposes an MPC gateway that handles protocol-specific specificities like transport and authentication, and proxies requests to the MCP server built from your connected repository.
This means that your repository **needs to expose an MCP server endpoint** that can be accessed by the Alpic gateway, either locally in stdio, or via SSE or Streamable HTTP.
## Public Endpoints
All deployed servers are hosted by default on domains in the form of `https://my-domain-123456.alpic.live`. Each environment receives its own unique domain that you can use to connect your MCP clients.
Here is the list of available endpoints on your MCP server domain:
* `/` - Main MCP Server Endpoint. It supports both **SSE** and **StreamableHTTP** transports.
* `/mcp` - it supports **StreamableHTTP** transport only and is used for compatibility with certain MCP Clients.
* `/try` - The [Playground](/distribution/playground), an AI-powered interface where users can try your MCP server directly from their browser.
## Internal Endpoints
The following endpoints are used internally by Alpic for authentication and server management.
#### OAuth Authentication Endpoints
These endpoints are only available if your server is not public and requires authentication:
* **`/.well-known/protected-resource-metadata`**: Part of the OAuth authentication flow, provides metadata about protected resources
* **`/.well-known/oauth-authorization-server`**: Part of the OAuth authentication flow. Only available if authentication is not delegated to an external authorization server
#### Dynamic Client Registration (DCR) Proxy Endpoints
These endpoints are only available if Dynamic Client Registration (DCR) proxy is activated:
* **`/register`**: Endpoint for client registration
* **`/authorize`**: OAuth authorization endpoint
* **`/token`**: OAuth token endpoint
* **`/callback`**: OAuth callback endpoint
## Static Assets
**`/assets`**: Static assets exposed by your MCP server. This endpoint serves any static files you've configured for deployment in your repository.
Learn more about how static assets are generated and served by Alpic in our guide on [Hosting ChatGPT Apps](/build-deploy/assets#hosting-your-chatgpt-app-assets-on-alpic).

---

## 

**URL:** https://docs.alpic.ai/build-deploy/env-variables.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.alpic.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# Environment Variables
> System-provided environment variables available in your MCP server deployments
Alpic automatically provides system environment variables to your MCP server deployments. These variables are set automatically and cannot be overridden by users.
## System environment variables
### ALPIC\_HOST
**Available at:** Both build and runtime
The hostname of your environment's MCP server URL. Used internally to treat the deployed host as an internal host (like `localhost`) when it's used as the OAuth server.
```
ALPIC_HOST=server-123456.alpic.live
```
### ALPIC\_CUSTOM\_DOMAINS
**Available at:** Both build and runtime
A comma-separated list of custom domains that are configured for your environment. Used internally to treat the deployed host as an internal host (like `localhost`) when it's used as the OAuth server.
```
ALPIC_CUSTOM_DOMAINS=yourdomain.com,anotherdomain.com
```

---

## 

**URL:** https://docs.alpic.ai/build-deploy/environments.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.alpic.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# Environments
> How to manage your deployment environments
Alpic allows you to create multiple deployment environments for your MCP server. Each environment is linked to a specific branch of your git repository and corresponds to a different version of your MCP server.
To create a new environment:
1. Go to your project overview page.
2. Click on **Environments**.
3. Click on **New environment**.
4. Name your new environment.
5. Select the branch you want to link to this environment.
6. Add any environment variables you need for this environment.
7. Click **Create**.
This will generate a new URL that you can use to access this environment's MCP server.
## Changing the tracked branch
You can change the branch linked to an environment after creation:
1. Go to your project overview page.
2. Click on **Environments** and select the environment you want to update.
3. Click the edit icon next to the current branch name.
4. Select or type the new branch name and click **Save**.
You'll be notified of the branch tracking update result and you'll get a chance to trigger a redeploy with the latest code from the new branch if the update was successful.
You can delete environments at any time by clicking the **Delete** button in your environment settings.

---

## 

**URL:** https://docs.alpic.ai/cli/audit.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.alpic.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# audit
> Run a beacon audit on an MCP server
Audit a remote MCP server against Alpic's Beacon checks. The audit verifies readiness for platforms like ChatGPT and Claude.ai, and reports any issues found.
End-to-end (e2e) widget checks are currently skipped and will not appear as failures in the report.
## Usage
```bash theme={null}
alpic audit --url https://my-server.example.com/mcp
```
Runs the audit against the specified MCP server URL and prints a summary report with passed, failed, and skipped checks.
## Extended Usage
Output the full report as JSON (useful for CI or further processing):
```bash theme={null}
alpic audit --url https://my-server.example.com/mcp --json
```
Skip confirmation prompts:
```bash theme={null}
alpic audit --url https://my-server.example.com/mcp --non-interactive
```
## Options
| Flag                | Description                                                                        | Default |
| ------------------- | ---------------------------------------------------------------------------------- | ------- |
| `--url`             | The HTTPS URL of the MCP server to audit (standalone mode, no project association) |         |
| `--json`            | Output the full report as JSON                                                     | `false` |
| `--team-id`         | Team ID (only with `--url` for standalone audits)                                  |         |
| `--project-id`      | Project ID to audit                                                                |         |
| `--environment-id`  | Environment ID to audit (defaults to production)                                   |         |
| `--non-interactive` | Skip all confirmation prompts                                                      | `false` |
Authentication is required. Run `alpic login` or set `ALPIC_API_KEY` before running an audit.
If the current directory is linked to an Alpic project, the audit automatically associates with that project. Use
`--non-interactive` to skip the confirmation prompt.

---

## 

**URL:** https://docs.alpic.ai/cli/deploy.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.alpic.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# deploy
> Deploy a project to Alpic
Package and deploy an MCP server project to Alpic. The command collects source files, uploads them, and waits for the deployment to complete before printing the server URL.
## Usage
```bash theme={null}
alpic deploy
```
Deploys the current directory. Prompts for any missing configuration (project name, runtime) if not already set.
## Extended Usage
Skip all prompts (useful in CI):
```bash theme={null}
alpic deploy --non-interactive --project-name my-app --runtime node24
```
Create and deploy a new project whose app root is a monorepo subdirectory (path is relative to the directory where you run the command):
```bash theme={null}
alpic deploy --project-name my-app --root-dir ./packages/my-mcp-server
```
`--root-dir` is passed through the same linking flow as `alpic link`: it only applies when this run **creates** a new Alpic project. For an already linked directory, the app root was set at link/create time.
Import environment variables from a `.env` file when creating a new project:
```bash theme={null}
alpic deploy --project-name my-app --runtime node24 --env-file .env
```
## Options
| Flag                | Description                                                                                                               |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `--non-interactive` | Skip all confirmation prompts                                                                                             |
| `--runtime`         | Runtime to use: `node24`, `node22`, `python3.14`, `python3.13`                                                            |
| `--root-dir`        | Relative path to the app root for builds and deployments; only when **creating** a new project (omit for repository root) |
| `--project-name`    | Name for a new project                                                                                                    |
| `--team-id`         | Team ID                                                                                                                   |
| `--project-id`      | Project ID to deploy to directly                                                                                          |
| `--environment-id`  | Environment ID to deploy to directly                                                                                      |
| `--env-file`        | Path to a `.env` file to source environment variables from (new projects only)                                            |
Project names can be renamed. For CI/CD pipelines, prefer `--project-id` to avoid breakage.
Authentication is required. Run `alpic login` or set `ALPIC_API_KEY` before deploying.

---

## 

**URL:** https://docs.alpic.ai/cli/deployment-inspect.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.alpic.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# deployment inspect
> Show details of a deployment
Displays detailed information about a specific deployment, including its status, environment, author, source branch, commit, and duration.
## Usage
```bash theme={null}
alpic deployment inspect --deployment-id
```
Fetches and prints the details of the specified deployment.
## Extended Usage
Inspect the latest deployment for an environment:
```bash theme={null}
alpic deployment inspect --environment-id
```
Wait for an in-progress deployment to reach a final state before printing its details:
```bash theme={null}
alpic deployment inspect --deployment-id
--wait
```
## Options
| Flag               | Description                                                                                    | Default |
| ------------------ | ---------------------------------------------------------------------------------------------- | ------- |
| `--deployment-id`  | The ID of the deployment. Mutually exclusive with `--environment-id`.                          | —       |
| `--environment-id` | Inspect the latest deployment for this environment. Mutually exclusive with `--deployment-id`. | —       |
| `--wait`           | Wait for the deployment to reach a final state (deployed, failed, or canceled).                | `false` |

---

## 

**URL:** https://docs.alpic.ai/cli/deployment-list.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.alpic.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# deployment list
> List deployments for the current project
Lists all deployments for the current project, showing their ID, age, environment, status, whether the deployment is current, duration, and author.
## Usage
```bash theme={null}
alpic deployment list
```
Lists all deployments for the project linked to the current directory.
## Extended Usage
List deployments by project ID:
```bash theme={null}
alpic deployment list --project-id
```
List deployments by project name:
```bash theme={null}
alpic deployment list --project-name
```
Filter deployments by environment:
```bash theme={null}
alpic deployment list --environment-id
```
Filter by one or more statuses:
```bash theme={null}
alpic deployment list --status deployed --status failed
```
## Options
| Flag               | Description                                                                                                      | Default |
| ------------------ | ---------------------------------------------------------------------------------------------------------------- | ------- |
| `--project-id`     | The ID of the project.                                                                                           | —       |
| `--project-name`   | The name of the project.                                                                                         | —       |
| `--environment-id` | Filter by environment ID.                                                                                        | —       |
| `--status`         | Filter by status. Accepted values: `deployed`, `ongoing`, `failed`, `canceled`. Can be specified multiple times. | —       |

---

## 

**URL:** https://docs.alpic.ai/cli/deployment-logs.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.alpic.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# deployment logs
> Retrieve build logs for a deployment
Retrieves the build logs for a specific deployment or the latest deployment of an environment.
## Usage
```bash theme={null}
alpic deployment logs --deployment-id
```
Prints the build logs for the specified deployment.
## Extended Usage
Follow logs while the build is still running:
```bash theme={null}
alpic deployment logs --deployment-id
--follow
```
Retrieve logs for the latest deployment of an environment:
```bash theme={null}
alpic deployment logs --environment-id
```
Disable colorized output:
```bash theme={null}
alpic deployment logs --deployment-id
--no-color
```
## Options
| Flag               | Description                                                                                         | Default |
| ------------------ | --------------------------------------------------------------------------------------------------- | ------- |
| `--deployment-id`  | The ID of the deployment (e.g. `dpl_xxx`). Mutually exclusive with `--environment-id`.              | —       |
| `--environment-id` | Show logs for the latest deployment of this environment. Mutually exclusive with `--deployment-id`. | —       |
| `-f, --follow`     | Poll for new logs while the build is still running.                                                 | `false` |
| `--no-color`       | Disable colorized output.                                                                           | `false` |

---

## 

**URL:** https://docs.alpic.ai/cli/environment-inspect.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.alpic.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# environment inspect
> Show details of an environment
Displays detailed information about an environment, including its ID, name, project, team, source branch, MCP server URL, custom domains, and creation date.
## Usage
```bash theme={null}
alpic environment inspect --environment-id
```
Shows details of the specified environment.
## Extended Usage
Inspect an environment by name:
```bash theme={null}
alpic environment inspect --environment-name
--project-name
```
When no identifier is provided, you will be prompted to select a project and then an environment interactively:
```bash theme={null}
alpic environment inspect
```
## Options
| Flag                 | Description                                                                       | Default |
| -------------------- | --------------------------------------------------------------------------------- | ------- |
| `--environment-id`   | The ID of the environment.                                                        | —       |
| `--environment-name` | The name of the environment.                                                      | —       |
| `--project-id`       | The ID of the project.                                                            | —       |
| `--project-name`     | The name of the project.                                                          | —       |
| `--non-interactive`  | Disable interactive prompts. Requires `--environment-id` or `--environment-name`. | `false` |
