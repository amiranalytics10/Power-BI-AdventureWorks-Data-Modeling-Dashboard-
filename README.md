# Power-BI-AdventureWorks-Data-Modeling-Dashboard
# AdventureWorks Sales & Profit Analytics — Power BI Data Modeling & Report

An end-to-end **Power BI** hands-on project built on the **AdventureWorks Sales** dataset, focused on **Star Schema data modeling**, **Power Query parameterization**, **explicit DAX measures**, and an **executive-ready single-page Sales Performance Report**.

---

## 📊 Dashboard Preview

![Sales and Profit Analytics Report](./data_modeling_and_visuals/Advworks_report.png)

---

## 🏗️ Data Model (Star Schema)

![Star Schema Data Model](./data_modeling_and_visuals/Advworks_schema_model.png)

### Key Modeling Decisions
- **Star Schema Architecture:** Central fact table (`Sales`) surrounded by conformed dimension tables (`Dim_Date`, `Dim_Product`, `Dim_Customer`, `Dim_Reseller`, `Dim_SalesTerritory`, and `SalesOrder`).
- **Role-Playing Dates:** Primary active `1:*` relationship on `OrderDateKey` and inactive relationship on `DueDateKey` to `Dim_Date`.
- **Dedicated Date Table:** Marked as a Date Table with proper chronological sorting (`Month Name` sorted by numeric `Month Number`).
- **Clean Field List:** Foreign keys and surrogate keys (`ProductKey`, `CustomerKey`, `ResellerKey`, `SalesTerritoryKey`, `DateKey`) are hidden in Report View to prevent accidental aggregation and keep the user experience clean.
- **Dedicated Measures Table:** All explicit DAX measures are organized inside `_Measures`.
- **Parameter-Driven Source:** Connected to the Excel source via a Power Query `FilePath` parameter so the data source can be updated from one place.

---

## 📈 Key Business Metrics (DAX Measures)

| Measure | Description | Formula |
| :--- | :--- | :--- |
| **Total Sales** | Total revenue generated | `SUM ( Sales[Sales Amount] )` |
| **Total Cost** | Total product cost across sales lines | `SUM ( Sales[Total Product Cost] )` |
| **Profit** | Gross profit (reuses `Total Sales` and `Total Cost`) | `[Total Sales] - [Total Cost]` |
| **Total Quantity Sold** | Total units ordered | `SUM ( Sales[Order Quantity] )` |
| **Total Orders** | Unique order count | `DISTINCTCOUNT ( Sales[SalesOrderNumber] )` |
| **Profit Margin %** | Safe profit margin calculation | `DIVIDE ( [Profit], [Total Sales], 0 )` |

---

## 🔍 Headline Insights (Full Dataset)

- **Total Sales:** `$109.81M`
- **Total Profit:** `$12.55M` (**`11.43%`** Profit Margin)
- **Total Quantity Sold:** `275K` units across **`121K`** orders
- **Top Product Category:** **Bikes** drives the overwhelming majority of revenue (`$95M`), followed by Components (`$12M`), Clothing (`$2M`), and Accessories (`$1M`).
- **Seasonality / Trend:** Monthly sales peak in **November (`$13.5M`)** and **May (`$11.7M`)**, with dips in **October (`$6.3M`)** and **January (`$6.4M`)**.
- **Country Performance:**
  - **United States** leads in total revenue (`$63.00M`) and profit (`$4.44M`), though at a lower margin (`7.05%`).
  - **Australia** achieves the highest profit margin (**`33.57%`**) on `$10.66M` in sales (`$3.58M` profit).

---

## 🛠️ Tech Stack & Skills Demonstrated

- **Power BI Desktop** — Data modeling, visualization, conditional formatting, slicers & filtering
- **Power Query (M)** — Data extraction, parameterization, profiling, data cleaning & type enforcement
- **DAX** — Explicit KPI measures, measure reuse, safe division (`DIVIDE`), distinct counts
- **Data Modeling** — Star Schema design, cardinality (`1:*`), role-playing dates, hiding surrogate keys, sorting by column

---

## 📂 Repository Structure

```text
├── data_modeling_and_visuals/
│   ├── AdventureWorks_Sales.xlsx
│   ├── Advworks_report.png
│   ├── Advworks_schema_model.png
│   └── Data_Modeling.pbix
└── README.md
