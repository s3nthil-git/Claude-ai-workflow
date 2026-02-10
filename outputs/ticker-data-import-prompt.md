# Baseline Workflow Prompt: Ticker Data Import

## Title and Purpose

| Field | Value |
|---|---|
| **Workflow Name** | Ticker Data Import |
| **Description** | Fetch stock information from Yahoo Finance and SEC EDGAR, then populate a Notion stocks database with summary data, key financial metrics, filing links, and historical prices |
| **Outcome** | A fully (or partially) populated Notion database row for a given ticker symbol |
| **When to Use** | Every time a new ticker symbol needs to be researched and added to the stocks database |

---

## Instructions

### Step 1: Receive and Validate Ticker (AI-Deterministic)

1. Accept the ticker symbol provided by the user.
2. Validate the ticker symbol format — it should be 1–5 uppercase letters (e.g., AAPL, MSFT, BRK.B). Accept common formats including dots for share classes.
3. Check the Notion stocks database for duplicates — if this ticker already exists, stop and inform the user.
4. If the ticker is invalid or a duplicate, report the issue and do not proceed.
5. If valid and new, proceed to Steps 2–5 using this ticker symbol.

### Step 2: Fetch Summary Data from Yahoo Finance (AI-Deterministic)

1. Query Yahoo Finance for the ticker's summary page data.
2. Extract the following fields:
   - **Current Price** (regular market price)
   - **Market Cap**
   - **P/E Ratio** (trailing twelve months)
   - **EPS** (trailing twelve months)
   - **Dividend Yield** (forward annual, if applicable — "N/A" if none)
   - **52-Week High**
   - **52-Week Low**
   - **Volume** (average daily volume)
   - **Beta**
3. If the ticker is not found on Yahoo Finance, flag this step as failed and record "Ticker not found on Yahoo Finance" as the error.
4. If individual fields are missing, record "N/A" for those fields and continue.
5. Structure the extracted data as a key-value set ready for Notion update.

### Step 3: Fetch Key Financial Metrics (AI-Semi-Autonomous)

1. Query Yahoo Finance for financial statements:
   - Income statement (most recent annual): extract **Revenue**, **Net Income**, **EPS**
   - Balance sheet (most recent annual): extract **Total Assets**, **Total Debt**
   - Cash flow statement (most recent annual): extract **Free Cash Flow**
2. Calculate derived metrics from the above:
   - **Debt-to-Equity Ratio** = Total Debt / (Total Assets − Total Debt)
   - **Operating Margin** = Operating Income / Revenue (extract Operating Income from income statement)
   - **ROE** = Net Income / (Total Assets − Total Liabilities)
3. Query SEC EDGAR for supplementary financial data:
   - Look up the company's CIK number using the ticker symbol (via SEC EDGAR company tickers JSON or search API).
   - Fetch the most recent annual filing (10-K) financial data if available.
4. **Reconciliation rules:**
   - If both Yahoo Finance and SEC EDGAR provide the same metric, prefer the SEC EDGAR value (authoritative source).
   - If only one source provides a metric, use that value.
   - If neither source provides a metric, record "N/A".
5. Fetch analyst recommendations from Yahoo Finance:
   - **Analyst Consensus** (Strong Buy / Buy / Hold / Sell / Strong Sell)
   - **Analyst Target Price** (mean target)
   - If not available, record "N/A".
6. If the company is newly listed, non-US, or otherwise has limited financial data, record what is available and note gaps.
7. Structure all metrics as a key-value set ready for Notion update.

### Step 4: Fetch Filing Links from SEC EDGAR (AI-Deterministic)

1. Look up the company's CIK number using the ticker symbol (reuse from Step 3 if already resolved).
2. Query SEC EDGAR company filings API for the most recent **10-K** filing:
   - Extract the direct URL to the filing document.
3. Query for the most recent **10-Q** filing:
   - Extract the direct URL to the filing document.
4. If the company is not found in EDGAR (non-US company, ETF, etc.), record both links as "N/A".
5. If only one filing type is found, record what is available and "N/A" for the other.
6. Structure the URLs ready for Notion update.

