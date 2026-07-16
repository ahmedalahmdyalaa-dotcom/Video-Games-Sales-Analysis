#  Video Games Global Sales Analysis

A hands-on Power BI project analyzing historical global video game sales (40K+ titles across 81 platforms) using Maven Analytics dataset.

## What I Did in This Project:
* **Dimensional Modeling:** I split the messy flat table into a clean Star Schema. Created a `dim_game` table, removed duplicates, and generated a unique `game_id` (Index Column) to connect it with my fact table.
* **Data Cleaning (Power Query):** Cleaned up regional sales columns and replaced all `null` values with `0` so they don't break my DAX calculations.
* **DAX & Metrics:** Built dynamic measures to calculate total sales and regional market shares.

## Quick Insights from the Dashboard:
* **Total Market:** Global sales hit **$5.34B**, with North America leading the market (over 50% of total sales).
* **Top Platform:** PlayStation 2 (PS2) is the all-time king with **$876M** in sales, followed by Xbox 360.
* **Top Genre:** Sports and Action are the highest-grossing genres.
* **Top Game:** GTA V is the best-selling individual title in this dataset.

---
*Note: You can download my `.pbix` file above to check the data model and DAX formulas!*
