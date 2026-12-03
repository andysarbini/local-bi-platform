# Data Model Documentation

## 1. Purpose

This document describes the analytical data model built from the Northwind sample database in PostgreSQL. The model is organized as a simple star schema in the `mart` schema to support sales analysis in Apache Superset and other BI tools.

The objects described below are PostgreSQL **views**, not separately materialized tables.

## 2. Source Database

The source database is named `northwind` and uses the `public` schema. The analytical model uses selected operational tables:

| Source table | Role in the model | Validated row count |
|---|---|---:|
| `orders` | Order header and transaction context | 830 |
| `order_details` | Order-line products, quantities, prices, and discounts | 2,155 |
| `customers` | Customer attributes | 91 |
| `products` | Product attributes | 77 |
| `categories` | Product category descriptions | 8 |
| `suppliers` | Product supplier attributes | 29 |
| `employees` | Sales representative and reporting hierarchy | 9 |
| `shippers` | Shipping company attributes | 6 |

Other Northwind source tables remain available in the source database but are not currently part of this analytical star schema.

## 3. Model Overview

The central fact view is `mart.fact_sales`. It is related to five dimension views:

- `mart.dim_customer`
- `mart.dim_product`
- `mart.dim_employee`
- `mart.dim_shipper`
- `mart.dim_date`

The enriched view `mart.vw_sales_enriched` combines the fact and dimension attributes for convenient BI exploration.

### Logical star schema

```mermaid
erDiagram
    DIM_CUSTOMER ||--o{ FACT_SALES : customer_id
    DIM_PRODUCT ||--o{ FACT_SALES : product_id
    DIM_EMPLOYEE ||--o{ FACT_SALES : employee_id
    DIM_SHIPPER ||--o{ FACT_SALES : shipper_id
    DIM_DATE ||--o{ FACT_SALES : order_date

    FACT_SALES {
        integer order_id
        integer product_id
        string customer_id
        integer employee_id
        integer shipper_id
        date order_date
        date required_date
        date shipped_date
        smallint quantity
        numeric unit_price
        real discount
        numeric gross_sales
        numeric net_sales
    }
    DIM_CUSTOMER {
        string customer_id
    }
    DIM_PRODUCT {
        integer product_id
        integer category_id
        integer supplier_id
    }
    DIM_EMPLOYEE {
        integer employee_id
        integer reports_to
    }
    DIM_SHIPPER {
        integer shipper_id
    }
    DIM_DATE {
        integer date_key
        date full_date
    }
```

The diagram shows the logical relationships used by the analytical model. It is not a physical database constraint diagram.

## 4. Fact View: `mart.fact_sales`

### Grain

One row represents **one product line within one order**. The natural grain is the combination of `order_id` and `product_id` in the Northwind order details data.

The view is built by joining `public.orders` with `public.order_details` using `order_id`.

### Main columns

| Column | Description |
|---|---|
| `order_id` | Order identifier |
| `product_id` | Product sold on the order line |
| `customer_id` | Customer who placed the order |
| `employee_id` | Employee associated with the order |
| `shipper_id` | Shipper associated with the order |
| `order_date` | Date the order was placed |
| `required_date` | Requested delivery date |
| `shipped_date` | Actual shipping date, when available |
| `quantity` | Quantity on the order line |
| `unit_price` | Transaction unit price from order details |
| `discount` | Discount fraction recorded on the order line |
| `gross_sales` | Quantity multiplied by transaction unit price |
| `net_sales` | Gross sales after the line discount |

### Measures and calculations

```sql
gross_sales = quantity * unit_price

net_sales = quantity * unit_price * (1 - discount)
```

The `discount` value is treated as a fraction. For example, `0.15` represents a 15% discount.

The validated row count for `mart.fact_sales` is **2,155**.

## 5. Dimension Views

### 5.1 `mart.dim_customer`

Based on `public.customers`.

Provides customer-level attributes for analysis by customer, company, location, and other available customer fields.

