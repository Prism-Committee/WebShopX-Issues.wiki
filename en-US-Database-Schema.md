# Database Schema

[Back to Home](./Home.md) | [中文版本](./zh-CN-Database-Schema.md)

> Engine: InnoDB, Charset: `utf8mb4`.

## 1. Schema Overview

`SchemaManager` performs table creation and migrations at startup. Core domains:

- account and authentication
- wallet and ledger
- products and official orders
- market and bidding
- admin and audit
- system metadata

## 2. Table List (By Domain)

### 2.1 Account and Auth

- `web_users`
  - web account master table
  - key fields: `username`, `password_hash`, `auth_state`, `bound_uuid`
- `web_sessions`
  - session token table
  - key fields: `token`, `user_id`, `expires_at`
- `bind_requests`
  - binding code/request records

### 2.2 Admin and Audit

- `web_admins`
  - admin access table
  - key fields: `is_super_admin`, `permissions_json`, `template_key`
- `admin_audit_logs`
  - admin action audit log

### 2.3 Wallet and Redeem

- `wallets`
  - balances (`shop_coin`, `game_coin`)
- `wallet_ledger`
  - wallet transaction ledger
  - unique key: `(wallet_id, biz_type, biz_id)` for idempotency
- `redeem_codes`
  - redeem code definitions
- `redeem_usage`
  - per-user redeem usage counts

### 2.4 Products and Official Orders

- `products`
  - official products
  - includes dynamic pricing, publish schedule, stock, per-user limits
- `product_user_usage`
  - per-user product usage quota
- `orders`
  - official order master
  - key fields: `order_no`, `status`, `claim_token`, `refund_deadline`
- `order_items`
  - order line items
- `delivery_queue`
  - official delivery queue

### 2.5 Player Market

- `market_listings`
  - listing data with source/trade mode, dynamic, auction, and supply fields
- `market_bids`
  - bid records and bid lifecycle
- `market_trades`
  - trade records with fee/tax/refund fields
- `market_item_deliveries`
  - market delivery queue

### 2.6 Vouchers and Metadata

- `group_buy_vouchers`
  - voucher lifecycle and consume records
- `webshop_meta`
  - migration metadata markers

## 3. Core Relationships

- `web_users` 1:n `web_sessions`
- `web_users` 1:1 `wallets`
- `orders` 1:n `delivery_queue`
- `orders` 1:n `order_items`
- `market_listings` 1:n `market_bids`
- `market_listings` 1:n `market_trades`
- `market_trades` 1:n `market_item_deliveries` (delivery entries for sale trades)

## 4. Idempotency and Unique Keys

- `orders`: `UNIQUE (user_id, idempotency_key)`
- `market_trades`: `UNIQUE (buyer_user_id, idempotency_key)`
- `market_bids`: `UNIQUE (bidder_user_id, idempotency_key)`
- `wallet_ledger`: `UNIQUE (wallet_id, biz_type, biz_id)`

These constraints protect retry semantics from duplicate debits/credits.

## 5. Claim Token Fields

- `orders.claim_token`
  - official claim token (`CLM-...`)
- `market_trades.claim_token`
  - market claim token (`MCL-...`)

## 6. Common Status Fields

### 6.1 Orders

- `PENDING`
- `WAIT_CLAIM`
- `DELIVERED`
- `REFUNDED`
- `RECYCLED`

### 6.2 Listings

- `ACTIVE`
- `PAUSED`
- `SOLD`
- `UNLISTED`

### 6.3 Market Trades

- `PENDING`
- `WAIT_CLAIM`
- `DELIVERED`
- `REFUNDED`

### 6.4 Delivery Queues

- `PENDING`
- `WAIT_CLAIM`
- `DELIVERED`
- `CANCELLED`

## 7. Migration Behavior

- Uses `CREATE TABLE IF NOT EXISTS` on startup.
- Adds missing columns/indexes on existing installs.
- Includes data-fix steps for legacy rows/statuses.
- Tracks timezone migration markers in `webshop_meta`.

## 8. Operations Recommendations

- Back up with full backup + binlog strategy.
- On larger servers, monitor growth of:
  - `wallet_ledger`
  - `admin_audit_logs`
  - `market_bids`
  - `market_trades`
- Archive historical records when needed.

## 9. Related Pages

- [API Reference](./en-US-API-Reference.md)
- [Admin Guide](./en-US-Admin-Guide.md)
- [Troubleshooting](./en-US-Troubleshooting.md)
