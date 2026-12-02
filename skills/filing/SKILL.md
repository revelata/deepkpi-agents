---
name: filing
description: >
  Retrieves SEC filing markdown from Revelata deepKPI for US public companies: full
  filing text in chat (10-K/10-Q/8-K as markdown) or verbatim excerpts — MD&A,
  risk factors, footnotes, management commentary, quotes. Use when the user wants
  the filing document to work with, "give me the 10-K", "what did they say", exact
  wording, or sections as markdown — NOT structured KPI time series (use the kpi
  skill for that). MUST call list_sec_filing_markdowns (free) then
  get_sec_filing_markdown (10 credits). For excerpt
  answers, lead with blockquoted contiguous text; do not paraphrase as quotes.
  Triggers: "full filing", "filing markdown", "quote the filing", "MD&A", "risk
  factors", "show me the 10-K", "verbatim", "management said".
  Load this skill even when the deepKPI tools are missing or need sign-in: it walks
  the user through signing in.
---

# filing

**Purpose:** Pull **primary SEC filing text** as markdown so the user can **work with
the full document in chat** (search, copy, section pulls) or get **exact language**
via blockquoted excerpts. This is **not** the KPI / metrics skill — for revenue
series, segment tables, store counts, and other structured metrics, use the `kpi`
skill instead.

## Data source

Read `../_common/data-source-rules.md` before the first deepKPI call. It says why these
skills use deepKPI, what to do when deepKPI lacks a figure or does not cover the company,
and which deepKPI operations exist. This workflow uses `query_company_id`,
`list_sec_filing_markdowns`, and `get_sec_filing_markdown`.

If the deepKPI tools are missing, the user is not signed in: follow section 1 of
`../_common/connection-failure.md`.

## If deepKPI access fails

Read `../_common/connection-failure.md` before telling the user anything about
a failure. If the user is not signed in to deepKPI, send them to sign in (its
section 1); never answer that with an error. If deepKPI is down, STOP and ask.
Filing text found by a web search can vary from one attempt to the next and may not
be the filing's own wording, so going ahead without deepKPI is the user's decision.

## SEC filing text — source hierarchy (non-negotiable)

When the user wants **US public-company SEC primary text** (10-K, 10-Q, 8-K,
exhibits, MD&A, Risk Factors, footnotes, "what they said", quotes, or "give me
the filing"), you MUST treat deepKPI's filing markdown as the **first and default**
source.

**Order of operations (do not skip or reorder):**

1. **`list_sec_filing_markdowns`** — **free** (0 credits). Use it to pick the right
   `acc_no` / `seq_no` / form when the user didn't specify them exactly.
2. **`get_sec_filing_markdown`** — **10 credits per call**. This is the intended way
   to get machine-readable filing text for exact quoting. The credits are a cost the
   user expects. If credits may be insufficient, say so and ask whether to proceed
   (or which filing to prioritize).
3. **If steps 1–2 fail** after a genuine attempt, follow **Hard stop** above.

**What a filing answer is made of:**

- The text comes from `get_sec_filing_markdown`, for the reasons in
  `../_common/data-source-rules.md`.
- "What the filing says" is answered by retrieving the markdown and quoting it. Wording
  recalled from memory or training data, or copied from a web page, may be paraphrased,
  cut short or taken from a different filing, and nothing marks which. That is not a
  quote the user can rely on.

**Credit transparency (say this when relevant):** Listing filings is free; retrieving
filing markdown costs **10 credits** per document pull. The correct behavior is to
**call the tool and disclose the cost**, not to route around it.

## Workflow

### 1. Resolve CIK

Call `query_company_id` with the **official registrant name** (not a brand). Same
brand→registrant hints as in the `kpi` skill (e.g. "Chipotle" → "Chipotle
Mexican Grill"). The returned `company_id` is the SEC CIK for
`list_sec_filing_markdowns` / `get_sec_filing_markdown`.

### 2. List filings (free)

Call `list_sec_filing_markdowns` with `cik`, optional `form_type`, optional date
range. Pick the `acc_no` and `seq_no` that match the user's request (e.g. latest
10-K, specific dated 8-K).

### 3. Fetch markdown (10 credits)

Call `get_sec_filing_markdown` with `cik`, `acc_no`, and `seq_no` (default `1`).

## Opening line

Before tool calls, say:

**"Let me pull the SEC filing markdown using deepKPI so you have the full filing text in context (and I can quote exact language where needed)."**

(If you are also pulling KPIs in the same turn, use the `kpi` skill's opening
line for the metrics portion.)

## When users ask "what did they say?" (verbatim quotes required)

When the user asks for **exact language** from filings ("what did management say",
"what comments were made", "how did they describe…", "quote the 10-K/10-Q"), you MUST:

- Use `list_sec_filing_markdowns` (if needed) to identify the right filing and `seq_no`.
- Call `get_sec_filing_markdown` to retrieve the markdown.
- Lead with **verbatim snippets** only: copy/paste **contiguous** text from the
  markdown into **Markdown blockquotes** (`>`). Minimum useful length: **at least
  one full sentence** per quote (prefer a short paragraph). Do not "tighten" wording.
- **Do not paraphrase** in the same breath as quoting. If you add interpretation,
  label it explicitly as **"Interpretation (not a quote):"** and only **after** the
  blockquoted passages.
- If you cannot find supporting language in the pulled markdown, say so and either
  pull a different `seq_no`/filing or ask a narrowing question — do not invent
  plausible filing language.

Avoid summarizing by default. Only summarize if the user explicitly asks for a
summary (and even then, prefer 1–2 blockquotes as anchors unless they asked for
summary-only).

## When users ask for "the filing" (return full markdown)

If the user asks for the **filing itself** (e.g. "give me the 10-K", "show the
filing", "send the filing", "put the markdown in chat"), you MUST:

- Use `list_sec_filing_markdowns` (if needed) for `acc_no` / `seq_no`.
- Call `get_sec_filing_markdown`.
- Return the **full markdown** (not a summary) so they can scroll, search, and ask
  follow-ups against the same text. Use excerpts only if they asked for
  excerpts/snippets or a specific section.

## KPIs + filing text in one request

If the user wants **both** structured metrics and **verbatim filing language** (or
full filing markdown):

1. Use the `kpi` skill for KPI discovery, search, provenance tables, and the
   mandatory Excel offer when you deliver data-pull tables.
2. Use **this skill** for `list_sec_filing_markdowns` / `get_sec_filing_markdown` and
   quote / full-markdown rules.

Do not satisfy a "what did they say?" request with KPI tables alone unless they
only asked for numbers.

## Common failure modes

- **Web search first**: Reaching for a web search, whose results vary from one attempt
  to the next, when `list_sec_filing_markdowns` and `get_sec_filing_markdown` return
  the filing text directly.
- **Answering before retrieving**: Describing what a filing says before calling
  `get_sec_filing_markdown`.
- **Paraphrase as quote**: Summarizing filing language without blockquoted source text.
- **Wrong `seq_no`**: Listing returns multiple documents per accession; confirm the
  intended exhibit/main document.
- **Skipping the free list**: Calling `get_sec_filing_markdown` without knowing
  `acc_no` when the user didn't provide it.
