# Amazon Sales Data Analysis

Exploratory Data Analysis (EDA) of 100,000 synthetic Amazon sales records

## Problem Statement

Raw sales records do not show on their own what sells, how customers pay, how orders end up or how revenue changes over time. This project uses exploratory data analysis (EDA) on 100,000 Amazon sales records (January 2020 to December 2024) to answer those questions.

**Approach**

1. **Data checks:** structure, data types, missing values and duplicates
2. **Univariate analysis:** categories, payment methods, order status, countries, brands and order amounts
3. **Bivariate analysis:** sales over time, correlations, and order amount against category, status, quantity and unit price
4. **Multivariate analysis:** combinations of category, payment method, order status, price, quantity and month
5. **Other:** sales by day of week and order volume by calendar month

> **Note:** The dataset is synthetic, created for practice. The findings describe this dataset and are not evidence about Amazon's real business.

## Summary of Findings

- **Clean data:** 100,000 rows and 20 columns, with no missing values or duplicate rows.
- **Stable revenue:** Total sales were about 91.8 million. Each year fell between 18.17 and 18.53 million, highest in 2020 and lowest in 2024, a gap of about 2%.
- **Balanced categories:** Each of the six categories earned 15.2 to 15.6 million. Electronics ranked first and Home & Kitchen last.
- **Balanced brands:** Each of the 10 brands earned 9.0 to 9.3 million. CoreTech ranked first and HomeEase last.
- **US-led demand:** The United States placed 70.1% of orders, followed by India (15.1%), Canada (5.8%), the United Kingdom (4.9%) and Australia (4.1%).
- **Mostly non-cash payments:** Credit cards (35.0%) and debit cards (20.0%) led. UPI and Amazon Pay made up 30.1% together, net banking 9.9% and cash on delivery 4.9%.
- **Order status:** 74.6% of orders were delivered, 15.2% shipped, 4.1% pending, 3.0% returned and 3.0% cancelled.
- **Order value is right-skewed:** The mean order was 918 and the median 714, with a maximum of 3,535.
- **What moves order value:** Unit price (correlation 0.72) and quantity (0.59) are the main drivers. Discount has a weak negative link (-0.11) and shipping cost almost none (0.04). Tax also correlates (0.78), but it is part of the total, so it is not an independent driver.
- **No strong seasonality:** Monthly order counts were similar across the year. February was lowest, which is consistent with it having fewer days. Sales by day of week were also nearly flat, highest on Tuesday and lowest on Sunday.
- **Little difference between groups:** Order amounts looked similar across order statuses. Average order amounts for each category and payment method pair stayed between 878 and 956.

## Recommendations

- Keep all categories well stocked, since demand is spread evenly.
- Keep card, UPI and wallet checkout fast and reliable.
- Track pending, returned and cancelled orders by payment method and location.
- Test price and quantity bundles, and check their effect on profit margin.

## Future Work

- Add derived features such as Gross Order Value, Discount Amount and Shipping Cost Ratio.
- Analyze seller performance, regional cancellation rates and discount sensitivity.
- Run statistical tests on differences between groups.
- Build and validate a sales forecasting model.

## Dataset

File: `Dataset/Amazon.csv`

| Group | Columns |
|---|---|
| Order | OrderID, OrderDate, OrderStatus, PaymentMethod |
| Customer | CustomerID, CustomerName |
| Product | ProductID, ProductName, Category, Brand, SellerID |
| Amounts | Quantity, UnitPrice, Discount, Tax, ShippingCost, TotalAmount |
| Location | City, State, Country |

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## How to Run

1. Install the libraries: `pip install pandas numpy matplotlib seaborn notebook`
2. Place `Amazon.csv` in the `Dataset/` folder.
3. Create an `Output/` folder for the saved charts.
4. Open the notebook and run all cells from top to bottom.
