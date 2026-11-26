# 🛍️ Customer Data Analysis & Shopping Behavior Dashboard

[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Data_Analysis_Expressions-blue?style=for-the-badge)](https://learn.microsoft.com/en-us/dax/)
[![Power Query](https://img.shields.io/badge/Power_Query-ETL_Transformation-orange?style=for-the-badge)](https://learn.microsoft.com/en-us/power-query/)
[![Data Size](https://img.shields.io/badge/Records-99%2C457-green?style=for-the-badge)]()
[![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)]()

An end-to-end business intelligence and data analytics project developed in **Microsoft Power BI** analyzing **99,457+ retail shopping transactions** across 10 major shopping malls between **2021 and 2023**. 

This project transforms raw transactional data into interactive, actionable executive dashboards to uncover customer shopping behavior, demographic patterns, product category performance, and payment method adoption.

---

## 📌 Table of Contents
- [Executive Summary](#-executive-summary)
- [Key Performance Indicators (KPIs)](#-key-performance-indicators-kpis)
- [Interactive Dashboards](#-interactive-dashboards)
  - [Page 1: Customer Overview & Demographics](#page-1-customer-overview--demographics)
  - [Page 2: Deep-Dive Category & Payment Analysis](#page-2-deep-dive-category--payment-analysis)
- [Key Business Insights](#-key-business-insights)
- [Strategic Recommendations](#-strategic-recommendations)
- [Dataset Architecture & Dictionary](#-dataset-architecture--dictionary)
- [ETL & Data Modeling Pipeline](#-etl--data-modeling-pipeline)
- [DAX Measures & Calculations](#-dax-measures--calculations)
- [Repository Structure](#-repository-structure)
- [How to Run This Project](#-how-to-run-this-project)
- [Project Team & Credits](#-project-team--credits)

---

## 🚀 Executive Summary

Retail enterprises generate vast transaction volumes, yet extracting meaningful customer purchasing patterns across demographics, mall locations, and payment modes is challenging without intuitive BI solutions.

This project delivers:
- **Comprehensive Demographic Profiling:** Analyzes age brackets and gender behavior to determine dominant customer segments.
- **Product Category Insights:** Identifies high-margin and high-volume categories to optimize inventory turnover.
- **Payment Method Preferences:** Tracks cash vs. card adoption to optimize checkout operations and digital payment campaigns.
- **Geographic Mall Performance:** Evaluates footfall and revenue distributions across 10 shopping centers.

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

## 🖥️ Interactive Dashboards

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
├── assets/                                      # Dashboard visual assets and screenshots
│   ├── dashboard_overview.png                  # High-resolution screenshot of Overview page
│   └── dashboard_detailed.png                  # High-resolution screenshot of Detailed Breakdown page
│
├── data/                                       # Project raw dataset
│   └── customer_data.csv                       # Source transactional dataset (99,457 records)
│
├── CUSTOMER DATA ANALYSIS.pptx                 # Project presentation deck for stakeholders
├── Customer_Data_Analysis_documentation.pdf    # Comprehensive project documentation report
├── DASHBOARDs.pbix                             # Interactive Power BI Desktop project file
├── .gitignore                                  # Git exclusion configuration
└── README.md                                   # Professional project documentation
```

---

## 💻 How to Run This Project

### Prerequisites
- [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Free download, Windows 10/11)
- [Microsoft PowerPoint / PDF Reader](https://www.microsoft.com/) (To view presentation deck & documentation)

### Steps:
1. **Clone the repository:**
   ```bash
   git clone https://github.com/salmanm-11/Customer-Data-Analysis-Power-BI.git
   cd Customer-Data-Analysis-Power-BI
   ```
2. **Open the Dashboard:**
   - Double-click `DASHBOARDs.pbix` to launch the report in **Power BI Desktop**.
3. **Explore the Visuals:**
   - Use the slicers on the left (Year/Month, Mall, Category, Age) to cross-filter across all charts interactively.
   - Switch between page tabs at the bottom to explore both summary and deep-dive views.
4. **Review Documentation & Presentation:**
   - View `Customer_Data_Analysis_documentation.pdf` for complete analysis methodologies.
   - Open `CUSTOMER DATA ANALYSIS.pptx` for client/management reporting slides.

---

## 👥 Project Team & Credits

- **Salman Mohammed** ([GitHub Profile](https://github.com/salmanm-11))
- **Bhavani**
- **Rubha**
- **Puneeth Kumar Reddy**

- **Project ID:** `PRDA-05`
- **Team ID:** `PT1D-CDA-JAN-26-1135`
- **Domain:** Retail & Customer Shopping Analytics

---

⭐ **If you find this project helpful for your learning or portfolio, please consider giving it a star!** ⭐
