# Vendor Performance Analysis

A data pipeline and analysis project that digs into vendor purchasing and sales data to figure out which vendors are actually worth the money, where cash is getting stuck in unsold stock, and whether buying in bulk is worth it.

## What this project does

I pulled raw purchase, sales, and freight data (originally spread across separate CSVs) into a SQLite database, wrote a SQL query to merge it all into one clean vendor summary table, and then used Python to explore it and answer a few real business questions:

- Which vendors and brands bring in the most sales?
- How much of total spending is tied up in just a handful of vendors?
- Does buying in bulk actually lower the price per unit?
- Which vendors have slow-moving stock sitting around?
- Is there a real difference in profit margins between top-selling and low-selling vendors?

## What I found

- Just 10 vendors make up **65.69%** of all purchase spending — Diageo alone is over 16% of it. That's a lot of eggs in a few baskets.
- Buying in bulk really does bring the price down — from **$39 a unit** for small orders to under **$11** for large ones. That's a 72% drop.
- Almost **$2.71M** is sitting in unsold inventory across vendors.
- Here's the surprising one: the vendors with the highest sales actually have *lower* profit margins (31%) than the smaller, lower-selling vendors (41%). I ran a statistical test to confirm it wasn't random — it's a real, significant difference.
- There's also a specific list of brands that have great margins but barely any sales — good candidates for a marketing push.

## Why it matters

This isn't just "here are some numbers" — it points to actual decisions a business could make: which vendor relationships carry the most risk if something goes wrong, where to push for better bulk-order terms, which slow-moving stock to deal with first, and which brands deserve more marketing attention.

## What's in here

- The data pipeline scripts (ingestion + summary table generation)
- The exploratory analysis notebook
- The main analysis notebook with all the business questions and findings
- The cleaned vendor summary dataset
- A documentation report summarizing the whole project

## Limitations

This is based on cumulative totals, not a time series — so it doesn't show trends or seasonality. There are also a few data quality issues worth flagging (some transactions show negative profit or zero revenue), and the "top vs. low performing" grouping is a simple split by sales volume, not a deep dive into why each vendor behaves the way it does.