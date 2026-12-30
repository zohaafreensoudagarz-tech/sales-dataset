# Sales Data Analysis and Data Quality Audit

## Project Overview

This project analyses a sales dataset to understand sales performance and identify data-quality problems that may affect business decisions. The work was carried out using **Python in Google Colab**.

The project has two main purposes:

1. **Data quality audit:** identify missing, invalid, inconsistent, unusual, and potentially incorrect values in the sales records.
2. **Sales analysis:** study recorded sales by channel, product category, product, city, region, order status, and available order dates.

The project does not assume that every value in the dataset is correct. Results are presented as provisional where missing or inconsistent data may affect the analysis.

## Project Objectives

- Understand the structure and columns of the sales dataset.
- Check missing values and exact duplicate records.
- Identify invalid quantities, discounts, and customer ratings.
- Find inconsistent text labels, such as spelling and spacing variations.
- Validate Gross Amount and Net Amount calculations.
- Review unusual unit prices and negative-profit records.
- Compare sales across channels, categories, products, cities, and regions.
- Present findings and practical recommendations for improving sales data management.

## Dataset Description

The analysed CSV file contains **9,900 rows and 24 columns**. Each row represents a sales order record. It includes information about orders, customers, employees, campaigns, products, locations, pricing, payments, order status, customer ratings, and sales targets.

Important columns include:

| Column | Description |
|---|---|
| `OrderID` | Unique order reference |
| `OrderDate` | Date of the order |
| `CustomerID` | Customer reference |
| `SalesEmployeeID` | Sales employee reference |
| `CampaignID` | Campaign reference |
| `City`, `Region`, `DeliveryCity` | Location information |
| `Channel` | Sales channel |
| `Category`, `ProductID`, `ProductName` | Product information |
| `Quantity`, `UnitPrice` | Quantity ordered and unit price |
| `DiscountPct` | Discount percentage |
| `GrossAmount`, `NetAmount` | Sales amounts before and after discount |
| `CostAmount`, `Profit` | Recorded cost and profit |
| `PaymentMode` | Payment method |
| `OrderStatus` | Order status |
| `Rating` | Customer rating |
| `Currency` | Currency recorded in the dataset |
| `TargetAmount` | Target amount recorded for the order |

## Tools and Technologies

- **Python** – programming language used for the analysis.
- **Google Colab** – cloud-based notebook environment used to work with the dataset.
- **Pandas** – used for reading, checking, cleaning, grouping, and analysing tabular data.
- **Matplotlib** – used for charts and visual presentation of results.

## Data Quality Checks

The audit identified the following issues in the analysed file:

| Check | Finding |
|---|---:|
| Total records | 9,900 |
| Total columns | 24 |
| Unique order IDs | 9,900 |
| Missing order dates | 6,654 |
| Missing Region values | 300 |
| Missing values in each of Quantity, UnitPrice, DiscountPct, NetAmount, PaymentMode, and Rating | 300 |
| Exact duplicate rows | 0 |
| Negative quantities | 75 |
| Invalid discount percentages | 78 |
| Ratings outside the 1–5 range | 76 |
| Gross Amount formula mismatches | 147 |
| Net Amount formula mismatches | 75 |
| Records with negative recorded profit | 351 |
| Unusually high unit prices flagged for review | 76 |

Some text labels also contain extra spaces, shortened spellings, or inconsistent forms. Examples include `Audio`/`Audi`, `Phones`/`Phone`, `South`/`Sout`, and `UPI`/`UP`.

These differences can split one category into multiple groups during analysis. Similar labels were grouped for comparison where appropriate, but the official values should be confirmed before changing the original records.

## Analysis Performed

### 1. Overall financial summary

The report calculates totals from available numeric values:

- Available Net Amount total: **₹110,921,167.07**
- Recorded Gross Amount total: **₹132,732,368.47**
- Recorded Cost Amount total: **₹90,600,482.05**
- Recorded Profit total: **₹24,369,107.35**
- Average available Net Amount: **₹11,646.49**

These figures are based on values present in the dataset and should not be treated as audited financial statements.

### 2. Sales channel analysis

Recorded Net Amount by channel:

| Channel | Net sales |
|---|---:|
| Online | ₹66,499,341.12 |
| Store | ₹33,232,063.96 |
| Partner | ₹11,189,761.99 |

Online has the highest recorded sales among the three channels.

### 3. Product category analysis

The category labels were grouped for comparison:

