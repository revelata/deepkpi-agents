---
name: operating-model
description: >
  Builds a full operating model of a US public company in Excel (.xlsx) from
  Revelata deepKPI data: a single-sheet workbook with Revenue, Costs, Consolidated
  Financials, Depreciation Schedule and Net Working Capital sections, each filled
  by its own sub-skill. Takes a ticker or company name. Supports restaurant, retail
  and software companies only; any other industry stops with an unsupported-industry
  message and no workbook.
  Triggers:
  "build an operating model", "build a model for", "operating model for a ticker
  or company", "model out this company", "set up the model", "scaffold a model".
  For a one-off KPI pull, or filing text, use the kpi / filing skills directly instead.
  Load this skill even when the deepKPI tools are missing or need sign-in: it walks
  the user through signing in.
---

# operating-model

This skill is the **orchestrator** for building an operating model. Its own job
is narrow: **resolve the company**, **have its industry classified once** (and
stop if it is not one the skill models), **fix the model timeline**, and
**discover the company's full KPI inventory once** so it can be shared. It does
**not** populate any section itself — each of the sheet's five sections (REVENUE,
COSTS, CONSOLIDATED FINANCIALS, DEPRECIATION SCHEDULE, NET WORKING CAPITAL) is built
by a dedicated sub-skill that this skill invokes in turn, drawing on the shared KPI
inventory.

The workbook is rendered and audited by **`render_model`**, a tool of the connected
deepKPI server (**Build mechanics**; `render-tool.md`). In this skill "the server" and
"the renderer" mean that tool, and "the document" is the JSON it renders.

**Every figure that lands in the workbook comes from a deepKPI call, or is derived
from figures that do, and can be traced to its deepKPI source** (the sub-skills
enforce this), for the reasons in `../_common/data-source-rules.md`. A figure that
cannot be traced that way does not go into the workbook.

## GOLDEN RULES (non-negotiable — read before every build)

These rules override convenience, speed, and your own judgment. Violating any of
them is a failed build, even if the output looks correct.

1. **Follow the workflow exactly, in order. Never look ahead.** Execute this
   skill's steps (and each sub-skill's steps) strictly in sequence. Do **not**
   open, read, or reason about a downstream sub-skill before the workflow has
   actually routed you there. You may only read a sub-skill's file at the moment
   the workflow hands control to it. Peeking ahead to "see what's coming" or to
   pre-plan biases your decisions and is prohibited.

2. **Never skip `list_kpis`, and always wait for it to fully resolve.** The full
   KPI inventory discovery (Step 3) is mandatory and must complete before **any**
   routing or sub-skill work begins. It may be large and slow — that is expected.
   Wait for it. If the result is too large to read inline, page through it / parse
   it from the saved file, but **do not** substitute a handful of `search_kpis`
   guesses for the full inventory. Every routing decision depends on the complete
   inventory being in hand, and the sub-skills rely on it to know exactly what to
   call.

3. **Route only on the available KPIs — never on your own knowledge.** Routing
   decisions (e.g. which revenue sub-build to use) must be made **solely** from
   what the KPI inventory contains, exactly as each router's criteria specify. Do
   **not** factor in anything else — not the company's real-world characteristics,
   and not which sub-skill is more complete. Facts about the **nature of the
   business** are not the routers' to decide: the company's **industry** and, for
   software, its **revenue model** (platform / subscription / advertising / mixed)
   are determined exactly once, by the `industry-classification` sub-skill in
   Step 1.2, from the 10-K business description, and handed to the routers as
   inputs. A router may use those determinations and the inventory, and nothing
   else. A company outside the three supported industries (restaurant, retail,
   software) stops at Step 1.2. Nothing is ever routed to a placeholder.

4. **Do not go off on tangents. Build only what the active skill specifies —
   nothing more.** If a sub-skill says it is authored section by section and that
   only the sections present are implemented, build **exactly** those sections and
   **stop**. Do **not** invent, add, "improve," or extrapolate extra sections,
   line items, or analysis beyond what the current skill explicitly defines, even
   if you think it would be helpful. When a skill is incomplete, stop and say so —
   do not fill the gap with your own construction.

If a rule here conflicts with something you want to do, the rule wins. When in
doubt, stop and ask the user rather than improvising.

## Model timeline — historical and projection years

This section is the **single source of truth** for the model's fiscal-year
columns. **Every sub-skill inherits this timeline; none defines its own.**

Let **`N`** = the **last historical fiscal year** — the most recent fiscal year
for which deepKPI has complete reported actuals.

- **Historical years (actuals).** The **four most recent fiscal years** with
  deepKPI actuals: **`N−3`, `N−2`, `N−1`, `N`**. This is the established window the
  revenue build lays down and every downstream section mirrors; older years are
  dropped.
- **Projection years (forecast).** The **five fiscal years immediately after the
  last historical year**: **`N+1`, `N+2`, `N+3`, `N+4`, `N+5`**. The projection
  window is therefore **always five years long**, beginning the year after the last
  historical year.
  - *Example:* if the last historical year is **FY2025**, the projection years are
    **FY2026, FY2027, FY2028, FY2029, FY2030**.
- **Full model horizon** = the four historical years followed by the five
  projection years, oldest → newest, left → right: **`N−3 … N`** (historical) then
  **`N+1 … N+5`** (projection) — **nine fiscal-year columns** in total.

Notes on this definition:

- **"Fiscal year" means the company's fiscal year-end**, not the calendar year —
  many issuers are non-December. `N` is the latest fiscal year fully reported in
  deepKPI.
- The historical/projection boundary is also where cell behavior changes:
  historical columns carry reported deepKPI inputs and live historical formulas;
  projection columns carry the forward drivers/assumptions.
- **Scope of this section:** it fixes *which* fiscal years are historical and
  which are projection, and nothing else. How each section lays its projection
  columns — its drivers, their seeds and the formulas that invert them — is
  defined in that section's own file (every build carries a Projections section);
  build the projection columns exactly as the active sub-skill instructs, never
  from this definition alone.

## Units, scale, and number format

`../_common/revelata-excel-units-and-scale.md` is the **single source of truth** for how
every number in this model is stored, scaled, and labeled. **Read it before
writing any cell, and follow it in every section.** Like the **Model timeline**
above, it is a sheet-wide contract that the sub-skills inherit.

