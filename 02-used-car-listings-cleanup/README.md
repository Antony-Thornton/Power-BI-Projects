# 02 – Used Car Listings Cleanup (Power Query)  ⏱ ~1–2 hours

**Scenario:** A car-price comparison start-up has scraped 1,200 used-car listings from 4 dealers. The export is a mess. Clean it up and build a pricing report.

**Objective:** Use repeatable Power Query steps to turn `listings_export.txt` into a clean table. Then answer: *How does price fall with age and mileage, by make?*

**Problems to fix:**
- The file is **pipe-delimited** (`|`), not comma-separated
- `Vehicle` holds make and model together. Split them, and fix inconsistent make names (`VW`, `V.W.`, `Toyta`, `Vauxhal`, `ford`…)
- Mileage comes in mixed formats: `48166`, `37.1k`, `45,000 miles`, `52,000mi`, and some values **in km** that need converting to miles
- Price comes in mixed formats: `£10.8k`, `GBP 7,402.55`, `9450`, and `POA`, which should become null
- Inconsistent text in Fuel (`petrol`, `Diesel `), Gearbox (`M`, `Auto`, `manual`) and Colour
- `Year` contains `unknown`
- Three different date formats in `Listed`
- **Duplicate listings**
- Merge with `make_lookup.csv` to add each make's parent group and country

**Build:**
- Clean `Listings` table → Age (years), Price per 1,000 miles
- Scatter chart of Price vs Mileage, coloured by make
- Average price by make and by age (line chart)
- A data-quality card: rows in, duplicates removed, nulls

**Show your work:** Screenshot the Applied Steps pane, with clear step names. A custom column using `Text.Contains` / `if … then` for the units is a good thing to show reviewers.

<details><summary>Spoiler</summary>About 4% of rows are duplicates. BMW holds the highest price but loses value fastest in cash terms. Vauxhall is the cheapest make at every age.</details>
