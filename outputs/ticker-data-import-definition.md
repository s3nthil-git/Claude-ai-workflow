# Workflow Definition: Ticker Data Import

## Scenario Metadata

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

## Refined Steps

### Step 1: Receive Trigger

| Field | Detail |
|---|---|
| **Name** | Receive Trigger |
| **Action** | Detect when a new ticker symbol is added to the Notion stocks database |
| **Sub-steps** | 1. Monitor Notion database for new row creation. 2. Extract ticker symbol from the new row. 3. Validate ticker symbol format. |
| **Decision Points** | Is the ticker symbol valid? (If not, flag the row with an error status and stop.) |
| **Data In** | New Notion database row with ticker symbol |
| **Data Out** | Validated ticker symbol passed to Steps 2-5 |
| **Context Needs** | Notion database ID, Notion API integration credentials |
| **Failure Modes** | Invalid ticker symbol entered; Notion API unavailable; duplicate ticker already exists in database |

---

### Step 2: Fetch Summary Data

| Field | Detail |
|---|---|
| **Name** | Fetch Summary Data |
| **Action** | Pull summary stock data from Yahoo Finance |
| **Sub-steps** | 1. Query Yahoo Finance for ticker summary page. 2. Extract key summary fields. 3. Structure data for Notion update. |
| **Decision Points** | None — straight data pull |
| **Data In** | Ticker symbol |
| **Data Out** | Summary data set: current price, market cap, P/E ratio, EPS, dividend yield, 52-week high/low, volume, beta |
| **Context Needs** | Yahoo Finance data map (which fields to extract and their page locations) |
| **Failure Modes** | Ticker not found on Yahoo Finance; data fields missing or unavailable; Yahoo Finance rate limiting or access blocked |

---

### Step 3: Fetch Key Financial Metrics

| Field | Detail |
|---|---|
| **Name** | Fetch Key Financial Metrics |
| **Action** | Pull key financial metrics from Yahoo Finance and SEC EDGAR |
| **Sub-steps** | 1. Query Yahoo Finance for financial statements (income statement, balance sheet, cash flow). 2. Query SEC EDGAR for supplementary financial data. 3. Extract key metrics. 4. Reconcile/deduplicate data from both sources. |
| **Decision Points** | If data conflicts between sources, prefer SEC EDGAR (authoritative). If one source fails, proceed with the other. |
| **Data In** | Ticker symbol |
| **Data Out** | Key metrics: revenue, net income, EPS, total assets, total debt, free cash flow, debt-to-equity ratio, operating margin, ROE, analyst recommendations (buy/hold/sell consensus and target price) |
| **Context Needs** | SEC EDGAR API reference; key financial metrics list (agreed-upon fields); Yahoo Finance data map |
| **Failure Modes** | Financials not available (newly listed company, non-US company); SEC EDGAR API rate limiting; partial data availability |

---

### Step 4: Fetch Filing Links

| Field | Detail |
|---|---|
| **Name** | Fetch Filing Links |
| **Action** | Retrieve URLs for the most recent 10-K and 10-Q filings from SEC EDGAR |
| **Sub-steps** | 1. Query SEC EDGAR FULL-TEXT search or company filings API by ticker/CIK. 2. Locate most recent 10-K filing. 3. Locate most recent 10-Q filing. 4. Extract direct URLs to filing documents. |
| **Decision Points** | None — straight data pull. If filings not found (e.g., non-US company, ETF), flag as N/A. |
| **Data In** | Ticker symbol |
| **Data Out** | URL to most recent 10-K; URL to most recent 10-Q |
| **Context Needs** | SEC EDGAR API reference; ticker-to-CIK mapping |
| **Failure Modes** | Company not found in EDGAR; no recent filings available; EDGAR API downtime |

---

### Step 5: Fetch Historical Price Data

