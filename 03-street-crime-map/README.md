# 03 – Neighbourhood Street Crime Map  ⏱ ~1.5 hours

**Scenario:** Northshire Police's neighbourhood policing inspector is planning patrols for next quarter. She wants to know where crime is concentrated, which crime types are rising, and whether last year's patrol initiative worked.

**Objective:** Build an interactive crime map and trend report that ranks areas by **crime rate**, not just raw counts.

**Data:**
- `northshire-street.csv`: one row per crime, January 2024 to October 2026. It uses the **same column layout as the real data.police.uk street-level downloads**, so you can later swap in real data for your own force.
- `area_population.csv`: population for each area, for calculating rates

**Build:**
- A map visual (Azure Map or Map) plotting crimes by lat/long, with a slicer for crime type
- Crimes per 1,000 population by area (relate on `LSOA code`)
- Monthly trend by crime type, with YoY %
- Outcome breakdown: the share of crimes with "no suspect identified" (anti-social behaviour has no outcome, so exclude it)
- A ranking table: worst 5 areas for the selected crime type, using `RANKX`

**DAX to practise:**
```DAX
Crimes = COUNTROWS ( 'northshire-street' )
Crime Rate per 1k = DIVIDE ( [Crimes], SUM ( area_population[Population] ) ) * 1000
Area Rank = RANKX ( ALL ( area_population[LSOA name] ), [Crime Rate per 1k] )
```
Note: `Month` is text (`2025-09`). Convert it to a date in Power Query so time intelligence works.

**Stretch goal:** Download real data for your local force from data.police.uk and point the report at it.

<details><summary>Spoiler</summary>Shoplifting in Station Quarter roughly triples from September 2025, which you could frame as a new retail park opening. Millbrook has an anti-social behaviour spike every October and November (bonfire season). Violence in Riverside falls by about a third from April 2025, after extra patrols started. Crime overall is higher in summer.</details>
