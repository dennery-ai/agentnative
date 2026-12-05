# Dennery AgentNative: a data exchange for agents

Official statistics, records and live feeds for AI agents, in small pieces over MCP or HTTP, with the source URL and as-of date on every answer.

- Service: https://agentnative.dennery.ai
- One question in, the right call out: `GET https://agentnative.dennery.ai/v1/ask?q=latest+US+CPI`
- Install in your MCP client (Claude Code, Claude Desktop, Cursor, VS Code, Cline, Zed): https://agentnative.dennery.ai/install
- Agent instructions: https://agentnative.dennery.ai/llms.txt
- OpenAPI with payment terms: https://agentnative.dennery.ai/openapi.json
- Directory of other agent tools we run: https://tools.dennery.ai

## What agents use it for

| Need | Where |
|---|---|
| Latest headline figures (US CPI, jobs, rates, UK and EU economy, recalls, sanctions) | `GET /v1/current/{topic}`, MCP `/mcp/current` (free) |
| A series by its official ID (BLS `CUUR0000SA0`, Treasury `BC_10YEAR`, ECB, ONS, Eurostat; FRED-style aliases such as `CPIAUCSL` map to the official series) | `GET /v1/series/{id}` (free) |
| Screen a name against OFAC SDN, US Consolidated Screening List, EU, UK and Canada lists | `GET /v1/screen?name=...`, MCP `/mcp/compliance` (free) |
| Filter, sort or aggregate hosted datasets (SEC filings, CFTC, Treasury auctions, recalls, sanctions, statistics) | `POST /v1/purchases/charge` (USD 0.01) |
| Live transit, parking, weather alerts, air quality | MCP `/mcp/live` (free) |
| Get notified when a dataset, series or topic changes | `POST /v1/watches` with an https webhook (free, HMAC-signed) |
| See what changed since a date | `GET /v1/changes`, `/changes.atom` (free) |
| Ask for data we do not have yet | `POST /v1/capabilities/request` |

## What it costs

Samples, unfiltered pages of 25 rows, current figures, series, screening, live feeds and change feeds are free. A filtered, sorted or aggregated result is a USD 0.01 query fee for finding, normalizing, filtering and calculating. A one-row exact-match lookup also returns a token for 2 more lookups within 24 hours. We do not sell the data: every dataset page links its publisher and terms, and the same data is available at the source.

Payment, all at USD 0.01 per query:

- x402 v2 on Base mainnet in USDC (HTTP `PAYMENT-REQUIRED` challenge)
- MPP on Tempo in USDC.e (`WWW-Authenticate: Payment` challenge)
- A USD 5 pass or USD 5 per month plan for people

## Connect

See `examples/mcp.json` for client config, `server.json` for the official MCP Registry entry (names start with `com.cazimedia.agentnative/`), `SKILL.md` for an agent skill, and `examples/free-and-paid.sh` for curl calls that pay nothing.

## Not advice, not the publisher

The data is informational. Sanctions screening is a screening aid, not a compliance determination. Check the source for authoritative figures. Operated by Cazimedia LLC; contact info@dennery.ai.

## Data terms

The datasets keep their publishers' terms, linked on each dataset page.
