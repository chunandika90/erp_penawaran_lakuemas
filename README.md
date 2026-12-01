# Lakuemas ERP

Back-office ERP for a gold trading business: vendor quotations, purchase orders, receiving of serialized gold items, stock movements, and sales. Plain PHP 8 and MySQL, no framework, no build step.

![Dashboard with sample data](docs/screenshots/dashboard.png)

## At a glance

- **What it is:** Back-office ERP for a gold trading business: vendor quotations, purchase orders, receiving of serialized gold items, stock and sales.
- **Stack:** PHP 8 (no framework), MySQL, vanilla JS and CSS, Chart.js, JsBarcode.
- **My role:** Built alone: business analysis with the users, data model, code, setup guide.
- **How it was built:** 9 of the 11 commits made before the 1 Dec 2026 README update were made with Claude Code (Anthropic's AI coding agent) and carry its co-author tag. I set the requirements, then reviewed, tested and shipped each change.
- **Period:** Aug – Nov 2026.

## What problem it solves

A gold shop does not sell "10 units of SKU X". Every bar or piece of jewellery is a physical item with its own supplier certificate number and its own weight, and each one has a purchase cost that the shop needs to know when it is sold. Spreadsheets lose that link: which vendor offer a bar came from, which PO paid for it, where it sits now, and what margin it carried.

This app tracks each physical item from the vendor's offer to the sale:

- one row per physical item, with certificate code, weight, and an auto-generated PLU code printed as a barcode label
- a document chain where every received item points back to the PO line it fulfils, and every PO line can point back to the quotation line it came from
- purchase cost and list price captured on the item at the moment it is received, so margin per item stays correct when list prices change later

The users are the shop's own staff: purchasing, warehouse, and sales. It is multi-tenant, so one installation can hold several organizations, and one user can belong to several of them with a different role in each.

## Business flow

The quotation in this app is an offer **from a vendor** (what the shop can buy), not an offer to a customer. The header comment in `backoffice/quotation-gold.php` states this, and the quotation form only lists contacts of type `vendor`.

```mermaid
flowchart LR
    Q["Vendor quotation<br/>quotations_gold<br/>draft / sent / approved / rejected"]
    PO["Purchase order<br/>purchase_orders_gold<br/>draft / sent / partial / received / void"]
    GR["Goods receipt<br/>gold_goods_receipts"]
    INV[("inventory_items<br/>1 row per physical item<br/>PLU, certificate, weight,<br/>unit_cost, market_price_snapshot")]
    TR["Stock transfer<br/>in_transit -> in_stock"]
    SALE["Sale<br/>sales_gold -> status sold"]
    MELT["Melting<br/>status melted -> new item"]
    RET["Supplier return<br/>status returned"]

    Q -- "approved lines, split over many POs<br/>(purchase_order_gold_lines.quotation_line_id)" --> PO
    PO -- "lines from many POs merged into one receipt<br/>(inventory_items.po_line_id)" --> GR
    GR -- "creates items, copies PO unit_cost<br/>and products.base_price" --> INV
    INV <--> TR
    INV --> SALE
    INV --> MELT
    MELT -- "melting_output" --> INV
    INV --> RET
```

Step by step, as the code does it:

1. **Vendor quotation** (`quotation-gold.php`). Product lines with qty and unit price. Status moves `draft -> sent -> approved/rejected`. As soon as any line is used by a PO, the whole quotation is locked from editing (`quotation_is_locked()`), so a PO price can never drift from its source.
2. **Purchase order** (`purchase-order-gold.php`). Each PO line can pick an approved quotation line as its source. Only quotation lines with remaining qty are offered (`SUM(po qty) < quotation qty`), so one quotation can be split across several POs without over-ordering.
3. **Goods receipt** (`goods-receipt-gold.php`). Each receipt line is one physical item. The user enters certificate code, weight and stock type; the app generates the PLU code (`next_plu_code()`, format `YYYY-NNNNNN`). Each line can point to a PO line from any open PO, so one receipt can merge deliveries from several POs. After saving, PO status is recomputed from `COUNT(inventory_items)` per PO line versus ordered qty: `sent`, `partial`, or `received`.
4. **COGS snapshot.** At receipt the item gets `unit_cost` (from the PO line) and `market_price_snapshot` (from `products.base_price`). `item-lookup.php` shows both and the estimated margin per item, plus the item's history (source PO, receipt, transfer, sale).
5. **Stock movement.** Transfers have two steps: sent (`in_transit`) and received (`in_stock` at the new location). Melting marks items `melted` and creates one new item whose weight can be corrected for loss. Supplier returns are tied to the original receipt and only accept items still `in_stock`.
6. **Sale** (`sale-gold.php`). The user picks `in_stock` items and sets a price per item. The items are locked with `SELECT ... FOR UPDATE` inside a transaction and set to `sold`.

The sample data in the screenshots follows this path: 1 vendor quotation for 4 x 5 gr and 6 x 1 gr bars, split into 2 POs, plus 1 PO from another vendor without a quotation. Two receipts bring in 10 items; one PO ends `partial` (3 of 6 small bars received), the others `received`. Two items are sent to the shop (still in transit), and two are sold.

| Vendor quotation with fulfilment bar (7 of 10 received) | Item lookup by PLU: cost, list price, margin, history |
|---|---|
| ![Quotation list](docs/screenshots/quotation.png) | ![Item lookup](docs/screenshots/item-lookup.png) |

![Project flow board](docs/screenshots/project-flow.png)

*Project Flow: one column per document type for a project, with lines between documents that are linked by line-level provenance.*

## Features

- Master data: 3-level product category tree (group, brand or item type, denomination), 2-level location tree (location group, location), stock types (ready stock, resell, and so on), contacts as customer, vendor, or both, with individual or company entity type.
- Transactions: vendor quotation, PO, goods receipt, stock transfer, sale, melting, supplier return.
- Barcode labels: `goods-receipt-barcode-print.php` prints Code128 labels of the PLU codes for one receipt, rendered with a locally vendored JsBarcode.
- Reports: dashboard (items in stock, total weight, items received and sales this month, charts per customer and per product group, stock per location), stock report with 8 filters, item lookup by PLU.
- Projects: group documents under a project; Project Flow board per month.
- Access control: register creates a user, an organization and an Owner role with full access. The Owner can add users and roles with view/create/edit/delete/print flags per module.
- Document numbers per organization, document type and year, for example `LKE/PO-EMAS/2026/0001`, using a counter row locked with `FOR UPDATE`.

## Architecture

```mermaid
flowchart TB
    Browser -->|"HTTP, session cookie"| Pages
    subgraph backoffice["backoffice/ (one PHP file per screen)"]
        Pages["quotation-gold.php, purchase-order-gold.php,<br/>goods-receipt-gold.php, sale-gold.php, ..."]
        Layout["includes/header.php, footer.php<br/>sidebar, auth check"]
    end
    subgraph shared["backoffice-shared/"]
        Auth["auth.php<br/>login, org switch, role matrix, CSRF"]
        Doc["doc_number.php<br/>document numbers, PLU codes"]
        DB["db.php<br/>PDO singleton"]
        Cfg["config.php -> config.local.php (dev)"]
    end
    Pages --> Layout --> Auth
    Pages --> Doc --> DB
    Auth --> DB --> Cfg
    DB --> MySQL[("MySQL 8")]
```

Each screen is a single PHP file that handles its own POST (action field + CSRF token), then queries and renders the page. There is no router and no ORM; all queries are prepared PDO statements with `organization_id` in the `WHERE` clause.

## Data model

Base tables come from `sql/wujud-erp-schema-DEPLOY-READY.sql` (users, organizations, roles, contacts, products, projects, doc counters). The gold tables come from the dated migrations. The furniture tables of the original base are dropped by `2026-08-10-lakuemas-retire-furniture.sql`, which leaves 26 tables.

```mermaid
erDiagram
    organizations ||--o{ user_organization_roles : has
    users ||--o{ user_organization_roles : joins
    roles ||--o{ user_organization_roles : grants
    roles ||--o{ role_module_access : "per module flags"
    product_categories ||--o{ product_categories : parent
    product_categories ||--o{ products : classifies
    locations ||--o{ locations : parent
    contacts ||--o{ quotations_gold : "vendor"
    quotations_gold ||--o{ quotation_gold_lines : has
    purchase_orders_gold ||--o{ purchase_order_gold_lines : has
    quotation_gold_lines |o--o{ purchase_order_gold_lines : "split source"
    gold_goods_receipts ||--o{ inventory_items : "source_id"
    purchase_order_gold_lines |o--o{ inventory_items : "po_line_id"
    products ||--o{ inventory_items : "is a"
    locations ||--o{ inventory_items : "stored at"
    stock_types |o--o{ inventory_items : "typed as"
    sales_gold ||--o{ sales_gold_lines : has
    inventory_items ||--o| sales_gold_lines : "sold in"
    stock_transfers ||--o{ stock_transfer_lines : has
    melting_batches ||--o{ melting_batch_lines : has
    gold_goods_receipts ||--o{ supplier_returns : "returned from"
    supplier_returns ||--o{ supplier_return_lines : has

    inventory_items {
        varchar plu_code "unique per org"
        varchar certificate_code
        decimal weight
        decimal unit_cost "COGS snapshot"
        decimal market_price_snapshot
        enum status "in_stock in_transit melted returned sold"
        enum source_type "goods_receipt melting_output adjustment"
    }
```

## Stack

- PHP 8.3 (uses `str_contains`, `match`), sessions, PDO MySQL. No Composer packages.
- MySQL 8.4 (per `SETUP.md`). See the MariaDB note under Limitations.
- Vanilla JS and CSS, Inter from Google Fonts, Chart.js 4 from jsDelivr on the dashboard, JsBarcode vendored in `backoffice/assets/js/vendor/`.

## Run locally

Tested on macOS with PHP 8.3 and MariaDB 13.1 (with the PO-list issue listed below). The original setup in `SETUP.md` uses Laragon on Windows.

```bash
git clone https://github.com/chunandika90/erp_penawaran_lakuemas.git
cd erp_penawaran_lakuemas

# 1. Database. Import order matters (foreign keys); a plain `sql/*.sql` glob is wrong.
mysql -u root -e "CREATE DATABASE wujud_erp_local CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
for f in sql/wujud-erp-schema-DEPLOY-READY.sql \
         sql/2026-08-07-lakuemas-master-data.sql \
         sql/2026-08-07-lakuemas-inventory.sql \
         sql/2026-08-07-lakuemas-melting-retur.sql \
         sql/2026-08-08-lakuemas-penawaran-po-penjualan.sql \
         sql/2026-08-10-*.sql; do
  mysql -u root wujud_erp_local < "$f" || break
done

# 2. Config. Both copies are git-ignored.
cp backoffice-shared/config.example.php backoffice-shared/config.php
cp backoffice-shared/config.local.example.php backoffice-shared/config.local.php
# edit config.local.php if your DB host, name, user or password differ

# 3. Server
cd backoffice
php -S 0.0.0.0:8000
```

Open `http://localhost:8000/register.php`, create an account and an organization (you become its Owner). Then fill master data in this order: Kategori Produk, Master Produk, Lokasi (a group plus a location under it), Tipe Stock, Kontak. After that the transaction screens have something to pick from.

`config.php` loads `config.local.php` when it runs under `php -S` or on a `localhost` host name; otherwise it uses the production constants you fill in.

## Technical decisions visible in the code

- **Serialized inventory.** One `inventory_items` row per physical item instead of a qty per SKU, because each gold item has its own certificate and weight (`2026-08-07-lakuemas-inventory.sql`).
- **Provenance on lines, not headers.** `quotation_line_id` on PO lines and `po_line_id` on items allow one quotation to split into many POs and one receipt to merge many POs (`2026-08-10-lakuemas-line-provenance.sql`). The receipt header `po_id` remains as a summary only.
- **Received qty is computed, not stored.** PO status comes from `COUNT()` of items per PO line, so there is no `received_qty` column that can drift out of sync (`2026-08-10-lakuemas-po-fulfillment-cogs.sql`).
- **Cost captured at receipt, not at sale.** `unit_cost` and `market_price_snapshot` are frozen when the item arrives, so later price changes do not rewrite past margins.
- **Short PLU codes.** `YYYY-NNNNNN` with no prefix, because the code is printed as a barcode and sometimes written by hand when a label is damaged (`doc_number.php`).
- **New gold tables instead of reusing the furniture ones.** The old quotation and PO tables were tied to a tier/BOM concept that does not apply to gold; they were later dropped.
- **Locked source documents.** A quotation used by any PO cannot be edited.

## Limitations and known issues

- **No customer quotations, invoices or payments.** The quotation module is vendor-side only. `sales_gold.quotation_id` exists in the schema but `sale-gold.php` never fills it. There is no invoice, receipt of payment, or tax logic; `contacts.entity_type` is stored for future tax rules only.
- **No gross profit report.** COGS is stored per item and shown per item in Cek Barang, but no report sums sales minus `unit_cost`. The project detail page shows revenue only.
- **PO list needs MySQL 8.0.14 or newer.** The list query in `purchase-order-gold.php` references `po.id` inside a derived table. MariaDB rejects this (`Unknown column 'po.id'`), so the PO page fails to render on MariaDB, although saving a PO still works because the save runs before the list query.
- **Admin User page fails on a fresh install.** `users.php` reads `users.entity_type` and `users.subject_to_pph`, but no file in `sql/` adds these columns.
- **Coarse permissions.** `MODULES` has 3 keys (`dashboard`, `penawaran`, `kontak`). 16 pages, covering all master data and gold transactions, check `kontak`; the 2 project pages check `penawaran`. The admin pages check whether the active role is named `Owner` rather than reading `roles.is_owner_role`.
- **No status transition rules.** Quotation and PO status can be set to any allowed value from the list, in any order.
- **Stock type `is_sellable` is not enforced** when selecting items for a sale.
- **`register.php` has no CSRF token** and anyone who can reach it can create an organization.
- **No automated tests on `main`.** A Playwright scaffold exists on the unmerged branch `chore/playwright-e2e`.
- `wujud-erp/` holds design notes from the earlier furniture/construction phase, kept as history.

## Project layout

```
backoffice/            one PHP file per screen, assets, includes/
backoffice-shared/     auth, PDO, document numbers, module list, config templates
sql/                   base schema + dated migrations
docs/screenshots/      screenshots from a local run with sample data
wujud-erp/             architecture notes from the earlier furniture phase
SETUP.md               original setup notes (Indonesian, Laragon on Windows)
```
