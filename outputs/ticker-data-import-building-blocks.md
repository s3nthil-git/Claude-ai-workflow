# AI Building Block Map: Ticker Data Import

## Scenario Summary

| Field | Value |
|---|---|
| **Workflow Name** | Ticker Data Import |
| **Description** | Fetch stock information from Yahoo Finance and SEC EDGAR, then populate a Notion stocks database with summary data, key financial metrics, filing links, and historical prices |
| **Outcome** | Notion database row populated with current stock data and filing links for a new ticker |
| **Trigger** | New ticker symbol added to Notion stocks database |
| **Type** | Automated |
| **Business Objective** | Eliminate manual data collection across multiple financial sources and centralize stock research data in Notion |
| **Current Owner** | Senthil (manual process) |

---

## Step-by-Step Decomposition

| # | Step | Action | Type | Decision Points | Failure Mode | Data In | Data Out | Context Needed | AI Building Block(s) |
|---|------|--------|------|----------------|--------------|---------|----------|----------------|---------------------|
| 1 | Receive Trigger | Detect when a new ticker symbol is added to the Notion stocks database; extract and validate the ticker symbol | AI-Deterministic | Is the ticker symbol valid? (If not, flag row with error status and stop) | Invalid ticker symbol; Notion API unavailable; duplicate ticker already exists | New Notion database row with ticker symbol | Validated ticker symbol passed to Steps 2–5 | Notion database ID, Notion API integration credentials | MCP (Notion), Agent |
| 2 | Fetch Summary Data | Pull summary stock data from Yahoo Finance — current price, market cap, P/E ratio, EPS, dividend yield, 52-week high/low, volume, beta | AI-Deterministic | None — straight data pull | Ticker not found on Yahoo Finance; data fields missing; rate limiting | Ticker symbol | Summary data set: current price, market cap, P/E ratio, EPS, dividend yield, 52-week high/low, volume, beta | Yahoo Finance Data Map | Agent, Context |
| 3 | Fetch Key Financial Metrics | Pull key financial metrics from Yahoo Finance and SEC EDGAR; reconcile/deduplicate data from both sources | AI-Semi-Autonomous | If data conflicts between sources, prefer SEC EDGAR (authoritative). If one source fails, proceed with the other. | Financials not available (newly listed/non-US company); SEC EDGAR rate limiting; partial data | Ticker symbol | Revenue, net income, EPS, total assets, total debt, free cash flow, debt-to-equity ratio, operating margin, ROE, analyst recommendations (consensus + target price) | SEC EDGAR API Reference, Key Financial Metrics List, Yahoo Finance Data Map | Agent, Context, Skill |
| 4 | Fetch Filing Links | Retrieve URLs for the most recent 10-K and 10-Q filings from SEC EDGAR | AI-Deterministic | None — if filings not found (non-US company, ETF), flag as N/A | Company not found in EDGAR; no recent filings; EDGAR API downtime | Ticker symbol | URL to most recent 10-K; URL to most recent 10-Q | SEC EDGAR API Reference, Ticker-to-CIK Mapping | Agent, Context |
| 5 | Fetch Historical Price Data | Pull 1-year historical price data from Yahoo Finance; calculate derived metrics (1Y return, average daily volume) | AI-Deterministic | None — formulaic calculation | Limited history for newly listed stocks; Yahoo Finance rate limiting | Ticker symbol, date range (today minus 1 year to today) | 1Y return percentage, average daily volume, price trend data | Yahoo Finance Data Map | Agent, Context |
| 6 | Update Notion Row | Write all collected data back to the ticker's row in the Notion stocks database; set status to Complete or Partial | AI-Deterministic | If any upstream step failed, write available data and set status to "Partial" with gap notes. If all succeeded, set status to "Complete". | Notion API error; schema mismatch; row deleted between trigger and update | All data from Steps 2–5; success/failure flags from each step | Fully or partially populated Notion database row | Notion Database Schema, Notion API Integration, Field-to-Property Mapping | MCP (Notion), Agent |

---

## Autonomy Spectrum Summary

| Category | Steps | Count |
|---|---|---|
| **Human** | — | 0 |
| **AI-Deterministic** | 1 (Receive Trigger), 2 (Fetch Summary Data), 4 (Fetch Filing Links), 5 (Fetch Historical Price Data), 6 (Update Notion Row) | 5 |
| **AI-Semi-Autonomous** | 3 (Fetch Key Financial Metrics) | 1 |
| **AI-Autonomous** | — | 0 |

