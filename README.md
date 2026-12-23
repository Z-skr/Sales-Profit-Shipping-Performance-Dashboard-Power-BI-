# 📊 Sales, Profit & Shipping Performance Dashboard (Power BI)

![Dashboard Demo](images/dashboard_demo.gif)

## 📌 Project Overview
An end-to-end Business Intelligence project built with **Microsoft Power BI** using the **Superstore dataset from Kaggle**. The workflow covers data cleaning and preprocessing in Power Query, star-schema data modeling, custom DAX calculated columns and measures, and interactive dashboard design.

The report enables stakeholders to dynamically explore sales performance, profitability, customer behavior, and shipping efficiency through interactive slicers to identify top-performing products, high-value customers, and operational bottlenecks.

---

## 📂 Dataset & Data Preprocessing (Power Query & DAX)
- **Source**: Sample Superstore Dataset (Kaggle)
- **Raw Columns**: `Row ID`, `Order ID`, `Order Date`, `Ship Date`, `Ship Mode`, `Customer ID`, `Customer Name`, `Segment`, `Country`, `City`, `State`, `Postal Code`, `Region`, `Product ID`, `Category`, `Sub-Category`, `Product Name`, `Sales`, `Quantity`, `Discount`, `Profit`.
- **ETL & Data Preparation**:
  - Standardized data types across dates, currency, numeric metrics, and text attributes.
  - Normalized the flat source file into a Star Schema consisting of one Fact table and three Dimension tables.
  - Created DAX calculated columns for delivery lead time (`Delivery Days` in `Fact_Sales`) and calendar attributes (`Month`, `Month Number`, `Year` in `Dim_Date`).

---

## 🗄️ Data Modeling (Star Schema)
The data model follows a clean **Star Schema** architecture with `1:*` single-direction relationships:

- **`Fact_Sales` (Fact Table)**:
  - **Keys & Attributes**: `Row ID`, `Order ID`, `Customer ID`, `Product ID`, `Order Date`, `Ship Date`, `Region`, `Ship Mode`.
  - **Metrics & Calculated Columns**: `Sales`, `Profit`, `Quantity`, `Discount`, `Delivery Days` *(Calculated Column)*.
- **`Dim_Date` (Dimension Table)**:
  - `Date` *(Primary Key linked to `Order Date`)*, `Month` *(Calculated Column)*, `Month Number` *(Calculated Column)*, `Year` *(Calculated Column)*.
- **`Dim_Customer` (Dimension Table)**:
  - `Customer ID` *(Primary Key)*, `Customer Name`, `Segment`, `Country`, `State`, `City`, `Postal Code`.
- **`Dim_Product` (Dimension Table)**:
  - `Product ID` *(Primary Key)*, `Product Name`, `Category`, `Sub-Category`.

---

## 🧮 DAX Measures
A complete suite of **10 custom DAX measures** powers the dynamic KPIs, time-intelligence comparisons, and rankings across the report:

### In `Fact_Sales`:
- **`Total Sales`**: `2.30M` — Total revenue (`SUM(Fact_Sales[Sales])`).
- **`Total Profit`**: `286.40K` — Total net profit (`SUM(Fact_Sales[Profit])`).
- **`Profit Margin`**: `0.12` (12%) — Profitability ratio (`DIVIDE([Total Profit], [Total Sales])`).
- **`Profit Status`**: Dynamic profitability indicator/classification.
- **`Total Quantity`**: `38K` — Total units sold (`SUM(Fact_Sales[Quantity])`).
- **`Avg Discount`**: Average discount rate applied across orders.
- **`Sales LY`**: Prior-year sales using Time Intelligence (`CALCULATE([Total Sales], SAMEPERIODLASTYEAR(Dim_Date[Date]))`).
- **`Sales YoY %`**: Year-over-Year sales growth percentage (`DIVIDE([Total Sales] - [Sales LY], [Sales LY])`).
- **`Avg Delivery Days`**: `3.96 days` — Average shipping duration (`AVERAGE(Fact_Sales[Delivery Days])`).

### In `Dim_Product`:
- **`Rank Product`**: Dynamic product ranking based on sales/profit performance (`RANKX`).

---

## 🧭 Report Pages & Visual Breakdown
The dashboard features a custom left-hand navigation panel allowing seamless switching between **4 analytical views**:

### 1. 🏠 Home (Cover Page)
- Executive landing page introducing the **Sales, Profit & Shipping Performance** report with quick-access navigation icons.

### 2. 🏷️ Sales & Profit Overview
- **Interactive Slicers**: `Year` (2014–2017), `Segment`, and `Region`.
- **KPI Cards**: Total Sales (`2.30M`), Total Profit (`286.40K`), Profit Margin (`0.12`), and Total Quantity (`38K`).
- **Visualizations**:
  - *Total Sales by Year*: Line chart tracking revenue growth from 2014 to 2017.
  - *Sales by Category*: Horizontal bar chart comparing **Technology**, **Furniture**, and **Office Supplies**.
  - *Sales by Product*: Top-performing products led by *Canon imageCLASS 2200 Advanced Copier*.
  - *Total Sales by City*: Area chart showcasing top revenue-generating cities (*New York City*, *Los Angeles*, *Philadelphia*, *Seattle*, etc.).

### 3. 👥 Customer & Product Analysis
- **Interactive Slicers**: `State` multi-select filter.
- **Visualizations**:
  - *Total Sales by Segment*: Pie chart showing revenue distribution across **Consumer** (`50.56%` / `1.16M`), **Corporate** (`30.74%` / `0.71M`), and **Home Office** (`18.7%` / `0.43M`).
  - *Customer Leaderboard*: Top customers ranked by Total Sales (e.g., `AB-10105`, `BM-11140`, `CC-12370`).
  - *Total Profit by Product Name*: Ranking of most profitable products.
  - *Total Sales by Category & Sub-Category*: Interactive **Decomposition Tree** allowing users to drill down from Total Sales (`2,297,200.86`) into Categories and Sub-Categories (*Storage*, *Binders*, *Appliances*, *Paper*, etc.).

### 4. 🚚 Shipping Analysis
- **Interactive Slicers**: `Ship Mode` buttons (*First Class*, *Second Class*, *Standard Class*, *Same Day*).
- **KPI Card**: Average Delivery Days (`3.96` days overall).
- **Visualizations**:
  - *Avg Delivery Days by Region*: Area chart comparing shipping lead times across **Central** (highest), **South**, **West**, and **East** (fastest).
  - *Total Sales by Ship Mode & Segment*: Multi-series area chart illustrating revenue volume across shipping tiers and customer segments (*Standard Class* dominating total volume).

---

## 📸 Screenshots
- **Home Page**: `![Home](home.png)`
- **Sales & Profit Overview**: `![Sales & Profit](sales_profit.png)`
- **Customer & Product Analysis**: `![Customer & Product](customer_product.png)`
- **Shipping Analysis**: `![Shipping Analysis](shipping.png)`
- **Data Model**: `![Data Model](data_model.png)`


