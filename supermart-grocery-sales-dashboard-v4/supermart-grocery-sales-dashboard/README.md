# Supermart Grocery Sales Dashboard

**Author:** Meghana Sharma (`@meghanaSharma6`) | **Primary Tool:** Power BI Desktop (with companion Excel workbook)

An end-to-end retail analytics report built on the Supermart Grocery Sales dataset (`2015–2018` across Tamil Nadu). The project addresses four core business objectives across four dedicated report pages—**1. Overall Sales**, **2. Product Performance**, **3. Profit & Discount**, and **4. Geographic Performance**—supported by standardized DAX measures and a multi-sheet Excel workbook (`excel/Supermart_All_Tasks_Dashboard_v3_2.xlsx`).

## 1. Project Overview

This dashboard gives Supermart's leadership and merchandising teams a unified view of revenue, profitability, product categories, discounting behavior, and geographic performance across Tamil Nadu. Each objective is presented on its own report page so stakeholders can review high-level executive trends before drilling into category, discount, and city-level drivers.

## 2. Dataset Summary

* **Source File:** `data/Supermart Grocery Sales - Retail Analytics Dataset.csv`
* **Volume & Schema:** **9,994 rows** and **11 columns**
* **Time Span:** `2015-01-03` to `2018-12-30`
* **Coverage:** **7 categories**, **23 sub-categories**, **5 region labels**, and **24 cities** in **Tamil Nadu**
* **Report Pages (Objectives 1–4):**
  1. `1. Overall Sales` — Executive KPIs, annual growth, and category/regional performance
  2. `2. Product Performance` — Category and sub-category rankings, revenue share, and profit margins
  3. `3. Profit & Discount` — Discount band analysis and relationship between discounts and profitability
  4. `4. Geographic Performance` — State and city performance across Tamil Nadu

## 3. Data Preparation

* **Quality Checks:** Verified **9,994 rows**, **0 missing values**, and **0 duplicate records**, keeping the raw CSV in `data/` untouched as the single source of truth.
* **Calculated Fields & Measures:** Created reusable DAX measures for sales, profit, profit margin, average discount, and order count (`powerbi/dax_measures.dax`).
* **Cancelled & Returned Orders:** The source dataset does not include an order status, cancellation, or return indicator column; therefore, all **9,994** recorded rows are treated as completed orders.

## 4. KPI Definitions (DAX)

```text
Total Sales = SUM('Supermart Grocery Sales - Retail Analytics Dataset'[Sales])
Total Profit = SUM('Supermart Grocery Sales - Retail Analytics Dataset'[Profit])
Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)
Avg Discount % = AVERAGE('Supermart Grocery Sales - Retail Analytics Dataset'[Discount])
Total Orders = DISTINCTCOUNT('Supermart Grocery Sales - Retail Analytics Dataset'[Order ID])
```

## 5. Dashboard Preview

Add or verify your exported page images under `screenshots/` so they render in your `meghanaSharma6` repository:

* ![Page 1 — Overall Sales Performance](screenshots/page1_overall_sales.png)
* ![Page 2 — Product & Sub-Category Performance](screenshots/page2_product_performance.png)
* ![Page 3 — Profit & Discount Analysis](screenshots/page3_profit_and_discount.png)
* ![Page 4 — Geographic Performance](screenshots/page4_geographic_performance.png)

## 6. Key Findings

1. **Strong Multi-Year Growth:** Total sales reached **₹14,956,982 (~₹1.50 Cr)** and total profit reached **₹3,747,121.20 (~₹37.47 L)**, delivering a **25.05%** overall profit margin across **9,994 orders**. Annual sales expanded consistently from **₹29.76 L (2015)** to **₹49.78 L (2018)**, with recurring peaks in **September**, **November**, and **December**.
2. **Category & Sub-Category Mix:** **Eggs, Meat & Fish** led category sales at **₹2,267,401 (15.16% share)**, while **Snacks** delivered the highest category profit at **₹568,178.85 (25.39% margin)**. Among sub-categories, **Health Drinks (₹1,051,439)** and **Soft Drinks (₹1,033,874)** led sales volume, whereas high-revenue **Spices (23.82% margin)** and **Masalas (24.23% margin)** trailed **Noodles (26.34%)** and **Fish (26.27%)**.
3. **Regional Concentration:** **West** accounted for the largest share of sales (**₹4,798,743; 32.08%**) and profit (**₹1,192,004.61**), followed by **East** (**₹4,248,368; 28.40%**). The **North** label appears on only a single order (**₹1,254**).
4. **Discount Impact:** Order discounts range from **10% to 35%** with an average of **22.68%**, showing virtually no linear correlation with profit (`r = 0.0000`) or profit margin (`r = 0.0083`), as margins stay clustered around **24.8%–25.3%** across discount tiers.
5. **City-Level Spread in Tamil Nadu:** **Kanyakumari (₹706,764 sales; 24.37% margin)** and **Vellore (₹676,550 sales; 25.73% margin)** lead city revenue. Within the top 10 cities by sales, **Tenkasi (24.27% margin)** and **Kanyakumari (24.37% margin)** operate at tighter margins than **Karur (26.36%)** and **Bodi (26.03%)**.

## 7. Recommendations

1. **Plan Seasonal Stock & Campaigns:** Build inventory and promotional readiness ahead of **September** and **November–December**—particularly across **Snacks**, **Eggs, Meat & Fish**, and **Health/Soft Drinks**—to capture peak seasonal demand without stockouts.
2. **Protect Margins on Lower-Margin Lines & Cities:** Review pricing, pack mix, and supplier terms for **Spices (23.82%)** and **Masalas (24.23%)**, as well as high-volume cities with thinner margins such as **Tenkasi** and **Kanyakumari**, to move them closer to the **25.05%** portfolio average.
3. **Discipline Blanket Discounting:** Avoid relying on heavy discounts above **20%** across the board when higher discount brackets (`26%+`) do not lift per-order profit above `10%–15%` discount levels.

## 8. How to Use This Project

### Clone & Explore on GitHub (`meghanaSharma6`)

```bash
git clone https://github.com/meghanaSharma6/Supermart-Grocery-Sales-Analytics.git
cd Supermart-Grocery-Sales-Analytics
```

*(Update the repository folder name in the clone command if your repo on `meghanaSharma6` uses a different name.)*

### Option A: Power BI Desktop

1. Open **Power BI Desktop** and load `data/Supermart Grocery Sales - Retail Analytics Dataset.csv` via **Home > Get data > Text/CSV > Load**.
2. Add the DAX measures listed in Section 4 (saved in `powerbi/dax_measures.dax`).
3. Build or review the four pages (`1. Overall Sales`, `2. Product Performance`, `3. Profit & Discount`, `4. Geographic Performance`), use slicers (**Year**, **Category**, **Sub Category**, **Region**, **City**) to filter dynamically, and save the report under `powerbi/`.

### Option B: Excel Workbook

* Open `excel/Supermart_All_Tasks_Dashboard_v3_2.xlsx` to inspect the multi-tab layout covering all four objectives alongside `Raw_Data`.

## 9. Limitations

* **Single-State Scope:** All records are confined to **Tamil Nadu**, limiting generalization to other states.
* **Missing Operational Fields:** The dataset does not include order status (returns/cancellations), payment method, fulfillment channel, unit cost, or SKU-level item descriptions, so return rates, fulfillment costs, and item-level margin drivers cannot be measured directly.