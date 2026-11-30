# Amazon Sales Data — Power BI Dashboard

**Author:** BUILA. A  
**Tool:** Microsoft Power BI Desktop

An interactive multi-page Power BI Desktop dashboard analyzing global Amazon sales performance across product categories, regional markets, shipping modes, countries, and states.

---

## Executive KPI Summary

| Metric | Value |
| :--- | :--- |
| **Total Sales** | `12.64M` |
| **Total Profit** | `1.47M` |
| **Total Quantity Sold** | `178K` |
| **Total Shipping Cost** | `1.35M` |
| **Countries Covered** | `147` |
| **States Covered** | `1,094` |
| **Cities Covered** | `3,636` |

---

## Dashboard Pages & Visuals

### Page 1 — Executive Overview (`AMAZON SALES DATA`)
Provides high-level KPI cards, interactive Market & Category slicers, and breakdowns across key business dimensions:
- **KPI Cards:** Sum of Quantity (`178K`), Sum of Sales (`12.64M`), Sum of Profit (`1.47M`), and Sum of Shipping Cost (`1.35M`).
- **Interactive Slicers:**
  - **Market:** Africa, APAC, Canada, EMEA, EU, LATAM, US
  - **Category:** Furniture, Office Supplies, Technology
- **Sum of Sales by Category (Pie Chart):**
  - **Technology:** `4.74M` (`37.53%`)
  - **Furniture:** `4.11M` (`32.52%`)
  - **Office Supplies:** `3.79M` (`29.96%`)
- **Sum of Sales by Market (Donut Chart):**
  - **APAC:** `3.59M` (`28.36%`)
  - **EU:** `2.94M` (`23.24%`)
  - **US:** `2.30M` (`18.17%`)
  - **LATAM:** `2.16M` (`17.12%`)
  - **EMEA:** `0.81M` (`6.3%`)
  - *(Plus Africa & Canada markets available via the Market slicer)*
- **Sum of Sales by Ship Mode (Area Chart):** Compares revenue across `Standard Class`, `Second Class`, `First Class`, and `Same Day`, with `Standard Class` driving the majority of sales.
- **Sum of Sales by Country (Bar & Top-5 Funnel Charts):** Highlights top-performing national markets led by the United States (`2.30M`), Australia (`0.93M`), France (`0.86M`), China (`0.70M`), and Germany (`0.63M`).

### Page 2 — Geographic & Order Volume Analysis
Focuses on geographic reach and country-level sales vs. order volume:
- **Geographic Reach Summary:** `1,094` States across `147` Countries and `3,636` Cities.
- **Sum of Sales and Count of ROW ID by Country:** Top 10 countries comparison (`United States`, `Australia`, `France`, `China`, `Germany`, `Mexico`, `India`, `United Kingdom`, `Indonesia`, `Brazil`).
- **Top 5 Countries Funnel:** Shows relative scale from the United States (`2.30M`, `100%`) down to Germany (`0.63M`, `27.4%`).

### Page 3 — State-Level Breakdown by Category
Interactive treemap and category selector for drilling into state/region performance:
- **Sum of Sales by State (Treemap):** Displays top-performing states when filtered (e.g., under **Technology**: `England`, `California`, `Ile-de-France`, `New York`, `New South Wales`).
- **Category Slicer:** Switch between `Furniture`, `Office Supplies`, and `Technology`.

---

## Key Insights

1. **Balanced Category Mix:** Revenue is fairly evenly distributed across the three categories, led by **Technology** (`37.53%`), followed by **Furniture** (`32.52%`) and **Office Supplies** (`29.96%`).
2. **APAC & EU Lead Regional Sales:** Together, **APAC** (`28.36%`) and **EU** (`23.24%`) generate over half of total global sales (`6.53M` combined).
3. **United States Dominates Country Revenue:** At `2.30M`, the United States more than doubles the second-largest country (**Australia** at `0.93M`), with **Germany** (`0.63M`) representing `27.4%` of the US total.
4. **Standard Class Shipping Preference:** `Standard Class` accounts for the largest share of sales across all shipping modes, tapering down through `Second Class`, `First Class`, and `Same Day`.

---

## Repository Structure

```text
amazon-sales-powerbi-dashboard/
├── assets/         # Dashboard screenshots / preview images (PNG/JPG)
├── data/           # Source dataset files (CSV / XLSX)
├── report/         # Power BI Desktop file (.pbix) and exported PDF
├── .gitignore
├── LICENSE
└── README.md
```

## Dashboard Screenshots

### Page 1 — Executive Overview
![Executive Overview](assets/page1.png)

### Page 2 — Geographic & Order Volume Analysis
![Geographic & Order Volume Analysis](assets/page2.png)

### Page 3 — State-Level Breakdown by Category
![State-Level Breakdown by Category](assets/page3.png)

---

## How to Use

1. Clone this repository:
   ```bash
   git clone https://github.com/Buila-2406/amazon-sales-powerbi-dashboard.git
   ```
2. Open the `.pbix` file in `report/` using **Microsoft Power BI Desktop** (Windows).
3. If adding your local `.pbix`, exported PDF, or screenshots later:
   - Place the Power BI file and PDF in `report/`
   - Place dashboard page screenshots in `assets/` and link them in this `README.md`
