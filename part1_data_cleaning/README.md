## 1. Problem summary
The raw data consists issues such as inconsistent text formatting, missing values, multiple date formats, duplicate recordss, invalid discounts and calculation mismatch. The main objective of this project was to clean the dataset, validate the business rules, document all issues found, and create summary reports using Excel.

## 2. Dataset description
The dataset contains retail sales information such as:
- Order details (order_id, order_date, ship_date)
- Customer information
- Product category and sub-category
- Sales, Cost, Profit and Discount Information
- Shipping details
- Payment and order status
Original Records: **932**
Final records after cleaning: **912**

## 3. Tools used
- Microsoft Excel
   - Pivot Tables
   - Excel Functions
     - TRIM, PROPER, IF Condition, YEAR, TEXT, COUNTIF, ROUND, ABS
    
## 4. Cleaning steps performed
1. Raw data Preservation
Created and performed all cleaning activites in cleaned_orders.xlsx separately and preserved raw data.
2. Text Cleaning
- Used TRIM and PROPER function to remove leading and trailing spaces
- Standardised text capitalization
- Corrected inconsistent text formatting
- Replaced missing region and ship_mode as "Unknown" 
3. Date Validation
- Standardised ship_date and order_date formats
- Converted text based dates to valid excel dates
- Created shipping_delay_days columns
- Identified records where ship_date occured before order_date
4. Handling Duplicates
- Identifed exact duplicate rows and removed them
- Flagged duplicate order_ids containing conflicting information
5. Business Rule Validation
- Missing Region → Unknown
- Missing ship_mode → Unknown
- Missing discount → 0 where applied
- Negative Discount →  Flagged as "Invalid"
- Ship date before order date → Flagged for review
6. Calculated Columns
Created the following columns:
 -cleaned_discount
 -calculated_sales
 -calculated_profit
 -profit_margin
 -shipping_delay_days	
 -order_month
 -order_year	
 -data_quality_flag

## 5. Business rules applied
- Missing Region → Unknown
- Missing ship_mode → Unknown
- Missing discount → 0 where applied
- Negative Discount →  Flagged as "Invalid"
- Ship date before order date → Flagged for review

## 6. Summary of data quality issues found
Missing Region Values - 25
Missing Ship mode Values - 22
Missing Discount - 22
Exact Duplicate Records	- 20
Duplicate Order ID Records Flagged	- 24 (12 Order IDs have been found 2 times each)
Negative Discount Records - 15
Invalid Shipping Records - 93
Sales Calculation Mismatches - 56
Profit Calculation Mismatches - 56

## 7. Summary of final pivot reports
The file includes pivot summaries for:

- Sales and profit by region
- Sales and profit by category and sub-category
- Order count by ship mode
- Profit margin by customer segment
- Refunded/cancelled/failed orders by region
- Monthly sales trend

## 8. Key business insights
- East Region generated the highest profit among all regions
- Technology category contributed significantly to overall revenue
- A noticeable number of orders contained shipping or discount-related data quality issues
- Standard Class was the most frequently used shipping mode
- Monthly sales varied across both years, showing seasonal fluctuations
- Around 56 records contained sales and profits calculation mismatches, which indicated the importance of reviewing the dataset

## 9. Assumptions and limitations
Assumptions:
   - Missing region and ship_mode values represent "Unknown" information
   - Missing discounts were treated as 0 where supporting sales data existed
   - Small rounding differences were ignored during validation

Limitations:
   - Source data accuracy couldn't be independently verified
   - Conflicting duplicate order IDs require manual review
   - Validation is limited to the business rules provided in the assignment

## 10. Screenshots included
The repository includes screenshots showing:

- Raw dataset preview
- Cleaned dataset preview
- Pivot summary output 1 : Sales and profit by category and sub-category
- Pivot summary output 2 : Profit margin by customer segment
