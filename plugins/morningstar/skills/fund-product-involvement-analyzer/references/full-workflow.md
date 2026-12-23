# Full workflow

Read this before running any analysis. It is the complete execution contract for the 10 steps SKILL.md outlines. Steps are numbered by topic, not by the order they run: step 6 (choose the areas) runs immediately after step 1, before holdings are pulled, so the user's area choice drives every later call. SKILL.md's outline already lists the steps in true execution order; the numbers below just let you jump to the right section.

### 1. Resolve the fund and check for a fund of funds
Use the id-lookup tool to get the Morningstar ID. If the name matches several share classes or funds, show the candidates and ask which one. Holdings are the same across share classes of one fund, but fees and returns are not, so the class matters for the financial snapshot.

Then call `morningstar-data-tool` once for the fund with the Fund of Funds datapoint (`OF00A`; re-resolve the ID with the id-lookup tool if the call errors). It returns Yes, No, or NA.
- **Yes:** do not run the involvement analysis on this fund, because it holds other funds, not companies. Pull its holdings (step 2) and list the underlying funds with their weights, leaving out cash-type rows with no Morningstar ID. Tell the user in a sentence or two that company-level involvement is available for the underlying funds, and ask whether they want to analyze one of them. If they choose one, treat it as a separate analysis: run the workflow again from step 1, using that fund's Morningstar ID from the holdings list. Never combine results across underlying funds or weight them by the fund of funds' allocations. If the user asks for the fund of funds' own returns, fees, or other financial figures, step 3 still applies.
- **No, NA, or no value returned:** continue. If most of the weight turns out to be other funds anyway, see "Handling problems."

Once the fund is resolved, settle the involvement areas as set out in step 6 before pulling holdings, so the user's choice drives every later call. If you also need to ask which share class, put both questions in the same message.

### 2. Pull holdings
Call the holdings tool for the top 25 holdings. Retrieve more only if the user asks, up to 100, which is the tool's maximum; if they ask for more than 100, explain that 100 is the limit. If the top 25 cover less than half of the fund's weight, say so in the coverage section and offer once to retrieve more. Record the weight of each holding and the total weight retrieved, because every later statement is only about that slice.

The holdings tool returns each holding's Morningstar ID, name, and weight, plus the holdings `as_of_date` and a `url` for the fund. It returns no SEDOL, ticker, or ISIN; step 5 gets these from the data tool. It returns the N largest holdings in descending order of weight, and N is at most 100. Always carry the `as_of_date` through to the report: every company-level result in this analysis is based on the holdings as of that date. The same issuer can appear more than once (for example, several share classes of one company); keep those lines separate for now and merge them in step 5.

Sustainalytics covers companies, so separate the holdings into:
- Operating-company equities: these go to Sustainalytics.
- Everything else (cash, government and corporate bonds, derivatives, other funds, unidentified securities, and any holding with no Morningstar ID): set aside, and count them as "not assessed" in the coverage section of the report.

### 3. Gather the financial snapshot
Keep it lean. It supports the involvement results and is not the main output. The default is:
- trailing returns, from `morningstar-portfolio-analysis-tool` with `fund_id` and `analysis_type` set to `trailing_returns`. One call returns the fund and the S&P 500 benchmark, with an `as_of_date`;
- the Morningstar Rating, prospectus net expense ratio, fund size, and fund size date, from the data tool in a single call, using the IDs in the datapoint table in SKILL.md.

Fetch more only if the user asks, for example sector, style, or risk statistics. The portfolio-analysis tool returns one slice per call, so every extra slice is another call. For any other datapoint, find the ID with the id-lookup tool instead of recalling it. If the user asked a narrower question, fetch less. Report each figure with the as-of date the tool returned.

Datapoints that do not apply to a fund come back absent, with no error. Report an absent datapoint as "not available for this fund," never as zero or "No."

### 4. Check entitlement
Call the entitlement tool once and confirm `Product Involvement Product Dataset` has `current_data` true. If it does not, stop the involvement half, tell the user which dataset is missing, and deliver the financial snapshot alone.

This is a one-time, dataset-level check: it tells you whether company involvement data is available at all for this session. It does not predict individual company results — later, an empty result for one specific company (step 7) means that company has no Sustainalytics coverage, not that entitlement failed. Don't treat the two as the same signal.

