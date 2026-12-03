# Platform Architecture

## Overview

Local BI Platform is a Docker Compose-based environment for developing and demonstrating an end-to-end Business Intelligence workflow. The current implementation uses the Northwind PostgreSQL database as its source dataset, a PostgreSQL `mart` schema for analytical views, and Apache Superset as the BI interface.

ClickHouse and Redis are also included in the local Docker environment. The current Northwind reporting workflow documented here reads from PostgreSQL; a ClickHouse-based analytical workflow is a future development item unless explicitly configured and validated separately.

## Logical Architecture

```mermaid
flowchart TD
    A[Northwind source tables<br/>PostgreSQL public schema] --> B[PostgreSQL transformation layer<br/>mart schema]
    B --> C[fact_sales]
    B --> D[Dimension views]
    C --> E[vw_sales_enriched]
    D --> E
    E --> F[Apache Superset]
    F --> G[Datasets, charts and dashboards]
    H[Docker Compose] -. runs .-> A
    H -. runs .-> B
    H -. runs .-> F
    H -. supporting services .-> I[Redis]
    H -. analytical database service .-> J[ClickHouse]
```

## Components

| Component | Responsibility in this project | Current status |
|---|---|---|
| Docker Compose | Starts and coordinates the local containers | Used for the local environment |
| PostgreSQL | Stores the Northwind source database and the `mart` analytical schema | Implemented and validated |
| Apache Superset | Connects to analytical data and provides SQL exploration and BI dashboards | Running; database connection and dashboard setup are next |
| Redis | Supporting cache/message-broker service for the Superset stack | Included in the environment |
| ClickHouse | Analytical database available in the local environment | Included; Northwind integration is not yet documented as completed |

## Data Flow

1. Northwind source tables are loaded into PostgreSQL under the `public` schema.
2. SQL views in the `mart` schema transform the source data into an analytical model.
3. `mart.fact_sales` combines `orders` and `order_details` at order-line grain: one row per order and product line.
4. Dimension views provide customer, product, employee, shipper, and date attributes.
5. `mart.vw_sales_enriched` combines the fact and dimensions for convenient analysis.
6. Apache Superset will connect to PostgreSQL and use the enriched view as a primary dataset for charts and dashboards.

## PostgreSQL Schemas

- `public`: original Northwind source tables.
- `mart`: analytical views created for reporting.

Current analytical objects:

| Object | Type | Validated row count |
|---|---|---:|
| `mart.fact_sales` | View | 2,155 |
| `mart.dim_customer` | View | 91 |
| `mart.dim_product` | View | 77 |
| `mart.dim_employee` | View | 9 |
| `mart.dim_shipper` | View | 6 |
| `mart.dim_date` | View | 672 |
| `mart.vw_sales_enriched` | View | 2,155 |

The fact-to-dimension validation returned 2,155 matched rows for customer, product, employee, shipper, and order date.

## Local Startup

1. Start Docker Desktop.
2. Open a terminal in the directory containing the project's `docker-compose.yml` file.
3. Start the services:

```bash
docker compose up -d
docker compose ps
```

4. Open Apache Superset at `http://localhost:8088`.

To stop the services:

```bash
docker compose down
```

Do not remove Docker volumes when you intend to preserve local database data. The exact service names, ports, credentials, and volume definitions are determined by the local Compose and environment files; do not publish secrets from those files.

## Superset-to-PostgreSQL Networking

When Superset and PostgreSQL are attached to the same user-defined Docker network, Superset should connect using the PostgreSQL Compose service name and container port (rather than `localhost`). The exact hostname must match the service name in the actual Compose file. For example, use `db:5432` only if the PostgreSQL service is named `db`.

Do not commit database passwords, secret keys, `.env` files, or other credentials to the repository.

## Planned Work

- Complete and document the Superset database connection.
- Register `mart.vw_sales_enriched` as a Superset dataset.
- Build and validate the Executive Sales Dashboard.
- Add architecture and data-model diagrams based on the final Compose configuration.
- Document any ClickHouse ingestion or query workflow after it has been implemented and tested.

## Implementation Notes

This document describes the workflow verified so far. It intentionally distinguishes services present in the local environment from integrations that are still planned.