### Step 5: Fetch Historical Price Data from Yahoo Finance (AI-Deterministic)

1. Query Yahoo Finance for historical daily closing prices for the past 1 year (today minus 365 days to today).
2. From the historical data, calculate:
   - **1-Year Return** = (Current Price − Price 1 Year Ago) / Price 1 Year Ago × 100, expressed as a percentage
   - **Average Daily Volume** over the 1-year period
3. If the stock has been listed for less than 1 year, calculate based on available history and note the shortened period.
4. If Yahoo Finance rate-limits or blocks the request, flag this step as failed.
5. Structure the summary metrics ready for Notion update.

### Step 6: Update Notion Row (AI-Deterministic)

1. Map all collected data to the Notion database properties using the field-to-property mapping below:

   | Data Field | Notion Property |
   |---|---|
   | Current Price | Price |
   | Market Cap | Market Cap |
   | P/E Ratio | P/E Ratio |
   | EPS | EPS |
   | Dividend Yield | Dividend Yield |
   | 52-Week High | 52-Week High |
   | 52-Week Low | 52-Week Low |
   | Volume | Volume |
   | Beta | Beta |
   | Revenue | Revenue |
   | Net Income | Net Income |
   | Total Assets | Total Assets |
   | Total Debt | Total Debt |
   | Free Cash Flow | Free Cash Flow |
   | Debt-to-Equity | Debt-to-Equity |
   | Operating Margin | Operating Margin |
   | ROE | ROE |
   | Analyst Consensus | Analyst Consensus |
   | Analyst Target Price | Analyst Target Price |
   | 10-K Link | 10-K Link |
   | 10-Q Link | 10-Q Link |
   | 1Y Return | 1Y Return |
   | Avg Daily Volume | Avg Daily Volume |

2. Write all available data to the ticker's row in the Notion stocks database.
3. Determine completeness:
   - If **all steps succeeded** and all fields are populated: set **Data Status** to "Complete".
   - If **any step failed** or fields are "N/A": set **Data Status** to "Partial" and add a note in a **Notes** property listing which steps failed or which fields are missing, and why.
4. Set **Last Updated** to the current date and time.
5. Report the final status to the user: which fields were populated, which are missing, and any errors encountered.

---

## Input Requirements

When running this prompt, provide:

| Input | Format | Example |
|---|---|---|
| **Ticker Symbol** | 1–5 uppercase letters, optional dot for share class | `AAPL`, `MSFT`, `BRK.B` |

That's it — the ticker symbol is the only user input. Everything else is fetched automatically.

---

## Context Requirements

Attach or pre-load the following when running this prompt:

| # | Artifact | Purpose | Status |
|---|---|---|---|
| 1 | **Notion Database Schema** | Ensures field mapping is correct between collected data and Notion properties | Needs Creation |
| 2 | **Yahoo Finance Data Map** | Defines which Yahoo Finance endpoints and fields to query for each step | Needs Creation |
| 3 | **SEC EDGAR API Reference** | Documents EDGAR API endpoints, rate limits, and CIK lookup method | Exists (public docs) |
| 4 | **Key Financial Metrics List** | Agreed-upon list of metrics to capture, with definitions | Needs Creation |
| 5 | **Notion API Credentials** | API key/token and database ID for writing to Notion | Exists |
| 6 | **Ticker-to-CIK Mapping** | Method for converting ticker symbols to SEC CIK numbers | Exists (SEC lookup) |

---

## Output Format

The prompt produces:

1. **A populated Notion database row** containing:
   - Summary data (price, market cap, P/E, EPS, dividend yield, 52-week range, volume, beta)
   - Key financial metrics (revenue, net income, total assets, total debt, free cash flow, debt-to-equity, operating margin, ROE, analyst consensus and target)
   - Filing links (10-K and 10-Q URLs)
   - Historical price summary (1Y return, average daily volume)
   - Data Status ("Complete" or "Partial" with notes)
   - Last Updated timestamp

