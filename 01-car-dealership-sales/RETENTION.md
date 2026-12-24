# Add-on – Customer Retention  ⏱ ~1.5 hours

**Scenario:** New-car margins are thin, so the Aftersales Director wants to know how well the group **keeps** customers. Do buyers come back for servicing, and do they buy their next car with us?

**Objective:** Add a *Customer Retention* page that answers these questions:
1. What % of sales come from **returning customers**?
2. What % of buyers come back for a **service within 13 months** of purchase?
3. Which branches, fuel types and finance types retain customers best, and which retain them worst?
4. How many customers have **lapsed**, meaning no visit or purchase in 12 months?

## Data (in `data/`)

| File | Description |
|---|---|
| `customers.csv` | 6,454 customers: age band, home town, `CustomerSince` (first relationship with the group, which can be years before 2025), home branch, marketing opt-in |
| `sale_customers.csv` | `SaleID` → `CustomerID` for every sale |
| `service_visits.csv` | 4,489 workshop visits, Jan 2025 – Nov 2026: customer, branch, date, visit type (Annual service, MOT, Repair, Tyres, Warranty work), spend |

## Model steps

1. **Power Query → Merge Queries:** merge `sale_customers` into `sales` on `SaleID` and expand `CustomerID`. This is the Power BI equivalent of a Qlik ApplyMap or join. Then right-click `sale_customers` and untick **Enable load**, so it doesn't load as a separate table.
2. Create these relationships:
   - `customers[CustomerID]` 1→* `sales[CustomerID]`
   - `customers[CustomerID]` 1→* `service_visits[CustomerID]`
   - `branches[BranchID]` 1→* `service_visits[BranchID]`
   - `Date[Date]` 1→* `service_visits[VisitDate]`

## Calculated columns (on `sales`)

```DAX
Customer Type =
IF ( RELATED ( customers[CustomerSince] ) < sales[SaleDate], "Returning", "New" )
```

```DAX
Returned For Service =
VAR Cust = sales[CustomerID]
VAR Sold = sales[SaleDate]
RETURN
    IF (
        COUNTROWS (
            FILTER ( service_visits,
                service_visits[CustomerID] = Cust
                    && service_visits[VisitDate] > Sold
                    && service_visits[VisitDate] <= Sold + 395 ) ) > 0,
        1, 0 )
```

```DAX
Service Eligible =
-- only count sales old enough to have had a 13-month window
IF ( sales[SaleDate] <= MAX ( service_visits[VisitDate] ) - 395, 1, 0 )
```

## Measures

```DAX
Returning Customer % =
DIVIDE ( CALCULATE ( COUNTROWS ( sales ), sales[Customer Type] = "Returning" ), COUNTROWS ( sales ) )
```

```DAX
Service Retention % =
DIVIDE (
    CALCULATE ( SUM ( sales[Returned For Service] ), sales[Service Eligible] = 1 ),
    CALCULATE ( COUNTROWS ( sales ), sales[Service Eligible] = 1 ) )
```

```DAX
Active Customers =
DISTINCTCOUNT ( service_visits[CustomerID] )
```

```DAX
Last Activity = -- calculated column on customers
MAX (
    CALCULATE ( MAX ( sales[SaleDate] ) ),
    CALCULATE ( MAX ( service_visits[VisitDate] ) ) )
```

```DAX
Lapsed Customers =
VAR Cutoff = MAX ( service_visits[VisitDate] ) - 365
RETURN COUNTROWS ( FILTER ( customers, customers[Last Activity] < Cutoff ) )
```

```DAX
Aftersales Revenue = SUM ( service_visits[Spend] )
```

```DAX
Avg Visits per Customer = DIVIDE ( COUNTROWS ( service_visits ), [Active Customers] )
```

## Suggested visuals

- KPI tiles: Returning Customer %, Service Retention %, Aftersales Revenue, Lapsed Customers
- Service Retention % by **Branch**, **Fuel Type** and **Finance Type** (three small bar charts)
- New vs Returning sales over time (stacked column by `Year-Month`)
- Aftersales revenue by visit type (donut or bar)
- **Stretch goal:** a cohort matrix with purchase month on the rows and months since purchase on the columns, showing the % of buyers who have come back

## Why this matters

Retention metrics turn a sales dashboard into a **customer** dashboard. In interviews you can talk about lifetime value, aftersales profit, and the fact that winning a new customer costs more than keeping an existing one.

<details><summary>Spoiler</summary>

- Around 30% of sales come from returning customers, but **Hull is at about 19%**.
- Service retention is about 70% for Leeds, Sheffield and York, but only **about 53% at Hull**. Combined with Hull's discounting and low ratings, that adds up to a clear story.
- **PCP buyers retain best** (about 72%) and **cash buyers retain worst** (about 57%). PCP keeps customers tied to the dealer.
- **EV buyers come back for servicing less** (about 58% vs 70% for petrol), because EVs need less maintenance. That's a long-term risk to aftersales revenue as EV share grows.
</details>