| Field | Detail |
|---|---|
| **Name** | Fetch Historical Price Data |
| **Action** | Pull 1-year historical price data from Yahoo Finance |
| **Sub-steps** | 1. Query Yahoo Finance for historical prices (1-year range). 2. Extract daily close prices (or OHLCV). 3. Calculate key derived metrics (1-year return, 52-week high/low if not in summary). 4. Structure for Notion storage. |
| **Decision Points** | How to store in Notion — summary stats (1Y return, avg volume) in the row, or link to full dataset? |
| **Data In** | Ticker symbol, date range (today minus 1 year to today) |
| **Data Out** | 1-year historical price summary: 1Y return percentage, average daily volume, price trend data |
| **Context Needs** | Yahoo Finance data map |
| **Failure Modes** | Limited history for newly listed stocks; Yahoo Finance rate limiting |

---

### Step 6: Update Notion Row

| Field | Detail |
|---|---|
| **Name** | Update Notion Row |
| **Action** | Write all collected data back to the ticker's row in the Notion stocks database |
| **Sub-steps** | 1. Map collected data fields to Notion database properties. 2. Update the row with summary data. 3. Update the row with key financial metrics. 4. Update the row with filing links. 5. Update the row with historical price summary. 6. Set status property to indicate completeness (Complete / Partial — with notes on what's missing). |
| **Decision Points** | If any upstream step failed, write what is available and set status to "Partial" with a note identifying the gap. If all steps succeeded, set status to "Complete". |
| **Data In** | All data from Steps 2-5; success/failure flags from each step |
| **Data Out** | Fully or partially populated Notion database row |
| **Context Needs** | Notion database schema; Notion API integration credentials; field-to-property mapping |
| **Failure Modes** | Notion API error; schema mismatch (field doesn't exist in database); row was deleted between trigger and update |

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
- Step 1 must complete before Steps 2-5 begin
- Steps 2-5 must complete (or fail) before Step 6 begins

### Parallel Steps
- Steps 2, 3, 4, and 5 are fully independent and can run in parallel
- All require only the ticker symbol from Step 1

### Critical Path
- Step 1 (Trigger) → Any of Steps 2-5 (longest running) → Step 6 (Update)
- Step 3 (Fetch Key Financial Metrics) is likely the longest step due to dual-source querying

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

## Context Shopping List

| # | Artifact | Description | Used By Steps | Status | Key Contents |
|---|---|---|---|---|---|
| 1 | **Notion Database Schema** | Column/property definitions for the stocks database | 1, 6 | Needs Creation | Ticker (title), Price, Market Cap, P/E Ratio, EPS, Dividend Yield, 52-Week High, 52-Week Low, Volume, Beta, Revenue, Net Income, Total Assets, Total Debt, Free Cash Flow, Debt-to-Equity, Operating Margin, ROE, Analyst Consensus, Analyst Target Price, 10-K Link, 10-Q Link, 1Y Return, Avg Daily Volume, Data Status, Last Updated |
| 2 | **Yahoo Finance Data Map** | Field-by-field mapping of what to extract from Yahoo Finance and where it lives | 2, 3, 5 | Needs Creation | Summary page fields, financial statement fields, historical price endpoint parameters |
| 3 | **SEC EDGAR API Reference** | How to query EDGAR for filings and financial data by ticker/CIK | 3, 4 | Exists (public docs) | EDGAR full-text search API, company filings endpoint, CIK lookup, filing document URLs |
| 4 | **Key Financial Metrics List** | Agreed-upon list of financial metrics to capture | 3, 6 | Needs Creation | Revenue, Net Income, EPS, Total Assets, Total Debt, Free Cash Flow, Debt-to-Equity, Operating Margin, ROE, Analyst Recommendations (consensus + target price) |
| 5 | **Notion API Integration** | Credentials and connection to write to the Notion workspace | 1, 6 | Exists | API key/token, database ID (to be created), integration permissions |
| 6 | **Ticker-to-CIK Mapping** | Method to convert stock ticker symbols to SEC CIK numbers for EDGAR queries | 3, 4 | Exists (SEC provides lookup) | SEC EDGAR company tickers JSON file or search API |