| Category | Net sales |
|---|---:|
| Audio | ₹28,657,384.79 |
| Phones | ₹24,812,969.59 |
| Wearables | ₹23,923,556.30 |
| Decor | ₹21,469,114.86 |
| Laptops | ₹12,058,141.53 |

Audio is the leading grouped category by recorded Net Amount.

### 4. City and regional analysis

Kolkata has the highest recorded city-wise Net Amount in the report, closely followed by Mumbai, Noida, and Bengaluru.

Regional results after grouping shortened labels:

| Region | Net sales |
|---|---:|
| South | ₹39,875,278.57 |
| West | ₹26,922,387.95 |
| North | ₹26,658,633.78 |
| East | ₹14,047,738.12 |

South has the highest recorded regional sales.

### 5. Order status and time analysis

The report also reviews order status:

- Delivered: 8,689 records
- Returned: 822 records
- Cancelled: 389 records

Only **3,246 records** have usable order dates. Therefore, the monthly sales chart uses only those records and does not represent the complete dataset.

## Data Cleaning and Validation Approach

The project recommends the following steps before using the data for important business decisions:

1. Keep an unchanged copy of the original CSV file.
2. Check for exact duplicate rows.
3. identify missing values in each column.
4. Check that quantity is positive.
5. Check that discount percentages are within the approved 0%–100% range.
6. Check that customer ratings are between 1 and 5.
7. Standardise text labels after confirming the correct official spelling.
8. Convert date and numeric columns into suitable data types.
9. Compare Gross Amount with `Quantity × UnitPrice`.
10. Compare Net Amount with Gross Amount after discount.
11. Investigate unusual prices and negative-profit records using original business records.

**Important:** The audit identifies issues; it does not mean every flagged value has been safely corrected. Missing values should not be filled with guessed values or automatically replaced with zero. Formula differences and unusual values should be checked against invoices or original records.

## Key Findings

- The dataset contains 9,900 sales records and 24 columns.
- Online is the leading sales channel by available Net Amount.
- Audio is the leading grouped product category.
- South is the leading grouped region.
- Kolkata is the highest city in the recorded city-wise comparison.
- Missing order dates limit the reliability of monthly trend analysis.
- Formula mismatches and inconsistent labels show why data validation is important.

## Business Recommendations

- Make important fields such as order date, quantity, price, discount, and payment mode mandatory where possible.
- Use dropdown lists for region, category, payment mode, and order status.
- Apply validation rules to quantity, discount percentage, and customer rating.
- Recheck gross and net amount calculations using the approved billing formula.
- Investigate unusually high unit prices and negative-profit records.
- Report delivered, returned, and cancelled orders separately.
- Maintain the original dataset, the analysed/cleaned version, and a record of all changes.

## Suggested Repository Structure

You can organise the GitHub repository like this:

```text
sales-data-analysis/
│
├── README.md
├── sales.csv
├── cleaned_sales.csv
├── sales_analysis_report.pdf
├── expanded_sales_analysis_report_8_pages.pdf
├── notebook/
│   └── sales_analysis.ipynb
└── sales_report_charts/
    ├── city.png
    ├── category.png
    ├── region.png
    ├── products.png
    ├── channel.png
    └── monthly.png
```

The structure above is a suggested organisation. Add only the files and folders that you actually upload to your GitHub repository. If your notebook has a different name or location, update the structure accordingly.

## How to Use This Project

1. Download or clone the repository.
2. Open the analysis notebook in Google Colab.
3. Upload the required CSV file when prompted by the notebook, or update the file path in the code.
4. Run the notebook cells in order.
5. Review the data-quality checks, analysis outputs, and charts.
6. Read the PDF report for the findings and recommendations.

## Limitations

- A large number of order dates are missing, so monthly analysis is incomplete.
- Some fields contain missing or invalid values.
- Similar text labels were grouped for analysis, but official labels need confirmation.
- Recorded financial totals may be affected by data-quality issues.
- The results are based only on the supplied dataset and do not establish the actual performance of a real company.

## Conclusion

This project demonstrates how Python and Google Colab can be used to examine sales data, identify data-quality issues, analyse business performance, and communicate findings through a report and charts. The analysis indicates that Online is the leading channel, Audio is the leading grouped category, and South is the leading region by recorded Net Amount. It also highlights that reliable business decisions depend on complete, consistent, and validated data.

---

**Project type:** BBA / Business Analytics project  
**Project title:** Sales Data Analysis and Data Quality Audit  
**Tools:** Python, Google Colab, Pandas, Matplotlib  
**Currency in dataset:** INR
