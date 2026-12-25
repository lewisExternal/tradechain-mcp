# TradeChain MCP server

TradeChain is a UK platform where tradesperson reviews can only come from customers who paid for the job. This public [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server lets AI assistants search for UK tradespeople on TradeChain and check UK companies on the Companies House register.

It works as a tradesperson due diligence tool and directory: find tradespeople by trade and location, then check a business's proprietary trust score, reviews and Companies House status before you hire.

All tools are read-only, and the server needs no sign-in or API key.

- **Endpoint:** `https://www.trade-chain.xyz/api/mcp/public`
- **Transport:** Streamable HTTP
- **Authentication:** none
- **MCP protocol version:** 2025-11-25 (the server also accepts earlier versions, such as 2025-03-26)
- **Server version:** 1.2.1
- **Website:** [trade-chain.xyz](https://www.trade-chain.xyz)

## Tools

| Tool | What it does | Parameters |
| --- | --- | --- |
| `search_directory_tradespeople` | Searches TradeChain for UK tradespeople by trade category and location. TradeChain members come first, then the rest of the directory. Each result has a rating, review count, contact route (enquiry page, phone, business emails) and the details shown on its public TradeChain page. Listings carry a trust score, with reasons, from TradeChain's proprietary scoring mechanism, which draws on publicly available information, TradeChain reviews and TradeChain proprietary data. | `category` (required; slug such as `electrician` or label such as `Electricians`), `location` (required), `page` (optional, zero-based) |
| `lookup_company` | Checks a UK company on the Companies House register and returns any matching TradeChain businesses. Returns company number, name, status, type, incorporation date and registered office address. No officer or director details are returned. | `company` (name or Companies House number), `address` (for example a town or postcode). Provide at least one, 2 to 100 characters each. |
| `list_trade_categories` | Lists the valid category values: the fixed directory labels, and the categories currently used by TradeChain members. | None |

Notes:

- `search_directory_tradespeople` has a fixed page size of 12 results per source, so a page can hold up to 24 results. Use `page` to get more.
- `lookup_company` queries the live Companies House register and is rate limited (5 requests per minute across all callers).

### `lookup_company` response

```json
{
  "companies": [
    {
      "number": "07707211",
      "name": "LOGICAL HEATING & PLUMBING SOLUTIONS LTD",
      "status": "Active",
      "incorporated": "2011-07-15",
      "address": "4 Oak Grove Road, London, SE20 7RQ"
    }
  ],
  "total": 1,
  "tradechain_matches": [
    {
      "source": "directory",
      "id": "7d8817a7-d0c4-466a-b260-5a38c7f2a116",
      "name": "Logical Heating & Plumbing Solutions Ltd",
      "location": "London",
      "categories": ["Plumbers and Heating Engineers"],
      "profile_url": "https://www.trade-chain.xyz/directory/7d8817a7-d0c4-466a-b260-5a38c7f2a116"
    }
  ]
}
```

| Field | Type | Meaning |
| --- | --- | --- |
| `companies[].number` | string | Companies House company number |
| `companies[].name` | string | Registered company name |
| `companies[].status` | string, optional | Register status, for example `Active` or `Dissolved` |
| `companies[].type` | string, optional | Company type, for example `Ltd` |
| `companies[].incorporated` | string, optional | Date of incorporation (`YYYY-MM-DD`) |
| `companies[].address` | string, optional | Registered office address |
| `total` | integer | Total matches on the register. This can exceed the length of `companies`. |
| `note` | string, optional | Explains any limit that was applied |
| `tradechain_matches[].source` | `registered` or `directory` | Which TradeChain dataset matched |
| `tradechain_matches[].id` | string | TradeChain id |
| `tradechain_matches[].name` | string | Business name on TradeChain |
| `tradechain_matches[].location` | string, optional | Location on TradeChain |
| `tradechain_matches[].categories` | string[] | Trade categories |
| `tradechain_matches[].profile_url` | string | Public TradeChain page |

If a call fails, the result has `isError: true` and a text message instead of this structure. `tradechain_matches` is an empty array when no TradeChain business matches, or if the match lookup fails.

## Example prompts

- "What trade categories can I search for on TradeChain?"
- "Find electricians in London on TradeChain."
- "Look up Logical Heating & Plumbing Solutions Ltd on Companies House and tell me whether it is active."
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

You can also install the [`tradechain-mcp`](https://github.com/lewisExternal/tradechain-mcp) repository as a Gemini CLI extension, which uses the `gemini-extension.json` manifest in its root:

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

- All tools are read-only. The server cannot create, change or delete anything.
- The server needs no sign-in, so it does not receive your name, account details, prompts or conversation history. Like any web service, it receives the network address and technical details of each request.
- `search_directory_tradespeople` returns TradeChain members and listed businesses. Each listing carries a trust score from TradeChain's proprietary scoring mechanism, which draws on publicly available information, TradeChain reviews and TradeChain proprietary data.
- `lookup_company` passes your query to the Companies House register and returns the result.

### Business contact details: sources, legal basis and removal

Listings can include business contact details, such as a business phone number, business email addresses, a website and social media links, and the owner's name as published on the listing.

- **Where the data comes from:** information that is already public: an agentic search API from AWS (used to find listings), the business's own website and the Companies House register. We did not collect it from the listed person. Members add their own details when they register.
- **Legal basis:** legitimate interests under UK GDPR (Article 6(1)(f)): publishing it lets people find and compare local tradespeople, and lets businesses claim their listing and take verified reviews. A listed person can object at any time, and we will remove their details unless we have compelling grounds not to.
- **How to be removed or corrected:** email [info@trade-chain.xyz](mailto:info@trade-chain.xyz) with the business name and the link to the listing. Every directory page also has a "Remove or correct my details" link that fills in the email for you. We respond within one month.
- **Controller:** Sonia Systems Limited, trading as TradeChain (Companies House 11509744).

For full details, read the [privacy policy](https://www.trade-chain.xyz/privacy-policy) and [terms of service](https://www.trade-chain.xyz/terms).

## Support

Support contact: [info@trade-chain.xyz](mailto:info@trade-chain.xyz)

## Licence

Released under the MIT Licence.

[![mcptry](https://mcptry.com/badge/xyz.trade-chain/tradechain)](https://mcptry.com/servers/xyz.trade-chain/tradechain)