A sub-skill may override a **display scale** or a **tag** for a named row or family
where its own file says so explicitly; nothing may override base-unit storage or
reintroduce a scale constant. Money **precision** is not a stage's choice either: the
server derives one format per money family from the stored historical inputs (one
decimal when the issuer reports below the display unit, whole units otherwise, the
contract's Rule 3) and the audit verifies it. The contract's **Rule 6** defines the audit that
every render runs and **Step 5** acts on before delivery.

## Contract rows — the labels sections may reference across section boundaries

The CONSOLIDATED FINANCIALS and DEPRECIATION SCHEDULE builders are identical for every
industry and carry no industry knowledge; they reach into the REVENUE and COSTS sections
**only through the rows below, by these exact labels**. The NET WORKING CAPITAL
builder's mechanics are industry-free too, and its industry knowledge is confined to
one **driver map** per industry (`net-working-capital/<industry>/`) that names which
upstream rows its drivers divide by — the contract rows below plus, under the
issuer's own captions, the cost-of-sales and labor lines the map describes. Every revenue
and cost build must lay the rows that apply to it under these labels, whatever the
issuer's own caption is (the issuer's wording goes in the Col C comment). A downstream
builder never resolves a label by industry, by example, or by fallback between two
spellings. Each contract row also has a **fixed key**, the `{key}` a formula writes to
reference it (Build mechanics), so a cross-section reference is exact whatever anyone's
spelling of the label; and an **existence condition**, evaluable from the shared
inventory or a hand-back report, which is how a downstream stage tells a row that is
missing from one that never exists for this company (Step 4.2).

| Contract row | Key | Laid by | Exists when | Meaning | Status |
|---|---|---|---|---|---|
| `Total Revenue` | `rev_total` | every revenue build (the grand-total row of its consolidated revenue table) | always | reported total revenue in history; the assembled total in projection | in force 2026-10-12 |
| `Revenue from <Stream>` | `rev_<stream>` (slug of the issuer's caption), one per stream | the software revenue builds and the retail units and square-footage builds, one row per named revenue stream each lays; a build whose single metric covers all revenue lays none — its one row is `Total Revenue` (the ARPU build's covers-all case) — (the stream's own block value row and the row that restates it in the consolidated revenue table carry this same label; `<Stream>` is the issuer's caption with the issuer's own revenue noun removed and every other word kept, including a qualifier such as ", net": `Subscription` → `Revenue from Subscription`; `Credit card revenues, net` → `Revenue from Credit Card, net`; `Macy's Media Network revenue, net` → `Revenue from Macy's Media Network, net`; `Net revenue from licensing` → `Revenue from Licensing, net`. The noun removed is one of revenue, revenues, sales, net sales; nothing else is shortened, reordered or renamed, and the issuer's full caption goes in the Col C comment. A caption that is only a revenue noun (`Revenues`, `Net sales`) is a total, never a stream; the residual plug is always `Other Revenue` and never carries a stream name) | for each named stream the revenue build lays; never for the residual, which is `Other Revenue` (`rev_other`) | that stream's revenue — the denominator a cost-of-revenue line divides by; the software cost build matches a cost line to its stream by this label and falls back to `Total Revenue` when no row matches | in force 2026-10-12 |
| `Net Sales` | `net_sales` | every retail revenue build, only when the issuer's income statement shows a merchandise net sales line **and** at least one separate revenue line (membership fees, other revenue); omitted for a single-revenue-line issuer | the shared inventory's `Consolidated Income Statement` shows a merchandise net sales line **and** at least one separate revenue line | the reported merchandise net sales line — the base the retail cost build strikes cost of sales against; it falls back to `Total Revenue` when the row is absent (a row-presence test). Retail-internal, like `Revenue from <Stream>` for software | in force 2026-10-13 |
| `Total Costs and Expenses` | `tce` | every cost build | always | the all-in total of every additive cost line between revenue and `Operating Income (modeled)`, including cost of sales / cost of revenue; `Operating Income (modeled) = Total Revenue − Total Costs and Expenses` | in force 2026-10-12 |
| `Total Costs and Expenses — <Segment>` | `tce_<segment>` | cost builds on a segment path (C1 / C2) | the cost build ran a segment path (its hand-back report says which) | that segment's all-in subtotal; forward, the segment subtotals and the consolidated total tie by the spine rule in `costs/segmentSpine.md` | in force 2026-10-12 |
| `Operating Income (modeled)` / `Operating Income (reported)` | `oi_modeled` / `oi_reported` | every cost build | always / when the inventory lists a reported operating-income line | modeled operating income and the reported cross-check | in force 2026-10-12 |
| `Depreciation & Amortization` | `dna` | the depreciation schedule (its `Depreciation` build) | always | the model's single D&A source: cash-flow D&A in history, `prior-year Net PP&E ÷ Implied Useful Life` forward. CONSOLIDATED FINANCIALS' `Total Depreciation & Amortization` references it in every column; a cost build's total-D&A line references it in the projection columns. A cost build that carries no D&A line (D&A embedded in its cost lines) references nothing — the consolidated section still has its source | in force 2026-10-12 |
| `Company-Operated EOP Balance` | `coeop_total` (consolidated); `coeop_<brand>` per brand / banner block | every location build (its consolidated Total block) | a location build ran (the revenue hand-back report says so) | the consolidated company-operated unit count — the per-location denominator for the cost builds' per-location rows and NWC's lease driver; a downstream builder keys its fallback on the row's absence, never on the industry | in force 2026-10-12 |
The cost-of-sales line is **not** a contract row: its only downstream reader, the NET
WORKING CAPITAL build, resolves it through its industry driver map, under the issuer's
own caption.

