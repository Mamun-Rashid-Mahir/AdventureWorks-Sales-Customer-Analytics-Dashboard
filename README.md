# Adventure Works Enterprise Sales & Customer Intelligence Ecosystem

## 📊 Global Corporate Analytics Workspaces
A professional, multi-page business intelligence framework built to monitor global retail sales pipelines, evaluate international supply-chain territories, track customer cohort profiles, and simulate product price sensitivity models.

<p align="center">
  <img src="Executive Summary.jpg" width="100%" alt="Executive Summary Workspace" />
</p>
<p align="center">
  <img src="Geo Summary.jpg" width="49%" alt="Geospatial Territory Workspace" />
  <img src="Customer Insights.jpg" width="49%" alt="Customer Insights Workspace" />
</p>
<p align="center">
  <img src="Product Analytics.jpg" width="100%" alt="Product Analytics & What-If Simulation Workspace" />
</p>

### 🔗 Public Interactive Link
* [👉 Click Here to Explore the Live Interactive Adventure Works Global Portfolio](YOUR_POWER_BI_SERVICE_OR_NOVYPRO_LINK_HERE) *

---

## 📈 Strategic Workspace Modules & Analytical Insights

### 1. Executive Revenue Tracking (`01_Executive_Summary.jpg`)
* **Core Sales Performance:** Centralizes high-level corporate performance tracking, reporting **13,325 Total Orders**, **$15.7M in Gross Revenue**, and **$6.6M in Net Profit**.
* **Year-over-Year (YoY) Velocity:** Isolates massive organizational scale trends, capturing an explosive **+407% growth in Orders**, **+146% growth in Revenue**, and **+152% growth in Net Profit** compared to the Previous Year (PY).
* **Product Category Volumes:** Maps product category concentration, identifying **Bikes (8.2K orders)** and **Accessories (7.4K orders)** as primary transaction drivers.

### 2. Global Territory Comparison (`02_Geo_Summary.jpg`)
* **Geospatial Revenue Share:** Tracks macro global performance, highlighting **North America ($5.9M revenue, 42.1% profit margin)** and the **Pacific ($5.0M revenue, 41.6% profit margin)** as core profit engines.
* **Granular Country Audits:** Breaks down national performance via detailed matrices, establishing **Australia ($5.0M revenue, 31.8% global share)** and the **United States ($4.8M revenue, 30.6% global share)** as top primary geographic revenue zones.

### 3. Customer Cohorts & Segment Analytics (`03_Customer_Insights.jpg`)
* **Demographic Distributions:** Evaluates a global customer base of **10,559 clients** generating an **Average Spend of $1,490 per customer**.
* **Income Level Concentrations:** Reveals that purchasing power is heavily concentrated among the **Low Income ($4.5K customers)** and **Medium Income ($4.7K customers)** brackets.
* **RFM Customer Segmentation:** Features a tree-map layout identifying key customer health cohorts, highlighting **5,803 Promising Customers**, **4,043 Potential Loyalists**, and isolating **2,401 About to Sleep** accounts requiring immediate marketing intervention.

### 4. Product Analytics & What-If Simulation (`04_Product_Analytics.jpg`)
* **Target Accountability Metrics:** Gauges sales pipelines against rigid operational quotas using gauge charts to monitor Year-to-Date targets (**689 Orders, $12K Revenue, $7.8K Profit**).
* **Price Adjustment Simulation:** Features a dynamic numerical slider workspace. By modifying the **Price Adjustment (%) parameter**, business teams can simulate hypothetical market fluctuations to instantly project **Adjusted Revenue** trends against original baseline targets.

---

## 🛠️ Advanced ETL Ingestion & Schema Data Modeling
* **Star Schema Implementation:** Enforces optimal filter propagation and high-performance DAX processing by connecting transactional sales logs (`Fact_Sales`) directly to decoupled dimensional lookup tables (`Dim_Products`, `Dim_Customers`, `Dim_Territories`, and `Dim_Calendar`) via rigid **1-to-Many (`1:*`) relationships**.
* **Dynamic Parameter Matrix:** Engineered a custom decoupled numeric what-if variable matrix to handle localized currency and pricing variations without altering historical row records.

### Centralized Explicit DAX Engineering

#### Dynamic Price-Adjusted Revenue Simulation
```dax
Adjusted Revenue = 
VAR PriceGrip = SELECTEDVALUE('Price Adjustment Parameter'[Price Adjustment Parameter], 0)
RETURN
SUMX(
    'Fact_Sales',
    'Fact_Sales'[OrderQty] * ('Fact_Sales'[UnitPrice] * (1 + PriceGrip))
)
