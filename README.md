# Pina Homes: August 2023 Sales Analysis and Excel Dashboard

An Excel project that shows how Pina Homes turned property leads into paying clients in August 2023, and what separated the leads who paid from those who did not.

**Author:** Ondopinamo Iyore James
**Tool:** Microsoft Excel (pivot tables, charts, slicers)
**Period covered:** 1 to 31 August 2023

![Dashboard](screenshots/dashboard.png)

*The dashboard shown here is filtered to Residential leads who inspected a property (86 leads, 25 prospects, 61 clients). See [How to Read the Dashboard](#how-to-read-the-dashboard).*

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Key Results at a Glance](#key-results-at-a-glance)
3. [Questions This Project Answers](#questions-this-project-answers)
4. [About the Data](#about-the-data)
5. [Workbook Structure](#workbook-structure)
6. [How to Read the Dashboard](#how-to-read-the-dashboard)
7. [Main Findings](#main-findings)
8. [Recommendations](#recommendations)
9. [Limitations](#limitations)
10. [Skills Shown](#skills-shown)
11. [Folder Contents](#folder-contents)

---

## Project Overview

Pina Homes sells **residential, commercial and industrial** property to clients in **Lagos and Rivers** through **six sales executives**.

This project takes one month of lead records and answers a simple question: **how many leads became paying clients, and why?** The results are shown in a one-page Excel dashboard that managers can filter with a click.

## Key Results at a Glance

| Measure | Result |
|---|---|
| Total leads | 225 |
| Total clients (paid) | 100 |
| Total prospects (not yet paid) | 125 |
| **Overall conversion rate** | **44.4%** |
| Leads who inspected a property | 171 (76.0%) |
| Conversion: inspected vs not inspected | 55.0% vs 11.1% |
| Best segment | Residential leads who inspected: 61 of 86 paid (70.9%) |
| Weakest segment | Industrial: 0 of 22 paid |
| Conversion by state | Lagos 50.8%, Rivers 35.5% |
| Conversion by gender | Male 72.3%, Female 21.8% |

**Main lesson:** the sale is won at the inspection. Leads who view a property pay five times as often as those who do not.

## Questions This Project Answers

1. How many leads did the company receive, and how many became clients?
2. How does each sales executive perform?
3. Does the property type (Residential, Commercial, Industrial) affect sales?
4. Does inspecting a property make a lead more likely to pay?
5. Do results differ by client gender or by state?
6. How did sales move week by week?

## About the Data

The data is in the **Data** sheet of the workbook. It has **225 rows**, one per lead, and every field is filled in. No Client ID is repeated.

| Column | What it records |
|---|---|
| Client ID | Unique number for each lead (1 to 225) |
| Client Gender | Female or Male |
| Sales Person | Ahmed, Chioma, Chukwudi, Funmi, Ngozi or Olumide |
| Date Given | Date recorded for the lead (1 to 31 August 2023) |
| Sales | Paid or Not Paid |
| State | Lagos or Rivers |
| Product | Residential, Commercial or Industrial |
| Inspection | Whether the lead inspected a property (Yes or No) |
| Week of Month | Week 1 (1 to 5 Aug), Week 2 (6 to 12), Week 3 (13 to 19), Week 4 (20 to 26), Week 5 (27 to 31) |

**Simple meanings of the terms used:**

- **Lead:** every person in the data (225).
- **Client:** a lead who has paid (100).
- **Prospect:** a lead who has not paid yet (125).
- **Conversion rate:** clients divided by leads, as a percentage.

**Data preparation:** the data needed no cleaning. There are no missing values, no duplicate IDs, and every date is inside August 2023. The column headers have extra spaces at the end (for example `Sales Person `), which are worth removing to avoid lookup errors.

## Workbook Structure

The **Data** sheet feeds the pivot tables. The pivot tables feed the charts. The charts and slicers sit together on the **Dashboard** sheet.

| Sheet | What it does |
|---|---|
| Data | The 225 lead records, the source for every figure |
| Conversion Rate | Paid vs Not Paid counts, and the helper table behind the gauge |
| Sales Person | Leads, clients and conversion for each executive |
| Client Gender | Leads, clients and conversion for female and male clients |
| Inspection | Leads, clients and conversion for inspected and not inspected leads |
| Product | Leads, clients and conversion for each property type |
| State | Leads, clients and conversion for Lagos and Rivers |
| Week Of Month | Leads and clients for each week |
| Secondary Hypothesis | Shows how each executive's leads split by gender, week, product, inspection and state |
| Dashboard | The one-page report with all charts, cards and slicers |

The workbook has **22 charts**.

## How to Read the Dashboard

| Area | What it shows |
|---|---|
| Top cards | Total Leads, Total Prospects, Total Clients |
| Gauge (top left) | Overall conversion rate (44.4%), which does not change when you filter |
| Executive charts (left) | Clients vs leads, and conversion rate, for each executive |
| Gender panel | Paid, leads and conversion rate for female and male clients |
| Product panel | Paid, leads and conversion rate for each property type |
| Inspection panel | Conversion for leads who inspected and those who did not |
| State panel | Conversion rate for Lagos and Rivers |
| Weekly panels | Weekly clients vs prospects, and clients vs leads |
| Slicers | Buttons for executive, gender, product and inspection that filter every chart |

**Using the slicers:** click a button (for example, *Residential*) to filter the whole page. Click it again to clear the filter.

**About the screenshot:** it is a *filtered* view, so it shows 86 leads, 25 prospects and 61 clients instead of the full-month 225, 125 and 100. The numbers match the Residential leads who inspected exactly.

**Known points to check:** under this filter, the Product panel shows 61 paid of 86 leads next to both Industrial and Commercial and 0 next to Residential, and the Yet To Inspect panel repeats the Inspected figures. These look like labels or links pointing at the wrong field and should be corrected before the dashboard is shared.

## Main Findings

**1. Inspection is the gate to a sale.**

| Inspected? | Paid | Not paid | Leads | Conversion |
|---|---|---|---|---|
| Yes | 94 | 77 | 171 | 55.0% |
| No | 6 | 48 | 54 | 11.1% |

**2. Residential sells best. Industrial did not sell at all.**

| Property type | Leads | Clients | Conversion |
|---|---|---|---|
| Residential | 99 | 64 | 64.6% |
| Commercial | 104 | 36 | 34.6% |
| Industrial | 22 | 0 | 0.0% |

**3. Results differ widely by sales executive.**

| Executive | Leads | Clients | Conversion | Leads who inspected |
|---|---|---|---|---|
| Ngozi | 21 | 15 | 71.4% | 95.2% |
| Funmi | 49 | 28 | 57.1% | 87.8% |
| Chukwudi | 43 | 18 | 41.9% | 72.1% |
| Chioma | 48 | 20 | 41.7% | 64.6% |
| Olumide | 42 | 14 | 33.3% | 78.6% |
| Ahmed | 22 | 5 | 22.7% | 59.1% |

- Executives whose leads inspect more tend to convert more.
- **Lead mix matters.** Ahmed's leads were 12 Commercial, 9 Industrial and only 1 Residential. All 21 of Olumide's Rivers leads were Commercial, and none paid, while other executives closed 31 of 48 Commercial leads in Rivers.

**4. Lagos sells Residential. Rivers sells Commercial.**

| State and property | Leads | Clients | Conversion |
|---|---|---|---|
| Lagos, Residential | 81 | 62 | 76.5% |
| Lagos, Commercial | 35 | 5 | 14.3% |
| Rivers, Commercial | 69 | 31 | 44.9% |
| Rivers, Residential | 18 | 2 | 11.1% |

Lagos Residential alone produced 62 of the 100 clients.

**5. Male leads convert far more than female leads, in every product.**

| Client gender | Leads | Clients | Conversion |
|---|---|---|---|
| Female | 124 | 27 | 21.8% |
| Male | 101 | 73 | 72.3% |

The data shows this gap but cannot explain it.

**6. Conversion slipped through the month.**

| Week | Leads | Clients | Conversion |
|---|---|---|---|
| Week 1 | 29 | 15 | 51.7% |
| Week 2 | 53 | 23 | 43.4% |
| Week 3 | 52 | 24 | 46.2% |
| Week 4 | 44 | 19 | 43.2% |
| Week 5 | 47 | 19 | 40.4% |

Weeks 1 and 5 have five days, and the others have seven, so compare rates, not raw counts.

## Recommendations

| # | What to do | Why |
|---|---|---|
| 1 | Follow up the 77 leads who inspected but have not paid | They have already seen a property and are the nearest sales |
| 2 | Book an inspection for every new lead within a set time | Only 6 of 54 leads who did not inspect paid |
| 3 | Match leads to the executives and states where they convert best | Lagos Residential converts at 76.5% |
| 4 | Review Olumide's 21 Rivers Commercial leads | 0 of 21 paid, but others closed 31 of 48 |
| 5 | Review the Industrial offer | 0 of 22 paid, and 20 of 22 did not inspect |
| 6 | Find out why female leads convert less | 21.8% against 72.3% |
| 7 | Share how Ngozi and Funmi get leads to inspect | Their inspection rates are 95.2% and 87.8% |
| 8 | Plan extra capacity for the end of the month | Week 5 had the most leads per day and the lowest conversion |
| 9 | Fix the dashboard cards and record more fields (sale value, lead source, date paid) | Some cards repeat figures, and the data has no money values |

## Limitations

- **One month only.** There is no trend across months.
- **No money values.** The data says only Paid or Not Paid, so revenue and profit were not measured.
- **Not Paid does not mean lost.** Some prospects may still pay.
- **Small groups.** Several results rest on few leads (Ngozi 21, Ahmed 22, Industrial 22), so treat them as signs to investigate.
- **Links, not causes.** The data shows what goes together, not why.
- **Lead allocation is unknown.** The workbook does not say how leads were given to executives.

## Skills Shown

- Organising and checking data in Excel
- Pivot tables and calculated conversion rates
- Charts, gauges and slicers on a single dashboard
- Finding patterns across segments
- Turning findings into practical recommendations

## Folder Contents

```
pina-homes-sales-analysis/
│
├── README.md
├── IYORES_Excel_Project.xlsx            # the workbook (Data, pivot sheets, Dashboard)
├── Pina_Homes_August_2023_sales_report.docx   # the full written report
└── screenshots/
    └── dashboard.png                    # the dashboard image
```