- **5 of 6 steps are fully deterministic** — clear inputs, predictable outputs, rule-based logic
- **1 step is semi-autonomous** — Step 3 requires dual-source reconciliation with judgment on edge cases
- **No human-in-the-loop gates required** for routine execution; optional review gate on Step 3 recommended during initial rollout

---

## Step Sequence and Dependencies

### Execution Flow

```
Step 1: Receive Trigger
    |
    v
Steps 2, 3, 4, 5 (PARALLEL)
    |     |     |     |
    v     v     v     v
Step 6: Update Notion Row
```

### Sequential Steps
- Step 1 must complete before Steps 2–5 begin
- Steps 2–5 must complete (or fail) before Step 6 begins

### Parallel Steps
- Steps 2, 3, 4, and 5 are fully independent and can run in parallel
- All require only the ticker symbol from Step 1

### Critical Path
- Step 1 → Step 3 (longest due to dual-source querying) → Step 6

### Dependency Map

| Step | Depends On | Blocks |
|---|---|---|
| 1. Receive Trigger | — | 2, 3, 4, 5 |
| 2. Fetch Summary Data | 1 | 6 |
| 3. Fetch Key Financial Metrics | 1 | 6 |
| 4. Fetch Filing Links | 1 | 6 |
| 5. Fetch Historical Price Data | 1 | 6 |
| 6. Update Notion Row | 2, 3, 4, 5 | — |

---

## Prerequisites

### Accounts and Access
- **Notion workspace** with API integration enabled and write access to the stocks database
- **Yahoo Finance** data access (public API or scraping method)
- **SEC EDGAR** API access (public, no key required, but rate-limited to 10 requests/second with User-Agent header)

### Data Sources
- Yahoo Finance data map defining which fields to extract and from which endpoints
- SEC EDGAR API reference for company filings and financial data queries
- Ticker-to-CIK mapping method (SEC provides a public lookup)

### Infrastructure
- An orchestration layer capable of running Steps 2–5 in parallel and aggregating results for Step 6
- Error handling for partial failures (some steps succeed, others fail)

---

## Context Inventory

| Artifact | Type | Description | Used By Steps | Status | Format | Key Contents |
|----------|------|-------------|---------------|--------|--------|--------------|
| Notion Database Schema | Reference | Column/property definitions for the stocks database | 1, 6 | Needs Creation | Notion database config | Ticker (title), Price, Market Cap, P/E Ratio, EPS, Dividend Yield, 52-Week High/Low, Volume, Beta, Revenue, Net Income, Total Assets, Total Debt, Free Cash Flow, Debt-to-Equity, Operating Margin, ROE, Analyst Consensus, Analyst Target Price, 10-K Link, 10-Q Link, 1Y Return, Avg Daily Volume, Data Status, Last Updated |
| Yahoo Finance Data Map | Reference | Field-by-field mapping of what to extract from Yahoo Finance | 2, 3, 5 | Needs Creation | Markdown/table | Summary page fields, financial statement fields, historical price endpoint parameters |
| SEC EDGAR API Reference | Reference | How to query EDGAR for filings and financial data by ticker/CIK | 3, 4 | Exists (public docs) | API documentation | EDGAR full-text search API, company filings endpoint, CIK lookup, filing document URLs |
| Key Financial Metrics List | Reference | Agreed-upon list of financial metrics to capture | 3, 6 | Needs Creation | Markdown/table | Revenue, Net Income, EPS, Total Assets, Total Debt, Free Cash Flow, Debt-to-Equity, Operating Margin, ROE, Analyst Recommendations |
| Notion API Integration | Credentials | Connection credentials for Notion workspace | 1, 6 | Exists | API key/token | API key, database ID, integration permissions |
| Ticker-to-CIK Mapping | Reference | Method to convert ticker symbols to SEC CIK numbers | 3, 4 | Exists (SEC lookup) | JSON/API | SEC EDGAR company tickers JSON or search API |

---

## Tools and Connectors Required

| Tool/Connector | Type | Used By Steps | Purpose | Status |
|---|---|---|---|---|
| Notion MCP | MCP Server | 1, 6 | Read trigger events from Notion database; write populated data back to rows | Available (Notion MCP server) |
| Yahoo Finance API | External API | 2, 3, 5 | Fetch summary data, financial statements, historical prices | Needs integration (public API, may require yfinance library or direct HTTP) |
| SEC EDGAR API | External API | 3, 4 | Fetch financial filings, metrics, CIK lookups | Needs integration (public API, rate-limited, requires User-Agent header) |
| Orchestration Agent | Agent | All | Coordinate parallel execution of Steps 2–5, aggregate results, handle partial failures | Needs creation |
