# Product Involvement areas

Sustainalytics Product Involvement covers 28 areas. The initial analysis uses two data points: the screening field, which says whether a company is involved in each area, and, for revenue areas, the area's overall revenue percentage. Other company details (types of involvement, ownership stakes, revenue sources, fiscal years, and analyst notes) are retrieved when the user asks follow-up questions (see step 8 of SKILL.md). They are also on the company's Global Access Product Involvement page, linked in the report's "Further Details & Analyst Notes" column. Questions about thresholds, revenue bands, or definitions are answered from `sustainalytics_methodology_docs_tool`, not from this file.

`https://globalaccess.sustainalytics.com/#/ga/research/company/<entity-id>/productInvolvement`

## The screening field

"Overall Product Involvement" (ID `171010103199`) returns one semicolon-separated list of two-letter area codes per company, for example `MC;OG`. A value of "0" means no involvement in any area. It covers all 28 areas in one call and includes involvement through a significant ownership stake as well as direct involvement. Confirm that the returned `udp_field_name` is "Overall Product Involvement".

If a returned code is not in the table below, Sustainalytics may have added an area since this file was written. Tell the user the code is new and unrecognized, and point them to the company's Global Access page. Do not guess its meaning.

## Areas

Level type: **revenue** areas have an overall revenue percentage, reported as a share of the company's total revenue. **Binary** areas report only whether the company is involved, with no percentage.

| Code | Area | Level type | Overall revenue % field |
|---|---|---|---|
| AB | Abortion | Binary | — |
| AC | Arctic Oil & Gas Exploration | Revenue | 171027151199 |
| AE | Adult Entertainment | Revenue | 171214161199 |
| AL | Alcoholic Beverages | Revenue | 171011211199 |
| AT | Animal Testing | Binary | — |
| CB | Cannabis | Revenue | 171116241199 |
| CO | Contraceptives | Binary | — |
| CW | Controversial Weapons | Binary | — |
| FA | Small Arms | Revenue | 171013301199 |
| FL | Fur & Specialty Leather | Revenue | 171014181199 |
| GB | Gambling | Revenue | 171015211199 |
| GM | Genetically Modified Plants & Seeds | Revenue | 171016181199 |
| MC | Military Contracting | Revenue | 171017211199 |
| ML | Metallurgical Coal | Revenue | 171029214099 |
| NP | Nuclear Power | Revenue | 171018211199 |
| OG | Oil and Gas | Revenue | 171114331199 |
| OS | Oil Sands | Revenue | 171026151199 |
| PE | Pesticides | Revenue | 171019181199 |
| PL | Predatory Lending | Revenue | 171023151199 |
| PM | Palm Oil | Revenue | 171021151199 |
| PP | Pork Products | Revenue | 171022211199 |
| PS | Private Prisons | Revenue | 171028331199 |
| RC | Riot Control | Binary | — |
| SC | Human Embryonic Stem Cell & Fetal Tissue | Binary | — |
| SE | Shale Energy | Revenue | 171113151199 |
| TC | Thermal Coal | Revenue | 171025211199 |
| TP | Tobacco Products | Revenue | 171020211199 |
| WM | Whale Meat | Revenue | 171115151199 |

Each revenue field's catalog name is "<area> Overall-Revenue Percentage". A few catalog names differ slightly from the area names above: "Nuclear" (Nuclear Power), "Oil & Gas" (Oil and Gas), "Fur and Specialty Leather", and "Genetically Modified Plants and Seeds". Treat these as matches when checking returned field names.

Several codes are not what the name suggests: `FA` is Small Arms, `SC` is human embryonic stem cells, `PM` is Palm Oil, `PS` is Private Prisons, and `ML` is Metallurgical Coal (`MC` is Military Contracting).

## Area selection list

Use this list, in this order, whenever you ask the user to choose areas. Areas are alphabetical and listed one by one, with no numbers. The code in brackets lets the user answer by code too.

- Abortion (AB)
- Adult Entertainment (AE)
- Alcoholic Beverages (AL)
- Animal Testing (AT)
- Arctic Oil & Gas Exploration (AC)
- Cannabis (CB)
- Contraceptives (CO)
- Controversial Weapons (CW)
- Fur & Specialty Leather (FL)
- Gambling (GB)
- Genetically Modified Plants & Seeds (GM)
- Human Embryonic Stem Cell & Fetal Tissue (SC)
- Metallurgical Coal (ML)
- Military Contracting (MC)
- Nuclear Power (NP)
- Oil and Gas (OG)
- Oil Sands (OS)
- Palm Oil (PM)
- Pesticides (PE)
- Pork Products (PP)
- Predatory Lending (PL)
- Private Prisons (PS)
- Riot Control (RC)
- Shale Energy (SE)
- Small Arms (FA)
- Thermal Coal (TC)
- Tobacco Products (TP)
- Whale Meat (WM)

## Mapping the user's wording to areas

Every area is chosen on its own. Map a user's word to an area only when it means exactly one area; never map a word to a set of areas. Use the area names above, and these common alternatives:

| The user says | Area |
|---|---|
| alcohol, beer, wine, spirits | AL Alcoholic Beverages |
| abortion | AB Abortion |
| adult content, pornography | AE Adult Entertainment |
| arctic drilling | AC Arctic Oil & Gas Exploration |
| cluster munitions, landmines, nuclear weapons, chemical or biological weapons | CW Controversial Weapons |
| firearms, guns, small arms | FA Small Arms |
| fracking, shale | SE Shale Energy |
| GMO, GM crops | GM Genetically Modified Plants & Seeds |
| defense contractors, military contracts | MC Military Contracting |
| nuclear, nuclear energy | NP Nuclear Power |
| tar sands | OS Oil Sands |
| payday loans, subprime lending | PL Predatory Lending |
| prisons, private detention | PS Private Prisons |
| stem cells, fetal tissue | SC Human Embryonic Stem Cell & Fetal Tissue |
| tobacco, cigarettes, vaping | TP Tobacco Products |
| casinos, betting, gaming | GB Gambling |
| coking coal, steelmaking coal | ML Metallurgical Coal |
| power-generation coal | TC Thermal Coal |

Words that cover several areas (for example "fossil fuels", "coal", "weapons", "defense", "energy", "sin stocks", "vice", "ESG", "controversial") do not map to any area. Ask the area question in step 6 instead, and do not preselect areas for them.

## Reading the values

- **Involved or not.** The screening field decides it. An area code in a company's list means involved; its absence means the company was researched and not found to be involved in that area. A screening value of "0" means no involvement in any area.
- **No involvement versus no data.** If the screening field returns no row for a company, report "No data" for that company, never no involvement. If the revenue percentage field returns no row or "Not researched" for a flagged company, report the company as involved with "percentage not available".
- **Percentage of 0 on a flagged area.** The overall revenue percentage counts direct revenue only. A company can be flagged with a percentage of 0, for example when its involvement comes through an ownership stake. Report it as "Involved (no direct revenue share)" and offer to retrieve the type of involvement for that company. Do not guess the type of involvement.
- **Binary areas.** Report only that the company is involved. Never report a revenue figure for them.
- **Overlapping revenue.** Revenue counted in one area can also be counted in another. Oil and Gas revenue includes Arctic, Shale, and Oil Sands revenue, and Military Contracting includes Small Arms. Never add revenue percentages across areas for a company.
- **Dates.** Current Product Involvement rows carry no dates. Do not attach a date to them.
