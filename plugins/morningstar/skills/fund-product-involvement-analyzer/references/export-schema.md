# Exporting the results

Read this file only when the user asks to export the results. The export contains what the analysis already retrieved, in a structure that keeps every coverage and date statement from the report.

## Rules

- **Export only what you already retrieved.** Make no new data calls to fill the export. If something the user wants was not retrieved, say so. If it is an involvement detail (type of involvement, ownership, revenue source, fiscal year, or analyst narrative), offer to retrieve it first as a follow-up question for the companies they care about, then export what was retrieved.
- **No totals or averages.** Do not add a total row, a sum of weights, or a weighted average to any sheet. The user can calculate them from the columns.
- **Keep the report's rules.** Never report a missing row or "Not researched" as no involvement, and never show a revenue figure for a binary area.
- **Create the file with whatever spreadsheet or file-creation capability the environment provides.** Prefer an Excel workbook (.xlsx). If the environment cannot create files, give each sheet in the reply as a CSV block and say which sheet it is.

## Workbook

Name the file `<fund ticker or short name>-product-involvement-<holdings as-of date>.xlsx`.

Give every sheet a header row, keep weights and percentages as numbers (state the unit in the header, for example "Fund weight (%)"). Freeze the header row and turn on filters. Do not merge cells.

### Sheet 1: Notes

One row per item, as a two-column list (Item, Value):
- Fund name and share class
- Holdings as-of date (from the holdings tool)
- Date of export
- Holdings retrieved, and the share of fund weight they represent
- Number of holdings matched to Sustainalytics, set aside as non-company securities, and could not be matched
- Areas covered
- Sources: the tools and datasets used, with the `url` values the holdings tool and the Morningstar data tool returned (never invent a URL)
- Data attribution: "Product involvement data: Sustainalytics. Holdings and financial data: Morningstar."
- Further detail: "Full detail on each company's involvement is available on its Sustainalytics Global Access page (linked in the "Further Details & Analyst Notes" column of the Companies sheet). Thresholds and methodology are described in the Sustainalytics Product Involvement methodology documents."
- Limitations: results describe the retrieved holdings only; the export contains no fund-level totals; Sustainalytics current data carries no date; "No involvement" means the company was researched and nothing was found, and "No data" means the field returned no row

### Sheet 2: Companies

One row per matched company and area where the company is involved. Columns:
Holding name (Morningstar) · Matched company (Sustainalytics) · Identifier used (SEDOL, ticker, ISIN, or name) · Fund weight (%) · Area code · Area · Status · Overall revenue (%) · Further Details & Analyst Notes

The Further Details & Analyst Notes column holds the Global Access link `https://globalaccess.sustainalytics.com/#/ga/research/company/<entity-id>/productInvolvement`, using the exact confirmed Sustainalytics entity ID. Leave it blank for any company without a confirmed entity ID.

Status is one of: Involved, Involved (no direct revenue share), No involvement in areas covered, No data. Leave Overall revenue (%) blank for binary areas and where the percentage was not available; do not fill blanks with zero.

Add one row for each matched company with no involvement in the areas covered, with the area columns left blank and Status set to "No involvement in areas covered".

Where a company's share classes were merged, show the summed fund weight and name all the holding names in the Holding name column.

### Sheet 3: Not assessed

One row per holding that was not analyzed. Columns:
Holding name · Fund weight (%) · Reason (non-company security, no Morningstar ID, could not be matched, name mismatch not resolved) · Note

### Optional sheet

Include this only if the corresponding step ran:
- **Financial snapshot:** Metric · Value · Source tool · Period or date, if the tool returned one.