**The segment map.** A segment's revenue is not a contract row either, because a revenue
build may lay it as one row or as several (a brand's row; an advertising stream plus that
segment's other-revenue stream). The revenue stage's hand-back report therefore carries a
**segment map**: for each issuer segment the build laid revenue rows for, the segment's
name as the inventory's segment series spell it and the keys of those rows; an empty map
when the build laid no segment, brand or banner rows. The orchestrator passes it with
the revenue hand-back to the costs router and to the consolidated section (Step 4). A
cost build on a segment path takes each segment's revenue from the map and from nothing
else; the consolidated section lays its segment revenue lines from the same map. No
downstream stage resolves a segment by comparing labels.

### Lays when — the row-condition vocabulary

Every stage file specifies its rows in tables that carry a **`Lays when`** column. That
column says under what condition the row must be on the sheet, and the render tool's
audit reads it on every render, against the Lays-when tables of the installed plugin
version, to check that every specified row was laid. The values below are the only
ones the column may hold; they are defined here once, and the server rejects any other
value.

| Value | Meaning |
|---|---|
| *(blank)* | the row is always laid, and its historical cells are never all dashes. This is the default; `ALWAYS_COMPLETE` is its explicit spelling. |
| `ALWAYS_COMPLETE` | as blank, written out |
| `ALWAYS_DASHES_OK` | the row is always laid; its historical cells may all be dashes where the issuer reported nothing (an intermittent impairment line, a stream disclosed in one year) |
| `DATA_DEPENDENT` | the row is laid only when the issuer reports the line, which the sheet cannot prove either way; the audit does not check it. Prefer `ALWAYS_DASHES_OK` wherever the text can lay the row empty instead — except for a reported anchor (`<row> (reported)`) and its `Memo: … − reported` check: when the issuer does not report the figure, both are omitted, never laid as dashes, because a check row with nothing to check reads as a failed check; completeness is still tested by the required `Operating Income (reported)` foot |
| a flag expression | the row is laid, complete, exactly when the expression is true; `NOT` and `AND` over the flags below, e.g. `NOT HAS_DNA_EMBEDDED`, `HAS_LOCATION_BLOCK AND HAS_SEGMENT_ROWS` |

Each flag is the presence of one fixed-label row on the finished sheet, so the server
derives the flags from the document and never from a hand-back:

| Flag | True when the sheet has |
|---|---|
| `HAS_GROSS_PROFIT_ROW` | a `Gross profit` row in COSTS (the issuer presents a gross-profit subtotal) |
| `HAS_DNA_EMBEDDED` | a `Memo: depreciation and amortization (embedded in the lines above)` row in COSTS — the retail cost build's memo row for an issuer whose D&A sits inside cost of sales and SG&A with no face line; the software build records the same fact in Notes and lays no row, so the flag is false on a software sheet and no software row keys on it |
| `HAS_SEGMENT_ROWS` | any `Total Costs and Expenses — <Segment>` row in COSTS (a segment cost path ran) |
| `HAS_LOCATION_BLOCK` | a `Company-Operated EOP Balance` row in REVENUE (a location build ran) |
| `HAS_NET_SALES_ROW` | a `Net Sales` row in REVENUE (the issuer reports merchandise net sales separately) |

A row whose label is a template (`Revenue from <Stream>`, `<Banner> — Costs`) is not
checked by label; the memo rows that foot those families to reported totals are what
guard them, and the audit checks every memo's content.

**How the audit reads a stage file's tables.** A stage file's row tables are written to
these conventions, which are what the row-presence check parses:

- A table is read when its header row holds a `Lays when` column and the line beneath
  the header is the `|---` rule. The header cell reads exactly `Lays when`, with no
  emphasis and no backticks. A table without that column is not read.
- A table whose nearest heading above it, at any level, contains "worked example" or
  "worked illustration" is not read.
- A row's labels are the backticked spans of its **first cell**; `A / B` inside one
  span means either label. The row is found when any one of its labels is a row of the
  stage's own section.
- A row with a label containing `<` or `…` is a template row and is not checked, and
  neither is a row whose first cell holds no backticked span.
- A row whose cells describe it as label-only, a label row, a sub-header, a block
  header, a group header or `(header)` is exempt from the all-dashes test: a header
  has no period cells to fill.
- A memo's label matches with or without its `(must …)` suffix, so a table may name
  the memo without it.

## Build mechanics — compose the sections, then render the workbook

The workbook is never edited in place. Every section is composed as rows and notes,
in one **stage output** per stage, and the whole workbook is rendered from those stage
outputs on every render, in the sheet order of Step 2, by **`render_model`**, a tool of
the connected deepKPI server. `render-tool.md` defines the tool: its terms, the build
directory, the document it renders, the call and its response. **Read `render-tool.md`
in full at Step 2, before writing `model.json`.** Where this skill, a stage file or a
`../_common/` contract says "the renderer" or "the server", it means that tool. These
rules follow:

- **One stage output per stage, holding rows.** A stage composes its rows and its
  Notes lines and writes them to its stage output in the build directory, nothing
  else. It never opens a workbook, never writes a cell into one, never computes a
  sheet address. The document `render_model` renders is `model.json` plus the stage
  outputs, in build order.
- **Formulas reference rows by key, never by address.** A formula writes `{key}`
  where it needs another row's row number (`=F{rev_total}-F{cost_total}`), and the
  server resolves every key at render time. A section may therefore reference a row
  that another section lays down, whichever is written first and wherever it sits on
  the sheet; no row number is carried from one stage to the next. Where a stage file's
  inputs or hand-back report speak of a row's address, the row's key is meant. A formula
  that repeats across columns is stated once per column range (the row's `fill`), and
  a driver seed once per row (the row's `projrule`).
- **Build order and sheet order are independent.** Step 4 builds the sections in
  dependency order (revenue → depreciation schedule → costs → consolidated financials
  → net working capital); the server always places them in the Step 2 sheet
  order. Nothing about the sheet layout changes when the build order changes.
- **Rendering is whole-workbook, from scratch.** The server assigns row numbers,
  resolves keys, applies the styling and the number formats, sets every row's indent
  from its kind (the styling rules' indent hierarchy: a stage indents only its
  headers), writes the Notes block, and computes every formula.
  Rendering again after any change re-resolves every reference: there is no
  insertion into a saved workbook and no address that can go stale. A key that no
  stage output lays down is the error `UNRESOLVED_KEY`, naming the key and the
  referencing row, not a `#REF!` discovered later.
- **A stage owns its rows; the renderer is never the fix.** Every row has one owner,
  the section or sub-build whose file defines it, and no stage adds, removes or edits a
  row in another stage's output. A stage that needs a row it does not lay references it
  by key and, if the row is missing, reports it (Step 4.2) rather than laying it. What
  gets edited in a correction is always the owner's **stage output**, the file the
  agent wrote for that stage; the rendering and the audit are the server's and are
  never what a correction changes. Build-process history — findings, re-runs, their
  outcomes — goes to `BUILD_LOG.md` in the build directory, never into the workbook's Notes block, which
  carries only modeling facts. A **modeling fact** is what a reader needs to interpret
  a number on the sheet: what a line contains, why a plug or a ratio has the size it
  has, which convention or basis was applied. **Build history** is what was tried,
  changed or re-run. The explanation of a plug is a fact and stays on the sheet; the
  story of how the builder found it is history and goes to the log.
- **Three places for what a build records, and the test for each.** Everything a
  stage would write down goes to exactly one of these:
  - **Notes block** — a modeling fact an analyst needs to read the model: what a line
    contains, which basis or convention a ratio uses, a judgment the build made where
    the filing allowed more than one reading, a default the analyst may want to
    override. One line per fact, written as `<Section>: <fact>` in the analyst's
    words, for a reader who has not read this skill: no section numbers, no route,
    tier, path, mode, case or layout names, no driver colors, no words such as
    contract row, spine, hand-back or stage.
  - **`BUILD_LOG.md`** — build history: which route, tier, path or mode ran and why,
    which series was chosen over a sibling, which checks were run and what they
    returned, every re-run and its outcome, every data trap met.
  - **Cell comment** — provenance and basis for one row, on its Col C label cell: the
    series or filing a value came from, the denominator a ratio divides by, which rung
    set a seed. An input cell itself carries no comment — its hyperlink and Col A series
    name are the provenance — unless the value is an override or on a basis the link
    does not show. A comment states its row's provenance and basis in full. No comment,
    on a label or on a cell, is shortened or left out to make the document smaller to send.
  A stage file that says "record" or "note" something names the place; where it
  does not, apply the test above.

- **A rate names its base, and a count identity holds only counts.** A rate
  driver's Col D tag names the row its formula multiplies or divides by, and that
  row is on the sheet; a formula never applies a rate to a different row than its
  tag names. A row inside an identity of counts (a unit roll, a store roll) is a
  count, so a percentage never enters a sum of counts. A quantity the issuer states
  as a share of a base is converted on the sheet from a visible share input against
  the row that carries that base, never typed into a formula as a constant; where
  the issuer's base is not one row, the share applies pro rata to each row that
  carries part of it, the comment saying so.
- **The default driver seed is the analyst's: guidance, else the latest year.**
  Every forward driver the builds lay takes its `N+1` value from the first of
  these rungs that applies, and every later year references the `N+1` cell, so
  the assumption is held flat and an override of `N+1` moves the whole line:
  1. **Guided.** The shared guidance table from Step 3.5 names the driver for
     fiscal year `N+1`: the midpoint of the range, written as a `fixed` `projrule`
     with the midpoint as its value and the earnings-release exhibit as its `url`, a
     red driver hyperlinked to the exhibit, the comment quoting the issuer's words.
  2. **Latest year, on the issuer's normalized basis.** The issuer discloses the
     latest year's figure with a distortion removed (organic or constant-currency
     growth, a 52-week comparable, a go-forward sales change, a balance net of a
     named one-off item): that figure, as a red constant with the disclosure cited
     in the comment. The reported historical cell is never changed.
  3. **Latest year as reported.** The `latest` `projrule`, for which the server writes
     `= IF(ISNUMBER(N), N, IF(ISNUMBER(N−1), N−1, IF(ISNUMBER(N−2), N−2, 0)))`:
     the most recent numeric value among the three seed years, and **0** when
     there is none (a decomposition disclosed only in the base year). The guard is
     `ISNUMBER`, never `IFERROR`, so a genuine error still surfaces.
  4. **Latest undistorted year.** Only when `N` itself is a disclosed distortion
     and no normalized figure exists — a program year in a unit roll, a 53-week
     `N` under a growth driver, the first comparison after an acquisition — the
     seed references the latest clean year among `N−1` and `N−2`, and the comment
     names the distortion.
  No build averages years into an `N+1` seed, drops a year on its own judgment, or
  seeds a CAGR. The one stated exception is the comparable-sales builds' `N+2`
  rate, which reverts to the historical average comp as the long-run rate after a
  guided or recency-seeded first year: such a row carries no `projrule` and lays its
  five projection cells explicitly, `N+1` as its stage file prescribes and `N+2 … N+5`
  as `driver` cells. Elsewhere a multi-year average appears only
  where a file lays it as a memo. The latest year
  is the convention because it carries no mechanical step at `N+1`: the first
  forward year continues the last actual, and the analyst's view goes on top as an
  override. The driver's cell comment states which rung set it; the build does not
  stop or ask.
- **Episodic cost lines are the one exception to the default seed.** Impairments,
  restructuring and closing charges, settlements and asset gains or losses are seeded
  by the rule in `costs/episodicLines.md`, which every cost build reads at its driver
  methodology step: zero for a one-off, a run-rate for a recurring program line, the
  disclosed remaining cost where the filing states one. Those seeds are written with
  the `fixed` and `runrate` projection rules; the default seed is never
  applied to a line in that class.
- **One seed for every driver; the residual is a ratio driver.** No build seeds a
  driver on a CAGR: a named revenue stream's `YoY %` takes the
  default seed above, and a historical CAGR appears only as an informational memo
  where a build lays one. A revenue build's residual plug (`Other Revenue`, the
  reported total less the named components) cannot stay a plug in projection,
  because there is no reported total to plug against, and it is never seeded to zero
  dollars, which would step projected revenue down at `N+1`. It is projected as a
  **share of modeled revenue**: a driver row `Other Revenue — % of modeled revenue`,
  tagged `(% of modeled revenue)`, holds the historical ratio of the residual to
  the named components the build projects (never to a total that contains the
  residual, which would be circular) and takes the default seed in projection; the
  residual is then that driver times those components. The row's historical cells
  are the build's fit diagnostic (low single digits expected) and are visible, not a
  memo.

**Every stage ends in a render.** A stage composes its rows and notes, writes its
stage output, and calls `render_model` with the document as it then stands: `model.json`
and every stage output written so far. It reads its own checks from the response's
`values` (a memo that must foot to zero, an implied ratio that must be plausible),
corrects its stage output and renders again until the response is `ok`, `cell_errors`
is empty and no finding is left that is the stage's own and that it can clear by
applying its own file: none on a row it laid, and none for a row its stage file
specifies. While a stage is running it is the owner of its findings, checks 7 and 8
included, and clears them itself without reporting to the user. Two kinds may stay in
place: a check 9 finding that applying its own file does not clear, and a row its file
specifies that the data does not let it lay or foot. The stage logs each with its
reason in `BUILD_LOG.md` and hands it back as unresolved; the build continues and
Step 5 reports it. A stage may render as often as it needs while it works; a section
not yet built shows as its header and two blank rows.

**Every `render_model` response carries `cell_errors`, which must be empty, and
`findings`** (a response with `ok: false` rendered nothing and carries `errors` in
their place). A formula error is fixed in the owning stage's output before anything
else is looked at. The findings are the audit's, and they are real at every stage of
the build, not only at the end; Step 5 says what each calls for.

**The `file` flag.** `file` is omitted on every stage render except the last stage's.
Every render the last stage makes (net working capital), its working renders included,
and every later render of the whole document set `file: true`, because any of them may
be the render that is delivered. No file is produced
while any formula error remains, and no workbook file exists before the last stage's
render: the server produces a file only for a document that holds all five sections.

The styling rules and the units contract in `../_common/` remain the specification;
the server carries their values (colors, number formats, borders) once. Skill text
names a convention — "pale-green input fill", "red driver", "SUM-BAR" — and never
restates a color code or a format string. A stage states a convention through the
document and applies no styling of its own: the cell kind (`input`, `tenk`, `driver`)
gives the pale-green input, the gold 10-K override and the red driver; `sumbar` gives
the SUM-BAR; `bold` and `italic` state a total and a trend row; a header's `indent`
states its level. A change to a rule is made in the rule text and on the server in
the same release.

## Data source

Read `../_common/data-source-rules.md` before the first deepKPI call. It says why these
skills use deepKPI, what to do when deepKPI lacks a figure or does not cover the company,
and which deepKPI operations exist. This skill uses `query_company_id`
(to resolve the company) and `list_kpis` (to discover the full, shared KPI
inventory once); the `industry-classification` sub-skill it invokes at Step 1.2
uses `get_company_summary` once; the `guidance` sub-skill it invokes at Step 3.5
uses `list_sec_filing_markdowns` and one `get_sec_filing_markdown` to read the
latest earnings-release exhibit once; the section sub-skills then use
`search_kpis` and the statement operations against that shared inventory.
Rendering and audit go through `render_model`, a tool of the same server that reads
no data (`render-tool.md`).

## If deepKPI access fails

Read `../_common/connection-failure.md` before telling the user anything about
a failure. If the user is not signed in to deepKPI, send them to sign in (its
section 1); never answer that with an error. If deepKPI is down, STOP and ask
before falling back.

`render_model` is a tool of the same server, and no workbook can be produced without
it. Step 1.2 opens by confirming it is in the tool list. If the other deepKPI tools
are present and `render_model` is not, stop: tell the user the deepKPI connector needs
reconnecting or updating, and build nothing. The workbook is never produced by any
other means.

## Opening line

Before doing anything else, say:

**"Let me resolve the company in deepKPI and fix the model timeline."**

## Step 1 — Resolve the company and classify its industry

### 1.1 — Resolve the company

The user provides **either a ticker or a company name**. Detect which:

- **Looks like a ticker** — 1–5 characters, all uppercase, no spaces (e.g.
  `DRI`, `CMG`, `AAPL`): map it to the **official registrant name** first. Use
  your knowledge of the common ticker → issuer mapping, and if there is any
  ambiguity, ask the user to confirm the company before proceeding. `query_company_id`
  resolves by **name**, not ticker.
- **Looks like a company / brand name** (e.g. `Darden`, `Olive Garden`,
  `Chipotle`): use it directly. If the user named a **brand or subsidiary**, map
  it to the **parent registrant** first (e.g. "Olive Garden" → "Darden
  Restaurants").

Then call **`query_company_id`** with the official `company_name` (set
`num_of_res` to 3 so you can disambiguate). Take the `company_id` (SEC CIK for US
companies) from the response. If multiple plausible matches come back, show them
and ask the user to pick. **The `company_id` is required by every sub-skill**, so
carry it forward.

### 1.2 — Classify the industry (supported: restaurant, retail, software)

Before classifying, confirm `render_model` is in the tool list (search the
deferred-tool listing if there is one). If it is not, stop as "If deepKPI access
fails" directs.

Invoke **`industry-classification/industry-classification.md`**, passing the
resolved `company_id` and the official company name. It makes one
`get_company_summary` call, applies its criteria in fixed precedence, and hands
back either **`industry: restaurant | retail | software`** with a one-line basis,
or **`UNSUPPORTED — <basis>`**.

- **Supported** → carry the industry and its basis forward — and, for software,
  the **revenue model** the skill also returns. The `revenue` router, the `costs`
  router and the `net-working-capital` build receive the industry in Step 4 and
  act on it; the software revenue router also receives the revenue model. None of
  them re-classifies.
- **`UNSUPPORTED`** → **stop here.** Tell the user, in one short paragraph, that
  this skill currently models **restaurant, retail and software** issuers, what
  the company was classified as and why (the basis), and that nothing was built:
  no build directory was created. Do not create one, do not run `list_kpis`, do not
  route anywhere, and do not improvise a generic build. The classification runs before
  Step 2 precisely so that an unsupported company costs nothing and leaves nothing behind.

## Step 2 — Fix the model timeline and title

The model is **one** `.xlsx` workbook with a **single worksheet** holding the five
sections **stacked vertically in this exact order**:

1. `REVENUE`
2. `COSTS`
3. `CONSOLIDATED FINANCIALS`
4. `DEPRECIATION SCHEDULE`
5. `NET WORKING CAPITAL`

**Fix the model timeline first.** Nothing can be rendered without a timeline, and the
server writes every fiscal year-end into the period header row on every render. So
before any section is built, set a **provisional `N`**: the fiscal year of the latest
annual filing in the free `list_sec_filing_markdowns` listing (one call, no credits),
with the issuer's fiscal year-end convention read from the same listing. Take
`hist = N−3 … N`, `proj = N+1 … N+5` and the nine year-end dates, and write them to
`model.json`. `N` is provisional because the listing can run a year ahead of the annual
series deepKPI holds; the revenue build confirms it (Step 4, item 1).

**Write `model.json`** into a new build directory in the user's workspace (by
convention `.model_build_<ticker>/`), with the fields `render-tool.md` defines. The
directory starts empty: if one of that name already holds an earlier build, leave it as
it is and use another name.

- `schema_version` and `plugin_version`, copied from `render-tool.md`;
- `company`: the `company_id`, the official registrant name and the ticker;
- `timeline`: the years and year-end dates above, and a `fye_note` stating the
  year-end convention in a few words;
- `title`: the workbook title in sentence case, containing the **full official
  registrant name** (from `query_company_id`) plus what the sheet is, e.g.
  `Darden Restaurants, Inc. — operating model (deepKPI)`;
- `filename`: `<Company>_operating_model.xlsx`, the name the delivered workbook is
  saved under, `<Company>` being the company's short name in letters and digits.

Where there is no file system, hold `model.json` and the stage outputs in context; the
same calls are made (`render-tool.md`, "The build directory").

Nothing is rendered at this step and nothing is shown to the user: the first render is
the first stage's. The title, the period header, the five section headers and every
other layout and visual convention of
**`../_common/revelata-excel-styling-rules.md`** are the server's, laid on every render.
The sub-skills lay the rows beneath the headers.

## Step 3 — Discover the full KPI inventory (once, shared)

**After** the timeline is fixed and **before** routing to any sub-skill,
discover **every KPI deepKPI has for this company** in a single call, so all the
sub-skills draw from **one shared inventory** instead of each re-discovering KPIs
on their own.

Call the **`list_kpis`** tool with the resolved `company_id`. Key points:

- **This call is free** — no credits — so always run it here rather than letting
  each sub-skill spend `search_kpis` credits to find the same names.
- Omit the `source` filter so the inventory spans **all filing types** (both
  annual 10-K and quarterly 10-Q metrics).
- The response is a JSON object keyed by **category** — `Company KPIs`, `Segment
  Financials`, `Consolidated Income Statement`, `Consolidated Balance Sheet`,
  `Consolidated Cash Flow`, `Capital Structure`, `Taxes`, `Miscellaneous`,
  `Off-Balance Sheet Items` — with each value an array of exact KPI name strings.

Read through the full inventory and **understand what is available** before
proceeding: note which categories are populated, which segments/brands appear,
and which KPI names map to each of the five sections. **Retain this inventory in
context as the shared KPI map** and pass it to every sub-skill in Step 4.

If `list_kpis` returns nothing or fails, follow `../_common/connection-failure.md`
(STOP and ask). The build needs the full inventory, so it does not continue on
per-section discovery.

**Which filing a historical value comes from.** A series' points are each taken from
some filing, and an issuer may present the same year differently in a later one: a
line reclassified, a figure restated, a line absorbed into another. Every stage applies
one rule: **a historical value is carried on the latest filing's presentation.**

- Before a stage takes a series for any line, it **lists every inventory series whose
  caption names that line** (the face caption, a `Total …` prefix, the note total, a
  segment or geography variant), across **every category** of the inventory and not
  only the category the line was found in; the inventory is in hand and the scan
  costs nothing.
  When that scan finds **two or more series for one caption**, compare their
  overlapping years with the latest 10-K and take the series that matches it; where
  the latest 10-K does not present the year, the provenance-id test below decides.
  Never take the first series found, and never skip the scan because the first
  series looked complete.
- When a later filing **restates** an earlier year, the restated figure is the value and
  the as-filed figure goes in the cell comment ("as filed in the FY<year> 10-K: <value>").
  Which filing a point comes from is read from its provenance id, not from the filing
  text: a deepKPI point carries a date and a docviewer id, and every point sharing one
  id was taken from one filing, so **the latest-dated point under an id is that
  filing's own year**. For year `Y`, the point whose id also carries a later year came
  from the later filing and is the restated value. Where the competing ids both end at
  `Y`, the FY`N` 10-K read in Step 3 settles it; where `Y` is outside that 10-K's
  window and the ids still tie, carry the point whose id ends at `Y`, the other in the
  comment, and log the choice.
- When a line reported in earlier years is later **absorbed into another line**, the
  receiving line is on a consistent basis only if the absorbed line is carried as its own
  row in the years it was separate, dashes after, so the totals agree across the window;
  where the inventory has no series for it, carry the latest presentation and state the
  break in a Notes line ("<Section>: FY<a>–FY<b> <line> excludes <absorbed line>, which
  the issuer folded into it from FY<c>"). A line reported in some years only is never
  omitted on that ground alone.
- Every such choice is one line in `BUILD_LOG.md`; a historical cell that differs from
  the as-filed figure gets the Notes line above.

## Step 3.5 — Pull the issuer's guidance (once, shared)

After the inventory and before any section is built, invoke
**`guidance/guidance.md`**, passing the `company_id`, the company name and the
model timeline. It lists the company's 8-K filings, pulls the **latest
earnings-release exhibit** once, and hands back a **guidance table** for fiscal
year `N+1`: each guided item from its fixed list with the low, high and midpoint,
the basis the issuer states, the verbatim phrase and the citation. An issuer that
guides nothing hands back an empty table, which is a normal outcome, not a stop.
**Retain the table in context and pass it to every sub-skill in Step 4** beside
the inventory: it is the first rung of the default driver seed (Build mechanics)
and the source of the guidance check in CONSOLIDATED FINANCIALS. No sub-skill
pulls a filing to look for guidance on its own.

## Step 4 — Hand off each section to its sub-skill

After the timeline is fixed **and the shared KPI inventory and guidance table are in
hand**, build the sections **in order** by invoking the sibling sub-skills, passing
each the resolved `company_id`, the official company name, the build directory, **the
shared KPI inventory from Step 3 and the guidance table from Step 3.5** so they can
go straight to the relevant KPI names (using `search_kpis` only for the specific
series they need, not to re-discover the catalog) and seed guided drivers without
re-reading any filing. Every sub-skill inherits the **Model timeline** defined
above — the four historical fiscal years (`N−3 … N`) plus the five projection
years (`N+1 … N+5`) — and must not define its own:

1. **`revenue`** — routes by industry and builds the revenue model beneath the
   `REVENUE` header. Pass it the **industry determination from Step 1.2** — and,
   for software, the **revenue model** — in addition to the standard inputs; it
   routes on those and does not classify.
   **Capture, when the revenue build returns, the segment map** from its hand-back
   report ("The segment map", above) and, **for retail, the revenue build method**
   (which revenue sub-build ran) — the costs router and the consolidated section need
   them.
   **Confirm `N`** when the revenue build returns: its first annual series shows the
   last fiscal year with complete actuals. If that differs from the provisional `N`
   of Step 2, correct `timeline` in `model.json`, re-run Step 3.5
   (its table is keyed on `N+1`), re-run the revenue section's stages against the
   corrected years (their cells are keyed by fiscal year, and a year outside the
   timeline is a `SCHEMA` error), and call `render_model`; rendering is whole-workbook,
   so nothing provisional survives. No later stage has run at that point.
2. **`depreciation-schedule`** — builds the PP&E roll-forward beneath the
   `DEPRECIATION SCHEDULE` header, including the model's single D&A source (the
   contract row `Depreciation & Amortization`). **Runs after `revenue`** (its capex
   and Other rows are a % of `Total Revenue`) **and before `costs`**, because the
   cost build's forward D&A and the consolidated financials' D&A reference it. On
   the sheet it still sits fourth; see **Build mechanics**.
3. **`costs`** — builds the cost structure beneath the `COSTS` header. **Runs only
   after the `revenue` build is fully done** (it depends on the revenue lines and
   on the industry classification established during the revenue build) **and
   after the depreciation schedule** (its total-D&A line's projected cells reference
   the schedule). Pass it the **industry determination from Step 1.2, the segment map and, for
   retail, the build method captured from Step 4, item 1** in addition to the
   `company_id`, company name, build directory, and shared KPI inventory, so the
   costs router can route by industry **without re-classifying**.
4. **`consolidated-financials`** — builds the consolidated statements beneath the
   `CONSOLIDATED FINANCIALS` header, as references to the REVENUE and COSTS rows and
   to the depreciation schedule's `Depreciation & Amortization` row. Pass it the
   **segment map** captured at item 1 and the cost build's hand-back report (which
   path it ran).
