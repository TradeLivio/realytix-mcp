# Realytix MCP server

Amazon product research and launch planning from your AI assistant. Connect Claude, ChatGPT,
Cursor, Claude Code, Codex or any MCP client to Realytix and ask about products, keywords and
markets in plain language.

- **Server URL:** `https://mcp.realytix.io/mcp` (Streamable HTTP)
- **Sign-in:** OAuth 2.1. The client opens the Realytix sign-in, you click Allow. No API key to copy.
- **CLI:** `npx @realytix/cli` for Claude Code, Codex and scripts
- **Plan:** Pro+AI ($49.99 a month, or $449 a year). See [realytix.io/pricing](https://realytix.io/pricing)
- **Registry:** `io.realytix/mcp` on the [official MCP registry](https://registry.modelcontextprotocol.io)
- **Docs:** [realytix.io/mcp](https://realytix.io/mcp)

This repository holds the connection guide and the registry manifest (`server.json`). The server
itself is hosted by Realytix; there is nothing to install or run.

## What you can ask

- "What does this ASIN sell per month, and how has its price moved over the last year?"
- "Scan page 1 for *yoga mat* on amazon.com and tell me whether a newcomer can still get in."
- "Find related keywords for *garlic press* with their search volume, and save the best products to a list."
- "Track these 5 competitors in Pulse and tell me when their price or rank changes."
- "Run Market Intel on *travel yoga mat* and summarize the risks."

Sales figures in Realytix come from the purchase range Amazon displays on a listing ("X bought
in past month"), turned into a monthly revenue range from the price. Historical models and
keyword-volume estimates are separate metrics and are labelled as estimates.

## Connect

### Claude (claude.ai and desktop)

1. Settings → Connectors → Add custom connector
2. Paste `https://mcp.realytix.io/mcp` and click Connect
3. Sign in with Realytix and click Allow. The tools appear in your chats.

### ChatGPT

1. Settings → Connectors → Advanced → Developer mode
2. Click Create, name it Realytix, choose OAuth and paste `https://mcp.realytix.io/mcp`
3. In a chat, enable Realytix from the tools menu. The first call opens the Realytix sign-in; click Allow once.

### Cursor

Settings → Tools & MCP → New MCP server, or add this to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "realytix": { "url": "https://mcp.realytix.io/mcp" }
  }
}
```

Cursor shows a *Needs login* state next to realytix. Click it, sign in with Realytix, click Allow.

### Claude Code

```bash
claude mcp add --transport http realytix https://mcp.realytix.io/mcp
```

Then run `/mcp`, pick realytix and choose Authenticate.

### Codex

```bash
codex mcp add realytix --url https://mcp.realytix.io/mcp
codex mcp login realytix   # only if the browser sign-in did not finish
codex mcp list
```

### CLI

Node.js 22 or newer.

```bash
npm i -g @realytix/cli          # or run it once with: npx @realytix/cli
realytix login                  # opens the browser once
realytix get-product --asin B0ABCDEFGH --marketplace com --json
realytix tools                  # list every command
```

### Any other MCP client

Point it at `https://mcp.realytix.io/mcp`. The server publishes its OAuth metadata and registers
the client on the fly.

## Tools (34)

Tools that spend AI credit say so in their description. Live Amazon reads (page scans, Market
Intel) run through your own Realytix Chrome extension, version 7.2 or later, signed in with
Chrome open.

### Account

| Tool | What it does |
| --- | --- |
| `get_account` | Plan, AI allowance used this month (percentage and reset date), extra AI credit in dollars, keyword-research credits, and the marketplaces this account can read history for. |
| `get_workspace_overview` | Counts of lists, saved products, Pulse trackers and Launch projects, plus the most recently updated items of each kind with their ids. |

### Products

| Tool | What it does |
| --- | --- |
| `get_product` | Current facts for one Amazon product: title, brand, image, price, best-seller rank and category, rating, review count, units bought last month, listed-since date, variation count, referral and fulfilment fees, dimensions and weight, and an estimated monthly units and revenue figure with its confidence. |
| `get_product_history` | Price, best-seller rank, review count, rating, units-bought-last-month and Buy Box history for one product, with estimated monthly units and revenue derived from rank and price. |
| `compare_products` | Side-by-side facts for up to 10 products on one marketplace: price, rank, rating, reviews, units bought last month, listed-since date, months on market, estimated monthly revenue, and the 90-day price and review trend. |
| `get_listing_snapshots` | Dates at which a historical copy of this product page is available, grouped by year and month. |
| `get_listing_snapshot` | The product listing as it was on a given date: title, brand, bullet points, main and gallery image URLs, A+ content text and Q&A. |

### Keywords

| Tool | What it does |
| --- | --- |
| `get_keyword_volume` | Estimated Amazon search volume for up to 50 keywords on one marketplace, with the search-frequency rank, its week-over-week change, a trend label, and the products that receive most clicks and conversions for each keyword. |
| `get_product_keywords` | Search terms on which a product appears among the most clicked results, with each term's estimated Amazon search volume, rank, trend, and the product's click and conversion share. |
| `expand_keywords` | Related keyword ideas for a seed keyword with their search volume, up to the requested limit. |
| `get_keyword_trend` | Search-interest trend for a keyword in the marketplace's country over the chosen range: a monthly series plus direction, year-over-year change, seasonality label, peak months and a monthly profile. |

### Markets

| Tool | What it does |
| --- | --- |
| `scan_market` | Live read of page 1 of an Amazon search for a keyword, performed by the user's own Realytix Chrome extension (Chrome must be open with the extension signed in; otherwise the tool returns extension_offline with instructions). |
| `run_market_intel` | Full Market Intel analysis of a keyword, the same report the web app produces: a live page-1 scan through the user's Realytix extension (Chrome must be open with the extension signed in), then the Realytix AI read (market structure, value groups and price clusters, supply and demand, green and red flags, niche story, keyword-fit verdict). |
| `get_job` | Status, progress and result of a scan_market or run_market_intel job that was still running when it answered. |
| `list_market_reports` | The user's Market Intel reports, newest first: report id, keyword, marketplace, date, keyword-fit verdict and one-line summary. |
| `get_market_report` | One Market Intel report in full: market structure (maturity, newcomer proof, concentration), value groups and price clusters, supply and demand read, green and red flags, the niche story, keyword-fit verdict, chart insights, and the page-1 products the report was built on. |

### Lists and research checks

| Tool | What it does |
| --- | --- |
| `list_lists` | All product lists the user owns or has been invited to: id, name, type, keyword and marketplace for market lists, item count, stages, and the user's role (owner, editor, viewer). |
| `get_list` | Items of one list with their saved facts (title, brand, price, monthly revenue, reviews, rating), current stage, notes, custom fields, and the research dossier summary: status of each Realytix method check with its note (check_notes) and proof links (check_links), when the item entered its stage, and the rejection reason if any. |
| `create_list` | Create a product list. |
| `add_to_list` | Add up to 25 products to a list by ASIN. |
| `move_list_item` | Move a saved product to another stage of its list and record the move in its research dossier. |
| `update_list_item` | Set the notes and custom field values of a saved product. |
| `update_research_check` | Record the result of one Realytix method check in a product's research dossier: k1_keyword (keyword is specific), m1_sales_range (revenue in the right band), m2_maturity (market at least 18 months old), m3_newcomer_proof (a clean newcomer sells), w2_trend_check (demand steady all year), p1_price_war (no price war between similar offers). |
| `remove_from_list` | Remove up to 25 products from a list. |

### Pulse trackers

| Tool | What it does |
| --- | --- |
| `list_trackers` | The user's Pulse trackers (multi-product market watchlists): id, name, number of tracked products, marketplace, and when it was last updated. |
| `get_tracker` | Tracked products of one Pulse tracker with, for each, the current price, rank, reviews, rating and estimated monthly revenue, and the change over the chosen window. |
| `create_tracker` | Create a Pulse tracker and optionally add up to 20 products to it. |
| `track_products` | Add products to an existing Pulse tracker (20 products per tracker at most). |
| `untrack_products` | Remove products from a Pulse tracker. |

### Launch projects

| Tool | What it does |
| --- | --- |
| `list_launch_projects` | The user's Launch Workspace projects: id, name, current step, reference product, readiness score and when it was last updated. |
| `get_launch_project` | One Launch project with its readiness audit (score, blockers, next action, per-step checks) and the content of the requested step documents. |
| `update_launch_doc` | Merge fields into one step document of a Launch project (for example the chosen USP, a supplier quote, packaging notes or the listing draft). |
| `run_launch_tool` | Run one of the Launch Workspace AI tools on a project (readiness audit, brief, step critique, value matrix, spec sheet, quote comparison, sample verdict, packaging brief, media brief, listing, QC checklist, social plan) and store the result in the project. Spends AI credit. |

### Realytix AI

| Tool | What it does |
| --- | --- |
| `ask_realytix_ai` | Ask the Realytix AI mentor a product-research question. |

## Marketplaces

Realytix works on 23 Amazon marketplaces: US, UK, Germany, France, Japan, Canada, Italy, Spain,
India, Mexico, Brazil, Australia, Singapore, UAE, Saudi Arabia, Egypt, Türkiye, Netherlands,
Belgium, Sweden, Poland, Ireland and South Africa. Product history and some tools cover fewer
marketplaces; each tool says which.

## Disconnect

Remove the connector in your AI client, then revoke it in Realytix under Account → Connected
apps, or run `realytix logout`.

## Support

support@realytix.io · [realytix.io](https://realytix.io)
