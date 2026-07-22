# Cafe Sales Analysis — Dirty Data Cleaning & EDA

## About this project
This notebook works on a real-world messy cafe sales dataset
containing invalid entries, mixed data types, and missing values
across multiple columns. The project covers the complete data
analysis pipeline — from raw dirty data to clean insights.

## Dataset
Dirty Cafe Sales dataset from Kaggle
Contains 10,000 rows of intentionally messy sales transaction data
with ERROR, UNKNOWN, and null values across all columns.

## What this notebook covers

### Data Cleaning
- Replaced invalid text entries (ERROR, UNKNOWN) with NaN
- Converted object columns to correct numeric and datetime types
- Handled missing values differently based on column type
- Verified Total Spent = Quantity x Price Per Unit
- Retained numerical nulls intentionally to avoid distorting analysis

### Questions explored
- Which month had the highest and lowest sales by quantity and revenue?
- Which item is most and least popular by units sold?
- Which item generates the most total revenue?
- Do customers prefer Takeaway or In-store?
- Which payment method is most preferred?

### Key findings
- Sales follow a quarterly cycle — steady for two months then
  a surge in the third month, with February as the sole exception
- Price point does not drive demand — Salad is the most expensive
  item yet generates the highest revenue, while Cookie is mid-priced
  but records the lowest sales and revenue
- Customer preferences are exceptionally balanced — 50/50 split
  between Takeaway and In-store, and 33% each across all three
  payment methods

## Tools used
- Python
- Pandas
- NumPy
- Matplotlib

## What I learned
Handling real-world messy data is fundamentally different from
clean tutorial datasets. Key lesson — the decision to fill or
keep NaN depends entirely on how that column will be used in
analysis, not just on whether nulls exist.

## Author
Yash Pawar — BSc Data Science Student, MIT ACSC Alandi, Pune
GitHub: https://github.com/yashpawar-ds
LinkedIn: https://www.linkedin.com/in/yash-pawar-aaa6ba382/
Kaggle: https://www.kaggle.com/yashpawar7053