5. **`net-working-capital`** — builds the net working capital schedule. Pass it the
   **industry determination from Step 1.2** as well: it reads that industry's driver
   map (`net-working-capital/restaurants/`, `retail/` or `software/`) for which
   current operating lines to expect and which upstream rows its drivers divide by;
   its mechanics are the same for every industry.

**Order dependency (non-negotiable):** `revenue` first; the `depreciation-schedule`
before `costs`; `costs` before `consolidated-financials`; `net-working-capital`
last. The industry classified once in Step 1.2 is handed to both the revenue
router and the costs router, so the two sections are always built for the same
company profile; neither router re-derives it.
The build order deliberately differs from the sheet order: the server lays the section
headers and places every section under its own regardless of when it was built, so a
section's position on the sheet never changes.

Each sub-skill is responsible for its own deepKPI pulls, period columns,
formulas, rows, notes and comments (all of them also follow
`../_common/revelata-excel-units-and-scale.md`). Build the whole model **end to
end**, one section after another, without pausing for review between sections. The
model is built whole or not at all: where the user asks for one section only, say that
this skill builds the full model, and offer the `kpi` skill for a raw pull.

### 4.1 — Vocabulary for the two loops below

A **stage** is one unit of the build that lays rows: the location build, the customer
roll-forward, a revenue sub-build, the depreciation schedule, a cost build, the
consolidated section, net working capital. Each stage writes one stage output. The
franchise revenue block is not a stage: it is a **component block**, read inline by a
restaurant revenue sub-build, and its rows belong to that stage and sit in its stage
output (`render-tool.md`, Terms). A build is the ordered list of stages actually
run, in the Step 4 order. A **router** (`revenue/revenue.md`, `costs/costs.md`, the
industry routers beneath `revenue/`) picks which stage file runs in a slot and runs its
section's stages in order; it lays nothing. This orchestrator runs the sections in order,
keeps the build's one log, and is the only thing that ever re-runs a stage. A stage or
router returns an **outcome** by finishing its own hand-back section — `COMPLETE` with its
hand-back report, or one of the fixed strings below.

