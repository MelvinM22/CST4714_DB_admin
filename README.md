# Final Cloud Database Project: Game Studio Inventory and Restock Tracker

> Draft verification status: The outputs below are expected from the synthetic seed dataset. Before submission, run the setup and queries in Supabase, compare the actual results, and update this statement. The recovery procedure is a plan, not a claim of a completed backup or restore.

## Purpose and platform

This project helps a small game development studio monitor equipment and office supplies, identify low stock, and track supplier deliveries. I chose PostgreSQL on Supabase Free because the workload has structured records, relationships, and integrity rules. SQL joins and aggregation support inventory reporting without a separate application.

## Data model and seed data

The `studio_inventory` schema contains four related tables: `categories`, `suppliers`, `inventory_items`, and `restock_orders`, each with an integer primary key. Foreign keys connect items to categories and suppliers and orders to inventory items. Required fields use `NOT NULL`, names are unique, and check constraints prevent negative stock, invalid quantities, unsupported statuses, and delivery dates earlier than order dates. Monetary values use fixed-precision numeric types. The 28 synthetic records comprise four categories, four suppliers, twelve items, and eight orders, with varied stock levels and statuses.

## Query results

Query 1 identifies five items at or below their reorder thresholds. Query 2 groups inventory by category: development workstations have the highest value at $2,085, followed by audio and video ($1,095), testing and accessories ($461), and office supplies ($101). Query 3 shows three active deliveries: eight wireless controllers, four graphics cards, and five studio headsets. Query 4 identifies low-stock items without an active order: USB microphones, HDMI cables, and printer paper. These results help the manager prioritize purchases and monitor incoming stock.

| Query | Expected results |
|---|---|
| 1: Low stock | Item IDs 107, 109, 111, 102, 104 |
| 2: Category totals | 15, 14, 14, 23 units; $2,085, $1,095, $461, $101 respectively |
| 3: Active deliveries | Order IDs 1002, 1001, 1003; dates Dec 23, 24, 27, 2026 |
| 4: Low stock without active order | Item IDs 104, 109, 111 |

## Administration and reliability

The partial index `restock_orders_active_delivery_idx` stores delivery dates and IDs for active orders, supporting Query 3's filter and sort. PostgreSQL may still choose a sequential scan with eight orders; the index targets a larger workload. Unauthorized stock changes and cost disclosure are access concerns. The custom schema stays outside the exposed Data API schemas, revokes public privileges, and enables row-level security without client policies. Queries are run by the authorized administrator.

## Recovery procedure and verification

I would regularly back up the custom schema using `pg_dump`, store the archive off-site, and restore it into a fresh, separate PostgreSQL database. The archive includes the schema's tables, records, constraints, and index, not the entire Supabase deployment. Portable restoration skips original ownership and privileges, so I would review and reapply access restrictions. Changes after the latest backup cannot be recovered from that archive alone; frequent backups reduce potential data loss.

### Example recovery commands (Bash terminal)

Set `POOLER_HOST` and `DB_USER` privately from Supabase's **Session pooler** details. Prompt for the password; never submit credentials. Use compatible PostgreSQL tools matching the cloud server's major version.

```bash
PGSSLMODE=require pg_dump -h "$POOLER_HOST" -p 5432 -U "$DB_USER" \
  -d postgres -W --schema=studio_inventory -Fc -f studio_inventory.dump

# Run the remaining commands against a separate local PostgreSQL server.
createdb studio_inventory_restore
pg_restore --exit-on-error --no-owner --no-privileges \
  -d studio_inventory_restore studio_inventory.dump
```

### Restore verification checklist

- Confirm table counts match the source: 4 categories, 4 suppliers, 12 inventory items, 8 restock orders.
- Rerun Queries 1–4 and compare each result with the source database.
- Confirm the partial delivery index, primary keys, foreign keys, and check constraints are present.
- Confirm RLS is enabled on all four tables; review and reapply intended access privileges before using the restored database.

## Reproduce this project

Open `studio_inventory.sql` in Supabase SQL Editor. Run Section 1 once, Section 2 queries individually, and Section 3 to verify counts, index, and RLS. Inspect any existing schema before rebuilding. Record actual results before submission.

## Documentation

- Supabase: [Database Backups](https://supabase.com/docs/guides/platform/backups)
- Supabase: [Connect to your database](https://supabase.com/docs/guides/database/connecting-to-postgres)
- Supabase: [Using Custom Schemas](https://supabase.com/docs/guides/api/using-custom-schemas)
- PostgreSQL: [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html)
- PostgreSQL: [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html)
