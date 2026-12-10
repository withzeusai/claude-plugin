# Hercules MCP Plugin

Hercules builds the custom software your business runs on. Describe ERP workflows, warehouse and inventory systems, sales CRMs, scheduling tools, or customer portals in plain language, and Hercules builds full-stack apps with managed Hosting, Database, Hercules Auth (SAML 2.0 and OIDC SSO), Hercules Commerce, Hercules Email, hundreds of ready-made App Integrations, and Hercules Agents built in.

This plugin connects Claude Code and other MCP clients to the hosted [Hercules MCP server](https://hercules.app/docs/hercules-mcp) at `https://hercules.app/mcp` so you can create, edit, and manage Hercules apps and agents directly from your assistant.

## What you can do

- **Create and edit apps:** Build new Hercules apps or send changes to existing apps (`app_create`, `message_send`).
- **Inspect apps and threads:** List apps, read published URLs, and inspect build conversations (`app_list`, `app_read`, `thread_list`, `thread_read`, `message_read`).
- **Manage Hercules Agents:** List, read, create, and update recurring agents (`agent_list`, `agent_read`, `agent_create`, `agent_update`).
- **Check organization details:** Read organization details and available credits (`org_read`).

## Installation

### Claude Code

Add the marketplace and install the plugin:

```bash
/plugin marketplace add withzeusai/claude-plugin
/plugin install hercules@hercules
```

Or browse and install interactively:

```bash
/plugin marketplace add withzeusai/claude-plugin
/plugin
```

Select the **hercules** marketplace and install the **hercules** plugin.

### Other remote MCP clients

Point Cursor, VS Code, Codex, or any remote HTTP MCP client at the hosted endpoint:

```json
{
  "mcpServers": {
    "hercules": {
      "type": "http",
      "url": "https://hercules.app/mcp"
    }
  }
}
```

## Authentication

The first tool call opens an OAuth sign-in flow in your browser where you pick your Hercules organization. There are no API keys to copy or rotate.

## Links

- Start building: [https://hercules.app](https://hercules.app)
- Hercules MCP setup guide: [https://hercules.app/docs/hercules-mcp](https://hercules.app/docs/hercules-mcp)
- Plans and pricing: [https://hercules.app/pricing](https://hercules.app/pricing)
- Security and privacy: [https://trust.hercules.app](https://trust.hercules.app)
- Support: [hello@hercules.app](mailto:hello@hercules.app)
