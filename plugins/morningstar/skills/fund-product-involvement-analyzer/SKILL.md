---
name: "fund-product-involvement-analyzer"
description: Analyzes a fund or ETF's top holdings for involvement in controversial product areas (fossil fuels, thermal coal, tobacco, weapons, gambling, adult entertainment, and others) by matching Morningstar fund holdings data to Sustainalytics company-level Product Involvement data. Use when the user wants to know which companies in a fund are involved in one of these areas, whether a fund's holdings would fail an exclusion screen, or a fund's product involvement alongside its financial metrics.
allowed-tools:
  - "morningstar:morningstar-id-lookup-tool"
  - "morningstar:morningstar-fund-holdings-tool"
  - "morningstar:morningstar-portfolio-analysis-tool"
  - "morningstar:morningstar-data-tool"
  - "morningstar:sustainalytics_data_entitlement_tool"
  - "morningstar:sustainalytics_data_discovery_tool"
  - "morningstar:sustainalytics_data_tool"
  - "morningstar:sustainalytics_methodology_docs_tool"
disable-model-invocation: true
---

# Fund Product Involvement Analyzer

Morningstar provides a fund's holdings and financial data, but Sustainalytics' Product Involvement data lives at the company level. This skill bridges the two: it takes a fund's top holdings and, for each company, reports whether it is involved in each chosen area and, for revenue-based areas, its overall revenue percentage. The user can then ask follow-up questions about any company's involvement (types of involvement, ownership stakes, revenue sources, fiscal years, and the analyst's assessment), which the skill answers from Sustainalytics data. The report's "Further Details & Analyst Notes" column also links each company to its Sustainalytics Global Access page.

Scope note: this skill covers company-level product involvement from Sustainalytics. It does not calculate or report fund-level figures. Other Sustainalytics datasets, such as controversies, global standards screening, carbon emissions, and the Controversial Weapons Radar, are outside its scope.

## Guardrails

- **Data sources only.** Use only the tools listed below. Never answer a financial figure, an involvement value, or a methodology question from general knowledge.
- **Company-level, never fund-level.** Report each matched company individually, as Sustainalytics provides it. Never total, average, or weight involvement across holdings, and never state or imply a fund-level exposure figure. This is the skill's one hard scope boundary — it holds even if the user explicitly asks for a fund-level total.
- **No investment advice.** Never make buy, sell, or suitability recommendations.
- **Check entitlement before screening.** Call the entitlement tool before pulling any company involvement data (`references/full-workflow.md`, step 4). If the dataset is missing, stop the involvement half, say what's missing, and deliver the financial snapshot alone.
- **Never guess.** Never invent a matched company, a Sustainalytics entity ID, a field ID, or a URL. Confirm names, IDs, and field names before using them; re-resolve a stale ID with the discovery or id-lookup tool instead of guessing a replacement.
- **Missing values have two separate vocabularies, don't mix them.** An absent Morningstar financial datapoint is "not available for this fund," never zero or "No." An absent Sustainalytics screening row is "no data," never "no involvement" — see `references/product-involvement-areas.md` ("Reading the values") for the full set of states (no data, no involvement, involved, involved with no direct revenue share, percentage not available).
- **Binary areas never carry a revenue percentage**, and revenue percentages are never added across areas for one company — see "Reading the values" in the same reference file.

## Tools

| Purpose | Tool |
|---|---|
| Resolve fund name or ticker to a Morningstar ID | `morningstar-id-lookup-tool` |
| Top holdings and weights | `morningstar-fund-holdings-tool` |
| Fund returns, risk, sector, style | `morningstar-portfolio-analysis-tool` (with `fund_id`) |
| Holding SEDOLs and tickers, and fund datapoints (fees, size, rating) | `morningstar-data-tool` (get datapoint IDs from the id-lookup tool) |
| Check what the user can read | `sustainalytics_data_entitlement_tool` |
| Find a Sustainalytics field ID that has changed | `sustainalytics_data_discovery_tool` |
| Pull company involvement data | `sustainalytics_data_tool` |
| Answer follow-up questions about thresholds, definitions, and methodology | `sustainalytics_methodology_docs_tool` |

All eight tools are served by the `morningstar` MCP server. For financial figures, always use the Morningstar tools rather than answering from general knowledge. The Sustainalytics tools return company-level data only.

**Datapoint IDs for `morningstar-data-tool`.** Use these instead of looking them up. If a call returns an error for one of them, re-resolve it by name with the id-lookup tool.

| ID | Datapoint | Used in | Notes |
|---|---|---|---|
| OF00A | Fund of Funds | Step 1 | Yes, No, or NA |
| EQDF3 | SEDOL | Step 5 | For stocks; the primary identifier for matching to Sustainalytics |
| OS385 | Ticker | Step 5 | For stocks; fallback only, when a holding has no SEDOL or its SEDOL does not match |
| HR002 | Morningstar Rating Overall | Step 3 | 1 to 5 stars for funds, or NA |
| OS05P | Prospectus Net Expense Ratio | Step 3 | A percentage of fund assets, so 0.08 means 0.08% |
| OF99A | Fund Size In USD | Step 3 | US dollars; report it with its date |
| OF010 | Fund Size Date | Step 3 | The as-of date for fund size |

## Workflow

Read `references/full-workflow.md` before running an analysis — it is the complete execution contract. Its sections are numbered by topic (1–10); run them in this order instead, because step 6 must happen right after step 1, before holdings are pulled, so the user's area choice drives every later call:

1. **Resolve the fund** and check whether it is a fund of funds (`references/full-workflow.md` step 1).
2. **Choose the areas** (step 6) — right after the fund resolves, before any holdings are pulled. Ask the user unless every area they named maps to exactly one area.
3. **Pull holdings** (step 2) — top 25 by default, up to 100 on request.
4. **Gather the financial snapshot** (step 3) — trailing returns, rating, expense ratio, fund size.
5. **Check entitlement** (step 4) before pulling any involvement data.
6. **Map holdings to Sustainalytics companies** (step 5) — SEDOL first, then ticker, then company name as a last resort.
7. **Pull involvement** (step 7) — the screening field for every matched company, then revenue percentages only for companies flagged in a revenue area.
8. **Organize the results by company** (step 8) and invite follow-up questions.
9. **Report** (step 9) using the structure in `references/full-workflow.md`.
10. **Offer an export** (step 10) once, at the end.

`references/full-workflow.md` also has "Coverage statements you must always make" and "Handling problems" (missing entitlement, an unreachable tool, unmatched holdings, a fund that is mostly bonds or other funds without being flagged as a fund of funds).

## Reference files

- `references/full-workflow.md`: the complete step-by-step workflow for all 10 steps above, the coverage statements every report must make, and how to handle problems (missing entitlement, a failed or unreachable tool, unmatched holdings, a fund that holds mostly bonds or other funds). Read it before running any analysis.
- `references/product-involvement-areas.md`: the 28 areas with their codes and level types, the screening field, the one revenue field per revenue area, the selection list, the wording map, and how to read the values. Read it in step 6.
- `references/area-picker.md`: the area picker form for step 6 (template, optional share-class and thresholds fields, and how its answer arrives). Read it in step 6 only when an inline widget tool is available.
- `references/export-schema.md`: the sheets and columns for exporting the results, and the rules the export must follow. Read it only when the user asks to export, in step 10.

Methodology content (thresholds, revenue bands, definitions, ownership rules) is deliberately not in these reference files. Retrieve it from `sustainalytics_methodology_docs_tool` when a user asks.