### 5. Map holdings to Sustainalytics companies
The holdings tool gives a name and Morningstar ID for each holding, and the Sustainalytics tool does not accept Morningstar IDs, so match on SEDOL first. A SEDOL identifies one exact listing, so it can't collide with another company that happens to share a ticker on a different exchange. A bare ticker can: it can resolve confidently to the wrong company, with no warning that anything went wrong.
1. Get the SEDOL (`EQDF3`) and the Ticker (`OS385`) for every equity holding from `morningstar-data-tool`, in one call for all holdings (split the call if it errors on size; re-resolve a datapoint ID with the id-lookup tool if it errors). Do not request ISINs from Morningstar: the ISIN datapoint returns "unsupported" for stocks. If the user supplies ISINs, use them in place of SEDOLs for those holdings.
2. Pass the SEDOLs to `sustainalytics_data_tool` in batches of at most 10 companies per call, requesting the Overall Product Involvement screening field (named and detailed in step 7) in the same call. The response lists the matched company name next to the data, so this saves a separate matching call. Map each result back to its holding through the `input` value.
3. Check that each returned company name is the holding's company before using any rows. Ignore legal-form and share-class wording when comparing (for example "Ltd", "AG", "SE", "PLC", "Inc", "Ordinary Shares", "Registered Shares", "Class A"); "Roche Holding AG Ordinary Shares new" and "Roche Holding AG" are the same company. Flag a real mismatch to the user, never accept it quietly, and discard its rows.
4. Fall back to the ticker only for holdings with no SEDOL, or whose SEDOL returned no match or a mismatch. If a numeric ticker with leading zeros returns no match, retry it once without the zeros (Hong Kong `00700` fails, while `700` resolves to Tencent). Do not strip zeros up front, because some markets' tickers match with them (Korean `005930` resolves to Samsung Electronics). On this path the name check in item 3 is mandatory, because a bare ticker can resolve to a different company. Do not qualify the ticker with the Morningstar exchange country code: Morningstar returns ISO codes such as `CHE`, which Sustainalytics does not recognize.
5. Use the company name only as a last resort, one holding per call — never batch name lookups, because one ambiguous name blocks the result for every holding in that call, not just its own. If several candidates come back, ask the user which company is meant. Never take the first candidate.
6. If none of these resolves the holding, report it as could not be matched.
7. Merge holdings that resolve to the same Sustainalytics entity ID (for example, several share classes of one issuer): sum their weights and treat them as one company.
8. Once you have entity IDs, reuse them rather than searching again. Retain each confirmed Sustainalytics entity ID with the matched company for the final report.

Report any holding that cannot be matched as "could not be matched to a Sustainalytics company." That is a matching outcome, not proof the company has no coverage.

### 6. Choose the areas
In short: if every area the user named maps to exactly one area, use them and confirm in one line; otherwise ask once — letting the user pick through whichever input capability this session has — before pulling any involvement data. The rest of this section covers each case in detail.

Read `references/product-involvement-areas.md`. It lists all 28 areas, maps the user's wording to single areas, and explains how to read the values. Choose each area on its own — never group areas by theme, and never let one word from the user expand into a set of areas.

**The user named specific areas.** If every area the user mentions maps to exactly one area under "Mapping the user's wording to areas" in the reference file (for example "thermal coal", "tobacco and gambling", "private prisons"), use exactly those areas and do not ask. Confirm them in one line, for example "Covering: Thermal Coal, Tobacco Products, Oil Sands", and continue.

**Otherwise, ask.** Ask the area question when the user gives only a fund or ticker, makes a broad request ("anything controversial", "product involvement for this fund"), or uses a word that does not map to exactly one area (for example "fossil fuels", "weapons", "coal", "sin stocks"). Ask it once, right after the fund is resolved, and pull no involvement data until the user answers.

**Let the user pick the areas rather than type them.** Use the first of these that this session's tools allow:

1. **Area picker form (preferred).** If an inline widget tool with an elicitation module is available (for example the Visualizer's `show_widget`, with `read_me` and module `elicitation`), load that module silently, then render the area picker in `references/area-picker.md`. Write one short sentence before the form, for example "Pick the areas to check for [fund name]'s top [N] holdings; the picker follows." After the widget call, write one short line ("Pick any areas, or use a shortcut.") and end your turn. Call no other tool until the answer arrives.
2. **Tappable choices.** If no widget tool is available but a tappable-choice tool is (for example `ask_user_input_v0`), it holds at most four options per question, so it cannot show 28 areas. Show the area selection list from the reference file in your message, then ask one single-select question, "How should I choose the areas?", with the options **Check all 28 areas** and **Show me what's flagged first**, and say in your message that they can type area names or codes instead. If the share class is also unresolved and has four or fewer candidates, add it as a second question in the same call.
3. **Text.** If neither tool is available, ask in text, using this template:

> Which product involvement areas should I check for [fund name]'s top [N] holdings? Reply with the area names, for example "thermal coal, tobacco, oil sands".
>
> [the list from "Area selection list" in the reference file]
>
> Or reply **Check all 28 areas**, or **Show me what's flagged first** to see which areas the holdings are involved in before choosing.

If it's unclear whether a session's tool actually qualifies as tier 1 (an elicitation-capable widget) or tier 2 (a tappable-choice tool), treat it as unavailable rather than guess at an unfamiliar tool's capabilities, and fall back to the next tier.

Never preselect areas in any of these. If the user's wording partly matched (for example they said "coal"), add one line before the picker or question noting the areas whose names contain that word ("Areas with 'coal' in the name: Thermal Coal, Metallurgical Coal"), and leave them unselected.

The share-class question from step 1, if it's still open, goes into this same picker or message — never a separate turn.

Reading the answer (from the form, a tapped option, or typed text):
- **Area names or codes:** use exactly those areas. Match names loosely ("tobacco" is Tobacco Products, "GMO" is Genetically Modified Plants & Seeds). If a typed name fits several areas or none, ask about that item only.
- **Check all 28 areas:** report every area each company is flagged in.
- **Show me what's flagged first:** run the screen in step 7, then list only the flagged areas, each with the number of companies flagged, and ask which to report on. Ask this follow-up the same way: as a multi-select tappable question if four or fewer areas are flagged, otherwise as the area picker showing only the flagged areas (each labelled with its company count), otherwise in text.
- **Both areas and a shortcut chosen:** the shortcut wins. Say so in one line, naming the areas that were set aside.
- **Form skipped:** treat it as **Show me what's flagged first**, the default that preselects nothing.

**The user's own exclusion policy decides the areas** (for example "check this against our exclusion list"): ask for the list of areas and any revenue thresholds in one question. With the area picker, add its thresholds field (see `references/area-picker.md`); otherwise show the area list so they can answer by name, and ask for thresholds in the same message.

### 7. Pull involvement
The initial analysis uses two data points per company and area: the screening field and, for revenue areas, the overall revenue percentage. Detail beyond these (type of involvement, ownership stakes, revenue sources, fiscal year, analyst assessment) is retrieved when the user asks for it, as described in step 8.

1. **Screen every matched company.** Fetch the "Overall Product Involvement" field (ID `171010103199`) for all matched companies, at most 10 per call, and confirm that the returned `udp_field_name` is "Overall Product Involvement". If the call fails or the name differs, find the current ID with the discovery tool and retry. The field returns a semicolon-separated list of two-letter area codes for each company, or "0" for none. It includes involvement through a significant ownership stake as well as direct involvement. Decode the codes with the reference file. This field alone decides whether a company is involved in an area.
2. **Get the revenue percentage for flagged revenue areas.** For each chosen area that is a revenue area, fetch its overall revenue percentage field (listed in the reference file) only for the companies the screen flags in that area. Use at most 10 companies per call and one area's field per call, and confirm that the returned field name starts with the expected area name. If a call fails on an unknown ID, the error names it; find the current ID with the discovery tool and continue. Never guess a replacement ID by modifying the digits of a known one — the numbering isn't sequential or predictable, and a guessed ID can silently return the wrong field.
3. **Binary areas** have no percentage. Report involvement only.

Read the values using the "Reading the values" section of the reference file. In particular, never report a binary area as a revenue figure, and never report "Not researched" or a missing row as no involvement.

Current rows carry no dates. Report the values as current and do not attach an as-of date to Sustainalytics data.

### 8. Organize the results by company
Present involvement company by company, as Sustainalytics reports it. Do not total, average, or weight involvement across holdings, and do not describe the fund as having an overall exposure to any area. A holding's weight in the fund is shown for context only.
- For each involved company, show its fund weight, the areas it is involved in (named using the reference file), for revenue areas the overall revenue percentage, and a "Further Details & Analyst Notes" link to its Global Access page, built from that company's confirmed Sustainalytics entity ID: `[Global Access](https://globalaccess.sustainalytics.com/#/ga/research/company/<entity-id>/productInvolvement)`. Show the company name as plain text. Substitute only the exact entity ID returned by Sustainalytics; never infer, alter, or add a link for an unmatched holding.
- Order companies by fund weight, largest first. If the user asked about one area, such as thermal coal, list only the companies involved in that area.
- Keep "involved at any level" separate from "involved above a meaningful revenue threshold." A flag alone can overstate a company's involvement. Show each company's percentage and let the user choose the threshold. If the user states a screen (for example "no tobacco over 5% of revenue"), apply it company by company and list the holdings that breach it.
- Revenue figures describe one company. Revenue counted in one area can also be counted in another (for example, Oil and Gas revenue includes Oil Sands, Shale Energy, and Arctic exploration revenue), so do not add revenue percentages across areas for a company.
- **Invite and answer follow-up questions about companies.** After presenting the results, invite the user to ask follow-up questions about any company's involvement. When they ask about a specific company's type of involvement, ownership stakes, whether a figure is reported or estimated, revenue sources, the fiscal year, or the analyst's assessment, answer from Sustainalytics data for that company. Use the entity ID you already retained, find the relevant field with `sustainalytics_data_discovery_tool`, and retrieve it with `sustainalytics_data_tool` for only the companies and areas the user asked about. Report it as Sustainalytics provides it, and offer the company's Global Access link for full detail. Do not answer these questions from memory.
- **Methodology questions go to the methodology docs.** When the user asks a follow-up about thresholds, revenue bands, what counts toward an area, how ownership stakes are treated, or how Sustainalytics assesses involvement, answer from `sustainalytics_methodology_docs_tool`. Call it with no arguments to see the document index, open the relevant document (for example `product-involvement-methodology` or `product-involvement-metric-guidelines`), and then the specific reference file. Answer from what the document says, cite the document by name, and do not answer from memory. Do not use the methodology to describe a particular company's involvement; get that from the company's Sustainalytics data.

### 9. Report
Use this structure unless the user asks for something else:

1. **Fund and coverage**: fund name and share class, the holdings as-of date, the number of holdings analyzed, stated plainly (for example, "the top 25 holdings"), the share of fund weight they represent, and how many holdings were matched to Sustainalytics, set aside as non-company securities, or could not be matched.
2. **Financial snapshot**: the figures from step 3, by source tool, with the as-of dates the tools returned.
3. **Product involvement by company**: one row per involved company, with these columns: Company · Fund weight · Areas involved · Overall revenue % (revenue areas only) · Further Details & Analyst Notes. Write the company name as plain text. In the last column, use the Global Access link template from step 8, with the exact confirmed entity ID. Add one line under the table inviting the user to ask follow-up questions about any company's involvement (type of involvement, ownership stakes, analyst assessment), and noting that questions about thresholds or methodology can be answered from the Sustainalytics methodology documents. Add one line naming the matched companies with no involvement in the areas covered, so the user can see they were checked.
4. **Flags and gaps**: name mismatches, unresolved holdings, companies where the percentage was unavailable, any screen breaches.
5. **Sources**: name the tool and dataset behind each section. Include the `url` that the Morningstar data tool returns as the source link for the figures it provides. The holdings tool also returns a `url` for the fund; include it as the source link for the holdings. Cite Sustainalytics results by tool and dataset name. The Global Access links in the "Further Details & Analyst Notes" column are the only derived URLs allowed: use only `https://globalaccess.sustainalytics.com/#/ga/research/company/<entity-id>/productInvolvement`, with a confirmed Sustainalytics entity ID. Never invent other URLs.

Lead with what answers the user's question, and say how many holdings the answer covers (for example, "Among [fund]'s top 25 holdings, ..."). If they asked about one area, such as thermal coal, do not bury it under a full table.

### 10. Offer an export
At the end of the report, offer once to export the results, for example as an Excel workbook. Do not create a file unless the user asks. If the user asked for a spreadsheet or file from the start, run the analysis and then export. When exporting, follow `references/export-schema.md`: export only what you already retrieved, make no new data calls, and add no totals or averages. If the environment cannot create files, give the tables in the reply as CSV.

## Coverage statements you must always make
These keep the analysis honest, because a top-N slice can look far more complete than it is:
- Results describe only the holdings analyzed, stated by number (for example, "the top 25 holdings"). Do not extrapolate to the rest of the fund.
- Never state or imply a fund-level total for any area (for example, "the fund has X% in tobacco").
- State the weight of the retrieved holdings and how many holdings were matched, set aside, or could not be matched.
- Always state the holdings as-of date returned by the holdings tool, in every report, so the user knows which holdings the company-level results describe. Sustainalytics current data carries no date, so do not attach the holdings date to it.
- Do not read absence of involvement as proof of none when a company has no Sustainalytics coverage.

## Handling problems
- Entitlement missing for the dataset: deliver the financial snapshot and explain what is missing.
- A field returns `not_entitled`: report it as an access gap, not as missing data.
- A tool is unreachable, errors, or is not connected in this session (distinct from a `not_entitled` response): do not retry silently or guess a result. Stop the step that tool supports, tell the user which tool failed and what that blocks, and deliver whatever sections do not depend on it (for example, the financial snapshot without the involvement screen).
- Most holdings could not be matched: tell the user the match rate and ask whether they can supply ISINs for the unmatched holdings, then retry those holdings by ISIN.
- Fund holds mostly bonds or other funds without being flagged as a fund of funds: say that company-level involvement is a poor fit. If the holdings are mostly other funds, list them and offer to analyze one underlying fund, as in step 1.