### 4.2 — A row missing upstream: the correction loop

The routers' `ABORTED` loop (their Step 4.1) handles a stage that cannot be built. This
step handles the other case: a stage finds that **a row it is entitled to expect from an
earlier stage does not exist**. No stage ever lays, edits or plugs another stage's row;
it reports, and the owner is re-run.

**What a stage may report, and how it knows.** A stage may report only a row its own file
declares in its **Dependencies** table: the row as that file names it, the stage that owns
it, the **existence condition** under which the owner lays it, and the **fallback** when
the condition is false (the net-working-capital driver maps are the model). Contract rows
are declared once in the table above with a fixed key and condition. Diagnosis is three
mechanical steps: the row is in the stage's Dependencies table; its existence condition
evaluates **true** on evidence the stage may read (the shared inventory, a hand-back
report, or the filing where the stage's own text already reads it); and no row in the
owner's stage output matches it — `render_model` returns `UNRESOLVED_KEY` for the key,
or the stage's own check finds none. Condition **false** is not a finding: the stage
takes its declared fallback. A reference that is in no Dependencies table and does not resolve is not a
finding either: the build stops with `RE-ENTRY FAILURE — undeclared dependency: <stage>,
<row>` and the pair is a skill defect to report, not something to work around.

**Outcomes.**

| Outcome | Returned by | Meaning |
|---|---|---|
| `DEFECT UPSTREAM — <owner>: no <row> for <scope>, <columns>; <evidence>` | any stage; returned **unchanged** by every router it passes through | a declared row whose condition is true does not exist. `owner` = the section and, where relevant, the stage within it, as the Dependencies table names it; `scope` = a brand / banner / segment as the owner's hand-back report spells it, or `consolidated`; `evidence` = the series or filing citation, informational only |
| `RE-ENTRY FAILURE — <reason>` | the re-run owner, or this orchestrator | the row could not be laid; or the finding repeats one already acted on; or the dependency is undeclared |
| `OUT OF ORDER — <section>` | a stage's prerequisite guard | this orchestrator's own error: build that section, then resume |

**The loop.**

1. **Report.** The stage stops at the check that found the row missing and returns the
   record to the file that invoked it, keeping its stage output as laid so far. A router
   returns the record unchanged as its own outcome, so every finding reaches this
   orchestrator by one or two hops; no file decides a level.
2. **Repeat check.** Keep one **ledger** in `BUILD_LOG.md`, keyed by (owner, row,
   scope). A record whose key is already there is **not** re-run — the owner would
   produce the same stage output from the same text — and the stage that reported it
   receives `RE-ENTRY FAILURE — unresolvable` (step 5). This is the only termination guard and it
   is sufficient: findings travel backward in build order, re-runs forward, the possible
   keys are finite, and a re-run is deterministic. Log the record.
3. **Re-run the owner.** Tell the owner's section router to re-run its section **from the
   owner stage forward** (re-run a cross-section builder directly). The owner reopens its
   own file — permitted under Golden Rule 1, the workflow now routes there — applies its
   own text to the finding, trying its own paths in its own order and testing after each
   whether a row matching the record now exists in its stage output, and commits the first
   path that satisfies it. **Satisfy or leave untouched:** if none does, it changes nothing
   and returns `RE-ENTRY FAILURE — <reason>` in its own terms ("gross split disclosed at the
   consolidated level only"). It re-pulls at most the series the finding needs; the
   inventory is never re-listed. It re-issues its hand-back report.
4. **Re-run everything after the owner, in build order.** The router finishes its section
   from the owner forward — its route selection runs again as part of that, so routing
   re-evaluates itself — and this orchestrator then re-runs every later section. Each
   stage runs again from its own file against the rows that now exist, so every
   row-presence test is re-evaluated. Stages between the owner and the one that reported
   never see the finding; they are simply run again. Before the owner re-runs, delete
   from the build directory the stage output of every stage after it: each is written
   again by its own re-run, so the document never holds an output older than the rows
   it depends on. Each re-run stage writes its stage output and calls `render_model`,
   and the `file` rule is the build's own: only the last stage's render, when the
   document is whole again, sets `file`. A forward re-run is never cut short: it is
   always correct and is one to a few stages.
5. **On `RE-ENTRY FAILURE`**, re-run the stage that reported with the reason. It does one
   of three things, in this order and nothing else: its declared fallback for that
   situation; its own `ABORTED` to its router, if it is a revenue sub-build that cannot
   build without the row; otherwise the build stops naming the row and the reason.
6. **New information is a new finding.** A stage may report against the same owner again
   only with a different row or scope; the identical record is what step 2 refuses.
7. **Log, not Notes.** Every event goes to `BUILD_LOG.md`. The workbook's Notes block
   carries only the **resulting modeling facts**, stated exactly as they would be had no
   loop occurred ("Company Openings for <banner> are 10-K overrides, store activity table
   FY<n>"). A resolved loop leaves no trace in the workbook. The loop never asks the user.

**Two cases this loop does not cover.** A *wrong value* upstream is the owner's own
pre-delivery checklist's job — a downstream stage has no independent evidence about an
upstream cell — and is never a finding. A customer roll-forward built on the *wrong
population* is caught by the software router before it dispatches the ARPU build
(`revenue/software/software.md`, Step 4), not downstream.

## Step 5 — Final QC and correction pass

After all five sections are built, act on the **unit audit** defined in **Rule 6** of
`../_common/revelata-excel-units-and-scale.md` across the finished workbook. The audit
is the server's and runs on every render; Step 5 reads the last response. It is never
replaced by a by-eye pass: all of checks 1–5 are mechanically computable, and
a by-eye pass is how unit defects reach delivery in the first place.

The checks that matter most are cross-section: a sub-skill cannot see what display
scale a sibling section chose. The response that counts is therefore one rendered with
every section present.

### 5.1 — Read the audit

The last stage's `render_model` response, rendered with `file: true`, is the audit. The
stage files it audits are the `stage` paths of the stage outputs (the files
`BUILD_LOG.md` records, in build order), so no stage file the build ran is left out.

Its `findings` cover Rule 6 checks 1–5 over every row of the data region (Col E onward),
for every section; its `magnitude` field is check 6, the stored and displayed
`Total Revenue`, which needs one lookup against the cited filing. The audit also runs
these checks, the first against the stage files' own row tables:

- **7 row presence** — every row a stage specifies with a `Lays when` that holds on this
  sheet (the vocabulary above) exists in that stage's section, and a required row whose
  historical cells are all dashes counts as missing unless its value is
  `ALWAYS_DASHES_OK`. The response's `flags` are the flag values the conditions were
  evaluated with.
- **8 memo content** — every row whose label ends `(must = 0)` reads zero within
  rounding in every historical column, and every `(must ≈ 0)` row within half a
  percent of that column's `Total Revenue`. Only numbers in the historical columns
  are read: a dash is skipped, not read as zero, and the projection columns are not
  checked, so a memo that is wrong only in the projection columns, or that holds
  only dashes, raises no finding from this check.
- **9 margin reads** — `Gross margin` equals gross profit over revenue and
  `Operating margin` equals operating income over revenue in the last historical column.
- **10 vocabulary** — no Notes row and no cell comment contains a section number, a
  route, case, mode, tier, layout or approach name, a driver color, or skill vocabulary
  such as contract row, spine or hand-back (Build mechanics, "Three places").
- **11 header rows** — a row with a label, no Col D tag and no value or formula in any
  period cell is a header: its period cells must be empty, never dashes. A data row
  that is empty in a period shows a dash and carries a tag.

Each finding names its check in its `check` field: `1 tag`, `2 General`, `3 family`,
`4 scale const`, `5 dimensional`, `7 presence`, `8 memo`, `9 margin`, `10 vocabulary`,
`11 header`, and `indent` (a label with leading whitespace).

What each part of a response calls for. The first two rows hold for every render; the
rest are Step 5's, once every stage has run (a running stage clears its own findings
as Build mechanics says, "Every stage ends in a render"):

| The response carries | Action |
|---|---|
| `ok: false` | Nothing was rendered. Fix what the error's code names (the owning stage's rows; `model.json` for a timeline or version error; a `stage` path for `UNKNOWN_STAGE`) and render again. A version error is never fixed by writing another version: stop, and tell the user the plugin version this build carries and the versions the server supports, which the error's message lists, so they know which plugin version to install. For `INTERNAL`, do what its message says: undo or rewrite what changed since the last render that succeeded, and where none succeeded, stop and tell the user. |
| `cell_errors` | The zero-formula-errors rule. No file is produced while any remain. Fix the formula in the owning stage's output and render again, before looking at the findings. |
| findings for checks 1 to 5, 10, 11, `indent` | Report them (5.2), then correct within scope (5.3) and render again. |
| findings for checks 7 or 8 | Never corrected in place: re-run the owning stage (5.3). |
| a finding for check 9 | A modeling defect. Leave it in place and surface it in the report (5.4). |
| `magnitude` | Compare the figure against the filing. |
| no findings, or only items recorded as unresolved | Report and deliver (5.4). |

### 5.2 — Report findings before changing anything

Emit the response's `findings` as a table (`Row` is the finding's `key`, blank where it
has none):

