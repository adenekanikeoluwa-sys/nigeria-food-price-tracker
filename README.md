# Nigeria Food Price Tracker

A Python analysis of monthly food prices in Nigeria from 2007 to 2026, using market-level data from the World Bank's Real-Time Food Prices (RTFP) dataset.

## Project question

How have the prices of four staple foods (rice, beans, yam and millet) changed in Nigeria over time, and which ones rose the most?

## Data

- **Source:** World Bank Microdata Library, *Monthly food price estimates by product and market*, Nigeria: https://microdata.worldbank.org/catalog/4503
- **Coverage:** 74 markets in 18 states, monthly, January 2007 to November 2026
- **Original file:** `NGA_RTFP_mkt_2007_2026-11-17.csv` (17,686 rows, 137 columns)

The original CSV is not included in this repo because of its size. To run the notebook, download the file from the link above and save it in the same folder as `food_price_analysis.ipynb`.

The original file has one row per market per month, with a column for each food item. Many market-months have no price for a given food. This project keeps the four staples and reshapes the data into one row per market, month and commodity.

## Method

1. Loaded the CSV with pandas.
2. Converted the price date to a date type and tidied the market and state names.
3. Kept rice, beans, yam and millet, and reshaped the data to long format.
4. Removed empty prices and duplicate rows. This left 12,106 prices: rice (2,706), beans (2,263), yam (3,352) and millet (3,785).
5. Saved the cleaned data to `data/cleaned_food_prices.csv`.
6. Calculated monthly averages across markets, and yearly averages for each commodity.
7. Compared average prices in 2020 and 2025.

## Findings

- Food prices rose sharply from around 2023 onward, with the steepest increases in 2024 and 2025.
- Rice had the highest average price for most of the period, and millet had the lowest.
- Between 2020 and 2025, average prices changed by:
  - Yam: 430%
  - Beans: 411%
  - Rice: 266%
  - Millet: 263%
- Yam and beans rose the most. Rice and millet rose by a similar amount, the smallest increases of the four.

## Charts

![Monthly food prices in Nigeria](charts/price_trends.png)

![Change in average prices, 2020 to 2025](charts/price_change_2020_2025.png)

- `charts/price_trends.png`: monthly average prices for the four staples, 2007 to 2026
- `charts/price_change_2020_2025.png`: percentage change in average prices, 2020 to 2025

## Limitations

- Each average uses only the markets that reported prices in that month or year, so the mix of markets can change from one period to the next.
- Many market-months have no price for a given food, so some months rest on very few observations.
- Prices are in Nigerian naira. The dataset documentation explains the exact units and how the prices were collected.
- The 2020 to 2025 comparison is a rough two-year comparison, not a full trend estimate.

## Project files

- `food_price_analysis.ipynb`: the Jupyter notebook with all the code
- `data/cleaned_food_prices.csv`: the cleaned price data (12,106 rows)
- `charts/`: saved charts
- `README.md`: this file

## Tools

Python, pandas, matplotlib, Jupyter Notebook

## Author

Ikeoluwa Adenekan
