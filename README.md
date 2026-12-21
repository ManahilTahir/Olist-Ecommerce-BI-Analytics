# Olist E-Commerce BI Analytics Dashboard

An interactive **Power BI** executive dashboard analyzing **99,441 Brazilian e-commerce orders ($13.59M in revenue)** from the Olist public dataset (2016–2018). Built to demonstrate end-to-end **Star Schema data modeling**, **Power Query ETL**, and **custom DAX time intelligence**.

![Dashboard Preview](dashboard_preview.png)

## Project Overview
This project transforms 9 raw, relational CSV tables into a clean business intelligence solution tracking revenue growth, customer retention, logistics efficiency, and review scores across Brazil.

## Key Metrics
| Metric | Value |
| :--- | :--- |
| **Total Revenue** | $13.59M |
| **Total Freight** | $2.25M |
| **Total Orders** | 99,441 |
| **Unique Customers** | 96,096 |
| **On-Time Delivery Rate** | 93.2% |
| **Average Review Score** | 4.09 / 5.00 |

## Tech Stack
* **Power BI Desktop** (Data Modeling, Visualization, Interactive Slicers)
* **Power Query (M)** (ETL, Deduplication, Merging, Data Cleaning)
* **DAX** (Custom KPI Measures, Time Intelligence, Conditional Formatting)
* **Dataset:** [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## Data Modeling & ETL Highlights
* **Star Schema Architecture:** Connected 9 relational tables (`orders`, `order_items`, `order_payments`, `order_reviews`, `products`, `customers`, `sellers`, `geolocation`, and `Dim_Date`) with clean `1:*` and `1:1` single-direction relationships.
* **Geolocation Deduplication:** Aggregated **1,000,000+ raw zip-code rows** down to **~19,015 unique zip-code prefixes** (averaging latitude/longitude) to eliminate many-to-many bottlenecks.
* **Category Translation:** Merged Portuguese product categories with English translations via a Left Outer Join in Power Query and standardized formatting.
* **Dedicated `_Measures` Table:** Centralized 15+ production DAX measures including MoM Revenue Growth %, On-Time Delivery %, and Unique Customer counts (`customer_unique_id`).

## Key Insights
* **Top Categories:** *Bed Bath Table* and *Health & Beauty* lead overall revenue generation.
* **Payment Preferences:** Credit cards account for the majority of transactions (~73.8%), followed by Boleto (~19.4%).
* **Regional Concentration:** Order volume is heavily concentrated in São Paulo (SP), Rio de Janeiro (RJ), and Minas Gerais (MG).
* **Delivery & Ratings:** Late deliveries correlate directly with drops in customer review scores.

## How to Use
1. Download `Olist_Ecommerce_Dashboard.pbix` from this repository.
2. Open it in **Power BI Desktop** (free).
3. Use the top slicers (*Date, Category, State, Order Status*) to explore interactive insights.
*(A static PDF export is also included for quick preview without Power BI.)*


