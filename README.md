# Amazon India Product Dashboard (Excel)

An Excel dashboard that answers one question for a business owner: **which products and categories stand out, and how far can you trust the star ratings?**

![Dashboard](dashboard_screenshot.png)

## The key finding

A 5-star rating means little on its own. In this data, some products have a perfect 5.0 from only a handful of people, while one product holds 4.4 stars from about 427,000 people. The dashboard shows two views side by side:

- **Most-rated:** the products the most customers have rated (popular and proven).
- **Best-rated (1,000+ ratings):** the highest-scoring products that also have enough ratings to be believable.

## What the data shows

- 1,351 unique products, average rating 4.09, average discount 47%, about 23.8 million ratings in total.
- About 75% of products are rated 4.0 or higher. 41 are rated below 3.5 and are worth reviewing.
- Computers & Accessories has the deepest discounts (53% on average) and the highest rating of the large categories (4.15).
- Bigger discounts did not bring better ratings: 4.16 stars for products under 20% off, 4.02 for products 80% off or more.

## What is in the workbook

| Sheet | What it does |
|---|---|
| **Dashboard** | Headline numbers, four key points and six charts. |
| **Read Me** | Plain-language guide to the dashboard, plus how the data was cleaned. |
| **Summary** | The tables behind the charts. Every number is an Excel formula (COUNTIF, AVERAGEIFS, SUMIFS, INDEX/MATCH). |
| **Clean_Data** | The cleaned product list. Change a value and everything updates. |

Blue cells in the Summary sheet are inputs you can change, for example the minimum number of ratings (default 1,000).

## How the data was cleaned

- The source file had 1,465 rows. 114 repeated a product ID, so one row per product was kept (1,351 products).
- Prices, discounts and rating counts were stored as text (such as ₹1,099 and 64%) and were converted to numbers.
- One rating was a stray "|" and was left blank. Two products with no rating count were left blank, not guessed.
- Categories were split into main category and sub category.
- Review text, reviewer IDs and links were left out. They are not needed for the numbers and the reviewer IDs belong to real people.

## Limits

This is a single snapshot of product listings and ratings. It cannot show who buys, how many units sold, or how things change over time. Charts by category cover the 4 largest categories only, because the other 5 have just 1–2 products each.

## Tools

Excel (formulas and charts). Data cleaning and workbook build done with Python.

## Contact

Freelance data analysis and dashboards: mutiomark406@gmail.com
