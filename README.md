# 🛍️ Myntra Sales & Product Analytics Dashboard

An interactive two-page **Power BI** report analysing orders, revenue, city tiers, brands and product inventory for a Myntra-style fashion e-commerce business.

> Learning / portfolio project using sample data. Not affiliated with or endorsed by Myntra.

## 🎯 Business questions
- How many orders are there, and how much revenue do they bring?
- Which categories and brands get the most orders?
- Which city tiers contribute the most?
- How many orders are delivered, shipped, cancelled or returned?
- How is the product catalog and stock distributed?

## 📊 Report pages

| Page | What it shows |
|---|---|
| **Sales Overview** | Total orders and revenue, orders by category, brand and city tier, with Category, Brand and City Tier slicers |
| **Product Analysis** | Product distribution, size-wise inventory view, revenue by brand and city tier, order status split, product table |

## 🔑 Key insights

| Area | Finding |
|---|---|
| Scale | About 1.8 lakh orders and 2,500 SKUs |
| Revenue | Over ₹117 Cr net revenue across all order statuses; only about a quarter is from delivered orders |
| Order status | Delivered, Shipped, Cancelled and Returned are each about 25% |
| Top categories | Kids Wear (~13%), School Shoes (~12%), Face Wash (~9%) |
| Top brands | Nike, HRX and H&M, each around 11%; competition is very close |
| City tiers | Tier 2 ~50%, Tier 1 ~37%, Tier 3 ~13% |
| Payment modes | Evenly split, about 20% each |
| Ratings | Average web rating about 4.1 / 5 |

## 💡 Recommendations
- **Reduce cancellations and returns.** Together they are about half of all orders. Record reasons and compare by category, brand, city and payment mode.
- **Keep high-demand categories in stock**, starting with Kids Wear and School Shoes.
- **Focus on Tier 2 cities**, the largest order base.

## 🗂️ Data model

| Table | Description |
|---|---|
| `myntra_orders_master` | All orders (main fact table) |
| `myntra_product_catalog` | SKU, brand, category, base price, size-wise stock, season |
| `myntra_web_catalog` | Web rating and review count per SKU |
| `myntra_festive_orders`, `myntra_summer_orders`, `myntra_winter_orders` | Seasonal subsets of orders |

Orders and web catalog link to the product catalog on `SKU`. Seasonal tables link to the orders table on `Order ID`.

## 🧮 DAX measures

```DAX
Total Orders      = COUNT(myntra_orders_master[Order ID])

Total Revenue     = SUM(myntra_orders_master[Net Revenue])

Total Products    = COUNT(myntra_product_catalog[Product Number])

Delivered Orders  =
CALCULATE([Total Orders], myntra_orders_master[Order Status] = "Delivered")
```

## 🧹 Data preparation (Power Query)
- Set data types and renamed columns
- Trimmed extra spaces from text fields
- Standardised brand name spelling
- Split product name into name and product number
- Parsed order dates, leaving unreadable values blank

## 🚀 How to use
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Open `Myntra_Dashboard.pbix`.
3. To refresh data, update the CSV paths under **Transform data → Data source settings**.

## 🛠️ Tools
Power BI Desktop · Power Query (M) · DAX
