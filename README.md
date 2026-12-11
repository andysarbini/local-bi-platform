# Local BI Platform

Platform Business Intelligence lokal berbasis Docker untuk latihan dan pengembangan alur analitik data end-to-end. Project ini menggunakan dataset **Northwind** sebagai sumber data utama, PostgreSQL untuk penyimpanan dan transformasi data, ClickHouse sebagai analytical database, serta Apache Superset untuk eksplorasi dan visualisasi.

> Status: pengembangan lokal / learning project. Struktur dan fitur akan diperbarui seiring perkembangan project.

## Tujuan Project
- Membangun lingkungan BI lokal menggunakan Docker Compose.
- Menggunakan dataset relasional Northwind sebagai data sumber.
- Menyusun model analitik berbentuk fact table dan dimension table.
- Menyediakan data yang siap dianalisis melalui SQL dan dashboard.
- Mendokumentasikan arsitektur, model data, proses ETL/ELT, dan visualisasi.

## Teknologi
| Komponen | Teknologi | Peran |
|---|---|---|
| Container orchestration | Docker Compose | Menjalankan layanan secara terintegrasi |
| Database sumber / data mart | PostgreSQL 16 | Menyimpan dataset Northwind dan model mart |
| Analytical database | ClickHouse 25.3 | Layanan analytical database dalam platform |
| BI & visualization | Apache Superset 6.0.0 | SQL exploration dan dashboard |
| Cache / message broker | Redis 7 | Infrastruktur pendukung Superset |
| Background processing | Superset Worker & Worker Beat | Pemrosesan tugas latar belakang Superset |

## Dataset
Dataset utama berasal dari repository [northwind_psql](https://github.com/andysarbini/northwind_psql).

Database `northwind` memiliki 14 tabel pada schema `public`. Tabel yang menjadi fokus analisis penjualan antara lain `orders`, `order_details`, `customers`, `products`, `categories`, `suppliers`, `employees`, dan `shippers`.

Hasil pemeriksaan awal:

| Tabel | Jumlah baris |
|---|---:|
| orders | 830 |
| order_details | 2.155 |
| customers | 91 |
| products | 77 |
| categories | 8 |
| suppliers | 29 |
| employees | 9 |
| shippers | 6 |
| territories | 53 |
| region | 4 |

## Model Data Analitik
Schema `mart` telah dibuat di PostgreSQL.

### Fact table
- `mart.fact_sales` — granularitas satu baris per kombinasi order dan produk (order line).
- Jumlah awal: 2.155 baris.
- Kolom yang telah diperiksa mencakup `order_id`, `product_id`, `customer_id`, `employee_id`, `shipper_id`, tanggal order/pengiriman, `quantity`, `unit_price`, `discount`, `gross_sales`, dan `net_sales`.

### Dimension tables
- `mart.dim_customer` — 91 baris.
- `mart.dim_product` — 77 baris.
- `mart.dim_employee` — 9 baris.
- `mart.dim_shipper` — 6 baris.
- `mart.dim_date` — 672 baris, rentang 1996-07-04 sampai 1998-05-06.

### Enriched view
- `mart.vw_sales_enriched` — menggabungkan fact sales dengan dimensi terkait untuk kebutuhan analisis.
- Validasi awal menunjukkan 2.155 baris pada view dan seluruh baris fact cocok dengan dimensi customer, product, employee, shipper, dan date.

## Menjalankan Project
Pastikan Docker Desktop sudah berjalan, kemudian jalankan perintah berikut dari folder project yang berisi `docker-compose.yml`:

```bash
docker compose up -d
docker compose ps
```

Untuk menghentikan layanan:

```bash
docker compose down
```

> Catatan: jangan menghapus Docker volumes jika ingin mempertahankan data database lokal.

## Akses Layanan
| Layanan | Alamat lokal |
|---|---|
| Apache Superset | http://localhost:8088 |
| ClickHouse HTTP | http://localhost:8123 |

Port dan konfigurasi aktual mengikuti file Docker Compose yang digunakan pada mesin pengembangan.

## Struktur Dokumentasi
- `docs/architecture.md` — arsitektur platform dan aliran data.
- `docs/data-model.md` — struktur tabel, relasi, dan model dimensional.
- `docs/etl-process.md` — proses ekstraksi, transformasi, dan pemuatan data.
- `docs/superset.md` — konfigurasi koneksi database, dataset, chart, dan dashboard.
- [`docs/troubleshooting.md`](docs/troubleshooting.md) — panduan pemecahan masalah, termasuk autentikasi PostgreSQL dan koneksi Superset.

## Catatan Pengembangan
Project ini masih dalam tahap pengembangan. README ini mencatat kondisi awal yang sudah diverifikasi dan akan diperbarui ketika komponen baru selesai dibangun.

## Author
**Andy Sarbini**  
GitHub: [@andysarbini](https://github.com/andysarbini)