

## DETAILS
* **Name:** Nelisa Wacera Muthii
* **Student ID:** 670347

---

## DATA SOURCE AND DETAILS
* **Data Source:** 
Data was sourced from Kaggle and is called Restaurant Sales-Dirty Data for Cleaning Training.

The data has 17534 rows and 9 columns.

---

## Core Business Problem & Objectives
The restaurant group currently suffers from operational blindness due to unintegrated transactional data streams. Management is unable to track immediate menu performance, identify systemic peak demand periods, or analyze customer demographic value segments dynamically. 

Without reports, the corporate team cannot determine if high-revenue periods are driven by menu inflation or transaction volume. 
---

## Power Query Transformations Performed

### A. Core Quality & Structural Normalization

* Renamed Unclear Columns
* Changed Data Types
* Removed Duplicate Records
* Trimmed and Cleaned Text Columns
* Replaced Inconsistent Values
* Removed Unnecessary Columns

### B. Intermediate Transformations
* Split Column into Multiple Columns
* Merged Two or More Columns 
* Created a Custom Column
* Create a Conditional Column 
* Temporal Element Extraction
* Added an Index Column

### C. Advanced Power Query Tasks Attempted
1. **Pivot a Column** Restructured rows of categorical data horizontally into independent metrics columns to allow matrix calculations.
2. **Extracted Text After Delimiter**
3. **Use Column Profiling:** Enabled column data distribution views to isolate hidden quality anomalies and empty vectors.
4. **Create Business Categories via Nested Conditional Logic:**  
5. **Create a Date Table in Power Query:** Built a continuous time dimension table (`Dim_Calendar`) from scratch using continuous M-code list logic (`= List.Dates(#date(2024, 1, 1), 182, #duration(1, 0, 0, 0))`) to decouple time intelligence analysis from the main fact table.

---

## List of visuals created

* **KPI Summary Cards:** Provides direct data summaries (`£168.202K Total Gross Revenue`, `£55.955K Sum of Price Base`, and an explicit `Distinct Count` of `Total Orders` to track true traffic metrics).
* **Line Chart:** Standard time-series visual plotting `Sum of Gross Revenue` over consecutive `Month Names` to isolate high-season revenue shifts.
* **Donut Chart:** Categorical distribution map splitting the baseline price layout into operational groups (*Desserts, Drinks, Side Dishes, Starters*).
* **Horizontal Bar Chart:** Ranks structural menu velocity by measuring `Sum of Quantity` directly against specific `Menu Details`.
* **Advanced Treemap Visual:** Nested rectangular heat-mapping that contrasts text categories side-by-side based on sheer volume capacity.
* **Vertical Column Chart (With Drill-Down Setup):** Built with stacked date fields (`Month` $\rightarrow$ `Day Name`) on the X-axis, allowing users to drill down from broad months into individual daily performance cycles.
* **Cross-Tabulation Matrix:** A pivot-table matrix displaying row-level `Menu Details` broken down across columns for specific months (`April`, `August`, `December`).
* **Granular Table Ledger:** Bottom-tier reference table rendering explicit details (`Customer ID`, `Menu Detail`, `Price`, `Quantity`) to maintain data transparency.
* **Dynamic Slicers:** Includes custom canvas filters for `Customer ID`, `Month Name`, and `Item Value Segment` to enable real-time cross-filtering.

## Strategic Business Insights & Data Diagnostics

### 1. High-Volume Menu Performance vs. Value-Tier Engineering
An evaluation of financial metrics highlights a distinct pricing structure within the menu catalog. The dashboard captures a **Total Gross Revenue profile of £168.202K** sitting against a **Base Price Sum of £55.955K**. When analyzed alongside the central Treemap and horizontal Bar Chart, this data uncovers a highly successful volume-multiplier effect. 

The restaurant’s cash flow is not heavily dependent on high-margin luxury plates. Instead, financial momentum is anchored by high-velocity repeat items (such as those in the *Drinks* and *Desserts* categories like Ice Cream and Chocolate Cake), which generate substantial cash flow through high transactional frequency. Management should use these low-overhead items as strategic entry-points to draw in traffic and sustain fixed operational overheads.

### 2. Time-Series Seasonal Inelasticity and Operational Forecasting
The primary macroeconomic trend line (*Sum of Gross Revenue by Month Name*) tracks a remarkably steady, flat performance pattern over time, staying securely within the **£12K to £14K monthly revenue bands** across almost the entire calendar timeline before showing minor structural adjustments in February. 

This behavior indicates exceptionally stable, inelastic consumer demand. Unlike traditional restaurants that suffer severe seasonal financial valleys, this business maintains a predictable baseline of monthly revenue. This consistency allows corporate management to confidently optimize fixed operational overheads, secure long-term vendor contract prices, and stabilize labor scheduling with minimal risk of unexpected revenue drops.

### 3. Balanced Category Cross-Tabulation & Bundle Optimization
Cross-referencing the matrix visual (*Menu Detail by Month*) against the top-left Donut Chart (*Sum of Price by Category*) reveals a perfectly symmetrical value distribution among core item categories. Each major category (*Desserts, Drinks, Side Dishes, and Starters*) accounts for exactly an **equal 25% share** of the base pricing configuration matrix. 

This confirms that the restaurant operates a balanced ecosystem where no single product group overpowers the others in baseline value. However, tracking the actual quantities sold at the bottom of the table ledger reveals that *Desserts* and *Drinks* consistently achieve far higher transaction counts than *Starters*. This indicates that while all categories are priced equitably, customer behavior favors cross-purchasing sweet and beverage items. Strategic menu bundle deals (e.g., matching a starter with a drink at a slight discount) could effectively encourage broader ordering habits and scale up the restaurant's Average Order Value (AOV).