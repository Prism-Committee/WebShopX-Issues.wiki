# Commands and Permissions

[Back to Home](./Home.md) | [中文版本](./zh-CN-Commands-and-Permissions.md)

## Root Command

- Main command: `/webshopx`
- Alias: `/ws`

## Player Commands

### Help

```text
/ws help
```

Shows base command help.

### Set Web Password (Account Binding)

```text
/ws password <new-password>
```

- In-game only.
- Password length: 8-64.
- Username uses current Minecraft player name.

### Market GUI and Listing

```text
/ws market
/ws market gui
/ws market sell <price> [amount] [currency]
/ws market logs [count]
```

Notes:

- `market` / `market gui`: opens market GUI.
- `market sell`: legacy listing command.
- `market logs`: shows recent seller trades.

### Claim Pending Deliveries

```text
/ws claim
/ws claim all
/ws claim ODR-...
/ws claim MKT-...
/ws claim CLM-...
/ws claim MCL-...
```

- `ODR-...`: official order filter
- `MKT-...`: market trade filter
- `CLM-...`: official claim token
- `MCL-...`: market claim token

Whether shared claim is allowed depends on `webshop.allow-shared-claim-command`.

## Admin Commands

### Reload Config and Embedded Web Assets

```text
/ws reload
```

Requires `webshop.admin`.

### Create Redeem Code

```text
/ws redeem create <shopCoin> <gameCoin> [maxUses] [perUserMaxUses] [minutes] [code]
```

Requires `webshop.admin`.

## Permission Nodes

### Bukkit Permissions

- `webshop.use`
  - default `true`
  - basic player usage
- `webshop.admin`
  - default `op`
  - admin command and admin-console entry capability

### Admin Fine-Grained Permissions (AdminPermission)

Admin APIs also enforce permission checks after admin authentication:

- `REDEEM_MANAGE`
- `PRODUCT_MANAGE`
- `PRODUCT_ZERO_PRICE`
- `ORDER_VIEW`
- `ECONOMY_MANAGE`
- `MARKET_MANAGE`
- `USER_SUPPORT`
- `AUDIT_VIEW`

## Built-In Role Templates

- `SUPER_ADMIN`
- `SHOP_ADMIN`
- `MARKET_MODERATOR`
- `SUPPORT_ADMIN`
- `AUDITOR`

Super admins can manage admin users, permissions, and templates from admin APIs.

## Common Errors

- Permission denied: verify `webshop.admin` and admin fine-grained permissions.
- Player-only command: run in-game (`password`, `market`, `claim`).
- Invalid number parameters: verify price, quantity, redeem args.

## Related Pages

- [Player Guide](./en-US-Player-Guide.md)
- [Admin Guide](./en-US-Admin-Guide.md)
- [API Reference](./en-US-API-Reference.md)
