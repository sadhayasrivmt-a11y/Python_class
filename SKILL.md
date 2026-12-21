---
name: indian-orders-dashboard
description: Generate a reproducible synthetic Indian e-commerce orders CSV and build a standalone INR dashboard for it.
---

# Indian orders dashboard skill

Use this skill when creating or updating the synthetic Indian order dataset and its browser-based analytics dashboard. Keep `orders.csv`, `dashboard.html`, and this skill in the same directory.

## CSV schema

The CSV has one header row and exactly one order per data row. The required columns, in order, are:

| Column | Meaning | Example / format |
| --- | --- | --- |
| `order_id` | Unique order number | `1001` |
| `order_date` | ISO calendar date | `2026-01-01` |
| `customer_id` | Stable customer key | `CUST0007` |
| `customer_name` | Synthetic Indian customer name | `Sneha Khan` |
| `city` | Indian city | `Coimbatore` |
| `state` | Indian state or union territory | `Tamil Nadu` |
| `product` | Product title | `Wireless Mouse` |
| `category` | Product category | `Electronics` |
| `quantity` | Integer quantity, at least 1 | `2` |
| `unit_price` | Price in INR before discount | `540` |
| `discount_pct` | Discount percentage | `10` |
| `amount` | Net line total in INR | `972.0` |
| `payment_method` | Payment option | `UPI` |
| `order_status` | Fulfillment outcome | `Delivered` |

Calculate each amount as `quantity * unit_price * (1 - discount_pct / 100)`. Use UTF-8 CSV, ISO dates, numeric values without currency symbols, and valid CSV quoting for text fields.

## Generate the synthetic data

1. Use Python's standard library (`csv`, `random`, and `datetime`) so generation needs no third-party packages.
2. Set a fixed random seed for repeatability. Create a product catalog mapping product names to categories and INR prices, a city-to-state mapping, a set of synthetic Indian names, and lists for payment methods and statuses.
3. Generate exactly 1,000 order records with sequential unique IDs. Choose dates from the requested time period, customers from a bounded synthetic customer pool, and product/location/payment/status values from those lists. Compute `amount` using the formula above and round to two decimal places.
4. Write `orders.csv` with `csv.DictWriter`, the schema columns in the documented order, and `newline=""`. Check that the output contains one header plus 1,000 rows and that the IDs are unique.
5. To reproduce this task's data profile, use order IDs `1001`–`2000`, dates across 2026, 250 synthetic customer IDs, cities Bengaluru, Chennai, Coimbatore, Delhi, Hyderabad, Kochi, Madurai, Mumbai, and Pune, and a mix of Delivered, Shipped, Cancelled, and Returned orders. Use realistic catalog items such as Headphones, Keyboard, Running Shoes, Backpack, Water Bottle, Desk Lamp, T-Shirt, Wireless Mouse, Notebook, and Pen Set; keep each product's category and price consistent.

## Build the dashboard

1. Create a self-contained `dashboard.html` using semantic HTML, responsive CSS, and browser-native JavaScript; do not require a build step or external chart library.
2. Load `orders.csv` with `fetch("orders.csv")` when the page is served over HTTP(S). Provide an Import CSV button and a file input for manual selection, including when opened outside HTTP.
3. Parse CSV rows with quote/escaped-quote support and verify the required columns before rendering. Display readable errors for missing or invalid data.
4. Add INR-formatted KPI cards for Total Revenue, Total Orders, Average Order Value, and Delivered %. Define Delivered % as delivered order count divided by all filtered orders. Add start/end dates, category and status filters; every KPI and chart should reflect those filters.
5. Add a Revenue over time visualization, revenue breakdowns by category and city, and a searchable orders table. Escape imported values before adding them to HTML, handle empty results, and keep the layout usable on narrow screens.
6. Verify with a local HTTP server and a browser. Confirm that the default CSV loads, importing another valid CSV updates the dashboard, filters and search update the visible results, and an invalid CSV produces a useful error.

## Verification

From the directory containing the files, run:

```sh
python -m http.server 8765
```

Open `http://localhost:8765/dashboard.html` in a browser. The dashboard should fetch `orders.csv` from the same directory automatically.
