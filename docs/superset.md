# Apache Superset Configuration

## 1. Purpose

This document describes how Apache Superset is connected to the PostgreSQL analytical data model in the Local BI Platform project, and how the model can be registered as a Superset dataset for dashboard development.

The current reporting source is PostgreSQL, specifically the `mart` schema. ClickHouse is part of the local platform environment, but this document does not describe a completed Northwind-to-ClickHouse integration.

## 2. Start the Local Services

1. Start Docker Desktop.
2. Open a terminal in the directory containing the project's Docker Compose file.
3. Start the services:

```bash
docker compose up -d
docker compose ps
```

4. Confirm that the Superset and PostgreSQL containers are running.
5. Open Superset in a browser at:

```text
http://localhost:8088
```

The browser uses the published host port. The database connection configured inside Superset uses Docker network addressing, as explained below.

## 3. PostgreSQL Connection

In Superset, open **Settings → Database Connections** (the menu label can vary slightly by Superset version), then choose **+ Database** or **Add Database**.

Select PostgreSQL and provide the connection details for the PostgreSQL instance that hosts the Northwind database.

### Docker networking

When Superset and PostgreSQL run in containers on the same Docker network, use:

- **Host:** the PostgreSQL service name defined in the active Docker Compose file
- **Port:** the PostgreSQL container port, commonly `5432`
- **Database name:** `northwind`
- **Username / Password:** the PostgreSQL credentials configured for the local environment

Do not use `localhost` as the database host from inside the Superset container. In that context, `localhost` refers to the Superset container itself, not the PostgreSQL container.

The PostgreSQL service name and credentials must be read from the local Compose and environment configuration. They are intentionally not hard-coded in this public documentation.

### SQLAlchemy URI pattern

The connection URI follows this pattern:

```text
postgresql+psycopg2://<username>:<password>@<postgres-service-name>:5432/northwind
```

Replace each placeholder with the values from the local environment. If a password contains reserved URL characters, URL-encode those characters before placing the password in the URI.

Keep credentials private. Do not commit the completed URI, passwords, secret keys, or local `.env` files to GitHub.

### Test and save

1. Use Superset's **Test Connection** action.
2. If the test succeeds, save the database connection.
3. If it fails, verify that both containers are running and share a Docker network, then check the service name, port, database name, username, password, and driver.

A successful connection test confirms that Superset can reach the configured PostgreSQL database. It does not by itself validate the analytical model or dashboard metrics.

## 4. Validate Access to the Analytical Schema

After saving the connection, open **SQL → SQL Lab** and select the PostgreSQL database connection.

Run a simple query to verify that the analytical view is accessible:

```sql
SELECT
    COUNT(*) AS row_count
FROM mart.vw_sales_enriched;
```

Expected result for the current Northwind dataset:

| Check | Expected result |
|---|---:|
| `mart.vw_sales_enriched` row count | 2,155 |

You can also inspect a sample:

```sql
SELECT *
FROM mart.vw_sales_enriched
LIMIT 10;
```

If the schema or view is not visible, confirm that the connection points to the `northwind` database and that the configured PostgreSQL user has permission to access the `mart` schema and its views.

## 5. Register a Superset Dataset

A dataset in Superset is a table or view registered for chart creation.

1. Open **Data → Datasets**.
2. Select **+ Dataset**.
3. Choose the PostgreSQL database connection created above.
4. Select schema `mart`.
5. Select table/view `vw_sales_enriched`.
6. Save the dataset.

Use the enriched view as a convenient starting point for the first dashboard because it contains the sales fact fields and related descriptive attributes in one view.

For more advanced modeling, the separate fact and dimension views can also be registered as datasets.

## 6. Suggested First Dashboard Metrics

The following metrics are suitable for an initial Northwind sales dashboard:

| Metric | Suggested calculation / field |
|---|---|
| Net Sales | Sum of `net_sales` |
| Gross Sales | Sum of `gross_sales` |
| Quantity Sold | Sum of `quantity` |
| Orders | Count distinct of `order_id` |
| Customers | Count distinct of `customer_id` |
| Average Order Value | Net Sales divided by distinct order count |

For Average Order Value, calculate the numerator and denominator at compatible order-level semantics. Do not average order-line values as a substitute for order-level AOV.

Suggested analysis dimensions:

- Order date (year, quarter, month, or day)
- Product category
- Product
- Customer and customer location
- Employee / sales representative
- Shipper

## 7. Important Modeling Considerations

### Order-level versus order-line measures

The grain of `mart.vw_sales_enriched` is one row per order line. Sales and quantity are order-line measures and can be summed across its rows.

Some fields from the order header, such as freight, are order-level measures. They may be repeated on every product line belonging to the same order. Do not sum such a field directly over the enriched view; aggregate it once per order or use a separate order-grain dataset.

### Transaction price versus product master price

Use the transaction `unit_price` from the fact view when calculating historical sales. A product's master/list price in the product dimension serves a different purpose and should not replace the transaction price.

### Date analysis

Use `order_date` for the primary sales trend unless the analysis explicitly concerns requested delivery or shipment timing. The fact view also retains `required_date` and `shipped_date` for those use cases.

## 8. Troubleshooting

| Symptom | Things to check |
|---|---|
| Connection test fails | Container status, Docker network, PostgreSQL service hostname, port, credentials, and driver |
| Hostname cannot be resolved | Use the actual PostgreSQL Compose service name; confirm both services share a network |
| Connection refused | Confirm PostgreSQL is running and listening on the container port |
| Database not found | Confirm the database name is `northwind` |
| Schema or view not visible | Confirm the `mart` schema and views exist and the database user has access |
| Dataset query fails | Check the selected database/schema, column names, and database permissions |

## 9. Current Status and Next Steps

The Northwind analytical views and their row counts have been validated in PostgreSQL. The Superset database connection has been configured and saved during the local setup workflow.

The next implementation steps are:

1. Verify that Superset can query `mart.vw_sales_enriched` through SQL Lab.
2. Register `mart.vw_sales_enriched` as a dataset.
3. Configure metric definitions and temporal columns.
4. Build charts for sales trends, category performance, products, customers, and employees.
5. Assemble and validate an initial sales dashboard.

Dashboard screenshots, final chart definitions, and any version-specific UI details can be added after the dashboard is built and tested.
