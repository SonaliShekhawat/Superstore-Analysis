
# Superstore-Analysis

Superstore-Analysis contains exploratory and report-ready analysis for the Superstore sales dataset. The repository stores raw and cleaned data along with final results produced from Power BI analysis. The goal is to provide a clear, reproducible reference for the sales and profit dashboards created for this dataset.

## Data source

- Dataset source: Kaggle (Superstore dataset)

## Tools and editor

- Data cleaning / ETL: Power Query (Power BI)
- Analysis & dashboarding: Power BI (Power BI Desktop)

## Repository structure

- `Raw Data/` — Original source files (CSV, Excel). Keep these read-only.
- `Clean Data/` — Cleaned and preprocessed datasets produced by Power Query.
- `Result/` — Final outputs: exported tables, images, or report artifacts from the Power BI dashboards.

## Project summary

This project performs sales and profit analysis across time, customer segments, product categories and sub-categories. It includes dashboards and visualizations created in Power BI that summarize trends, top contributors and segment-level performance.

Order count: 9,994

### Profit analysis

This dashboard provides a comprehensive analysis of profit and sales data.

- Profit by Year: The profit has shown a consistent upward trend from 2014 to 2017, reaching a high of $93K in 2017. The dashboard also shows a forecast for 2018 and 2019, with a continued increase in profit.

- Profit by Person: Anna Andreadi has the highest profit at $108K, followed by Chuck Magee at $92K. Kelly Williams has the lowest profit among the individuals listed.

- Profit by Category, Sub-Category, and Product: The "Technology" category is the most profitable, with "Phones" and "Copiers" being the top sub-categories. "Furniture" and "Office Supplies" are less profitable, with some sub-categories like "Tables" and "Bookcases" showing a negative profit.

- Profit by Segment: The "Home Office" segment is the most profitable, accounting for 46.83% of the total profit, followed by the "Corporate" segment at 32.12%.

### Sales analysis

This sales dashboard provides an overview of sales performance across different years, customer segments, and product categories.

- Overall Performance: The total order count is 9,994.

- Sales by Year: The "Sum of Sales by Year" graph shows a consistent upward trend in sales from 2014 to 2017, increasing from a low of $0.47M in 2015 to $0.73M in 2017. The graph also includes a projection for 2018 and 2019, indicating continued growth.

- Sales by Segment: The "Sales by Segment" donut chart reveals that the "Consumer" segment is the largest contributor to sales, accounting for $1.16M (50.56%) of the total. The "Corporate" segment follows with $0.71M (30.7%), and "Home Office" is the smallest segment at $0.43M (18.7%).

- Sales by Category and Sub-Category: The bar chart shows sales broken down by product category and sub-category.
	- Furniture: "Chairs" have the highest sales at $0.33M.
	- Office Supplies: "Storage" has the highest sales at $0.22M.
	- Technology: "Phones" have the highest sales at $0.33M.

## Reproducing or extending the analysis

Because the dashboards were created in Power BI, the primary artifact for reproduction is the Power BI report file (.pbix) and any Power Query transformations used to create the cleaned tables. To reproduce the results:

1. Open the Power BI Desktop report (if available) or re-import the raw CSV/Excel files from `Raw Data/`.
2. Re-run the Power Query transformations to produce the cleaned datasets in `Clean Data/`.
3. Refresh visuals and export any figures or tables into `Result/` as needed.

If you'd like this repository to also include reproducible Python notebooks or scripts (for example a minimal ETL in pandas), I can add a starter notebook and a `requirements.txt` that will read the raw data and produce a small sample figure in `Result/`.

## Notes & next steps

- If the `.pbix` files or any Power BI assets are missing from the repository, add them to a subfolder (for example `PowerBI/`) so others can open and interact with the dashboards.
- Optional: Add `requirements.txt` and a starter Jupyter notebook for Python-based reproducibility.
- Optional: add a brief `CONTRIBUTING.md` with data handling rules (e.g., do not overwrite `Raw Data/`).

## License

This repository includes a `LICENSE` file at the project root. Refer to it for license details.

## Contact

Repo owner: SonaliShekhawat
If you want me to add the Power BI report file, a starter notebook, or a `requirements.txt`, tell me which and I'll add it and validate it here.