2. **A completion report** to the user summarizing:
   - Which fields were successfully populated
   - Which fields are missing and why
   - Any errors encountered during execution

---

## Where to Run

**Recommendation: Project workspace**

**Reasoning:**
- This workflow will run frequently — every time a new ticker is added
- It requires 3+ context files (Yahoo Finance Data Map, Notion Database Schema, SEC EDGAR API Reference, Key Financial Metrics List)
- The same reference materials are used every run
- Conversation memory across runs helps track which tickers have been processed and common issues

**Project setup:**
1. Create a project named "Ticker Data Import"
2. Pre-load these files in the project:
   - Notion Database Schema
   - Yahoo Finance Data Map
   - SEC EDGAR API Reference (or a condensed version with the relevant endpoints)
   - Key Financial Metrics List
3. Paste this entire prompt as the project's custom instructions
4. Each conversation in the project = one ticker import run. Start with: "Import ticker: AAPL"

**Note:** The prompt contains all workflow logic. The project provides pre-loaded context files and conversation memory — it does not contain workflow logic. The prompt IS the workflow.

---

## Recommended Implementation Order

### Tier 1: Quick Wins (Start Here)

These are deterministic steps with clear inputs and outputs. Implement first to get immediate value.

| Step | What to Build |
|---|---|
| **Step 2: Fetch Summary Data** | Write a prompt or script that takes a ticker symbol and returns structured summary data from Yahoo Finance. Test with 3–5 known tickers. |
| **Step 4: Fetch Filing Links** | Write a prompt or script that takes a ticker symbol, resolves the CIK, and returns 10-K and 10-Q URLs from SEC EDGAR. Test with known US-listed companies. |
| **Step 5: Fetch Historical Price Data** | Write a prompt or script that fetches 1-year price history and calculates 1Y return and average daily volume. Test with tickers of varying listing ages. |

**Why first:** These are independent, single-source data fetches with no reconciliation logic. Each can be tested in isolation.

### Tier 2: High-Value Semi-Autonomous (Build Next)

| Step | What to Build |
|---|---|
| **Step 3: Fetch Key Financial Metrics** | Build a Skill that queries both Yahoo Finance and SEC EDGAR, applies reconciliation rules (prefer EDGAR), and outputs a unified metrics set. Include handling for partial data and newly listed companies. Test with companies that have data in both sources, and with edge cases (ETFs, non-US companies). |

**Why second:** This step has the most complexity (dual sources, reconciliation, edge cases). Building it after the quick wins means you already have working Yahoo Finance and SEC EDGAR integrations to build on.

### Tier 3: Orchestration and Connectors (Build Last)

| Step | What to Build |
|---|---|
| **Step 1: Receive Trigger** | Set up MCP connector for Notion to detect new rows. This requires the Notion MCP server and a monitoring mechanism (polling or webhook). |
| **Step 6: Update Notion Row** | Set up MCP connector for Notion to write data back. Build the field mapping and Complete/Partial status logic. |
| **End-to-end orchestration** | Build an Agent that coordinates Steps 1–6: receives trigger, runs Steps 2–5 in parallel, aggregates results, runs Step 6. Handles partial failures gracefully. |

**Why last:** These steps require MCP infrastructure (Notion connector) and orchestration logic. Building them last means all the data-fetching logic is already tested, and you can focus on integration and error handling.

---

## Deliverable Inventory

Across the Deconstruct and Build steps, three files were produced:

| # | File | What It Contains |
|---|---|---|
| 1 | `outputs/ticker-data-import-definition.md` | **Workflow Definition** — 6 refined steps with sub-steps, decision points, data flows, failure modes, and context shopping list |
| 2 | `outputs/ticker-data-import-building-blocks.md` | **AI Building Block Map** — Autonomy classification, AI building blocks per step, dependencies, prerequisites, context inventory, tools and connectors |
| 3 | `outputs/ticker-data-import-prompt.md` | **Baseline Workflow Prompt** — Ready-to-use prompt with full instructions, input/output specs, context requirements, where to run, and implementation order |
