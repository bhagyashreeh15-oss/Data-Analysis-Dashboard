UAE Beverage Sales Dashboard (2020 - 2025)

An Excel dashboard project analysing beverage sales across the UAE to understand
sales performance, discounting, and customer behaviour.

## Business questions
- How have net sales trended from 2020 to 2025?
- Which categories, cities and store types drive sales?
- Do discounts increase sales?
- How do customers differ by gender, and how do they rate products?

## Dataset
- 5,000 transactions, January 2020 to December 2025
- Columns: Sale_Id, Category, Price, Quantity, Sales, Discount_%, Net_Sales,
  Date, Day, Month, Year, Country, City, Store_Type, Gender, Rating
- 7 categories (e.g. Camel milk, Arabic coffee, Juice), 7 emirates, 5 store types
- Source: https://www.kaggle.com/datasets/ajitjha01/sales-dataset-uae-beverages
- The dataset has no cost, customer ID, or production data, so profit and
  repeat-purchase analysis were out of scope.

## Dashboards
**1. Sales Dashboard:** KPI cards (total sales, net sales, units sold, discount,
transactions, average discount, average rating), net sales trend by year,
month-on-month growth heat map, sales by category, city and store type.

Sales Dashboard Image
<img width="523" height="242" alt="Sales Dashboard Image" src="https://github.com/user-attachments/assets/3f02d88a-5974-46df-9020-8fa561632fba" />

Customert Dashbaord
<img width="440" height="259" alt="Csutomer Dashboard Image" src="https://github.com/user-attachments/assets/b9322e50-c33a-40b2-ab5b-a57ca2e5c64d" />


**2. Customers Dashboard:** gender split, sales and transactions by city and
gender, category performance by weekday, rating analysis, discount impact by
quantity, and a category performance score.

Slicers for Year, Month and Weekday filter the connected charts.

## Tools and techniques
Excel: PivotTables and PivotCharts, slicers, SUMIFS / COUNTIFS / AVERAGEIFS,
INDEX-MATCH, RANK, sparklines, conditional formatting, and a weighted scoring
model (40% net sales, 20% units sold, 20% discount, 20% rating).

## Key insights
1. Net sales have been flat since 2020, between about 237k and 264k a year.
2. Camel milk (28%) and Arabic coffee (20%) make up about 48% of net sales.
3. Discounts total 277.6k (15% of gross sales) but do not increase units per
   transaction, so deeper discounts reduce revenue per sale.
4. Gender is split about 49/49/2 (Female/Male/Other); women spend about 5% more
   per transaction.
5. Ratings are spread evenly from 1 to 5, so the 3.0 average hides a wide spread.

## KPI definitions
- Net Sales = Sales x (1 - Discount %)
- Discount amount = Sales - Net Sales
- Average discount % = Discount amount / Total Sales
- Average transaction value = Net Sales / Number of transactions

## Limitations and next steps
- The data appears to be sample data, so findings describe this dataset only.
- Add cost data to analyse profit, and customer IDs to analyse retention.
- Rebuild the dashboard in Power BI with DAX measures.

## Files
- `UAE_Beverage_Sales_Dashboard.xlsx`: working file with data, pivots, dashboards
- `images/`: dashboard screenshots


