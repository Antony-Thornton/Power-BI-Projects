<p align="center">
  <img src="Images/1b20f285-ac9b-40ee-ac99-7f1f83f165b8.png" alt="Yorkshire Motor Group" width="360">
</p>

# Car Dealership Sales – Power BI Report

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-measures-2B6CB0)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-00A6A6)
![Status](https://img.shields.io/badge/status-in%20progress-orange)

A sales and customer-retention report for **Yorkshire Motor Group**, a fictional dealer group with 4 branches (Leeds, Sheffield, York, Hull). It covers January 2025 to November 2026.

> All data is synthetic and was created for practice. The company, branches and people are fictional.

## The business problem

The Sales Director wants a monthly performance pack that answers four questions:

1. Which branches and salespeople make the most **profit**, as opposed to the most volume?
2. How fast is the **EV share** of sales growing?
3. Is any branch **buying sales with discounts**?
4. How well does the group **keep its customers**, through repeat purchases and returns for servicing?

## Dashboard

<!-- Save a screenshot as Images/overview.png, then delete this line and the closing arrow below to show it
![Overview](Images/overview.png)
-->

*Screenshots coming soon.*

## What I built

**Data model:** a star schema built in Power Query from CSV sources.

| Table | Type | Description |
|---|---|---|
| `sales` | Fact | ~5,000 vehicle sales: price, cost, finance type, days in stock, rating |
| `service_visits` | Fact | ~4,500 workshop visits: services, MOTs, repairs, tyres |
| `models` | Dimension | 12 models: make, body type, fuel type, list price |
| `branches` | Dimension | 4 branches |
| `customers` | Dimension | ~6,500 customers: age band, home town, customer since |
| `Date` | Dimension | Custom DAX calendar table (Year, Quarter, Month, Year-Month) |

**Key DAX measures**

```DAX
Revenue        = SUM ( sales[SalePrice] )
Gross Profit   = [Revenue] - SUM ( sales[VehicleCost] ) + SUM ( sales[FinanceCommission] )
Margin %       = DIVIDE ( [Gross Profit], [Revenue] )
EV Share %     = DIVIDE ( CALCULATE ( COUNTROWS ( sales ), 'models'[FuelType] = "Electric" ), COUNTROWS ( sales ) )
GP All Time    = CALCULATE ( [Gross Profit], REMOVEFILTERS ( 'Date' ), REMOVEFILTERS ( branches ) )

Top Branch Name =
VAR TopRow = TOPN ( 1, ALLSELECTED ( branches[Branch Name] ), [Gross Profit], DESC )
RETURN CONCATENATEX ( TopRow, branches[Branch Name], ", " )
```

**Report features**

- KPI tiles: All Time, This Year and Last Year gross profit, plus dynamic Top and Bottom Branch
- Profit over time by branch, profit and revenue by branch, monthly detail table
- Custom theme (`dealership-theme-v3.json`), branded background and logo
- Page navigation
- Customer retention analysis (in progress, see [RETENTION.md](RETENTION.md))

## Key findings

1. **EV share grew from ~15% to ~36%** of sales over two years.
2. **Leeds is the top branch** by gross profit (~31% of the group total).
3. **Hull is the weakest branch.** It has the lowest margin from April 2026, when heavy discounting started, the lowest customer ratings, and the lowest service retention (~53% vs ~70% at the other branches).
4. Sales **spike in March and September**, the UK number-plate change months.
5. **PCP buyers are the most loyal**, and **EV buyers return for servicing less often**. That's a long-term risk to aftersales revenue as EV share grows.

## Repository contents

```
├── README.md
├── RETENTION.md                  ← brief for the retention analysis page
├── dealership-theme*.json        ← Power BI report themes
├── Images/                       ← logo, backgrounds, screenshots
└── data/
    ├── Car Dealership Sales Example - Antony Thornton 2026.pbix
    ├── sales.csv, models.csv, branches.csv
    └── customers.csv, sale_customers.csv, service_visits.csv
```

## How to open

1. Download or clone this repo.
2. Open the `.pbix` in **Power BI Desktop** (free).
3. If prompted, go to **Transform data → Data source settings** and point the CSV sources to your local `data/` folder.

## Next steps

- [ ] Finish the retention page (cohort matrix)
- [ ] Add screenshots
- [ ] Margin heatmap by salesperson
