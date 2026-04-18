# Market and Pricing

[Back to Home](./Home.md) | [中文版本](./zh-CN-Market-and-Pricing.md)

## 1. Market Model Overview

WebShopX market is defined by two dimensions:

- Source mode (`source_mode`)
  - `MANUAL`
  - `SUPPLY`
- Trade mode (`trade_mode`)
  - `DIRECT`
  - `AUCTION`

> Constraint: `SUPPLY` listings cannot use `AUCTION` mode.

## 2. Direct Trading (`DIRECT`)

### 2.1 Buy Flow

1. Lock listing row
2. Calculate totals and fees
3. Debit buyer balance
4. Insert `market_trades`
5. Reduce stock and enqueue delivery
6. Settle seller after successful delivery

### 2.2 Fee Model

Let:

- `subtotal = unit_price * quantity`
- `tax = subtotal * trade-tax-percent`
- `fee = subtotal * trade-fee-percent`

Settlement values:

- `buyer_total = subtotal + tax`
- `seller_receive = subtotal - fee`

### 2.3 Refund Behavior

A market order can be refunded only under status/policy constraints (`PENDING` / `WAIT_CLAIM` and refund policy).
Refund operation:

- returns buyer-paid amount
- cancels pending market delivery entries
- restores listing quantity if listing is still restorable

## 3. Supply Listing Mode (`SUPPLY`)

### 3.1 How It Works

- Seller binds a container and sets a template item.
- Listing maintains transit stock.
- Refill is triggered by threshold/manual refresh.

### 3.2 Key Parameters

- `supply_batch_size`: per refresh transfer size
- `supply_max_stock`: max transit stock
- `auto-refresh-threshold`: trigger threshold for automatic refill

### 3.3 Protection

- If supply container becomes unavailable, listing is auto-paused.
- Bound supply containers are market-protected to avoid accidental interference.

## 4. Dynamic Pricing

### 4.1 Algorithm Enum

`DynamicAlgorithmType`:

- `LINEAR_DEMAND_V1`
- `DIMINISHING_RETURN_V1`
- `LOG_SMOOTH_V1`
- `EXPONENTIAL_DEFENSE_V1`
- `THRESHOLD_STEP_V1`
- `ELASTICITY_V1`
- `PANIC_BUYING_V1`

### 4.2 Core Fields

- `dynamic_pricing_enabled`
- `dynamic_algorithm`
- `dynamic_params_json`
- `dynamic_base_price`
- `dynamic_floor_price`
- `dynamic_cap_price`
- `dynamic_price_step`
- `dynamic_demand_score`

### 4.3 Evolution Rules

- Purchase events increase demand score and recompute price.
- Periodic cycles decay demand score over time.
- Final price is bounded by floor/cap.

## 5. Auction System (`AUCTION`)

### 5.1 Auction Algorithm Enum

`AuctionAlgorithmType`:

- `ENGLISH_AUCTION_V1`
- `DUTCH_AUCTION_V1`
- `VICKREY_AUCTION_V1`
- `CANDLE_AUCTION_V1`

### 5.2 Behavior Summary

- English: open ascending bids, anti-sniping extension.
- Dutch: descending price with direct buy support.
- Vickrey: sealed bids, second-price settlement.
- Candle: open bids with randomized actual ending.

### 5.3 Common `auction_params_json`

- General: `reservePrice`
- English: `antiSnipingWindowSeconds`, `antiSnipingExtendSeconds`
- Dutch: `floorPrice`, `durationSeconds`
- Candle: `baseDurationSeconds`, `maxExtensionSeconds`

### 5.4 Bid Hold and Refund

- Bid amount is held immediately.
- Outbid bids are automatically refunded.
- Auction settlement creates market trade + delivery.

## 6. Delivery and Settlement

### 6.1 Trade Delivery

Market delivery is handled by `market_item_deliveries` queue.

- Successful auto-delivery moves trade to `DELIVERED`.
- Repeated failures move it to `WAIT_CLAIM`.

### 6.2 Seller Credit Timing

Seller credit is applied after successful trade delivery, not at buy-click time.

## 7. Operational Recommendations

- Start with fixed `DIRECT` pricing, then gradually enable dynamic pricing and auctions.
- Use caps and reserve prices on high-value items.
- Keep supply batch/transit values conservative to avoid stock spikes.
- Review fee/tax rates regularly for healthy server economy.

## 8. Related Pages

- [Player Guide](./en-US-Player-Guide.md)
- [Admin Guide](./en-US-Admin-Guide.md)
- [API Reference](./en-US-API-Reference.md)
