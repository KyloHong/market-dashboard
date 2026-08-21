# Market Dashboard

A personal market dashboard for tracking gold, S&P 500, NASDAQ 100, and custom watchlist of US stocks & ETFs. Built as a single-file HTML app with localStorage persistence.

## Features

### Market Dashboard
- Core market overview: COMEX Gold, Gold 9999 (SSE), S&P 500, NASDAQ 100
- Customizable watchlist with search & autocomplete (16 pre-loaded US stocks/ETFs)
- Market hours display (NYSE/NASDAQ & A-share) with real-time open/closed status
- Click any card or row to open a detail slide panel with daily range & 52-week range visualization

### Daily Picks
- Top 5 recommended stocks & Top 5 recommended ETFs
- Each pick includes: price, change%, PE, 52-week position, 5D/20D/YTD performance
- Investment rationale & risk warning per pick
- Portfolio allocation suggestions (Conservative / Balanced / Aggressive)

### Knowledge Base
- Custom note management with categories
- Inline detail view (no popup)
- Inline editor with Markdown support
- Full-text search & category filtering
- localStorage persistence
- Pre-loaded guides: gold investment logic, S&P 500 vs NASDAQ 100, technical indicators, entry timing strategies

## Tech Stack
- Pure HTML / CSS / JavaScript (no dependencies, no build step)
- Data source: Tencent Westock MCP connector
- Storage: browser localStorage

## Data Source
All market data is fetched via the **Tencent Westock MCP connector** (westock-mcp):
- `data_futures` — futures & indices (COMEX Gold, S&P 500, NASDAQ 100, Gold 9999)
- `data_quote` — US stocks & ETFs (AAPL, NVDA, SPY, QQQ, etc.)

## Automated Refresh
Two daily automations (6:00 AM & 6:15 AM GMT+8) fetch latest market data and update the dashboard.

## Usage
Open `market-dashboard.html` in any modern browser. No server required.
