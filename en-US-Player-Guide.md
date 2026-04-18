# Player Guide

[Back to Home](./Home.md) | [中文版本](./zh-CN-Player-Guide.md)

## 1. First-Time Setup

### 1.1 Bind and Set Password

Run in-game:

```text
/ws password <new-password>
```

After success, use your Minecraft username and this password to sign in on the web app.

### 1.2 Web Login

- Player app: `/` (for example `http://host:8819/`)
- Sign in with username and password.
- After login, check wallet balance and exchange availability first.

## 2. Wallet and Exchange

### 2.1 Currency Types

- `SHOP_COIN`
- `GAME_COIN`

`GAME_COIN` may be backed by Vault economy provider, depending on server configuration.

### 2.2 Wallet Features

- View balances
- View recent ledger
- Perform currency exchange (if direction is enabled)
- Redeem code credit

## 3. Buying Official Products

### 3.1 Product Types

- `COMMAND`: executes server commands
- `GIVE_ITEM`: gives item(s)
- `POTION_EFFECT`: applies potion effect
- `RECYCLE_ITEM`: recycles specified items for currency
- `GROUP_BUY_VOUCHER`: issues voucher code

### 3.2 Order Status

- `PENDING`
- `WAIT_CLAIM`
- `DELIVERED`
- `REFUNDED`
- `RECYCLED` (for recycle products)

### 3.3 Delivery Modes (derived by product type and request)

- Default manual claim: `COMMAND`, `POTION_EFFECT`
- Default immediate: `GIVE_ITEM`, `RECYCLE_ITEM`, `GROUP_BUY_VOUCHER`

If immediate delivery fails (for example full inventory), order may move to `WAIT_CLAIM`.

## 4. Claim Flow

### 4.1 Claim All

```text
/ws claim all
```

### 4.2 Claim by Order/Trade

```text
/ws claim ODR-...
/ws claim MKT-...
```

### 4.3 Claim by Token

```text
/ws claim CLM-...
/ws claim MCL-...
```

- `CLM-` for official order claim token
- `MCL-` for market trade claim token

Shared-claim behavior depends on server config.

## 5. Refund Rules (Player View)

Refund eligibility depends on:

- current order status
- `refund-undelivered-enabled` configuration
- cooldown window status
- voucher consumed status (for group-buy vouchers)

If refundable, balance is returned to the original paid currency.

## 6. Player Market

### 6.1 Buyer Side

- Filter by currency, price range, material, keyword.
- Direct mode supports buy-now.
- Auction mode requires bidding; bid funds are held and automatically refunded when outbid.

### 6.2 Seller Side

- Use GUI to list, pause, resume, and unlist.
- Check recent trade logs:

```text
/ws market logs [count]
```

- Supply-container listings support auto refresh and manual refresh.

## 7. FAQ

### 7.1 I paid but did not receive item

Run:

```text
/ws claim all
```

Then check:

- inventory capacity
- temporary server lag
- whether order was refunded

### 7.2 My balance dropped after bidding

Bids hold funds temporarily. If you lose or auction is canceled, held funds are refunded automatically.

### 7.3 Exchange failed

Common causes:

- direction disabled
- invalid amount
- insufficient funds

## 8. Related Pages

- [Commands and Permissions](./en-US-Commands-and-Permissions.md)
- [Market and Pricing](./en-US-Market-and-Pricing.md)
- [Troubleshooting](./en-US-Troubleshooting.md)
