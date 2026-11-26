# 🛍️ Customer Data Analysis & Shopping Behavior Dashboard

[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Excel](https://img.shields.io/badge/Microsoft_Excel-Pivot_Tables_&_Charts-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://www.microsoft.com/en-us/microsoft-365/excel)
[![DAX](https://img.shields.io/badge/DAX-Data_Analysis_Expressions-blue?style=for-the-badge)](https://learn.microsoft.com/en-us/dax/)
[![Power Query](https://img.shields.io/badge/Power_Query-ETL_Transformation-orange?style=for-the-badge)](https://learn.microsoft.com/en-us/power-query/)
[![Data Size](https://img.shields.io/badge/Records-99%2C457-green?style=for-the-badge)]()
[![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)]()

An end-to-end retail analytics and business intelligence project developed across **Microsoft Excel** and **Microsoft Power BI**, analyzing **99,457+ retail shopping transactions** across 10 major shopping malls between **2021 and 2023**.

This project demonstrates a complete analytics lifecycle: from exploratory data analysis (EDA), multi-dimensional pivot tables, interactive slicers, and timelines in **Microsoft Excel**, to advanced ETL, DAX measures, and interactive executive dashboards in **Power BI**.

---

## 📌 Table of Contents
- [Executive Summary](#-executive-summary)
- [Key Performance Indicators (KPIs)](#-key-performance-indicators-kpis)
- [Interactive Dashboards (Power BI)](#-interactive-dashboards-power-bi)
  - [Page 1: Customer Overview & Demographics](#page-1-customer-overview--demographics)
  - [Page 2: Deep-Dive Category & Payment Analysis](#page-2-deep-dive-category--payment-analysis)
- [Exploratory Data Analysis in Excel](#-exploratory-data-analysis-in-excel)
- [Key Business Insights](#-key-business-insights)
- [Strategic Recommendations](#-strategic-recommendations)
- [Dataset Architecture & Dictionary](#-dataset-architecture--dictionary)
- [ETL & Data Modeling Pipeline](#-etl--data-modeling-pipeline)
- [DAX Measures & Calculations](#-dax-measures--calculations)
- [Repository Structure](#-repository-structure)
- [How to Run This Project](#-how-to-run-this-project)
- [Author & Contact](#-author--contact)

---

## 🚀 Executive Summary

Retail enterprises generate vast transaction volumes across stores, products, and payment channels. Extracting actionable customer purchasing patterns requires robust data modeling, exploratory analysis, and clear executive visualization.

This project delivers:
- **Comprehensive Demographic Profiling:** Analyzes age brackets and gender behavior to determine dominant customer segments.
- **Product Category Insights:** Identifies high-margin and high-volume categories to optimize inventory turnover.
- **Payment Method Preferences:** Tracks cash vs. card adoption to optimize checkout operations and digital payment campaigns.
- **Geographic Mall Performance:** Evaluates footfall and revenue distributions across 10 shopping centers.
- **Multi-Tool Analytical Architecture:** Combines deep Excel Pivot modeling with high-impact Power BI business intelligence dashboards.

---

## 📊 Key Performance Indicators (KPIs)

| Metric | Value | Business Significance |
| :--- | :--- | :--- |
| **Total Revenue** | **₹252,000,000 (₹252M)** | Strong cumulative sales volume across 3-year period (2021–2023) |
| **Total Transactions** | **99,457 orders** | Robust statistical sample size across 10 shopping malls |
| **Total Units Sold** | **~299,000 units** | Combined quantity purchased across 8 product categories |
| **Female Purchasing Volume** | **179,000 units (~60%)** | Female customers represent the primary purchasing volume |
| **Male Purchasing Volume** | **120,000 units (~40%)** | Secondary customer demographic with distinct category preferences |
| **Peak Purchasing Age Group** | **38 – 42 years** | Highest contributing revenue and volume segment |
| **Top Category by Share** | **Clothing (~34%)** | Dominant product category driving overall mall revenue |
| **Dominant Payment Method** | **Cash (~44.7%)** | Cash remains preferred, followed by Credit Card (35.1%) & Debit Card (20.2%) |

---

## 🖥️ Interactive Dashboards (Power BI)

### Page 1: Customer Overview & Demographics
Provides high-level KPI cards, interactive multi-attribute slicers, sales distribution by payment method, gender breakdown, and age-revenue correlation.

![Customer Data Analysis Dashboard - Overview](assets/dashboard_overview.png)

#### Visual Components:
1. **Executive KPI Cards:** Quick summary of Peak Age Group (`38-42`), Female Quantity (`179K`), Male Quantity (`120K`), and Total Revenue (`₹252M`).
2. **Sales Based on Payment Method (Donut Chart):** Cash (`44.69%`), Credit Card (`35.1%`), and Debit Card (`20.19%`).
3. **Total Products Sold by Gender (Bar Chart):** Female vs. Male volume comparison.
4. **Product Percentage Distribution (Pie Chart):** Category-level sales proportion led by Clothing, Cosmetics, and Food & Beverage.
5. **Revenue According to Age (Combo Line & Column Chart):** Tracks revenue curve, quantity, and gender count across 5-year age buckets.
6. **Dynamic Slicers:** Instant multi-filtering by Year/Month, Shopping Mall, Category, and Age.

---

### Page 2: Deep-Dive Category & Payment Analysis
Investigates transaction counts, payment preferences within genders, and revenue concentration across categories and age brackets.

![Customer Data Analysis Dashboard - Detailed Breakdown](assets/dashboard_detailed.png)

#### Visual Components:
1. **Revenue by Age Category (Column Chart):** Revenue contribution distributed across age bins from 18 to 72.
2. **Total Revenue by Gender:** Demonstrates female revenue dominance (~₹150M+) compared to male (~₹100M).
3. **Category vs Payment Method (Stacked Column Chart):** Displays how shoppers pay for each product category.
4. **Total Transactions by Gender:** 59K female transactions vs 40K male transactions.
5. **Payment Method by Gender (Horizontal Bar Chart):** Compares Cash, Credit Card, and Debit Card splits between male and female buyers.
6. **Category-Wise Sales & Volume:** Product category comparison evaluating transaction frequency against revenue contribution.
7. **Payment by Age Group:** Detailed breakdown of payment preferences across age demographics.

---

## 📊 Exploratory Data Analysis in Excel

The workbook [`Customer Data Analysis final 1.xlsx`](Customer%20Data%20Analysis%20final%201.xlsx) serves as the primary quantitative modeling and exploratory data analysis (EDA) foundation. It features **8 dedicated worksheets** utilizing advanced Excel capabilities:

| Worksheet Name | Analytical Purpose | Key Techniques |
| :--- | :--- | :--- |
| **`shopping distribution according`** | Evaluates mall-by-mall footfall and purchasing distribution | Pivot Tables, Mall Ranking |
| **`Gender did we sell more product`** | Quantifies total product units purchased by gender | Pivot Aggregations, Volume Comparison |
| **`gender generated more revenue`** | Compares monetary revenue contribution across genders | Financial Summarization, Percentage Splits |
| **`Total Products Sold by Gender`** | Visual presentation of gender shopping behavior | Pivot Charts & Dynamic Slicers |
| **`revenue acc to age`** | Analyzes revenue distribution mapped across individual age demographics | Age-Revenue Pivot Modeling |
| **`age catg sell more products`** | Bins customers into age categories to determine high-volume buyers | Age Binning & Quantity Aggregation |
| **`age catg revenue`** | Identifies top revenue-generating age brackets (38–42 cohort) | Multi-Level Pivot Summaries |
| **`Customer Data`** | Cleaned transactional master table (99,458 records) | Structured Excel Table & Data Types |

### Interactive Excel Features:
- **Dynamic Slicers:** Instant slicing across `Age`, `Gender`, and `Product Category`.
- **Date Timelines (`NativeTimeline_invoice_date`):** Time-period filtering across months, quarters, and years (2021–2023).
- **Pivot Charts:** Visual comparisons linked to real-time slicer filters.

---

### 📑 Excel Sheet-by-Sheet Visual Showcase

#### 1. Shopping & Transaction Distribution by Gender (`shopping distribution according`)
Evaluates overall transaction volumes across female vs. male customer segments.
- **Key Insight:** Female shoppers completed **59,482 transactions** compared to **39,975 male transactions**, establishing females as the primary retail footfall driver.

![Sheet 1 - Shopping Distribution by Gender](assets/excel/01_shopping_distribution.png)

---

#### 2. Product Units Sold by Gender (`Gender did we sell more product`)
Quantifies physical product volume (units sold) with dynamic Gender slicers and horizontal 3D bar visualization.
- **Key Insight:** Female customers purchased **178,659 units** vs. **120,053 units** by male shoppers (a difference of over 58,600 products).

![Sheet 2 - Total Products Sold](assets/excel/02_gender_products_sold.png)

---

#### 3. Monetary Revenue Contribution by Gender (`gender generated more revenue`)
Financial summarization comparing gross revenue between male and female cohorts across 2021–2023 with an interactive `invoice_date` timeline.
- **Key Insight:** Females generated **₹15,02,07,136 (59.7%)** vs. Males **₹10,12,98,658 (40.3%)** out of **₹25.15 Cr** total revenue.

![Sheet 3 - Revenue by Gender](assets/excel/03_gender_revenue.png)

---

#### 4. Product Sales Share Percentage (`Total Products Sold by Gender`)
Standardized percentage split of purchasing behavior across genders over time.
- **Key Insight:** Female share accounts for **59.81%** of overall units sold, while male share accounts for **40.19%**.

![Sheet 4 - Sales Percentage](assets/excel/04_total_products_by_gender.png)

---

#### 5. Revenue Mapped Across Age Groups (`revenue acc to age`)
Pivot table and stacked column chart displaying female and male spending behavior across 11 structured age brackets (18–72).
- **Key Insight:** Strong spending stability across age groups 23–67 (~₹2.3M–₹2.4M per cohort) with a sharp tapering in the 68–72 age group (₹95.6L).

![Sheet 5 - Revenue According to Age](assets/excel/05_revenue_according_to_age.png)

---

#### 6. Product Category Distribution Across Age Cohorts (`age catg sell more products`)
Cross-tabular matrix showing percentage share of all 8 product categories (Books, Clothing, Cosmetics, F&B, Shoes, Souvenirs, Technology, Toys) across age groups.
- **Key Insight:** Clothing dominates every single age segment with **34.67%** total product share, followed by Cosmetics (15.22%) and Food & Beverage (14.82%).

![Sheet 6 - Category Distribution](assets/excel/06_age_category_products.png)

---

#### 7. Age Category Revenue Contribution (`age catg revenue`)
Cumulative revenue generation per age bracket with custom age slicers and bar chart.
- **Key Insight:** Ages 38–42 generated the peak revenue of **₹2.49 Cr**, closely followed by ages 43–47 (**₹2.46 Cr**) and 23–27 (**₹2.45 Cr**).

![Sheet 7 - Age Category Revenue](assets/excel/07_age_category_revenue.png)

---

#### 8. Cleaned Master Transactional Dataset (`Customer Data`)
Master dataset featuring 99,458 transaction rows with standard data types and verified integrity.
- **Fields:** `invoice_no`, `customer_id`, `gender`, `age`, `category`, `quantity`, `price`, `payment_method`, `invoice_date`, `shopping_mall`.

![Sheet 8 - Master Customer Data](assets/excel/08_customer_data_master.png)

---

## 💡 Key Business Insights

1. **Female Buyers Drive the Retail Engine:**
   - Female shoppers completed **59,000 transactions (59.3%)** purchasing **179K items**, significantly outperforming male shoppers (**40,000 transactions, 120K items**).
   - Marketing campaigns, visual merchandising, and loyalty rewards tailored toward female audiences offer the highest return on marketing investment (ROMI).

2. **Prime Spending Demographics (Ages 38–42):**
   - The **38–42 age bracket** consistently generates the highest basket values and transaction frequencies.
   - Customers aged **23–52** form the solid core of retail sales.
   - Shoppers aged **68–72** contribute the lowest sales and footfall, highlighting potential accessibility or interest gaps.

3. **Product Category Leadership:**
   - **Clothing** is the clear market leader, contributing over **34%** of total product share.
   - **Cosmetics** and **Food & Beverage** rank second and third in volume and frequency, making them critical footfall drivers for shopping malls.
   - **Technology** and **Shoes** represent higher ticket sizes with lower volume frequency.

4. **Cash vs. Digital Payment Landscape:**
   - Despite modern digital payment infrastructure, **Cash is still the #1 payment mode (~44.7%)**, followed by **Credit Cards (35.1%)** and **Debit Cards (20.2%)**.
   - Cash usage is distributed uniformly across age groups, signifying cash handling efficiency at POS counters is critical for checkout speed.

---

## 🎯 Strategic Recommendations

| Focus Area | Recommendation | Expected Impact |
| :--- | :--- | :--- |
| **Targeted Marketing** | Focus paid acquisition, seasonal catalogs, and promotional emails on the **38–42 age cohort** and **female demographic**. | Higher campaign conversion rates and increased average order value (AOV). |
| **Customer Loyalty** | Launch personalized loyalty tiers offering points, early sale access, and bundled cosmetic/clothing promotions. | Boost repeat purchase frequency and customer lifetime value (CLV). |
| **Inventory Optimization** | Increase inventory buffer stock and shelf space for top 3 categories (**Clothing, Cosmetics, Food & Beverage**). | Reduced stockouts and optimized working capital. |
| **Digital Payments Push** | Partner with banks and payment gateways to offer 5–10% instant cashback/discounts on Credit & Debit cards. | Decreases cash-handling costs, speeds up checkout counter queues, and reduces cash shrinkage. |
| **Demographic Re-engagement** | Design family-friendly shopping events or senior citizen discount days to re-engage the 55+ and 68–72 age demographics. | Expands the customer base beyond the core 30–45 age segment. |

---

## 📁 Dataset Architecture & Dictionary

The primary source dataset `customer_data.csv` contains **99,457 records** with **10 columns** spanning transactions across 10 major shopping malls from **2021 to 2023**.

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `invoice_no` | Text | Unique alphanumeric identifier for each transaction (e.g., `I100008`) |
| `customer_id` | Text | Unique customer identifier (e.g., `C199951`) |
| `gender` | Text | Gender of the customer (`Female`, `Male`) |
| `age` | Integer | Customer age (range: 18 – 70+) |
| `category` | Text | Product category (8 unique categories: Clothing, Cosmetics, Food & Beverage, Toys, Shoes, Technology, Books, Souvenir) |
| `quantity` | Integer | Number of units purchased per transaction |
| `price` | Decimal | Unit price per product |
| `payment_method` | Text | Mode of payment (`Cash`, `Credit Card`, `Debit Card`) |
| `invoice_date` | Date | Transaction timestamp (covering years 2021, 2022, 2023) |
| `shopping_mall` | Text | Name of the mall location (10 shopping malls across Istanbul) |

---

## ⚙️ ETL & Data Modeling Pipeline

### 1. Extraction & Cleaning (Power Query)
- **Data Ingestion:** Loaded `customer_data.csv` into Power BI Desktop via Power Query Engine.
- **Data Profiling:** Verified column quality, column distribution, and value frequencies; confirmed zero null values or corrupted rows.
- **Data Type Alignment:** Cast dates to `Date`, numerical fields (`age`, `quantity`) to `Whole Number`, and currency amounts (`price`) to `Fixed Decimal Number`.

### 2. Feature Engineering & Transformations
- **Revenue Calculation:** Added custom column:
  ```text
  Revenue = [quantity] * [price]
  ```
- **Age Demographic Binning:** Segmented individual ages into structured brackets (`18-22`, `23-27`, `28-32`, `33-37`, `38-42`, `43-47`, `48-52`, `53-57`, `58-62`, `63-67`, `68-72`) to facilitate demographic analysis.
- **Date Dimension Attributes:** Extracted `Year`, `Month`, `Month Name`, and `Quarter` from `invoice_date` for time-series trend analysis.

---

## 🧮 DAX Measures & Calculations

Key DAX formulas engineered to power the KPI cards and dynamic aggregations:

- **Total Revenue:**
  ```dax
  Total Revenue = SUMX(customer_data, customer_data[quantity] * customer_data[price])
  ```
- **Total Quantity Sold:**
  ```dax
  Total Quantity = SUM(customer_data[quantity])
  ```
- **Total Transactions:**
  ```dax
  Total Transactions = COUNTROWS(customer_data)
  ```
- **Quantity by Female:**
  ```dax
  Quantity by Female = CALCULATE(SUM(customer_data[quantity]), customer_data[gender] = "Female")
  ```
- **Quantity by Male:**
  ```dax
  Quantity by Male = CALCULATE(SUM(customer_data[quantity]), customer_data[gender] = "Male")
  ```
- **Top Purchasing Age Group:**
  ```dax
  Top Purchasing Age Group = 
  TOPN(
      1,
      VALUES(customer_data[Age Category]),
      [Total Revenue],
      DESC
  )
  ```

---

## 📂 Repository Structure

```text
Customer-Data-Analysis-Power-BI/
│
├── assets/                                           # Dashboard & Excel visual screenshots
│   ├── dashboard_overview.png                       # High-resolution Power BI Overview screenshot
│   ├── dashboard_detailed.png                       # High-resolution Power BI Detailed Breakdown screenshot
│   └── excel/                                       # High-resolution Excel worksheet screenshots
│       ├── 01_shopping_distribution.png
│       ├── 02_gender_products_sold.png
│       ├── 03_gender_revenue.png
│       ├── 04_total_products_by_gender.png
│       ├── 05_revenue_according_to_age.png
│       ├── 06_age_category_products.png
│       ├── 07_age_category_revenue.png
│       └── 08_customer_data_master.png
│
├── data/                                            # Project raw dataset
│   └── customer_data.csv                            # Source transactional dataset (99,457 records)
│
├── Customer Data Analysis final 1.xlsx              # Comprehensive Excel EDA with Pivot Tables, Slicers & Timelines
├── CUSTOMER DATA ANALYSIS.pptx                      # Project presentation deck for stakeholders
├── Customer_Data_Analysis_documentation.pdf         # Comprehensive project documentation report
├── DASHBOARDs.pbix                                  # Interactive Power BI Desktop project file
├── LICENSE                                          # MIT License
├── .gitignore                                       # Git exclusion configuration
└── README.md                                        # Professional project documentation
```

---

## 💻 How to Run This Project

### Prerequisites
- [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Free download, Windows 10/11)
- [Microsoft Excel](https://www.microsoft.com/en-us/microsoft-365/excel) (2016 or newer, to interact with Pivot Tables, Slicers & Timelines)
- [Microsoft PowerPoint / PDF Reader](https://www.microsoft.com/) (To view presentation deck & documentation)

### Steps:
1. **Clone the repository:**
   ```bash
   git clone https://github.com/salmanm-11/Customer-Data-Analysis-Power-BI.git
   cd Customer-Data-Analysis-Power-BI
   ```
2. **Explore the Excel Analytical Workbook:**
   - Open `Customer Data Analysis final 1.xlsx`.
   - Interact with the Pivot Tables, Slicers (`Age`, `Gender`, `Category`), and Timelines across the 7 dedicated analytical sheets.
3. **Open the Power BI Dashboard:**
   - Double-click `DASHBOARDs.pbix` to launch the report in **Power BI Desktop**.
   - Use the slicers on the left (Year/Month, Mall, Category, Age) to cross-filter across all charts interactively.
   - Switch between page tabs at the bottom to explore both summary and deep-dive views.
4. **Review Documentation & Presentation:**
   - View `Customer_Data_Analysis_documentation.pdf` for complete analysis methodologies.
   - Open `CUSTOMER DATA ANALYSIS.pptx` for client/management reporting slides.

---



## 👤 Author & Contact

- **Salman Mohammed** — [GitHub Profile](https://github.com/salmanm-11)
- **Role:** Data Analyst & BI Developer
- **Domain:** Retail Analytics & Business Intelligence

---

⭐ **If you find this project helpful for your learning or portfolio, please consider giving it a star!** ⭐
