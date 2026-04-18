# Troubleshooting

[Back to Home](./Home.md) | [中文版本](./zh-CN-Troubleshooting.md)

## 1. Startup Failures

### 1.1 Default DB placeholders still present

Symptom: plugin disables itself on startup with database placeholder warning.

Check: `database.*` in `config.yml`.

Fix: provide real DB host/schema/user/password and restart.

### 1.2 Port conflict

Symptom: embedded HTTP server fails to start.

Check: `webshop.embedded-http.port` already in use.

Fix: change port or stop conflicting process.

### 1.3 Invalid timezone

Symptom: `Invalid webshop.time-zone` error.

Fix: use a valid zone id like `Asia/Shanghai` or `UTC`.

## 2. Login and Session Issues

### 2.1 Cannot login on web

Check:

- you already ran `/ws password <new-password>` in-game
- username matches current Minecraft username
- password length is 8-64

### 2.2 `auth_invalid` / `auth_required`

Cause: missing/expired/malformed token.

Fix:

- send `Authorization: Bearer <token>`
- relogin to get a new session token

## 3. Wallet and Exchange Issues

### 3.1 `exchange_disabled`

Cause: exchange direction disabled in config.

### 3.2 `insufficient_funds`

Cause: not enough balance.

### 3.3 Vault errors

Symptom: `vault_unavailable` or `vault_error`.

Check:

- Vault plugin installed and enabled
- economy provider available

## 4. Order and Delivery Issues

### 4.1 Purchased but not received

Run:

```text
/ws claim all
```

Then check:

- order status (`WAIT_CLAIM`)
- inventory capacity
- whether order got refunded

### 4.2 Refund failed

Common causes:

- status is not refundable
- cooldown window expired
- group-buy voucher already consumed

## 5. Market Issues

### 5.1 Listing failed

Common errors:

- `not_bound`
- `listing_limit`
- `invalid_item` / `invalid_price`

### 5.2 Supply container issues

- `supply_missing`
- `sync_timeout` / `sync_interrupted`

Fix workflow:

1. verify container still exists and is accessible
2. check server main-thread load (TPS)
3. retry supply refresh or rebind listing

### 5.3 Bid hold/refund concerns

- bid funds are held while bidding
- outbid refunds should be automatic
- if delayed, inspect logs for auction/refund exceptions

## 6. Admin Issues

### 6.1 Login succeeds but APIs return `forbidden`

Meaning: authenticated, but missing required `AdminPermission`.

Fix: have a super admin review and grant required permissions.

### 6.2 Admin accidentally disabled

System prevents disabling the last active super admin.

## 7. Web Deployment Issues (`external` mode)

### 7.1 Blank page or API 404

Check:

- `webshop.server-mode=external`
- static assets are correctly hosted from exported directory
- reverse proxy routes `/api/` correctly

### 7.2 CORS errors

Built-in CORS allows `*`; if errors remain, proxy headers likely override upstream response.

## 8. Recommended Diagnosis Order

1. check plugin logs (`webshop.logging.*`)
2. check DB connection/schema
3. verify `/health`
4. verify player auth flow
5. verify order/market/admin critical paths

## 9. Recommended Issue Report Info

Include:

- WebShopX version
- server version (Paper/Spigot)
- Java version
- sanitized config snippet
- error logs and repro steps

## 10. Related Pages

- [Installation and Deployment](./en-US-Installation-and-Deployment.md)
- [API Reference](./en-US-API-Reference.md)
- [Database Schema](./en-US-Database-Schema.md)
