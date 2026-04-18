# WebShopX Overview

[Back to Home](./Home.md) | [中文版本](./zh-CN-Overview.md)

## Positioning

WebShopX is a web-first commerce plugin for Paper / Spigot servers. It combines the following capabilities in one system:

- Official shop (B2C)
- Player market (C2C)
- Dual-currency wallet and exchange
- Orders, delivery, manual claim, refunds
- Admin console and audit

No standalone frontend project is required. The plugin ships with built-in player and admin pages, while also supporting externally hosted static assets.

## Core Capabilities

### Official Shop

- Supported product types:
  - `COMMAND`
  - `GIVE_ITEM`
  - `POTION_EFFECT`
  - `RECYCLE_ITEM`
  - `GROUP_BUY_VOUCHER`
- Supports publish/unpublish schedule, stock, and per-user limits.
- Supports dynamic pricing algorithms for `GIVE_ITEM` and `RECYCLE_ITEM`.

### Player Market

- Players can create manual listings and supply-container listings.
- Supports direct buy (`DIRECT`) and auction (`AUCTION`) trade modes.
- Supports dynamic pricing, bidding, auto-restock, and auto-settlement.
- Supports configurable market fee and tax.

### Wallet and Economy

- Dual currency: `SHOP_COIN` and `GAME_COIN`.
- Bidirectional exchange with configurable ratios.
- Optional Vault integration to back `GAME_COIN` with existing economy plugins.

### Delivery and Claim

- Supports command, item, and potion-effect deliveries.
- Failed auto delivery moves to `WAIT_CLAIM`; players can claim via `/ws claim`.
- Shareable claim tokens are supported (subject to config).

### Admin Console

- Admin login and permission groups.
- Product, order, redeem-code, market, and user operations.
- Admin action audit logs.
- Super admins can manage admin users and permission templates.

## Runtime Modes

`webshop.server-mode` supports two modes:

- `internal`
  - Plugin serves API and static pages.
  - Best for quick deployment and testing.
- `external`
  - Plugin serves API only; static pages are exported and hosted by Nginx/CDN.
  - Best for production.

## Architecture Snapshot

Major modules (in `WebShopX/src/main/java/com/webshopx`):

- `WebShopPlugin`: plugin bootstrap, scheduler, service wiring.
- `EmbeddedWebServer`: HTTP API and static file hosting.
- `AuthService`: account, password, sessions.
- `WalletService`: wallet, ledger, exchange, Vault integration.
- `ProductService`: official product model and dynamic pricing.
- `OrderService`: official orders, refunds, group-buy vouchers.
- `MarketService`: listings, bidding, supply refresh, settlement.
- `DeliveryService`: delivery queue and claim flow.
- `AdminService` / `AdminAuditService`: admin authorization and auditing.
- `SchemaManager`: schema creation and migrations.

## State Models (Important)

### Official Order Status

- `PENDING`
- `WAIT_CLAIM`
- `DELIVERED`
- `REFUNDED`
- `RECYCLED`

### Market Trade Status

- `PENDING`
- `WAIT_CLAIM`
- `DELIVERED`
- `REFUNDED`

### Listing Status

- `ACTIVE`
- `PAUSED`
- `SOLD`
- `UNLISTED`

## Continue Reading

- [Installation and Deployment](./en-US-Installation-and-Deployment.md)
- [Configuration Reference](./en-US-Configuration-Reference.md)
- [Commands and Permissions](./en-US-Commands-and-Permissions.md)
- [Player Guide](./en-US-Player-Guide.md)
- [Market and Pricing](./en-US-Market-and-Pricing.md)
- [Admin Guide](./en-US-Admin-Guide.md)
- [API Reference](./en-US-API-Reference.md)
- [Database Schema](./en-US-Database-Schema.md)
- [Troubleshooting](./en-US-Troubleshooting.md)
- [Development and Build](./en-US-Development-and-Build.md)
