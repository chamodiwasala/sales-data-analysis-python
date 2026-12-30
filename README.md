# Sales Data Analysis Using Python

An analysis of 12 months of electronics sales data (2019), completed as Week 2 of my internship.

## Questions
1. Which months sell the most?
2. Which products sell the most?
3. Which cities bring in the most revenue?
4. What time of day do people order?
5. Which day of the week sells the most?

## Tools
Python, Google Colab, Pandas, NumPy, Matplotlib

## What I did
- Combined 12 monthly CSV files into one table (186,850 rows)
- Removed blank rows, repeated header rows and duplicates (185,652 rows left)
- Created Sales, Month and City columns
- Analysed and charted sales by month, product, city and hour

## Results

![Monthly sales](monthly_sales.png)
![Top products](top_products.png)
![Sales by city](sales_by_city.png)
![Orders by hour](orders_by_hour.png)
![Sales by day](sales_by_day.png)

## Key insights
- **Best month:** December had the highest sales, at $4.6 million. This may be because of Christmas shopping.
- **Units vs money:** AAA batteries sold the most units (30,981) but earned only about $93,000. The MacBook Pro sold 4,724 units but earned $8.0 million, because each one costs $1,700.
- **Best city:** San Francisco earned the most, at $8.3 million, about 24% of all sales.

## How to run
Open `Sales_Data_Analysis.ipynb` in Google Colab and choose **Runtime > Run all**. The data downloads automatically.

## Data source
Public dataset from [KeithGalli/Pandas-Data-Science-Tasks](https://github.com/KeithGalli/Pandas-Data-Science-Tasks).