| Row | Col C label | Check | Observed | Expected |
|---|---|---|---|---|

If the audit is clean, say so explicitly — do not pass over it in silence.

### 5.3 — Correct, within scope

**Fix only**, and always in the owning stage's output: missing or malformed Col D tags;
`General`-format cells in the data region; display scales inconsistent within a
family; a Notes line's or a comment's wording; a label with leading whitespace; a
header carrying dashes; and scale constants in formulas — fixed by correcting the
**stored value** per Rule 1 and then deleting the constant, never by adjusting the
constant. A number format is never set by hand: the format follows the tag, so a
format finding is corrected through the tag.

**Do not:** restructure rows, add or remove line items, change modeling drivers, or
revisit any routing or classification decision. If a finding cannot be corrected
without making a modeling judgment, leave it in place and surface it in 5.4.

A **row-presence** or **memo-content** finding (checks 7 and 8) is never corrected
here: it means a stage did not lay a row its own text specifies, or laid one that does
not foot. Re-run the owning stage from its file against the rows that now exist, as
Step 4.2 re-runs an owner, then re-run every later stage in build order and render
again, with `file: true`. A stage that cannot lay the row returns `RE-ENTRY FAILURE`
naming it and its reason. The build does **not** stop: record the finding and the
reason in `BUILD_LOG.md`, carry both into the report (5.4) as an unresolved finding,
and finish.
A reason of the form "my own text omits this row for this case" is a `Lays when`
defect in that file's row table — report it as a skill-text issue, not as a model
defect. A row-presence finding that a `Lays when` value is outside the vocabulary is
a skill-text issue too.

