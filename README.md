# BMW Sales & Revenue Performance (2010–2024)

Interactive single-page Power BI dashboard analyzing BMW sales and revenue performance (2010–2024) across models, regions, colors, transmission types, and sales classifications, featuring custom DAX measures and dynamic sidebar slicers.

## Dashboard Preview
![BMW Sales Dashboard](Screenshot%20(1826).png)

## Key KPIs
- **Total Revenue:** $19T
- **Total Units:** 253M
- **Top Model:** 7 Series
- **Avg Price:** $75K

## Visual Breakdown
- **Total Revenue by Year:** Line chart tracking annual revenue movement from 2010 to 2024.
- **Total Revenue by Region:** Column chart comparing revenue across global regions.
- **Total Units by Model:** Horizontal bar chart ranking models by unit volume.
- **Total Revenue by Sales Classification:** Donut chart showing revenue distribution across `High` and `Low` classifications.
- **Total Units by Model and Transmission:** Clustered column chart comparing unit sales across models and transmission types.
- **Interactive Slicers:** Sidebar slicers (`Model`, `Color`, `Region`) for dynamic cross-filtering.

## Tools & DAX
- **Tool:** Power BI Desktop
- **Core Measures:** `Total Revenue` (`SUMX` of `Price_USD` * `Sales_Volume`), `Total Units` (`SUM` of `Sales_Volume`), `Avg Price` (`AVERAGE` of `Price_USD`), and insight/band measures.
