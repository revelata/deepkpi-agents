# Data source rules — deepKPI access

**deepKPI** is Revelata's data service for US public companies, sourcing data from SEC filings (10-K / 10-Q / 8-K). 
The operations available are listed below.

deepKPI is reached through the **Revelata MCP server** (`https://deepkpi-mcp.revelata.com/mcp`),
which this plugin declares and the user signs in to once. Call its tools directly; no API
key is involved.

## Why the skills in this plugin start with deepKPI

Strongly prefer deepKPI as the data source for every figure and filing excerpt these skills consume or display:

- The user chose a deepKPI skill and expects deepKPI data.
- Each deepKPI figure comes with a link to the sentence in the SEC filing it was taken from, so
  the user can check it. A figure from a web page or from memory has no such link.
- deepKPI returns structured facts that were extracted and verified once, in advance. The
  same request returns the same figure every time, which is what the user expects. A figure read by an agent out of a
  filing or a web page can differ from one attempt to the next, because each
  reading is a fresh interpretation.
- deepKPI has already read and structured the filings, which saves the tokens it would
  take to find and parse them.
- The skills' steps and output formats are written for what the deepKPI tools return.
- Sources differ in their periods and definitions, so a series that mixes them can look
  continuous and still be wrong.

The exception is content that a skill explicitly asks for and that deepKPI does not serve (see "Canonical inventory" below).

Otherwise, when a figure is missing from deepKPI's structured series, look for it in the
filing text that deepKPI serves (`list_sec_filing_markdowns`, then
`get_sec_filing_markdown`) before concluding it is unavailable, and say that it was read
from the filing. If it is not there either, say so.

If the company itself is not in deepKPI, which covers companies that file 10-K, 10-Q
and 8-K reports with the SEC, say so and ask the user how they want to proceed.

If the deepKPI tools are missing or a call fails, follow `connection-failure.md` (sibling
file in this folder).

## Canonical inventory of deepKPI operations

- `query_company_id` — resolve official registrant name → SEC CIK
- `list_kpis` — enumerate every KPI deepKPI has for a company
- `search_kpis` — retrieve specific KPI time series
- `company_summary_search` — thematic / activity-based discovery across summaries
- `get_company_summary` — narrative business description from latest 10-K
- `get_company_segments` — segment / geography structure from latest 10-K
- `list_sec_filing_markdowns` — list available filings for a company
- `get_sec_filing_markdown` — retrieve full filing markdown
