# Admin Guide

[Back to Home](./Home.md) | [中文版本](./zh-CN-Admin-Guide.md)

## 1. Admin Console Entry

- Page: `/admin.html`
- Login API: `POST /api/admin/auth/login`

Admin login uses web credentials, but the user must also have admin access in `web_admins`.

## 2. Bootstrap Admin

Default in `config.yml`:

```yaml
webshop:
  admin-bootstrap:
    enabled: true
    username: admin
    password: admin123456
    role: SUPER_ADMIN
```

Recommendations:

1. Change password immediately after first login.
2. Disable or replace bootstrap credentials in production.

## 3. Permission Model

### 3.1 AdminPermission Codes

- `REDEEM_MANAGE`
- `PRODUCT_MANAGE`
- `PRODUCT_ZERO_PRICE`
- `ORDER_VIEW`
- `ECONOMY_MANAGE`
- `MARKET_MANAGE`
- `USER_SUPPORT`
- `AUDIT_VIEW`

### 3.2 Built-In Templates

- `SUPER_ADMIN`
- `SHOP_ADMIN`
- `SUPPORT_ADMIN`
- `MARKET_MODERATOR`
- `AUDITOR`

Admin users can be configured with template + custom permission set.

### 3.3 Super Admin APIs

- Metadata: `GET /api/admin/admin-users/meta`
- List admins: `GET /api/admin/admin-users/list`
- Upsert admin: `POST /api/admin/admin-users/upsert`
- Enable/disable admin: `POST /api/admin/admin-users/active`

## 4. Main Admin Modules

### 4.1 Redeem Management

- Create: `POST /api/admin/redeem/create`
- List: `GET /api/admin/redeem/list`

### 4.2 Product Management

- List: `GET /api/admin/products/list`
- Upsert: `POST /api/admin/products/upsert`
- Active toggle: `POST /api/admin/products/active`
- Reset usage limits: `POST /api/admin/products/reset-limit`
- Consume group-buy voucher: `POST /api/admin/group-buy/consume`

### 4.3 Order Management

- List: `GET /api/admin/orders/list`
- Supports filters by status, user, order number, keyword, currency, and product type

### 4.4 Economy Settings

- Read settings: `GET /api/admin/economy/settings`
- Update exchange: `POST /api/admin/economy/exchange`
- Update market fee/tax: `POST /api/admin/economy/market`

### 4.5 Market Moderation

- List listings: `GET /api/admin/market/listings`
- Force unlist: `POST /api/admin/market/unlist`

### 4.6 User Support

- Lookup: `GET /api/admin/users/lookup`
- List users: `GET /api/admin/users/list`
- Reset password: `POST /api/admin/users/reset-password`
- Unbind account: `POST /api/admin/users/unbind`
- Force logout: `POST /api/admin/users/logout`
- Wallet adjust: `POST /api/admin/users/wallet-adjust`

### 4.7 Audit Log

- List audits: `GET /api/admin/audit/list`

Core admin operations are audited with actor, action, target, and source IP.

## 5. Product Configuration Guidance

### 5.1 Product Type Selection

- command rewards: `COMMAND`
- item delivery: `GIVE_ITEM`
- potion effect delivery: `POTION_EFFECT`
- recycle workflow: `RECYCLE_ITEM`
- voucher workflow: `GROUP_BUY_VOUCHER`

### 5.2 Dynamic Pricing Guidance

- Enable only for `GIVE_ITEM` and `RECYCLE_ITEM`.
- Set `dynamic_floor_price` and `dynamic_cap_price`.
- Track `dynamic_demand_score` to understand heat trends.

## 6. User Support SOP (Suggested)

1. Use lookup first to verify identity and binding state.
2. Reset password/unbind/logout only when necessary.
3. Always provide clear wallet adjust reason.
4. For disputes, inspect order status and delivery queue before changing balances.

## 7. Security and Audit Recommendations

- Use strong credentials and strict access for super admins.
- Review admin permissions regularly (least privilege).
- Preserve source IP through reverse proxy (`X-Forwarded-For`).
- Export and archive audit logs periodically.

## 8. Related Pages

- [Commands and Permissions](./en-US-Commands-and-Permissions.md)
- [API Reference](./en-US-API-Reference.md)
- [Troubleshooting](./en-US-Troubleshooting.md)
