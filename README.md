# GN Hearing and Amplifon: Public Financials Dashboard (2023–2026)

An independent Power BI analysis of GN Hearing and Amplifon, built entirely from public company reports, results presentations and regulatory filings.

**Live dashboard:** see the GitHub Pages site for this repository (`index.html`).

## Why this project

Amplifon, the world's largest hearing-care retailer, completed its acquisition of GN Hearing (ReSound, Beltone, Interton) on 30 November 2026. The two companies have reported their results in different ways: different currencies (DKK and EUR), different profit measures (divisional profit, EBITA, adjusted EBITDA), and no disclosure of sales between them. This dashboard rebuilds three years of quarterly results and shows where the KPIs line up and where they would need harmonising.

## What the dashboard shows

- Latest-quarter KPIs with prior-year comparison
- Quarterly revenue (stacked), organic growth and profit margins, Q1 2023 – Q3 2026
- Full-year growth bridge: organic, FX and M&A effects
- 2025 revenue by region for each company
- A pro forma check of the combined 2025 group against Amplifon's published figures
- A KPI harmonisation table: what each company means by each measure

## Data

| File | Contents |
| --- | --- |
| `data/GN_Amplifon_Public_Financials_2023-2026.xlsx` | 169 sourced data rows (FactPublic), a quarterly wide table, KPI definitions and a register of 31 source documents with links |
| `data/GN_Amplifon_PowerBI_Pack.xlsx` | The tables loaded into Power BI: Quarterly, Annual, Regions2025, ProForma2025, KPI_Definitions, Sources |

Every figure carries a source ID and a method:

- **Reported:** copied from the source document
- **Derived:** simple arithmetic shown in the file, e.g. Q4 = full year minus nine months

About 85% of figures come directly from company or regulatory documents. A few come from secondary sources (results summaries and news reports), and those are labelled.

## Method notes

- GN Hearing figures are converted from DKK at 7.46 per EUR (the krone is pegged to the euro under ERM II). This is an assumption, not a reported figure.
- Combined figures are a simple sum of the two companies. They are not a consolidation, because sales between GN Hearing and Amplifon are not disclosed.
- GN reported Hearing as a discontinued operation in 2026, with an EBITA measure. Earlier years use divisional profit, which excludes R&D and shared group costs.
- Amplifon switched from recurring EBITDA to adjusted EBITDA in 2025 and restated 2024.

## Key DAX patterns

- Latest-quarter and same-quarter-last-year measures that update automatically as new quarters are added
- Margins computed as summed profit divided by summed revenue, never as an average of percentages
- Organic growth shown only at single-quarter level (`HASONEVALUE`), since rates cannot be added

## Disclaimer

Independent analysis by Aniruddha Damle. Not affiliated with, endorsed by or prepared for GN Store Nord A/S or Amplifon S.p.A. Figures may differ from later restatements by the companies. Verify against the original sources before reuse.
