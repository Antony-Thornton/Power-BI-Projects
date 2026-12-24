# 04 – Emergency Response Times  ⏱ ~1.5 hours

**Scenario:** The Chief Superintendent has to report to the Police and Crime Commissioner on how often response targets are met. One sector's figures have reportedly slipped.

**Objective:** Measure attendance against targets by grade, sector, shift and time of day. Find where and when performance is failing.

**Data:**
- `incidents.csv`: 8,000 incidents (Jan–Nov 2026), with call source, call-answer time, grade, sector, minutes to arrival, shift and outcome
- `response_targets.csv`: arrival targets for Grade 1 (15 minutes urban / 20 minutes rural) and Grade 2 (60 minutes). Relate the two tables on **Grade + AreaType** by building a key column.

**Build:**
- KPIs: Incidents, Grade 1 % in target, Grade 2 % in target, Median arrival minutes, 999 calls answered within 10 seconds %
- Monthly % in target by sector (small multiples or line chart)
- **Heatmap** of demand and arrival time by hour × weekday (matrix with conditional formatting)
- Call-source mix (999 / 101 / Online) and 101 answer times
- Drill-through to an incident detail page

**DAX to practise:**
```DAX
Target Key = incidents[Grade] & "|" & incidents[AreaType]      -- calculated column (same in targets)
In Target = IF ( incidents[MinutesToArrival] <= RELATED ( response_targets[TargetMinutes] ), 1, 0 )
% In Target = DIVIDE ( SUM ( incidents[In Target] ), COUNTROWS ( FILTER ( incidents, NOT ISBLANK ( RELATED ( response_targets[TargetMinutes] ) ) ) ) )
Median Arrival = MEDIAN ( incidents[MinutesToArrival] )
```
Explain in your README why the **median** is a better measure than the mean for response times.

<details><summary>Spoiler</summary>The rural sectors are behind the urban ones, but Moorland's performance collapses from July: % in target falls from about 70% to about 40%, which points to a staffing change. Demand peaks in the evenings, and early weekend mornings have the slowest arrivals. The 101 line takes far longer to answer than 999.</details>
