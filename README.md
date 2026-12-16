# TradeChain MCP server

TradeChain is a UK platform where tradesperson reviews can only come from customers who paid for the job. This public [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server lets AI assistants search TradeChain tradespeople, search the wider TradeChain directory and check UK companies on the Companies House register.

All tools are read-only, and the server needs no sign-in or API key.

- **Endpoint:** `https://www.trade-chain.xyz/api/mcp/public`
- **Transport:** Streamable HTTP
- **Authentication:** none
- **MCP protocol version:** 2025-03-26
- **Server version:** 1.1.1
- **Website:** [trade-chain.xyz](https://www.trade-chain.xyz)

## Tools

| Tool | What it does | Parameters |
| --- | --- | --- |
| `search_registered_tradespeople` | Searches tradespeople with a registered TradeChain account. Returns business name, trade categories, service location, average review score, review count, completed jobs and a ranking score. No contact details are returned. | `category` (exact match, for example `Plumbing`), `location` (UK town or city, partial match), `minRating`, `minTransactionCount`, `sortBy` (`volume`, the default, or `trust_score`), `page` (zero-based), `pageSize` (default 12, max 50) |
| `search_directory_tradespeople` | Searches the TradeChain directory of UK tradespeople who have not registered an account. Returns the details shown on each public directory page, including contact details. Ratings come from other platforms, not TradeChain reviews. | `category` (slug such as `electrician` or label such as `Electricians`), `location`, `page`, `pageSize` |
| `lookup_company` | Checks a UK company on the Companies House register and returns any matching TradeChain businesses. Returns company number, name, status, type, incorporation date and registered office address. No officer or director details are returned. | `company` (name or Companies House number), `address` (for example a town or postcode). Provide at least one, 2 to 100 characters each. |
| `list_trade_categories` | Lists the valid category values: the fixed directory labels and the categories currently used by registered tradespeople. | None |

Notes:

- `search_registered_tradespeople` matches `category` exactly against the categories registered members use. If you are unsure of the spelling, call `list_trade_categories` first or search by `location` only.
- Registered search results cover TradeChain members only. An empty result means no member matched, not that no tradesperson exists. Use `search_directory_tradespeople` to look further.
- `lookup_company` queries the live Companies House register and is rate limited.

## Example prompts

- "Find registered tradespeople in Manchester on TradeChain."
- "Show me plumbers in Manchester on TradeChain."
- "What trade categories can I search for on TradeChain?"
- "Find electricians in London in the TradeChain directory."
- "Look up TradeChain on Companies House and tell me whether any matching companies are active."
- "Is this builder's company still active on Companies House?"

## Connect

Use this URL in every client:

```text
https://www.trade-chain.xyz/api/mcp/public
```

### Claude (claude.ai, Claude Desktop and mobile)

1. Open the connectors page in Claude's settings.
2. Click **+ Add**, then **Add custom connector**.
3. Enter the endpoint URL above and click **Continue**.
4. Under **Sign-in method**, choose **No sign-in**.
5. Add the connector, then enable it in a conversation.

Claude connects to remote servers from Anthropic's cloud, including in Claude Desktop, so the same custom connector works across Claude clients. On Team and Enterprise plans, an Owner adds the connector under **Organization settings > Connectors**. See [Claude's custom connector guide](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp).

### ChatGPT

Adding custom MCP servers depends on your ChatGPT plan and workspace settings.

1. Go to **ChatGPT Plugins**.
2. Select the plus button, then **Add custom MCP server**.
3. Enter a name and description.
4. Under **Connection**, enter the endpoint URL above.
5. Set authentication to none, review the notice and create the connection.

See [OpenAI's guide to connecting an MCP server](https://developers.openai.com/apps-sdk/deploy/connect-chatgpt).

### Cursor

Add this to `.cursor/mcp.json` in your project, or to `~/.cursor/mcp.json` for all projects:

```json
{
  "mcpServers": {
    "tradechain": {
      "url": "https://www.trade-chain.xyz/api/mcp/public"
    }
  }
}
```

### VS Code (GitHub Copilot)

Add this to `.vscode/mcp.json` in your workspace:

```json
{
  "servers": {
    "tradechain": {
      "type": "http",
      "url": "https://www.trade-chain.xyz/api/mcp/public"
    }
  }
}
```

VS Code's newer Copilot configuration uses a top-level `mcpServers` object instead, in the workspace-root `.mcp.json` or in `~/.copilot/mcp-config.json`:

```json
{
  "mcpServers": {
    "tradechain": {
      "type": "http",
      "url": "https://www.trade-chain.xyz/api/mcp/public"
    }
  }
}
```

### Windsurf / Devin Desktop

Add this to the MCP config file (`mcp_config.json`), which you can open from the MCP menu:

```json
{
  "mcpServers": {
    "tradechain": {
      "serverUrl": "https://www.trade-chain.xyz/api/mcp/public"
    }
  }
}
```

### Cline

Add this to Cline's MCP settings file. Set `"type": "streamableHttp"` explicitly, because Cline falls back to the legacy SSE transport when `type` is omitted. You can also use the **Remote Servers** tab in the Cline panel: enter the URL and choose **Streamable HTTP**.

```json
{
  "mcpServers": {
    "tradechain": {
      "type": "streamableHttp",
      "url": "https://www.trade-chain.xyz/api/mcp/public"
    }
  }
}
```

### Gemini CLI

Add this to `~/.gemini/settings.json` (or `.gemini/settings.json` in your project):

```json
{
  "mcpServers": {
    "tradechain": {
      "httpUrl": "https://www.trade-chain.xyz/api/mcp/public"
    }
  }
}
```

You can also install this repository as a Gemini CLI extension, which uses the [`gemini-extension.json`](gemini-extension.json) manifest in the root:

```bash
gemini extensions install https://github.com/lewisExternal/tradechain-mcp
```

### MCP Inspector

To test the server from the command line:

```bash
npx @modelcontextprotocol/inspector --cli https://www.trade-chain.xyz/api/mcp/public --transport http --method tools/list
```

Or open the Inspector's web interface with `npx @modelcontextprotocol/inspector`, choose **Streamable HTTP** and enter the endpoint URL.

## Privacy and data

- All four tools are read-only. The server cannot create, change or delete anything.
- The server needs no sign-in, so it does not receive your name, account details, prompts or conversation history. Like any web service, it receives the network address and technical details of each request.
- `search_registered_tradespeople` returns TradeChain member profiles: business name, trades, service area, review scores and completed jobs.
- `search_directory_tradespeople` returns listings for businesses that have not joined TradeChain. According to the [privacy policy](https://www.trade-chain.xyz/privacy-policy), these listings come from information that is already public: a third-party trade directory, the business's own website and the Companies House register. Their ratings come from other platforms, not TradeChain reviews. Listed businesses can ask for their details to be corrected or removed through the privacy policy.
- `lookup_company` passes your query to the Companies House register and returns the result.

For full details, read the [privacy policy](https://www.trade-chain.xyz/privacy-policy) and [terms of service](https://www.trade-chain.xyz/terms).

## Support

Support contact: [info@trade-chain.xyz](mailto:info@trade-chain.xyz)

## Licence

Released under the [MIT Licence](LICENSE).
