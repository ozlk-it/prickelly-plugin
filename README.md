# Prickelly for Cursor

Official [Prickelly](https://prickelly.app) plugin by **OZLK**. It connects the Cursor agent to Prickelly's hosted Model Context Protocol (MCP) server, so the agent can search store prices, read a dated price history, list real price drops, and manage price watches.

- Publisher: **OZLK**
- Support: [hello@prickelly.app](mailto:hello@prickelly.app)
- License: [MIT](./LICENSE)
- Privacy: [prickelly.app/privacy](https://prickelly.app/privacy) · Terms: [prickelly.app/terms](https://prickelly.app/terms) · MCP overview: [prickelly.app/mcp](https://prickelly.app/mcp)

Prickelly is free to use. Live market today: **Turkey** (Trendyol, Hepsiburada, Amazon.com.tr). Other markets are not live yet.

## What it contains

| Component | Path | Purpose |
| --- | --- | --- |
| Manifest | `.cursor-plugin/plugin.json` | Plugin name `prickelly`, metadata, logo |
| MCP server | `mcp.json` | Remote Streamable HTTP server at `https://api.prickelly.app/mcp` |
| Skill | `skills/prickelly/SKILL.md` | Tells the agent when and how to use the tools |
| Logo | `assets/logo.svg` (PNG sizes alongside) | Marketplace icon |

The plugin ships no local server, no scripts, no hooks, and no secrets. There are no `${VAR}` placeholders to configure.

## Tools

| Tool | What it does | Sign-in |
| --- | --- | --- |
| `search_products` | Search the catalogue; returns current price, marketplace, shop URL and a Prickelly history link | No |
| `get_price_history` | Price history for one product (Prickelly id, shop id, or product URL): recent points, min, max, current, and a short verdict | No |
| `get_deals` | Real price drops from the last 7 days, optionally filtered by marketplace | No |
| `add_watch` | Watch a product, with an optional target price. Sends a confirmation email; alerts start after the user confirms | Yes |
| `list_watches` | List the signed-in user's watches | Yes |
| `remove_watch` | Remove one watch by watch id or product URL/id | Yes |

Output language follows the `lang` parameter (`tr` or `en`) and defaults to Turkish.

## Authentication

Search, price history and deals need no account. The watch tools need a Prickelly account and use **OAuth 2.1** (authorization code + PKCE, dynamic client registration):

- Protected resource metadata: `https://api.prickelly.app/.well-known/oauth-protected-resource`
- Authorization server metadata: `https://api.prickelly.app/.well-known/oauth-authorization-server`
- Scope: `prickelly.watches`

Cursor shows the Prickelly sign-in the first time you authenticate the server. Do not paste API keys or tokens into `mcp.json`.

## Installation

### From the Cursor Marketplace

Once the listing is approved: open **Customize → Plugins** in Cursor (or [cursor.com/marketplace](https://cursor.com/marketplace)), search for **Prickelly**, and install it. Sign in to Prickelly when Cursor asks, if you want watches.

### Before the listing: add the MCP server directly

Add this to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "prickelly": {
      "url": "https://api.prickelly.app/mcp"
    }
  }
}
```

Then enable **prickelly** in Cursor's MCP settings. Leave headers empty; Cursor handles OAuth for the watch tools.

### As a local plugin

1. `git clone https://github.com/ozulkuomer/prickelly-plugin`
2. Install the cloned folder as a local plugin from **Customize → Plugins** in Cursor.

## Example prompts

- "Is ₺12,999 a good price for a Roborock S8 Pro on Trendyol?"
- "What has Prima Premium Care size 5 sold for on Hepsiburada over the last 30 days?"
- "Show me this week's real price drops."
- "Watch this product and email me if the price drops below ₺1,000."

## Reviewer notes

1. Install the plugin (or add the MCP server above).
2. Without an account, ask: "Search Prickelly for airfryer" and "Show me Prickelly deals." `search_products`, `get_price_history` and `get_deals` answer immediately.
3. To test watches, create a free account at [prickelly.app](https://prickelly.app), approve the OAuth prompt, then ask the agent to watch a product from the search results. A confirmation email is sent; the watch becomes active only after that link is tapped.

## Layout

```text
.
├── .cursor-plugin/plugin.json
├── mcp.json
├── skills/prickelly/SKILL.md
├── assets/logo.svg
├── assets/logo-256.png
├── assets/logo-512.png
├── assets/logo-1024.png
├── assets/og-image.png
├── LICENSE
└── README.md
```
