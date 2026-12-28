# Uptacular Plugin for Cursor

Connect Cursor to [Uptacular](https://www.uptacular.cloud) to manage status pages, components, and monitors, see what is failing, and open, publish, update, and resolve incidents over MCP.

## What's included

- **MCP server (`mcp.json`)**: Connects over Streamable HTTP to `https://www.uptacular.cloud/v1/mcp` with OAuth 2.1 browser sign-in (PKCE + Dynamic Client Registration).
- **Agent skill (`skills/uptacular/SKILL.md`)**: Guides Cursor agents on session bootstrap (`uptacular_context`), page and monitor setup, incident drafts, and untrusted-content safety.

## Setup

1. Install the **Uptacular** plugin in Cursor from the [Cursor Marketplace](https://cursor.com/marketplace) (or from this [GitHub repository](https://github.com/stackhouse-cloud/cursor-plugins)).
2. When Cursor connects to the Uptacular MCP server, click **Connect** / **Needs authentication** to open Uptacular in your browser and approve access. Choose **Full access** or **Read-only** on the consent screen.
3. Ask Cursor to call `uptacular_context` or list your status pages to verify the connection.

> **Managing access:** Disconnect the app anytime on the Uptacular **API keys** page. Remove any duplicate manual `"uptacular"` entry from `~/.cursor/mcp.json` so the server is not loaded twice.

## Headless agents

An agent that can't open a browser uses an API key instead (`Authorization: Bearer upt_...`). See the Uptacular MCP docs for that path.

## Legal & support

- [Terms of Service](https://stackhouse.cloud/terms)
- [Privacy Policy](https://stackhouse.cloud/privacy)
- Support: [Contact StackHouse](https://stackhouse.cloud/contact) or email [privacy@captionworks.com](mailto:privacy@captionworks.com)

## License

[MIT](./LICENSE)
