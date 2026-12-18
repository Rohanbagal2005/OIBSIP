# Data Analytics — Level 1, Task 3: Cleaning Data

**Intern:** Rohan Suresh Bagal  
**Track:** Data Analytics | **Program:** Oasis Infobyte — SIP (`OIB/D2/IP7966`)  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## Project Overview
End-to-end data cleaning and validation workflow transforming a raw, messy Indian retail dataset (`dirty_retail_data.csv`) into an analysis-ready dataset (`cleaned_retail_data.csv`) using Python in VS Code.

## Cleaning Pipeline
1. **Initial Data Quality Report:** Audited schema, data types, missing counts, duplicates, formatting issues, and value range anomalies across 2,620 raw rows × 12 columns.
2. **Deduplication & Standardization:**
   - Removed **120 exact duplicate rows** (2,620 → 2,500 unique transactions; 0 duplicate `OrderID`s).
   - Stripped whitespace and standardized casing, abbreviations, and typos across `Gender` (15 → 3), `City` (17 → 5), `Category` (16 → 4), and `PaymentMethod` (16 → 5).
   - Parsed mixed `OrderDate` formats (`YYYY-MM-DD`, `YYYY/MM/DD`, `DD/MM/YYYY`, `DD-MM-YYYY`) into `datetime64[ns]` (`2024-01-01` to `2025-12-30`).
   - Cleaned `UnitPrice_INR` strings (`₹`, `INR`, commas, spaces) into `float64`.
3. **Missing Values Imputation (951 → 0 nulls):**
   - Chronological forward-fill/backward-fill for `OrderDate` (62).
   - Explicit placeholders for `CustomerID` (`Unknown`, 50) and `CustomerName` (`Unknown Customer`, 37).
   - Leakage-safe category-wise valid median imputation for `UnitPrice_INR` (87; overall valid median fallback for 2 rows missing both category and price).
   - Mode imputation for `Gender`, `City`, `Category`, and `PaymentMethod`.
   - Median imputation for `Age` (41.0), `Quantity` (2.0), and `Discount_Percent` (10.0).
4. **Outlier Detection & Correction:** Flagged and fixed **84 invalid/extreme values** (`Age`: 18, `Quantity`: 25, `UnitPrice_INR`: 24, `Discount_Percent`: 17) with domain-valid medians and verified **0 IQR outliers remaining** within every category.
5. **Feature Engineering & Validation:** Added 8 engineered columns (`GrossAmount_INR`, `DiscountAmount_INR`, `NetAmount_INR`, `OrderYear`, `OrderMonth`, `OrderMonthName`, `OrderDayOfWeek`, `AgeGroup`) and passed all **9 automated quality assertions**.

## Before vs After Summary
| Metric | Before Cleaning | After Cleaning |
| :--- | :---: | :---: |
| Total Rows | 2,620 | 2,500 |
| Total Columns | 12 | 20 |
| Exact Duplicate Rows | 120 | 0 |
| Missing Values | 997 | 0 |
| Invalid / Extreme Values* | 84 | 0 |
| Distinct Non-Null Category Variants (4 cols) | 64 | 17 |
| `OrderDate` Type | `object` | `datetime64[ns]` |
| `UnitPrice_INR` Type | `object` | `float64` |

*\*Counted after deduplication.*

## Files Included
- `cleaning_data.ipynb` — Complete step-by-step Jupyter Notebook with code, charts, and observations.
- `dirty_retail_data.csv` — Raw messy input dataset (2,620 × 12).
- `cleaned_retail_data.csv` — Final cleaned & feature-engineered dataset (2,500 × 20).
- `cleaning_quality_summary.png` — Before vs After data quality impact & verified category revenue chart.