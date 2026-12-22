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
