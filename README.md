# Prickelly for Cursor and Grok Bot

Official [Prickelly](https://prickelly.app) plugin. It connects an assistant to the existing Model Context Protocol server so it can search the catalogue, read a price history, list real deals, and manage watches.

Publisher: **OZLK**. Support: [hello@prickelly.app](mailto:hello@prickelly.app). License: [MIT](./LICENSE).

Privacy: [prickelly.app/privacy](https://prickelly.app/privacy). Terms: [prickelly.app/terms](https://prickelly.app/terms). MCP overview: [prickelly.app/mcp](https://prickelly.app/mcp).

## What it provides

The plugin points at `https://api.prickelly.app/mcp` (Streamable HTTP). It does not ship a local server or any secrets.

| Tool | What it does | Sign-in |
| --- | --- | --- |
| `search_products` | Search the catalogue | No |
| `get_price_history` | History and a short verdict for one product | No |
| `get_deals` | Real price drops from the last 7 days | No |
| `add_watch`, `list_watches`, `remove_watch` | The signed-in user's watches | OAuth 2.1 |

Prices are live for Turkey (Trendyol, Hepsiburada, Amazon TR). Output language follows the `lang` parameter and defaults to Turkish.

A skill, `skills/prickelly/SKILL.md`, tells the assistant when to use those tools.

## Install from the marketplace

When the listing is live, open **Connect Apps** in Cursor or Grok Bot, search for **Prickelly**, add it, and finish the Prickelly sign-in if you want watches.

## Use it before the listing

### Custom connector (Grok Bot and Cursor)

1. Open **Connect Apps** and choose **Add a custom connector**.
2. Type: Remote HTTPS.
3. Server URL: `https://api.prickelly.app/mcp`.
4. Leave headers and client secrets empty. The server supports OAuth 2.1 with dynamic client registration.
5. Add the plugin, then sign in when you need watches.

You can also ask the bot: "Add the MCP server at https://api.prickelly.app/mcp as a custom connector called Prickelly."

### Local plugin (Cursor)

1. Clone this repository.
2. In Cursor, install it as a local plugin from the repo root (Customize → plugins).
3. Sign in through the OAuth prompt when a watch tool needs your account.

Redirect URLs Cursor uses, if you ever register a static OAuth client (not required today):

- `https://www.cursor.com/agents/mcp/oauth/callback` (web and agents)
- `http://localhost:8787/callback` (desktop)

## Reviewer notes

- Searching, price history and deals work without an account.
- To test watches, create a free Prickelly account at [prickelly.app](https://prickelly.app) and approve the OAuth prompt.
- A new watch sends a confirmation email; alerts start only after the user taps that link.
- The publisher name must appear as **OZLK**, not a longer company name.

## Layout

```text
.
├── .cursor-plugin/plugin.json
├── mcp.json
├── skills/prickelly/SKILL.md
├── assets/logo.svg
├── assets/logo-512.png
├── LICENSE
└── README.md
```
