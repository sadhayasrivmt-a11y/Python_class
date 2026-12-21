# Python_class

## Indian Orders Dashboard

A lightweight, client-side dashboard for exploring a synthetic Indian e-commerce order dataset. It uses only browser-native HTML, CSS, and JavaScript; no build step or external packages are required.

### Files

- `orders.csv` — 1,000 synthetic orders with the schema below.
- `dashboard.html` — interactive order analytics dashboard.
- `SKILL.md` — reusable instructions for generating the dataset and building the dashboard.

All records are synthetic and intended for demonstration.

### Run locally

From this directory, start Python's built-in HTTP server:

```sh
python -m http.server 8765
```

Open [http://localhost:8765/dashboard.html](http://localhost:8765/dashboard.html). Over HTTP, the dashboard automatically loads `orders.csv` from the same directory. To use a different dataset, select **Import CSV** and choose a CSV file with the required columns. When opening the HTML directly from disk, use **Import CSV** instead of auto-load.

### Dashboard features

- KPI cards for Total Revenue, Total Orders, Average Order Value, and Delivered %.
- Date range, category, and status filters.
- Revenue over time, plus category and city revenue breakdowns.
- Searchable, paginated order table.
- CSV import with required-column and data validation.

All KPIs and visualizations respond to the filters. Revenue is the sum of each filtered order's `amount`; average order value is revenue divided by the number of filtered orders; Delivered % is delivered orders divided by all filtered orders.

### CSV schema

`orders.csv` has one header row and one order per data row. Monetary values are INR numbers without currency symbols; dates use `YYYY-MM-DD`.

| Column | Description |
| --- | --- |
| `order_id` | Unique order identifier |
| `order_date` | Order date |
| `customer_id` | Synthetic customer identifier |
| `customer_name` | Synthetic customer name |
| `city` | Customer city |
| `state` | Indian state or union territory |
| `product` | Product name |
| `category` | Product category |
| `quantity` | Units ordered |
| `unit_price` | Price per unit in INR, before discount |
| `discount_pct` | Discount percentage |
| `amount` | Net order line total in INR |
| `payment_method` | Payment option |
| `order_status` | Order fulfillment status |

`amount` is calculated as `quantity * unit_price * (1 - discount_pct / 100)`.
