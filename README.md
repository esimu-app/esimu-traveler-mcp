<a href="https://esimu.app/?utm_source=github&utm_medium=repo&utm_campaign=esimu-traveler-mcp"><img src=".github/assets/esimu-logo.webp" alt="eSimu" width="48" height="48"></a>

# eSimu MCP server for travel eSIMs

Let ChatGPT, Claude, Cursor or any MCP client find a travel eSIM for your trip: compare plans for a country, plan data for a trip through several countries, quote a price in your currency, show a plan's networks and check whether your phone supports eSIM.

Hosted, free, nothing to install, and no account needed. The tools only read, and never buy, reserve or change anything.

|               |                                                                |
| ------------- | -------------------------------------------------------------- |
| Server URL    | `https://esimu.app/mcp`                                        |
| Transport     | Streamable HTTP (stateless, JSON-RPC over `POST`), MCP protocol 2025-11-25 |
| Auth          | None                                                           |
| Rate limit    | 60 requests a minute per IP address, then HTTP 429 with `Retry-After` |
| Tools         | 6, all read-only                                               |

## What your assistant can do

- Find prepaid data plans for any of 200+ countries and territories, filtered by data and trip length
- Plan a trip through up to 20 countries: one regional eSIM for the whole trip next to one eSIM per country, and which costs less
- Quote a plan in 23 currencies, with the bulk discount for 2 to 10 eSIMs
- Show a plan's operators, 4G/5G, hotspot, fair-use speed and activation window, and for regional plans the countries covered
- Check whether a phone or tablet supports eSIM
- Give you the link to buy the plan on esimu.app

Example: "I'm spending 5 days in France, 4 in Italy and 3 in Spain and need about 10 GB. What's the cheapest eSIM setup?"

## Connect

> [!TIP]
> Travel eSIMs made incredibly easy. Compare plans for [200+ destinations](https://esimu.app/?utm_source=github&utm_medium=repo&utm_campaign=esimu-traveler-mcp), plan data for multi-country trips and get a price in your own currency. No account needed to connect, and your eSIM arrives by email right after checkout, ready before you land.

**Claude (claude.ai or Claude Desktop):** Settings, Connectors, Add custom connector, then paste `https://esimu.app/mcp`. No sign-in needed. You can also add eSimu in one click from the [Claude directory](https://claude.ai/directory/esimu-travel-esim).

**ChatGPT:** add a custom connector (MCP) with the URL `https://esimu.app/mcp` and no authentication. Custom connectors may require developer mode, depending on your ChatGPT plan.

**Claude Code:**

```bash
claude mcp add --transport http esimu https://esimu.app/mcp
```

**Cursor**, in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "esimu": { "url": "https://esimu.app/mcp" }
  }
}
```

**VS Code**, in `.vscode/mcp.json`:

```json
{
  "servers": {
    "esimu": { "type": "http", "url": "https://esimu.app/mcp" }
  }
}
```

**Clients that only support stdio:**

```bash
npx -y mcp-remote https://esimu.app/mcp
```

## Tools

| Tool                         | What it does                                                                                      |
| ---------------------------- | ------------------------------------------------------------------------------------------------- |
| `search_esim_plans`          | Plans for a country, filtered by data (GB) and trip length (days), with the best fit and regional plans that also cover it |
| `plan_trip`                  | For a multi-country trip, the cheapest regional eSIMs covering every stop, compared with one eSIM per country |
| `get_quote`                  | Current price for one or more eSIMs, in USD or the traveler's currency, with the bulk discount    |
| `get_plan_details`           | Operators, network type, hotspot, fair-use speed, activation window and covered countries         |
| `check_device_compatibility` | Whether a phone or tablet model supports eSIM                                                     |
| `get_checkout_url`           | The link where the traveler buys the plan on esimu.app                                            |

Prices come from the live catalog. Promo codes and referral discounts are applied at checkout.

## About eSimu

eSimu sells prepaid, data-only travel eSIMs for 200+ destinations, plus regional and global plans. The eSIM is delivered by email right after payment, and any eSIM that has not been activated is refunded in full. Support is available 24/7 on WhatsApp.

Your phone must support eSIM and be unlocked. eSIMs are data only: no phone number, calls or SMS.

## Links

- Website: https://esimu.app
- MCP docs: https://esimu.app/mcp/docs
- For AI assistants: https://esimu.app/llms.txt
- Help and FAQ: https://esimu.app/help
- Refund policy: https://esimu.app/refund-policy

## License

The contents of this repository are MIT licensed. The eSimu service itself is proprietary.
