# Configuration Reference

[Back to Home](./Home.md) | [中文版本](./zh-CN-Configuration-Reference.md)

> Primary config file: `plugins/WebShopX/config.yml`

## Reload Behavior

- Most settings can be hot-reloaded with `/ws reload`.
- For database connectivity changes, a full server restart is recommended.
- Reload recreates web runtime state (including static mode behavior).

## Top-Level Sections

- `webshop.*`: web runtime, session, delivery, market, logging, admin bootstrap
- `database.*`: DB connectivity and pool
- `exchange.*`: dual-currency exchange
- `currency.*`: display names
- `economy.*`: fee/tax and inflation control
- `redis.*`: reserved (not wired into core flows yet)
- `sample-products`: sample product definitions (main production flow uses admin product management)

## `webshop` Key Options

### Web Runtime

- `webshop.server-mode`
  - `internal`: plugin serves API and static pages
  - `external`: API only, static assets exported for external hosting
- `webshop.api-base-url`
  - Common in `external` mode, frontend API base URL
- `webshop.default-locale`
  - fallback locale, such as `zh-CN` / `en-US`

### Session and Auth

- `webshop.session-expire-hours`
- `webshop.bind-request-expire-minutes`
- `webshop.access-token-length` (recommended 32-64)

### Time and Orders

- `webshop.time-zone` (business timezone for scheduling)
- `webshop.order-cooldown-seconds`
- `webshop.refund-undelivered-enabled`
- `webshop.allow-shared-claim-command`

### Delivery Loop

- `webshop.delivery-batch-size`
- `webshop.delivery-retry-seconds`

### Player Market

- `webshop.market.max-active-listings`
- `webshop.market.supply.*`
  - `auto-refresh-threshold`
  - `default-transfer-batch-size`
  - `max-transfer-batch-size`
  - `default-transit-stock`
  - `max-transit-stock`

### Maintenance

- `webshop.maintenance.cleanup-interval-minutes`
- `webshop.maintenance.pending-bind-retention-hours`
- `webshop.maintenance.pending-password-retention-hours`
- `webshop.maintenance.bind-request-retention-hours`
- `webshop.maintenance.redeem-code-retention-days`

### Logging

- `webshop.logging.enabled`
- `webshop.logging.level`: `ERROR | WARN | INFO | DEBUG | TRACE`
- `webshop.logging.directory`
- `webshop.logging.max-file-size-mb`
- `webshop.logging.max-files`
- `webshop.logging.retention-days`

### Admin Bootstrap

- `webshop.admin-bootstrap.enabled`
- `webshop.admin-bootstrap.username`
- `webshop.admin-bootstrap.password`
- `webshop.admin-bootstrap.role` (for example `SUPER_ADMIN`)

### Embedded HTTP

- `webshop.embedded-http.host`
- `webshop.embedded-http.port`
- `webshop.embedded-http.static-root`

## `database` (Must Be Correct)

- `database.host`
- `database.port`
- `database.schema`
- `database.username`
- `database.password`
- `database.use-ssl`
- `database.pool-size`

Important: default placeholders are intentionally blocked during startup.

## `exchange` Dual Currency Conversion

- `exchange.shopcoin-to-gamecoin.enabled`
- `exchange.shopcoin-to-gamecoin.ratio`
- `exchange.gamecoin-to-shopcoin.enabled`
- `exchange.gamecoin-to-shopcoin.ratio`

Exchange is directional; disabled direction returns `exchange_disabled` in API.

## `currency` Display Names

- `currency.shopcoin.name`
- `currency.shopcoin.short`
- `currency.gamecoin.name`
- `currency.gamecoin.short`

These affect display only, not enum/storage values.

## `economy` Market Economy

### Market Fee/Tax

- `economy.market.trade-fee-percent`: seller-side fee
- `economy.market.trade-tax-percent`: buyer-side tax

Both are applied during market settlement and can be changed from admin APIs.

### Inflation Control

- `economy.inflation-control.mode`
  - `burn`
  - `treasury`
- `economy.inflation-control.treasury-user-id`

## `redis` (Reserved)

- `redis.enabled`
- `redis.host`
- `redis.port`

This section is reserved for future extensions in the current release.

## Vault Integration Notes

- When Vault + economy provider is available, `GAME_COIN` is read from Vault and mirrored to local wallet storage.
- When Vault is unavailable, `GAME_COIN` uses local wallet values.

## Recommended Config Change Workflow

1. Validate in staging first.
2. Apply production changes and run `/ws reload`.
3. Verify:
   - `/health` endpoint
   - player login/order flows
   - admin economy read/update flows
4. Restart server for DB config changes.

## Related Pages

- [Installation and Deployment](./en-US-Installation-and-Deployment.md)
- [API Reference](./en-US-API-Reference.md)
- [Troubleshooting](./en-US-Troubleshooting.md)
