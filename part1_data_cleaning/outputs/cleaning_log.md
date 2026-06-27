## 1.List of issues found
- Extra Spaces and Inconsistent text formatting
- Multiple date formats
- Exact duplicate records
- Missing values in region, ship_mode and discount values
- Duplicate order IDs with conflicting information
- Sales and profit calculation mismatch
- Negative discount values

## 2. Cleaning actions performed
- Preserved the original dataset and created a new sheet "cleaned_orders"
- Cleaned the extra spaces using TRIM and PROPER functions
- Filled Missing regions and ship_mode values as "Unknown"
- Standardised Date formats and created shipping_delay_days
- Removed exact duplicate rows
- Flagged duplicate order_ids with conflicting information
- Applied business rules validations as given
- Created and calculated sales, profits, profit margin and data_quality_check
- Generated data quality summary and pivot summary reports.

## 3. Business rules applied
- Missing Region → Unknown
- Missing ship_mode → Unknown
- Missing discount → 0 where applied
- Negative Discount →  Flagged as "Invalid"
- Ship date before order date → Flagged for review

## 4. Assumptions made
- Missing region and ship_mode values represent "Unknown" information
- Missing discounts were treated as 0 where supporting sales data existed
- Small rounding differences were ignored during validation

## 5. Records removed, if any
- 20 Exact duplicate rows removed

## 6. Records flagged, if any
- 24 order IDs which were found duplicate are flagged for review
- 15 records flagged as Negative Discounts
- 93 records flagged for invalid shipping dates
- 56 sales calculation mismatch found
- 56 profit calculation mismatch found


## 7. Limitations of your cleaning process
- Source data accuracy couldn't be independently verified
- Conflicting duplicate order IDs require manual review
- Validation is limited to the business rules provided in the assignment