Validated row count: **91**.

### 5.2 `mart.dim_product`

Combines `public.products` with `public.categories` and `public.suppliers`.

This view makes product, category, and supplier attributes available together, avoiding the need for BI users to join those source tables separately.

Validated row count: **77**.

**Important:** the product master `unit_price`, if used from this dimension, is the product's listed/master price. It is not the same as `fact_sales.unit_price`, which is the transaction unit price recorded for an order line.

### 5.3 `mart.dim_employee`

Based on `public.employees`, with a self-join to the employee table using `reports_to` to expose the manager relationship.

This supports analysis by employee and, where manager attributes are included, by reporting hierarchy.

Validated row count: **9**.

### 5.4 `mart.dim_shipper`

Based on `public.shippers`.

Provides shipping-company attributes for analysis of orders by shipper.

Validated row count: **6**.

### 5.5 `mart.dim_date`

Generated as a continuous date range from the minimum to maximum `order_date) found in the source orders.

The current range is **1996-07-04 through 1998-05-06**, containing **672 dates**.

The date dimension includes `date_key` and `full_date`. The current fact-to-date relationship uses `fact_sales.order_date = dim_date.full_date`. The model can be extended with additional calendar attributes such as year, quarter, month, and weekday when required by reporting.

## 6. Enriched View: `mart.vw_sales_enriched`

This view combines `mart.fact_sales` with the customer, product, employee, shipper, and date dimensions, along with additional order-level context from `public.orders`, including shipping destination fields.

It contains **2,155 rows**, matching the fact view's row count. Validation confirmed that every fact row matched a customer, product, employee, shipper, and order-date dimension record in the current dataset.

Use this view as a convenient starting point for Superset datasets when a single, denormalized source is appropriate. Use the fact and dimension views separately when a more explicit star-schema model is preferred.

### Important aggregation note: freight

Freight is an **order-level** amount. Because `vw_sales_enriched` has one row per order line, an order's freight value can appear repeatedly for orders containing multiple products.

Therefore, **do not calculate total freight by directly summing the freight column across `vw_sales_enriched`**. Aggregate freight once per order first, or use a separate order-grain view for freight analysis.

## 7. Data Quality and Model Validation

The following checks were completed against the current Northwind dataset:

| Validation | Result |
|---|---:|
| Source `orders` rows | 830 |
| Source `order_details` rows | 2,155 |
| `mart.fact_sales` rows | 2,155 |
| `mart.dim_customer` rows | 91 |
| `mart.dim_product` rows | 77 |
| `mart.dim_employee` rows | 9 |
| `mart.dim_shipper` rows | 6 |
| `mart.dim_date` rows | 672 |
| `mart.vw_sales_enriched` rows | 2,155 |
| Fact-to-dimension join matches | 2,155 for each of the five dimensions |

The matching row counts indicate that the current fact rows successfully resolve to the corresponding dimension records in the validation performed.

## 8. Recommended BI Usage

- Use `net_sales` as the primary sales amount for revenue analysis.
- Use `quantity` for product volume analysis.
- Analyze sales over time using `order_date` and `dim_date`.
- Use customer, product/category, employee, and shipper attributes for slicing and filtering.
- Use `vw_sales_enriched` for straightforward dashboard development, while keeping the grain and order-level measure cautions in mind.
- Avoid mixing product master prices with transaction prices in the same sales calculation.

## 9. Current Scope and Future Enhancements

The current model is a foundational sales mart for the Northwind sample database. Potential future enhancements include:

1. Add calendar attributes to `dim_date` (year, quarter, month, month name, and weekday).
2. Add role-playing date relationships for `required_date` and `shipped_date` if those dates become important reporting perspectives.
3. Create an order-grain view for order-level measures such as freight.
4. Add documented SQL validation queries and data quality checks.
5. Configure Superset datasets and dashboards on top of the mart views.

These are proposed enhancements and are not represented as completed implementation.
