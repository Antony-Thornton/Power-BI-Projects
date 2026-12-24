# 01 – Car Dealership Sales  ⏱ ~1.5 hours

**Scenario:** A dealer group in Yorkshire runs 4 branches. The Sales Director wants a monthly performance pack covering volume, profit, the switch to electric vehicles (EVs), and how each branch and salesperson is doing.

**Objective:** Build a 1–2 page report that answers three questions:
1. Which branches and salespeople make the most **profit**, as opposed to the most volume?
2. How fast is the **EV share** growing?
3. Is any branch buying sales with discounts?

**Data:** `sales.csv` is the fact table, with `models.csv` and `branches.csv` as dimension tables. It covers 2025 to November 2026.

**Build:**
- KPIs: Units, Revenue, Gross Profit, Margin %, Avg Days in Stock, Finance penetration %
- Monthly units, with the UK number-plate change months (March and September) visible
- EV share % trend by quarter, split by fuel type
- A branch and salesperson table with a margin heatmap
- New vs Used comparison

**DAX to practise:**
```DAX
Revenue = SUM ( sales[SalePrice] )
Gross Profit = [Revenue] - SUM ( sales[VehicleCost] ) + SUM ( sales[FinanceCommission] )
Margin % = DIVIDE ( [Gross Profit], [Revenue] )
EV Share % = DIVIDE ( CALCULATE ( COUNTROWS ( sales ), models[FuelType] = "Electric" ), COUNTROWS ( sales ) )
Units LY = CALCULATE ( COUNTROWS ( sales ), SAMEPERIODLASTYEAR ( 'Date'[Date] ) )
```
**Stretch goal:** Add a Top N salesperson slicer using `TOPN` with a what-if parameter.

<details><summary>Spoiler</summary>EV share rises from about 15% to about 36% of sales. Sales spike in March and September (plate-change months). The Hull branch's margin drops from April 2026 because of heavy discounting, and its customer ratings are also the lowest. Used EVs sell at a bigger discount than other used cars.</details>
