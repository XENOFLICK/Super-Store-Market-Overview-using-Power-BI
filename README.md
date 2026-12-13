# Superstore Sales & Profitability Overview (Power BI)

## Project Overview
This project presents an interactive executive dashboard built in **Microsoft Power BI** to analyze retail sales, profitability, shipping efficiency, and customer segment performance using the Superstore dataset. The report provides high-level KPIs alongside multi-dimensional breakdowns to identify revenue drivers, high-performing regions, and loss-making sub-categories.

---

## Key Objectives
- **Executive Tracking:** Monitor overall business health through top-level KPIs (Sales, Profit, Profit Margin, Delivery Time, and Order Volume).
- **Trend Analysis:** Evaluate year-over-year growth across revenue and net profit.
- **Customer & Logistics Insights:** Understand revenue distribution across customer segments and shipping modes.
- **Regional & Product Performance:** Pinpoint top-performing states and identify sub-categories generating negative profit.

---

## Key Metrics & KPIs
- **Total Sales:** $2M
- **Total Profit:** $286K
- **Average Delivery Days:** 4.0 Days
- **Profit Margin:** 12.5%
- **Total Orders:** 5K

---

## Dashboard Visuals & Insights
1. **Sales and Profit Trend (by Year):** A combo chart tracking annual sales volume (columns) alongside profit trajectory (line) from 2014 to 2017, highlighting steady upward growth.
2. **Total Sales by Segment:** A donut chart illustrating revenue share across **Consumer (50.56%)**, **Corporate (30.74%)**, and **Home Office (18.7%)**.
3. **Sales and Profit Margin by State:** A horizontal clustered bar chart comparing state-level revenue against profit margins, led by California and New York.
4. **Total Profit by Sub-Category:** A horizontal bar chart ranking product sub-categories by profitability, spotlighting top earners (e.g., Copiers, Phones, Accessories) as well as negative-profit categories (e.g., Tables) for margin optimization.
5. **Total Sales by Ship Mode:** A column chart breaking down order revenue by delivery tier (**Standard Class**, **Second Class**, **First Class**, and **Same Day**), showing Standard Class as the primary shipping choice.
6. **Interactive Filtering:** Includes Year slicers (`Order Date. Year`) at the top for dynamic time-period filtering across all visuals.

---

## Tools & Technologies
- **Microsoft Power BI Desktop:** Data modeling, DAX measures, and interactive report design.
- **Power Query:** Data cleaning, transformation, and feature engineering (e.g., calculating `Delivery Days`).
- **DAX (Data Analysis Expressions):** Custom measures organized in a dedicated `_Measures` table (`Total Sales`, `Total Profit`, `Profit Margin`, `Total Orders`, `Avg Delivery Days`).

---

## How to Use
1. Download the `.pbix` file from this repository.
2. Open the file in **Power BI Desktop**.
3. Use the **Order Date (Year)** slicers at the top or click any data point on the charts to cross-filter the dashboard dynamically.
