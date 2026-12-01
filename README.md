# Retail Sales Analysis (Superstore Dataset 2014–2017)

An end-to-end exploratory data analysis (EDA) and time-series project analyzing 9,994 retail orders across the United States to identify revenue drivers, profitable categories, customer segments, and seasonal trends.

## Key Business Insights
- **Diversified Revenue:** Technology (36.28%), Furniture (32.10%), and Office Supplies (31.62%) contribute almost evenly to total sales ($2.26M).
- **Profitability vs. Sales:** Technology sub-categories (*Copiers* and *Phones*) drive the highest profits, whereas *Tables* and *Bookcases* generate net losses despite high revenue.
- **Impact of Discounting:** Orders discounted at **30% or higher** disproportionately account for negative-profit transactions.
- **Regional & Geographic Leaders:** **California** and **New York** lead state revenues, while the **West** is the most profitable region overall.
- **Seasonality & Growth:** Sales consistently spike in **Q4 (November/December)** and dip in **January/February**, with steady year-over-year top-line growth from 2014 to 2017.

## Tech Stack & Techniques Used
- **Python 3** (Google Colab)
- **NumPy:** Vectorized calculations (`np.where`, broadcasting, array aggregations).
- **Pandas:** Data cleaning (`fillna`, `to_datetime`), multi-level `groupby()`, `pivot_table()`, boolean indexing, and `query()`.
- **Time-Series Analysis:** `DatetimeIndex` resampling (`ME`, `QE`, `YE`), 30-day rolling averages, cumulative revenue (`cumsum`), and month-over-month percentage growth (`pct_change`).

## Project Structure
- `Retail_Sales_Analysis.ipynb` — Complete Jupyter/Colab notebook with code, outputs, and business takeaways.
- `Superstore (2).csv` — Raw dataset (optional to upload if sharing publicly).
