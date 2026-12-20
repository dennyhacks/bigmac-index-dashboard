# Big Mac Index: Data Cleaning and Dashboard

By Denny Mathew | [GitHub](https://github.com/dennyhacks) | [LinkedIn](https://www.linkedin.com/in/denny-mathew-/)

**[Open the live dashboard](https://dennyhacks.github.io/bigmac-index-dashboard/dashboard.html)**

A small data project on The Economist's Big Mac Index: where a Big Mac is cheap or expensive, and how that changed since 2000.

## What is in this folder
- `bigmac_analysis.ipynb`: cleaning, checks and analysis in pandas
- `bigmac_clean.csv`: the cleaned data (2,056 rows, 57 countries, 2000 to July 2026)
- `big-mac-full-index.csv`: the original data
- `dashboard_data.json` and `dashboard.html`: the data and page behind the interactive dashboard

## What I did
1. Loaded the data and renamed the columns so they are easy to read.
2. Checked it: no duplicate country and date rows, and the dollar price matches local price divided by the exchange rate in every row.
3. Found 254 rows with no GDP-adjusted values. I left them empty and used the raw index for the main charts.
4. Asked questions: cheapest and priciest countries, how many currencies are undervalued, how dollar prices changed since 2011, whether richer countries pay more, and which currencies are always undervalued.
5. Built the dashboard with Chart.js.

## Things to keep in mind
- Prices in dollars also move when exchange rates move, not only when burger costs move.
- Correlation between GDP per person and burger price is only about 0.3, so GDP is a weak predictor here.

## Data
The Economist, [big-mac-data](https://github.com/TheEconomist/big-mac-data), licensed CC BY 4.0.

## Run it
`pip install pandas numpy jupyter`, put `big-mac-full-index.csv` next to the notebook and run all cells.
