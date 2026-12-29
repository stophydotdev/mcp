# Stophy MCP

Give your agent the live web: search it, read any page, get data from sites like Amazon and Reddit, and use a real browser. One address, one API key.

## Connect

1. [Get an API key](https://stophy.dev/signup) and set it as `STOPHY_API_KEY`.
2. Add the server to your client. In Claude Code:

   ```bash
   claude mcp add --transport http stophy https://mcp.stophy.dev/mcp \
     --header "Authorization: Bearer $STOPHY_API_KEY"
   ```

The [setup page](https://docs.stophy.dev/install-mcp) has the steps for Codex, Cursor, OpenCode and other clients.

## Tools

| Tool | What it does |
| --- | --- |
| `search` | Searches the web, news or images, and finds [site tools](https://docs.stophy.dev/site-tools) |
| `scrape` | Reads one page, or runs a site tool |
| `map` | Lists a site's pages |
| `crawl` | Starts, checks or stops a crawl |
| `parse` | Reads a PDF, Word file or other document at a link |
| `browser_open`, `browser_act`, `browser_close` | Opens a real browser, takes steps in it and closes it |
| `monitor` | Creates, lists or deletes monitors, which tell you when a page or search changes |

You pay per call, at the [same prices as the API](https://docs.stophy.dev/pricing). Reading 1,000 pages costs $1.

## Links

[Docs](https://docs.stophy.dev) · [CLI and SDKs](https://github.com/stophydotdev/stophy) · [Website](https://stophy.dev)

MIT licensed.
