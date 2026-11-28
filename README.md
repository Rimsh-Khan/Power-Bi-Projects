# Croma Mobile Sales Dashboard

An interactive Power BI dashboard that analyses mobile phone sales across brands, models, cities, payment methods and customer ratings.

![Dashboard Preview](dashboard.png)

## Objective
Understand what drives mobile sales at Croma: which brands and models perform best, when customers buy, how they pay, and how satisfied they are.

## Key Metrics
| Metric | Value |
|---|---|
| Total Sales | ₹769M |
| Units Sold | ~19.2K |
| Transactions | ~3.8K |
| Average Price per Unit | ~₹40K |

## Key Insights

**1. Brand performance is very close**
- Apple leads with ₹161.6M in sales (about 21% of the total), followed by Samsung (₹160.0M) and OnePlus (₹153.7M).
- Xiaomi is last at ₹143.8M. The gap between first and last is only about 11%, so no brand dominates the market.
- Apple earns the most revenue with similar units to Samsung (3,932 vs 3,923), which shows its higher price per unit.

**2. Sales are steady through the year, with a mid-year peak**
- Monthly units sold stay in a narrow band of about 1,450 to 1,700.
- July is the best month (1,700 units), followed by March (1,696) and January (1,672).
- February is the weakest (1,451 units). It has fewer days, which explains part of the dip.
- September is the second-lowest month (1,521 units).

**3. Saturday and Monday are the strongest sales days**
- Saturday leads with ₹115M, followed by Monday (₹114M) and Friday (₹112M).
- Wednesday is the weakest day (₹105M), about 9% below Saturday.

**4. Customers use all payment methods evenly**
- UPI 26.3%, Debit Card 25.9%, Cash 25.0%, Credit Card 22.8%.
- UPI is the top method, and Credit Card is the least used.

**5. Customers are mostly satisfied**
- 5-star is the largest rating group, and the counts fall steadily down to 1-star (the smallest group).

**6. Popular models**
- iPhone SE (₹60M), OnePlus Nord (₹58M) and Galaxy Note 20 (₹56M) are the top sellers by sales value.

**7. Wide geographic reach**
- Sales come from many cities across India, including Delhi, Mumbai, Kolkata, Hyderabad, Bangalore, Coimbatore, Indore and Patna.

## Recommendations
- **Run weekday promotions.** Offer deals on Wednesday and Thursday to lift the slowest days.
- **Plan stock for peaks.** Stock up before March and July, and run offers in February and September.
- **Push UPI and card cashback offers.** Payments are evenly split, so small incentives could shift buying habits.
- **Support Xiaomi.** It is the lowest-selling brand, so bundles or exchange offers could close the gap.
- **Feature top models.** Promote iPhone SE, OnePlus Nord and Galaxy Note 20 in campaigns.

## Dashboard Features
- Slicers for Mobile Model, Brand, Day Name and Payment Method
- Month buttons for quick filtering
- KPI cards, map, funnel, line, area, bar and pie charts

## Tools Used
- Power BI (data modelling, DAX measures, visuals)
- Excel / CSV dataset

## Dataset
Columns: Transaction ID, Date, Day Name, Brand, Units Sold, Price Per Unit, Customer Name, Customer Age, City, Payment Method, Customer Ratings, Mobile Model.
