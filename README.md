# Olist E-Commerce Power BI Dashboard

A Power BI project using the **Brazilian E-Commerce Public Dataset by Olist** (Kaggle) to analyze sales performance, customer behavior, product categories, and delivery logistics.

**Data Source:** [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

---

## 1. Data Cleaning & Preparation (Power Query / ETL)

### Selected Tables

Four core CSV files were imported using **UTF-8 encoding** and **comma delimiter**, then renamed using Star Schema prefixes (`f` = Fact table, `d` = Dimension table):

| Original File | Renamed Query | Role |
| :--- | :--- | :--- |
| `olist_orders_dataset.csv` | `fPedidos` | Fact — order status and key dates |
| `olist_order_items_dataset.csv` | `fItens` | Fact — item prices, freight, product, and seller IDs |
| `olist_customers_dataset.csv` | `dClientes` | Dimension — customer city, state, ZIP prefix, and `customer_unique_id` |
| `olist_products_dataset.csv` | `dProdutos` | Dimension — product categories and attributes |

> **Excluded files:** `olist_geolocation_dataset.csv` (heavy file prone to many-to-many issues; city/state are already available in `dClientes`) and `product_category_name_translation.csv` (not needed since category names are kept in Portuguese).

### Transformations Applied

- **Decimal locale fix (`fItens`):** Removed the automatic *Changed Type* step and converted `price` and `freight_value` to Decimal Number using the **English (United States)** locale so dot decimals (`58.90`) are parsed correctly.
- **Data type validation:** Kept all IDs (`order_id`, `product_id`, `customer_id`, `seller_id`) and `customer_zip_code_prefix` as **Text** to preserve leading zeros; kept `order_item_id` as **Whole Number** and timestamps as **Date/Time**.
- **`dProdutos` (`product_category_name`):**
  - Replaced blank/null values with `"sem categoria"`.
  - Replaced underscores (`_`) with spaces.
  - Applied **Capitalize Each Word** (e.g., `cama_mesa_banho` → `Cama Mesa Banho`).
- **`dClientes` (`customer_city`):** Applied **Capitalize Each Word** for consistent formatting.
- **`fPedidos` (date-only columns):** Created three date-only columns derived from the original timestamps:
  - `data_compra` (from `order_purchase_timestamp`)
  - `data_entrega_real` (from `order_delivered_customer_date`)
  - `data_entrega_prevista` (from `order_estimated_delivery_date`)


## 2. Data Modeling (Star Schema & DAX Setup)

To support time intelligence and clean DAX organization, the data model was structured in three steps:

- **Date Dimension (`dCalendario`):** Created using DAX (`CALENDAR` + `ADDCOLUMNS`) covering the full year range of `fPedidos[data_compra]`. Marked as the official date table on `Date`, formatted as `dd/mm/yyyy`, and configured with proper column sorting (`Mes` and `MesNome` by `NumMes`; `DiaSemana` by `DiaSemanaNum`).
- **Relationships:** Arranged in a Star Schema with dimensions (`dCalendario`, `dClientes`, `dProdutos`) above fact tables (`fPedidos`, `fItens`) using active single-direction relationships (`1:*`, with `dClientes` → `fPedidos` as `1:1` due to Olist's per-order `customer_id`). Only `data_compra` was kept linked to `dCalendario`.
- **Measures Table (`_Medidas`):** Created an empty table via **Enter data** to centralize all DAX formulas at the top of the model.

## 3. Essential DAX Measures (`_Medidas`)

All DAX measures were centralized inside the `_Medidas` table. After creating the first measure, the placeholder `Coluna1` column was deleted from the model so `_Medidas` renders as a measures-only table pinned to the top of the Data pane. Each measure was formatted immediately via **Measure tools** (currency `R$`, percentage `%`, decimal places, and thousand separators).

| Measure | Format | Description |
| :--- | :--- | :--- |
| `Faturamento Produtos` | Currency (`R$`, 2 dec.) | Total product revenue (`SUM(fItens[price])`) |
| `Total Frete` | Currency (`R$`, 2 dec.) | Total freight revenue (`SUM(fItens[freight_value])`) |
| `Faturamento Total` | Currency (`R$`, 2 dec.) | Combined product and freight revenue |
| `Qtd Pedidos` | Whole number | Distinct count of orders (`fPedidos[order_id]`) |
| `Qtd Itens` | Whole number | Total rows in `fItens` |
| `Ticket Médio` | Currency (`R$`, 2 dec.) | Average order value using `DIVIDE` and `fItens[order_id]` |
| `Qtd Clientes Únicos` | Whole number | Distinct count of `dClientes[customer_unique_id]`  |

```dax
Faturamento Produtos = SUM ( fItens[price] )

Total Frete = SUM ( fItens[freight_value] )

Faturamento Total = [Faturamento Produtos] + [Total Frete]

Qtd Pedidos = DISTINCTCOUNT ( fPedidos[order_id] )

Qtd Itens = COUNTROWS ( fItens )

Ticket Médio =
DIVIDE ( [Faturamento Total], DISTINCTCOUNT ( fItens[order_id] ) )

Qtd Clientes Únicos = DISTINCTCOUNT ( dClientes[customer_unique_id] )


## 4 . Dashboard Design & Layout

The report was structured into two pages connected by a native **Page Navigator** (`Insert` → `Buttons` → `Navigator` → `Page navigator`), using a clean minimalist layout to highlight key metrics.

### Visual Identity
- **Canvas Background:** Light gray (`#F4F6F9`, `0%` transparency) so white visual containers stand out naturally.
- **Primary Color (Sales / OK):** Navy blue (`#1E3A5F`).
- **Accent Color (Delays / Alerts):** Orange (`#E67E22`).
- **Portfolio Polish:** Slightly rounded visual borders, consistent spacing/alignment, clear human-readable titles (e.g., *Total Revenue by Month*), and hidden numeric axes wherever data labels are enabled.

---

### Page 1 — Overview (`Visão Geral`)

<img width="608" height="340" alt="image" src="https://github.com/user-attachments/assets/6ea460c9-879d-4b38-a9da-e9429e6f35df" />


### Page 2 — Logistics and Delivery (`Logistica e Entregas`)

<img width="601" height="338" alt="image" src="https://github.com/user-attachments/assets/58935cef-1ac9-40c4-a433-8437f2a529a0" />