**Never edit a stored value to make a check pass.** A stored number that disagrees
with the filing is a data problem, not a formatting one — report it.

### 5.4 — Render again, then report and deliver

Render again, with `file: true`, until `cell_errors` is empty and checks 1–11 return
zero findings, or only the findings recorded as unresolved under 5.3. If the last
stage's render already met that, it is the delivered render and no further call is
made. Then report to the user: what was corrected, any unresolved finding with the
owner's reason, and any judgment items needing their call — for example a bare
`(%)` whose denominator is not clear from its row label, or a family whose
conventional display scale is genuinely debatable.

**Deliver the workbook of that render.** Its response carries `download`. Where there
is a file system, fetch the file from `download.url` into the user's workspace folder
under `filename` and report the saved path, as a link where the runtime offers one.
Where there is none, or the fetch fails, give the user the link and say when it stops
working (`download.expires_at`). Record the render's `renderer_version` in `BUILD_LOG.md`.

## Notes

- **Derived cells must be live `=` formulas** wherever sub-skills compute values
  (margins, totals, ratios) — never hardcoded results. This is enforced
  per section but the orchestrator should remind the user the model is built to
  recalc.
- **Supported industries are restaurant, retail and software; there is no generic
  build.** Adding an industry means four things, all of them: a criterion in
  `industry-classification/`, a revenue build under `revenue/`, a cost build under
  `costs/`, and a net-working-capital driver map under `net-working-capital/`.
