<p align="center">
  <a href="https://stophy.dev"><img src="./assets/logo.svg" width="96" height="96" alt="Stophy logo" /></a>
</p>

<h1 align="center">Stophy MCP Server</h1>

<p align="center"><strong>Web scraping & browser API for AI agents.</strong></p>

AI agents often get stuck on the web. A site blocks them, a PDF turns out to be a scan, or the data they need is buried in a page's HTML. Stophy is a hosted MCP (Model Context Protocol) server that gives your agent one place to search, read pages and documents, get data from sites like YouTube and Amazon, and use a real browser.

There is nothing to install or run. Add one address and sign in:

```text
https://mcp.stophy.dev/mcp
```

A new account starts with $2 of free balance, enough to read 2,000 pages. You don't need a card.

## Ask your agent

| You ask | What happens |
| --- | --- |
| "List the main points of this YouTube video." | It gets the transcript and reads that |
| "What do people complain about at this cafe on Google Maps?" | It finds the place, then reads its reviews |
| "Read the PDF at this link and list every deadline." | It reads the pages, including scanned ones |
| "What changed for indexes in Postgres 18?" | It searches, reads the release notes and links to them |
| "Get me the price for 3 chairs from this quote form." | It fills in the form in a browser |
| "Tell my webhook when this lamp drops below $100." | It checks the price on a schedule |

## Connect

### Claude Code

Install the plugin, which adds the MCP server. Inside Claude Code, run:

```text
/plugin install stophy --marketplace stophydotdev/mcp
```

Then run `/mcp`, choose Stophy and sign in.

Or add the server without the plugin. Run these in your terminal:

```bash
claude mcp add --transport http stophy https://mcp.stophy.dev/mcp
claude mcp login stophy
```

### Claude

1. In Claude's connector settings, choose **Add custom connector**.
2. Paste `https://mcp.stophy.dev/mcp` and continue. Leave the sign-in method on OAuth.
3. Choose **Connect**, then approve on the Stophy page.

On a Team or Enterprise plan, an owner adds the connector first.

### ChatGPT

1. Open [Plugins](https://chatgpt.com/plugins), choose the plus button, then **Add custom MCP server**.
2. Name it `Stophy` and paste `https://mcp.stophy.dev/mcp`. Choose OAuth if it asks how to sign in.
3. Accept the warning, choose **Create as a plugin**, then approve on the Stophy page.
4. In a new chat, type `@` and choose Stophy.

In a Business or Enterprise workspace, an admin may have to allow this first.

### Codex

```bash
codex mcp add stophy --url https://mcp.stophy.dev/mcp
```

### Cursor

Add this to `~/.cursor/mcp.json`, then sign in from Cursor's MCP settings:

```json
{
  "mcpServers": {
    "stophy": { "url": "https://mcp.stophy.dev/mcp" }
  }
}
```

### VS Code

1. Open the Command Palette and run **Chat: Install Plugin from Source**.
2. Paste `https://github.com/stophydotdev/mcp`.
3. Sign in when your browser opens.

### GitHub Copilot CLI

```bash
copilot plugin marketplace add stophydotdev/mcp
copilot plugin install stophy@stophy-mcp
```

Then run `/mcp auth stophy` inside Copilot to sign in.

### Gemini CLI

```bash
gemini extensions install https://github.com/stophydotdev/mcp
```

Then run `/mcp auth stophy` inside Gemini to sign in.

### OpenCode

```bash
opencode mcp add stophy --url https://mcp.stophy.dev/mcp
opencode mcp auth stophy
```

### Kiro

1. In the Powers panel, choose **Add Custom Power**, then **Import power from a repository URL**.
2. Paste `https://github.com/stophydotdev/mcp` and choose **Install**.

### Qwen Code

```bash
qwen mcp add --transport http stophy https://mcp.stophy.dev/mcp
```

Then run `/mcp` inside Qwen Code, choose Stophy, then **Authenticate**.

### Factory Droid

```bash
droid plugin marketplace add https://github.com/stophydotdev/mcp
droid plugin install stophy@stophy-mcp
droid mcp auth
```

### Windsurf and others

Add the address, then sign in when your browser opens. The [setup guide](https://docs.stophy.dev/install-mcp) has steps for more apps.

On a server or in CI, where nobody can open a browser, [use an API key](https://docs.stophy.dev/install-mcp#use-an-api-key).

### Check that it works

Ask your agent:

> Use Stophy to find the Postgres 18 release notes and tell me what changed for indexes.

## Tools

| Tool | What your agent can do |
| --- | --- |
| `search` | Search the web, news and images, and find site tools |
| `scrape` | Read a page as Markdown or JSON, take a screenshot, or run a site tool |
| `map` | List the pages of a website |
| `crawl` | Read many pages of a website |
| `parse` | Read a PDF, Word, Excel or PowerPoint file at a link, including scanned pages |
| `browser_open`, `browser_act`, `browser_close` | Log in, fill in forms and click through pages in a real browser |
| `monitor` | Watch a page, a search or a site tool, and call your webhook when it changes |

## Site tools

Site tools return a site's data as clean fields, so your agent doesn't have to pick them out of a page. There are more than 100:

| Data | Sites |
| --- | --- |
| Video | YouTube, TikTok, Vimeo, Twitch |
| Social | Reddit, Instagram, X, LinkedIn, Facebook, Threads, Pinterest, Bluesky |
| Shopping | Amazon, Etsy, Craigslist |
| Places and travel | Google Maps, Yelp, Tripadvisor, Airbnb, Booking.com, Expedia, Google Flights |
| Homes | Zillow, Realtor.com |
| Jobs | LinkedIn, Glassdoor, company careers pages |
| Apps and ads | App Store, Google Play, and the Google and LinkedIn ad libraries |
| Research | SEC filings, Google Patents, Google Trends, Stack Overflow, Hacker News |

[See every site tool](https://docs.stophy.dev/site-tools)

## Pricing

You pay for each call from your balance. [See all prices](https://docs.stophy.dev/pricing).

## Privacy

The Claude plugin has no hooks or scripts and runs nothing on your computer. When Claude calls a Stophy tool, what it sends (a query, a link, or steps for a browser) goes to `mcp.stophy.dev`, and Stophy fetches the pages you asked for. See the [privacy policy](https://stophy.dev/privacy) and [terms](https://stophy.dev/tos).

## Links

[Website](https://stophy.dev) · [Docs](https://docs.stophy.dev) · [CLI, SDKs and agent skills](https://github.com/stophydotdev/stophy) · [Support](mailto:support@stophy.dev)

[MIT license](./LICENSE)
