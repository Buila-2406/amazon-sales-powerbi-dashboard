# Data — Source Dataset

This folder contains the raw source data used to build the **Amazon Sales Data Power BI Dashboard**.

---

## File

| File | Format | Size |
|:---|:---|:---|
| `global-superstore.xlsx` | Microsoft Excel Workbook (.xlsx) | ~6.0 MB |

---

## Dataset Overview

**Global Superstore** is a widely-used retail analytics dataset representing a fictional global e-commerce store (similar to Amazon) that sells products across **7 markets**, **147 countries**, and **3 product categories** over a 4-year period.

| Property | Value |
|:---|:---|
| **Date Range** | 1 January 2011 — 30 December 2014 |
| **Total Orders** | 51,290 |
| **Countries Covered** | 147 |
| **States / Provinces** | 1,094 |
| **Cities** | 3,636 |
| **Total Sales** | \$12.64M |
| **Total Profit** | \$1.47M |
| **Total Quantity Sold** | 178K units |
| **Total Shipping Cost** | \$1.35M |

---

## Sheets

The workbook contains **3 sheets**:

### 1. Orders (51,290 rows × 24 columns)
The primary transactional dataset. Each row represents one line item in a customer order.

| # | Column | Type | Description |
|:---|:---|:---|:---|
| 1 | `Row ID` | Integer | Unique row identifier |
| 2 | `Order ID` | Text | Unique order identifier (e.g. `CA-2012-124891`) |
| 3 | `Order Date` | Date | Date the order was placed (`YYYY-MM-DD`) |
| 4 | `Ship Date` | Date | Date the order was shipped |
| 5 | `Ship Mode` | Categorical | Shipping speed — see values below |
| 6 | `Customer ID` | Text | Unique customer identifier |
| 7 | `Customer Name` | Text | Full name of the customer |
| 8 | `Segment` | Categorical | Customer market segment — see values below |
| 9 | `City` | Text | Customer city |
| 10 | `State` | Text | Customer state / province |
| 11 | `Country` | Text | Customer country |
| 12 | `Postal Code` | Text | Postal / ZIP code (where available) |
| 13 | `Market` | Categorical | Global sales region — see values below |
| 14 | `Region` | Categorical | Sub-region within the market |
| 15 | `Product ID` | Text | Unique product identifier |
| 16 | `Category` | Categorical | Product category — see values below |
| 17 | `Sub-Category` | Categorical | Product sub-category — see values below |
| 18 | `Product Name` | Text | Full product name / description |
| 19 | `Sales` | Decimal | Order line revenue (USD) |
| 20 | `Quantity` | Integer | Number of units ordered |
| 21 | `Discount` | Decimal | Discount applied (0.0 – 1.0) |
| 22 | `Profit` | Decimal | Profit on the line item (USD, can be negative) |
| 23 | `Shipping Cost` | Decimal | Shipping cost for the line item (USD) |
| 24 | `Order Priority` | Categorical | Fulfilment urgency — see values below |

---

### 2. Returns (1,173 rows × 3 columns)
Tracks orders that were returned by customers.

| Column | Type | Description |
|:---|:---|:---|
| `Returned` | Text | Always `"Yes"` — flags the order as returned |
| `Order ID` | Text | Foreign key linking back to `Orders.Order ID` |
| `Market` | Categorical | Market in which the return occurred |

---

### 3. People (13 rows × 2 columns)
Maps regional sales managers to their assigned regions.

| Column | Type | Description |
|:---|:---|:---|
| `Person` | Text | Name of the regional sales manager |
| `Region` | Text | Region they are responsible for |

---

## Categorical Column Values

### Ship Mode
| Value | Description |
|:---|:---|
| `Standard Class` | Slowest, most economical shipping (majority of orders) |
| `Second Class` | Mid-tier shipping speed |
| `First Class` | Faster, premium shipping |
| `Same Day` | Fastest, highest-cost shipping |

### Customer Segment
| Value | Description |
|:---|:---|
| `Consumer` | Individual retail customers |
| `Corporate` | Business customers |
| `Home Office` | Small home-business customers |

### Market
| Value | Full Name |
|:---|:---|
| `US` | United States |
| `EU` | European Union |
| `APAC` | Asia-Pacific |
| `LATAM` | Latin America |
| `EMEA` | Europe, Middle East & Africa |
| `Africa` | Africa |
| `Canada` | Canada |

### Region
`East`, `West`, `Central`, `North`, `South`, `Oceania`, `Southeast Asia`, `North Asia`, `EMEA`, `Caribbean`, `Africa`, `Canada`

### Category & Sub-Category

| Category | Sub-Categories |
|:---|:---|
| **Furniture** | Bookcases, Chairs, Furnishings, Tables |
| **Office Supplies** | Art, Binders, Envelopes, Fasteners, Labels, Paper, Storage, Supplies |
| **Technology** | Accessories, Copiers, Machines, Phones |

### Order Priority
| Value | Description |
|:---|:---|
| `Critical` | Highest urgency |
| `High` | High urgency |
| `Medium` | Standard urgency |
| `Low` | Lowest urgency |

---

## Key Relationships

```
Orders ──(Order ID)──► Returns
Orders ──(Region)────► People
```

- **Orders ↔ Returns:** Join on `Order ID` to flag returned transactions.
- **Orders ↔ People:** Join on `Region` to associate a regional manager with each order.

---

## Usage in Power BI

The `global-superstore.xlsx` file is loaded directly into Power BI Desktop:

1. Open `report/` and launch the `.pbix` file in **Power BI Desktop**.
2. If prompted to reconnect the data source, select **Excel Workbook** and point it to this file.
3. All three sheets (`Orders`, `Returns`, `People`) are imported as tables and related via the data model.

> **Note:** The `.pbix` file already contains the full data model with relationships defined. No manual transformation is required.
