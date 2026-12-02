# The render tool — `render_model`

`render_model` is a tool of the connected deepKPI server, the same server that serves
`list_kpis` and `search_kpis`. It is the operating model's **renderer** and its
**audit**. It takes a JSON **document** that describes the model's one worksheet, lays
out and styles the sheet, computes every formula, checks the result against the stage
files' own row tables, and returns the computed values, the findings and, when asked,
a link to the `.xlsx` file. The agent never writes, opens or edits a workbook. It writes
the document, and the tool does the rest.

Two properties shape every use of the tool:

- **It keeps nothing between calls.** Every call carries the whole document. There is
  no model id and no session. The only thing that outlives a call is a rendered file,
  held for seven days behind its download link.
- **It never reads deepKPI.** Every value, provenance id, comment and note in the
  document is a literal the agent wrote. The agent pulls the data and decides what it
  means; the tool renders what it is given.

`SKILL.md` says when the tool is called and what is done with each response ("Build
mechanics", Step 4.2, Step 5). This file defines what is sent and what comes back.

`render_model` is reached like every other tool of the deepKPI server. A call that
fails to complete is retried as `../_common/connection-failure.md` prescribes for a
transient failure. If the other deepKPI tools are present and `render_model` is not,
the connector is out of date: stop and tell the user to reconnect or update it. The
tool has no substitute: the workbook is never produced by any other means.

## Versions

| Field | Value |
|---|---|
| `plugin_version` | `1.2.2` |
| `schema_version` | `1.0.0` |

Write both into `model.json` exactly as given here. `plugin_version` selects the copy
of this skill's stage files the server audits against; `schema_version` is the version
of the document format below. Never write a version other than these two. Where the
server rejects one, the build stops and the user is told which versions the server
supports, as the error's message lists them.

## Terms

These words carry one meaning each, here and everywhere in the skill.

| Term | Meaning |
|---|---|
| **stage** | One run of one stage file by the agent, laying rows into one section. REVENUE may have more than one stage; every other section has one. |
| **stage file** | A Markdown file of this skill that lays rows and carries row tables with a Lays-when column, named by its path relative to this skill's folder (`depreciation-schedule/depreciation-schedule.md`). The stage files are the files `BUILD_LOG.md` records as run. Never a JSON file. The routers, and the shared files a stage reads that lay no rows (the episodic-lines rule, the segment-spine rule, the guidance sub-skill, the net-working-capital driver maps), are not stage files. |
| **component block** | A stage file read inline by another stage at a fixed point in its layout: the franchise revenue block, read by a restaurant revenue build at its franchise section. Its rows are laid inside the invoking stage's output at the point it is read, and its path is listed after the invoking stage's path in that output's `stage`. |
| **stage output** | The JSON file `stage_<nn>_<name>.json` a stage writes into the build directory: `{"stage": [<paths>], "rows": [...], "notes": [...]}`, the rows and Notes lines the stage laid, and nothing else. |
| **build directory** | The directory holding `model.json`, every stage output and `BUILD_LOG.md` for one build. It is what the orchestrator passes to every sub-skill. |
| **document** | The JSON object the tool renders: `model.json`'s fields less `filename`, with `stages` set to the stage outputs in filename order. Nothing is computed to produce it. It is never stored; it is put together for each call. |
| **`values`** | The `values` object of the most recent `render_model` response: row key → fiscal year → the computed cell. It is the only place a computed number exists during the build, so every check a stage makes against the sheet, every value a later stage reads from an earlier one, and every figure in the final report is read from it. It is not written to disk. If it is no longer in context, one `render_model` call with `file` omitted reproduces it. |

## The build directory

- **`model.json`** holds `schema_version`, `plugin_version`, `company`, `timeline`,
  `title` and `filename`. It holds no list of stages: the stage outputs are the list,
  so the rows rendered and the stage files audited can never disagree.
- **One stage output per stage**, `stage_<nn>_<name>.json`. `<nn>` is the stage's
  position in build order (`01`, `02`, …), so the directory listing is the document's
  `stages` order. `<name>` is the stage file's base name without its extension. Only
  the order matters: a removed stage leaves a gap, a replacement reuses the deleted
  output's number, and a stage inserted where no gap exists renumbers the outputs
  after it.
- **`BUILD_LOG.md`**, the build's history.

A correction to a stage edits its stage output. A re-run of a stage rewrites it. A
re-run whose router selects a different stage file deletes the superseded output, so
there is exactly one output per build position. An aborted build's output is deleted,
and it drops out of the document with it.

The build directory is the state of the build: the stage outputs are what a long build
resumes from and what a stage is re-run against. Where the agent has no file system,
the document lives in context and the same calls are made.

## The document

The document describes one worksheet as five **sections** in a fixed sheet order:
`REVENUE`, `COSTS`, `CONSOLIDATED FINANCIALS`, `DEPRECIATION SCHEDULE`,
`NET WORKING CAPITAL`. It carries the stage outputs in build order.

```json
{
  "schema_version": "1.0.0",
  "plugin_version": "1.2.2",
  "company": {"company_id": "<SEC CIK>", "name": "<registrant name>", "ticker": "<ticker>"},
  "timeline": {
    "hist": [2022, 2023, 2024, 2025],
    "proj": [2026, 2027, 2028, 2029, 2030],
    "fye": {"2022": "2022-12-31", "2023": "2023-12-31", "2024": "2024-12-31",
            "2025": "2025-12-31", "2026": "2026-12-31", "2027": "2027-12-31",
            "2028": "2028-12-31", "2029": "2029-12-31", "2030": "2030-12-31"},
    "fye_note": "<the fiscal year-end convention, in a few words>"
  },
  "title": "<registrant name> — operating model (deepKPI)",
  "stages": [
    {"stage": ["<stage file path>"], "rows": [], "notes": []},
    {"stage": ["<stage file path>", "<component block path>"], "rows": [], "notes": []}
  ]
}
```

| Field | Notes |
|---|---|
| `schema_version` | The document format's version, from **Versions** above. |
| `plugin_version` | The installed plugin's version, from **Versions** above. |
| `company` | Optional metadata; the render does not read it. `company_id` is the SEC CIK from `query_company_id`. |
| `timeline.hist` / `timeline.proj` | The four historical and the five projection fiscal years of the Model timeline, ascending: nine consecutive fiscal years. |
| `timeline.fye` | Fiscal year (as a string) → that year's fiscal year-end date (`YYYY-MM-DD`), one entry for each of the nine years: the issuer's dates for the historical years and the dates its year-end convention gives for the projection years. The period header shows a date for every column. |
| `timeline.fye_note` | Optional text shown beside the period header. |
| `title` | The sheet's title cell. |
| `stages` | The stage outputs in build order, each exactly as written to the build directory. Any subset of the five sections may be present. |

How the server lays the sheet from the document:

- **The section comes from the path.** A stage output belongs to the section named by
  the first folder of the first path in its `stage`: `revenue/` is `REVENUE`, `costs/`
  is `COSTS`, `consolidated-financials/` is `CONSOLIDATED FINANCIALS`,
  `depreciation-schedule/` is `DEPRECIATION SCHEDULE`, `net-working-capital/` is
  `NET WORKING CAPITAL`.
- **`stage` is a list of paths** relative to this skill's folder: the stage file the
  output came from, followed by any component block that stage read inline. Every
  listed path is audited against its own row tables. Every path must be a stage file
  of this skill, all paths of one output share their first folder, and no path is
  listed twice in the document.
- **A section's rows** are the rows of its stage outputs, in the order the outputs are
  listed and in the order each list gives them. That order is the order on the sheet.
- **Section headers are the server's.** The five ALL-CAPS headers are never rows of a
  stage output. A stage output holds only the rows beneath its section's header,
  including every sub-header, blank spacer and memo row the stage lays.
- **Sheet order is fixed** whatever order the stage outputs are listed in. A section
  with no stage output renders as its header and two blank rows. One blank row is
  added after a section whose last row is not already a blank.
- **The Notes block** at the foot of the sheet is the stage outputs' `notes`, section
  by section in build order: REVENUE, DEPRECIATION SCHEDULE, COSTS, CONSOLIDATED
  FINANCIALS, NET WORKING CAPITAL. The server numbers the lines.
- **Row numbers do not exist in the document.** The server assigns them at render time,
  so inserting or deleting a row never breaks a reference. Rows reference each other,
  in any section, by key.

The columns are fixed. Column A holds the audit-trail text and column B the row index,
both hidden; column C the label; column D the units tag; columns **E, F, G, H** are
`N−3`, `N−2`, `N−1`, `N`; columns **I, J, K, L, M** are `N+1` through `N+5`.

### Row

A row is one JSON object. Every field is optional except where the notes say otherwise;
a field not listed here is a `SCHEMA` error.

```json
{
  "key": "<key>",
  "label": "<label>",
  "indent": 1,
  "bold": false,
  "italic": false,
  "tag": "<units tag>",
  "colA": "<deepKPI metric name>",
  "sumbar": false,
  "hidden": false,
  "comment": "<label comment>",
  "cells": {"<fiscal year>": {"kind": "<cell kind>"}},
  "fill": {"<first column>:<last column>": "<formula>"},
  "projrule": {"rule": "<rule>", "note": "<driver comment>"}
}
```

| Field | Default | Notes |
|---|---|---|
| `key` | none | Makes the row addressable from formulas as `{key}`, and is how `values`, `cell_errors` and findings name the row. Letters, digits and underscores. Required on every row that has `cells`, `fill` or `projrule`; unique across the whole document. Omitted on headers and blanks. The contract rows carry the fixed keys `SKILL.md` gives them ("Contract rows"). |
| `label` | `""` | The column C text, in the issuer's own captions, with no leading whitespace: a leading space is reported as an `indent` finding and the label is rendered as given. A row with a label but no cells and no `tag` is a **header**: rendered bold and underlined whatever flags it carries. A row with no label and no cells is a **blank spacer**, written `{}`. |
| `indent` | 0 | The column C indent level, read on headers only. Every header states it: 1 for a block directly under the section header, one more for each block nested inside another. A stage file counts its levels from its own outermost header, whatever number it gives that header; in the document that header is 1. A header that omits `indent` or gives 0 is placed one deeper than the header before it, which nests it under that block and is rarely what is meant. Every other row's indent is set by the server from the row's kind, relative to the nearest header above it, by the first of these that applies: a `bold` row (a total) sits at the header's level; a memo (its label starts `Memo:`, ends `(memo)`, or contains `(reported)`) sits at the items' level; an `italic` row (a trend or ratio) sits one deeper than the line above it; any other row (an item) sits one deeper than the header. "The line above" is the nearest header, total or plain item; memo and italic rows do not move it. Builds use up to four levels. |
| `bold`, `italic` | false | The label's font, applied to the row's data cells as well. They are the agent's statement of the row's kind: `bold` marks a total and any other row its stage file shows in bold, `italic` a trend or ratio row, and the server reads them to set the indent. A row that totals or subtotals the rows above it is marked `bold`, and carries `sumbar` where it is a sum of those rows; where its stage file marks the row, or marks or names the totals of the row's block, the stage file governs (some totals are reported figures and carry no sum bar, and a growth-rate total is bold with none). A `bold` row sits at its header's level whatever it holds, and `bold` decides the level where a row is both. Neither follows from another field: a total need not carry a sum bar, and a percentage row need not be italic. |
| `tag` | none | The column D units tag. It also selects the number format (below). A row with a tag is a **data row**: every year it gives no cell for shows a dash. |
| `colA` | none | The hidden column A audit-trail text: the deepKPI metric name. |
| `sumbar` | false | The SUM-BAR: a single thin top border across the data cells of a total row. |
| `hidden` | false | Places the row in an outline group, left expanded. Consecutive `hidden` rows form one group. |
| `comment` | none | The comment on the column C label: the operand recipe, the basis, which rung set a seed. A header carries none; where a stage file writes a comment beside a header, it is left out. |
| `cells` | `{}` | Fiscal year (as a string) → a cell (below). |
| `fill` | `{}` | Column range → one formula, written as it reads in the range's first column and filled right (**Formula syntax**). Each filled cell is a `formula` cell. A range always names both ends, and may cover a single column by naming it twice. Ranges do not overlap. |
| `projrule` | none | A projection rule (below). It fills every projection year not given in `cells` or `fill`. |

**Precedence.** A year given in `cells` wins over `fill` and over `projrule` for that
year. Whether a row is a header, a data row, or shows a dash is decided on the row's
cells after `fill` and `projrule` have been expanded.

**Number format.** The server derives it from `tag`; the document never supplies one.
The format is the one the units contract (`../_common/revelata-excel-units-and-scale.md`,
Rule 3) gives the tag's dimension and scale, and a recognized tag has exactly one
format. A tag is recognized in two steps:

1. By the fixed forms of the units contract, matched as a prefix so that a qualified
   tag matches its family (`(% of total revenue)` matches `(%`): money, `(USD in
   millions` and `(USD in thousands`; per-unit money, `(USD per `, `(USD millions per `
   and `(USD thousands per `; square footage, `(sq ft in millions`, `(sq ft in
   thousands` and `(sq ft per `; `(people, in millions`; percent, `(%`; `(days)`,
   `(years)` and `(x)`; the location counts `(locations)`, `(stores)` and
   `(restaurants)`. The longest matching prefix wins.
2. Otherwise by the count template: `(<noun>)` is a count in ones, `(<noun>, in
   thousands)` a count shown in whole thousands, `(<noun>, in millions)` a count shown
   in millions with two decimals. `<noun>` is one or more words of letters separated
   by single spaces (`customers`, `paying users`), containing neither `in` nor `per`
   as a word, neither scale word, and no three-capital currency code.

A tag that fits neither step is unrecognized: its cells take the count format and the
row is reported as a `3 family` finding. Money precision is not a choice either. Each
of the two money families takes one format for the whole sheet, derived from its
historical `input` and `tenk` values: one decimal when any of them is not a whole number
of the display unit, whole units otherwise.

### Cell

A cell is one JSON object with a `kind`.

```json
{"kind": "input",   "v": 0, "pvid": "<provenance id>", "note": "<comment>"}
{"kind": "tenk",    "v": 0, "url": "<filing URL>", "note": "<why the filing overrides deepKPI>"}
{"kind": "formula", "v": "=F{a}*F{b}"}
{"kind": "driver",  "v": 0, "note": "<comment>", "url": "<filing URL>"}
{"kind": "dash"}
{"kind": "zero"}
```

| Kind | Meaning |
|---|---|
| `input` | A deepKPI input the agent pulled: the pale-green input cell, its value hyperlinked to its provenance. `note` is optional and becomes the cell comment. |
| `tenk` | A value read from the 10-K text that overrides or stands in for deepKPI: the gold override cell, hyperlinked to its source. `note` is required and states why. |
| `formula` | A live formula in the syntax below. |
| `driver` | A forward driver: the red driver cell with its dashed box. `v` is a number or a formula string in the syntax below (a reference to the latest clean year, a program cost over `N+1` revenue, a long-run average). `note` is optional and becomes the cell comment; a link is optional and points at the filing a guided seed was read from. |
| `dash` | The text dash. |
| `zero` | A literal zero. |

**Links.** A cell's link is either `pvid`, the provenance id of the deepKPI point, as a
string (the `pvid` value in the provenance link deepKPI returns with it; the server
turns it back into that document-viewer link), or `url`, any other address, in practice
an SEC filing. Exactly one is required on `input` and `tenk`, because those cells are
always hyperlinked. A `driver` cell may carry one of the two or none. Neither is
accepted on `formula`, `dash` or `zero`.

**Values.** A numeric `v` is the stored value, at full source precision: money in
dollars, counts in ones, a percentage as a fraction (the units contract, Rule 1). The
tag decides how it is displayed.

### Formula syntax

A formula is a string that starts with `=`, in Excel syntax with one substitution:
every row number is written as a row key in braces. Columns are the fixed column
letters, in capitals.

```
=F{a}-F{b}
=SUM(F{first}:F{last})
=AVERAGE($F{a}:$H{a})
```

| Element | Meaning |
|---|---|
| `F{key}` | the cell of row `key` in column F. The key must be a row somewhere in the document, in any section. |
| `$F{key}` | the same cell, with the column anchored so that a fill does not shift it |
| `F{a}:F{b}` | a vertical range from row `a` to row `b`, both inclusive |
| `F{a}:H{a}` | a horizontal range over columns F to H of row `a` |
| functions, operators, constants | unchanged Excel syntax |

Only columns E to M are addressable.

**Fill.** A row's `fill` maps a column range to one formula written as it reads in the
first column of that range. The server fills it right under Excel's own rule for a
formula dragged across a row: in each later column every unanchored column letter
shifts by the distance from the first column, every `$`-anchored letter stays, and
every `{key}` resolves to its row.

| Written once, at the range's first column | Lands in the next column as |
|---|---|
| `"I:M": "=I{a}*I{b}"` | `=J{a}*J{b}` |
| `"F:H": "=F{a}/E{a}-1"` | `=G{a}/F{a}-1` |
| `"J:M": "=$I{a}"` | `=$I{a}` |
| `"E:M": "=SUM(E{first}:E{last})"` | `=SUM(F{first}:F{last})` |

This is how the stage files state a row's formula ("this column", "prior column"): it
is written once for the range, never once per year.

**Formula errors.** A bare row number, a sheet name, a defined name, or a column outside
E to M (including a letter a fill shifts past M) is `BAD_FORMULA`. A key no stage output
in the document lays is `UNRESOLVED_KEY`. A function the server cannot evaluate comes
back as a `#NAME?` entry in `cell_errors`. A circular reference comes back as error
entries in `cell_errors` for the cells of the cycle and the cells that read them, so an
empty `cell_errors` also means no circular reference.

### Projection rules

A projection rule states a driver seed once for the row. The server writes the cells.

```json
{"rule": "latest",  "note": "<comment>"}
{"rule": "runrate", "note": "<comment>"}
{"rule": "fixed", "value": 0, "note": "<comment>", "url": "<filing URL>"}
```

| Rule | `N+1` | `N+2` … `N+5` |
|---|---|---|
| `latest` | the first numeric value among the row's own `N`, `N−1`, `N−2` cells, else 0, as a live `ISNUMBER`-guarded formula | `= N+1` |
| `runrate` | the median of the row's own numeric `N−2` … `N` cells, 0 when none is numeric, as a live formula | `= N+1` |
| `fixed` | `value`: a number or a formula string in the syntax above (a guided midpoint, an issuer-normalized constant, a reference to the latest clean year, 0 for a one-off line, a program cost over `N+1` revenue) | `= N+1` |

- Every cell a rule fills is a `driver` cell. `note` becomes the comment on every one
  of them, `N+1` through `N+5`.
- A `pvid` or a `url` on the `fixed` rule links the `N+1` cell. `latest` and `runrate`
  take no link.
- A projection year given in `cells` wins over the rule; the later years still read
  `= N+1`, whatever `N+1` then holds.
- A row whose later years follow anything other than `N+1` (a rate that reverts at
  `N+2` and is held from there) carries no `projrule` and lays its five projection
  cells in `cells`: `N+1` as its stage file prescribes, an `input` cell for a seed
  taken from a reported period and a `driver` cell otherwise, and `N+2` through `N+5`
  as `driver` cells. A single guided figure shown for `N+1` only is one `driver` cell
  in `cells`, with no rule.

## Calling `render_model`

The tool renders the document, computes every formula, audits the result, and returns
the computed values, the findings and, when `file` is true and no formula is in error,
the file's download link.

### Input

The document's fields, plus two:

| Field | Notes |
|---|---|
| `filename` | The name the workbook is saved under, copied from `model.json`. Required on every call, unused when no file is produced. It ends in `.xlsx`. |
| `file` | Whether to produce the workbook file. `false`, or omitted, on every stage render except the last stage's. `true` on every render the last stage makes, working renders included, and on every later render of the whole document, because any of them may be the one delivered. A file is produced only for a document that holds a stage output in all five sections. No file is produced, and nothing is kept, when `file` is false or when `cell_errors` is not empty: a workbook with a formula error is never deliverable. |

### Output

```json
{
  "ok": true,
  "renderer_version": "<version>",
  "values": {"<key>": {"<fiscal year>": 0}},
  "cell_errors": [{"key": "<key>", "fy": "<fiscal year>", "error": "#DIV/0!"}],
  "flags": {"<flag>": false},
  "findings": [{"check": "<check>", "key": "<key>", "label": "<label>", "observed": "<observed>", "expected": "<expected>"}],
  "magnitude": "<one line of text>",
  "download": {"url": "<link>", "expires_at": "<timestamp>"}
}
```

The block shows each field's shape. A response never holds both a `cell_errors` entry
and `download`. The tool hands the object back as JSON text inside a field named
`result`; that text is the object described here.

| Field | Notes |
|---|---|
| `renderer_version` | The version of the server's renderer. It moves independently of the two versions the document carries. `BUILD_LOG.md` records it for the delivered render. |
| `values` | Every keyed row in sheet order, every year of the timeline, after the formulas are computed: a number, the text `"-"` for a dash, `null` for an empty cell, or the error text (`"#DIV/0!"`) for a cell in error. A computed number can carry floating-point residue, so a memo that foots may read as a value a hair off zero. Read a zero check as the audit does, never as exact equality: a difference under one stored unit is rounding, and the test is the absence of an `8 memo` finding. Check 8 reads a `(must = 0)` or `(must ≈ 0)` memo in the historical columns only, and skips a dash there; it never reads a dash as zero. A memo that is wrong only in the projection columns, or that holds only dashes, therefore raises no `8 memo` finding. |
| `cell_errors` | Every cell whose formula evaluates to an Excel error: `{key, fy, error}`, `fy` the fiscal year as a string. It must be empty before anything else is acted on, and it is always empty when `download` is present. |
| `flags` | The Lays-when flags `SKILL.md` defines, true or false, derived from the document by the server. They are never supplied. |
| `findings` | The audit's findings, one object each: `check`, the check's label; `key`, the row's key; `label`; `observed`; `expected`. The checks are defined in `SKILL.md`, Step 5.1, and `check` holds one of `1 tag`, `2 General`, `3 family`, `4 scale const`, `5 dimensional`, `7 presence`, `8 memo`, `9 margin`, `10 vocabulary`, `11 header` or `indent` (a label with leading whitespace). There is no sheet-row field; where a cell is named it is inside `observed`. A finding on a row that has no key (a header, a Notes line) or on no row at all (a row a stage file specifies that is not in its section, or a Lays-when value outside the vocabulary) carries `key: null`, and its `label` is the row's label, the first 40 characters of the Notes line as numbered on the sheet, or the stage file's path and line number. Row presence is checked for every path listed in `stages`, against the section its first folder names. |
| `magnitude` | Check 6, one line of text that names where `Total Revenue` of the last historical year sits on the rendered sheet (its sheet row and column) and gives its stored and its displayed value, to compare against the filing. The sheet row is there for reading the line only; nothing in the document or elsewhere in the response uses sheet row numbers. It is not a finding. Absent until that row exists. |
| `download` | Present only when `file` is true and `cell_errors` is empty: `url`, the link to the rendered file, and `expires_at`, the instant the link stops working, seven days after the render. The link needs no sign-in. Each render that produces a file gets its own link; a file is never shared between calls or users. Where the agent has a file system it fetches the file into the user's workspace under `filename` and reports the saved path; where it has none it gives the user the link and its expiry. |

Every finding is real at every stage of the build. Row presence is checked only for
the stage files listed in the document, and no stage file's `Lays when` condition
depends on a section built after it.

### Errors

A structural failure returns `ok: false` and an `errors` list, and nothing is rendered.
An error is `{code, message}`, plus `key` and `row` (the key of the row holding the
formula) where a key or a row is involved.

```json
{"ok": false, "errors": [{"code": "UNRESOLVED_KEY", "key": "<key>", "row": "<key>", "message": "<text>"}]}
```

| Code | Meaning |
|---|---|
| `SCHEMA` | The call does not match this file. The conditions: an unknown major `schema_version`; a row with `cells`, `fill` or `projrule` and no `key`; a missing link, or both links, on an `input` or `tenk` cell; a link on a `formula`, `dash` or `zero` cell; a link on a `latest` or `runrate` rule, or both links on a `fixed` rule; a `tenk` cell without `note`; `hist` and `proj` that are not four and five ascending years, nine consecutive; a `fye` entry missing for one of the nine years; a `cells` year or a `fill` column outside the timeline; a `fill` range that does not name both ends or whose last column comes before its first, or two ranges that overlap; a missing `filename`, or one that does not end in `.xlsx`; `file` set true on a document that lacks a stage output in any of the five sections; a row labeled `Notes` (a note is never a row: its text goes in the stage output's `notes`, and so does the text of each note-line row laid beneath that label); an empty `stages` list; a `stage` path listed twice, or one `stage` list whose paths do not share their first folder; any field this file does not define, on the document, a row, a cell or a rule. |
| `DUPLICATE_KEY` | Two rows share a key. |
| `UNRESOLVED_KEY` | A formula names a key that no stage output in the document lays. |
| `BAD_FORMULA` | A row number where a key belongs, a sheet name or a defined name, or a column outside E to M after any fill shift. |
| `UNKNOWN_STAGE` | A `stage` path is not a stage file of this skill at `plugin_version`. |
| `UNSUPPORTED_PLUGIN_VERSION` | The server does not hold that plugin version. The message lists the versions it does hold. |
| `INTERNAL` | The server failed while rendering. The call completed, so it is not a connection failure, and the same document fails the same way: it is not sent again unchanged. The message says what to do. |
