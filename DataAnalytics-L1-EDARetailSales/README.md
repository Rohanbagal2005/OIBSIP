# Exploratory Data Analysis (EDA) on Retail Sales Data

**Internship Track:** Data Analytics  
**Level & Task:** Level 1 — Task 1  
**Intern Name:** Rohan Suresh Bagal  

## Project Overview
This project performs a comprehensive Exploratory Data Analysis (EDA) on a retail sales dataset containing **20,000 transactions** across 2023–2024 to uncover sales trends, product performance, customer purchasing behavior, and profitability drivers.

## Dataset Details
- **File:** `sales_data_20k_enhanced.csv`
- **Records:** 20,000 rows × 17 columns (0 missing values, 0 duplicates)
- **Time Period:** January 2023 – December 2024
- **Key Features:** `OrderDate`, `City`, `SalesChannel`, `Category`, `Product`, `Quantity`, `UnitPrice`, `Discount_Percent`, `TotalSales`, `Profit`, `PaymentMethod`, `OrderStatus`

## Tools & Libraries Used
- Python 3
- Pandas & NumPy
- Matplotlib & Seaborn
- Jupyter Notebook

## Key Analyses Performed
1. **Data Inspection & Descriptive Statistics:** Checked shape, data types, missing values, duplicates, and summary metrics (mean, median, mode, standard deviation).
2. **Time Series Analysis:** Analyzed monthly and quarterly revenue trends across 2023–2024 using line charts.
3. **Geographic & Channel Analysis:** Evaluated sales performance across 5 cities and 4 sales channels (Mobile App, Website, Amazon, Flipkart).
4. **Product & Category Performance:** Identified the Top 10 revenue-generating products and compared total revenue across product categories.
5. **Correlation Analysis:** Built a correlation matrix heatmap to evaluate relationships between `Quantity`, `UnitPrice`, `Discount_Percent`, `TotalSales`, and `Profit`.
6. **Order Fulfillment & Discount Impact:** Analyzed order completion vs. cancellation/return rates and measured how discount tiers affect average profit.

## Key Business Recommendations
1. **Optimize Discounting:** Cap blanket 15%–20% discounts on high-ticket items, as higher discounts reduce profit per order by ~18.6% without increasing order volume.
2. **Reduce Cancellations & Returns (~28.7% Leakage):** Strengthen order verification (especially for Cash on Delivery and Electronics) and improve product listings to boost the 57.0% delivery rate.
3. **Prioritize High-Ticket Electronics & Cross-Selling:** Maintain strong inventory for top SKUs (**Smartphone X**, **Laptop Pro 15**) and bundle accessories like **Headphones BT** to grow average order value.
