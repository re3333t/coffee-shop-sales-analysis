# Sales Analysis Formulas

The analysis uses the columns in `coffee-shop-sales-revenue.csv` directly. Let row `i` represent one transaction record and let `p` represent a product ID.

## Revenue

Revenue for a transaction:

```text
revenue_i = transaction_qty_i * unit_price_i
```

Total revenue:

```text
total_revenue = sum(revenue_i)
```

This calculation does not apply tax, discounts, or currency conversion.

## Quantity sold

Total quantity sold:

```text
total_quantity = sum(transaction_qty_i)
```

Quantity sold for product `p`:

```text
quantity_by_product(p) = sum(transaction_qty_i where product_id_i = p)
```

The best-selling product is the product ID with the greatest `quantity_by_product`.

## Revenue by product

Revenue for product `p`:

```text
revenue_by_product(p) = sum(revenue_i where product_id_i = p)
```

The highest-revenue product is the product ID with the greatest `revenue_by_product`.

## Top five products

Top five products by quantity sold:

```text
top_five_by_quantity = quantity_by_product.nlargest(5)
```

Top five products by revenue:

```text
top_five_by_revenue = revenue_by_product.nlargest(5)
```

Both rankings use product-level totals, not individual transaction rows.

## Data checks

The script also reports the number of missing values, duplicate rows, records with `transaction_qty <= 0`, and records with `unit_price <= 0`.
