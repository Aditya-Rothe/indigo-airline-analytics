# IndiGo Domestic Airline Operations & Analytics

An interactive Power BI report exploring IndiGo's domestic passenger traffic, flight operations, passenger demand, and cargo performance. The report turns monthly operational statistics into executive-level KPIs and trends for the FY 2025–26 reporting period.

## Dashboard preview

### Executive overview

Passenger volumes, aircraft departures, passenger load factor, and cargo totals, with monthly passenger and departure trends.

![IndiGo executive dashboard](Dashboard/Dashboard_Screenshots/Indigo_Executive_dash.png)

### Operational performance

Aircraft hours and distance, monthly operational totals, passenger efficiency, and weight load factor.

![IndiGo operational dashboard](Dashboard/Dashboard_Screenshots/Indigo_Operational_dash.png)

### Growth and capacity

Passenger volume against load factor, month-over-month passenger growth, and passenger demand compared with available capacity.

![IndiGo growth dashboard](Dashboard/Dashboard_Screenshots/Indigo_growth_dash.png)

## Key figures

Figures below are the totals and KPI values shown in the report; displayed values are rounded.

| Metric | Dashboard value |
| --- | ---: |
| Passengers carried | 106.8M |
| Aircraft departures | 684.39K |
| Passenger load factor | 85.64% |
| Cargo carried | 357.64K tonnes |
| Aircraft hours | 1.22M |
| Aircraft distance | 600.81K thousand km |
| Weight load factor | 71.54% |
| Average monthly passengers | 8.90M |
| Average monthly departures | 57.03K |

The report highlights strong passenger demand across the year, with the highest monthly passenger traffic around 9.7M. Passenger load factor ranges from about 81.5% to 89.6% across the displayed months, while the operational page also makes aircraft utilization and cargo performance easy to compare.

## Report pages

- **Executive dashboard** — headline passenger, departure, load-factor, and cargo KPIs; monthly passenger and departure trends; cargo breakdown.
- **Operational dashboard** — aircraft hours and distance, monthly operations, passengers per departure, passenger efficiency, and weight load factor.
- **Growth dashboard** — monthly passenger volume and load factor, month-over-month passenger growth, and demand versus available seat capacity.

## Files

```text
.
├── Dashboard/
│   ├── Indigo Analysis.pbix
│   └── Dashboard_Screenshots/
│       ├── Indigo_Executive_dash.png
│       ├── Indigo_Operational_dash.png
│       └── Indigo_growth_dash.png
├── Dataset/
│   └── 5-11-Ops-Stats_Domestic.xlsx
└── README.md
```

## Data

The included Excel workbook contains the **Domestic Services** sheet, titled “Monthly Operational Statistics for FY 2025-26 on scheduled domestic services.” It includes monthly measures for:

- Aircraft departures, hours, and distance
- Passengers carried, passenger-kilometres, and available seat-kilometres
- Passenger load factor
- Freight, mail, and total cargo
- Tonne-kilometres and weight load factor

The dashboard visualizes the measures in the workbook and includes interactive report controls. Values and units follow the source workbook and report; for example, passenger-kilometres and aircraft distance are expressed in thousands.

## Open the report

1. Install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Open `Dashboard/Indigo Analysis.pbix`.
3. If Power BI prompts for the data source, point it to `Dataset/5-11-Ops-Stats_Domestic.xlsx` and refresh the report.
4. Use the report's filters and page navigation to explore the views.

## Tools

- Microsoft Power BI Desktop
- Microsoft Excel workbook as the source dataset

---

*This repository contains the Power BI report, its source workbook, and exported dashboard screenshots.*