# MAX API - Private Response Types (Orders, Trades, Account)

All private endpoints require authentication (see auth.md).
Numeric values are returned as **strings** for precision.

> ⚠️ **Pagination quirk applies to every list endpoint below:** `order=asc` (or `order_by=asc` on the orders endpoints) returns an **empty array** unless you also pass a starting cursor — `from_id` for trades, `timestamp` (in **milliseconds**) for time-keyed lists. `timestamp=0` and second-precision values are rejected with error `1001`; pass an ms value before the user's earliest record (e.g. `1577836800000` for 2020-01-01). Omitting `order` defaults to descending and works without a cursor. Verified empirically against `/wallet/*/trades`, `/deposits`, `/rewards`, `/converts`, `/internal_transfers`, `/wallet/*/orders/closed`.
>
> ⚠️ **`/deposits` ignores `order=asc`** — always returns descending even when a valid `timestamp` cursor is passed. Don't rely on asc ordering for deposits pagination.

---

## UserInfo

**Endpoint:** `GET /api/v3/info` → UserInfo

```
email: string
level: integer
m_wallet_enabled: boolean       // may be absent
current_vip_level: VipLevel
next_vip_level: VipLevel | null
```

### VipLevel (nested)
```
level: integer
minimum_trading_volume: string
minimum_staking_volume: string
maker_fee: float              // ⚠️ float, not string
taker_fee: float              // ⚠️ float, not string
```

---

## Account

**Endpoint:** `GET /api/v3/wallet/{wallet_type}/accounts` → Account[]

**Params:**
- `wallet_type` (path): "spot" | "m"
- `currency` (optional): string — filter by currency

```
currency: string
balance: string
locked: string
staked: string | null
principal: string       // present in m-wallet accounts
interest: string        // present in m-wallet accounts
```

---

## Order

**Endpoints:**
- `POST /api/v3/wallet/{wallet_type}/order` → Order (create, returns **HTTP 201**)
- `GET /api/v3/wallet/{wallet_type}/orders/open` → Order[]
- `GET /api/v3/wallet/{wallet_type}/orders/closed` → Order[]
- `GET /api/v3/wallet/{wallet_type}/orders/history` → Order[]
- `GET /api/v3/order` → Order (single)
- `DELETE /api/v3/order` → `{ success: boolean }` (single cancel)
- `DELETE /api/v3/wallet/{wallet_type}/orders` → `{ error: object | null, order: Order }[]` (bulk cancel by market/side/group_id) — **note**: the per-item success indicator is `error === null`, NOT a `success` boolean; and the bulk endpoint shape is different from the single-cancel shape

```
id: integer
wallet_type: WalletType         // "spot" | "m"
market: string
client_oid: string | null
group_id: integer | null
side: "buy" | "sell"
state: OrderState               // "wait" | "done" | "cancel" | "convert"
ord_type: string                // "limit" | "market" | "stop_limit" | "stop_market" | "post_only" | "ioc_limit"
price: string | null            // ⚠️ null for market orders
stop_price: string | null
avg_price: string
volume: string
remaining_volume: string
executed_volume: string
trades_count: integer
created_at: integer             // unix ms
updated_at: integer             // unix ms
```

### Create Order Params
- `market` (required): string
- `side` (required): "buy" | "sell"
- `volume` (required): string
- `price` (optional): string — required for limit orders
- `ord_type` (optional): OrdType — defaults to "limit"
- `client_oid` (optional): string — client-assigned order ID
- `stop_price` (optional): string — for stop orders
- `group_id` (optional): integer — group orders together

### Query Order Params
- `GET /api/v3/order`: `id` (integer) or `client_oid` (string)
- `DELETE /api/v3/order`: `id` or `client_oid`
- `GET .../orders/open|closed`: `market`, `timestamp?`, `order_by?` (OrderBy), `limit?` (1-1000)
- `GET .../orders/history`: `market`, `from_id?`, `limit?` (1-1000)
- `DELETE .../orders`: `market?`, `side?`, `group_id?` → `{ error: object | null, order: Order }[]` — the embedded `order` is a snapshot at the moment of cancel acceptance (still `state: "wait"`); the actual transition to `"cancel"` is asynchronous and visible only via a follow-up `GET /api/v3/order`. Pass at least `market` (or `group_id`) to scope the cancel — with no filters this cancels every open order on the wallet.

### Order Lifecycle
- **Create** returns the full Order with `state: "wait"` and `HTTP 201`. The server normalizes `price` to its quote precision (e.g. on `btctwd` with `quote_unit_precision: 1`, input `"1000000"` is returned as `"1000000.0"`).
- **Cancel** (`DELETE /api/v3/order`) only returns `{ success: true }` — the Order body itself is **not** echoed. To observe the post-cancel state, follow up with `GET /api/v3/order`.
- **After cancel**, `state` becomes `"cancel"` but `remaining_volume`, `executed_volume`, and `avg_price` are **preserved** (not zeroed). For an unfilled cancelled order this means `remaining_volume == volume` — do not treat a non-zero `remaining_volume` as "still open"; always check `state` first.
- For unfilled orders, `avg_price` is `"0.0"` (string), `executed_volume` is `"0.0"`, `trades_count` is `0` — never `null`.
- **Filled order shape (state=done)**: `executed_volume == volume`, `remaining_volume == "0.0"`, `trades_count >= 1` (one Trade per ask/bid level matched). `price` is the original limit price; `avg_price` is the volume-weighted exec price.
- **`avg_price` is high-precision raw fraction, not rounded to `quote_unit_precision`.** Observed `"9.3414785714285714285714285714286"` on a maxtwd order whose quote precision is 4. SDKs must parse with arbitrary-precision decimal types — `parseFloat`/`Decimal(price, places=quote_unit_precision)` will lose accuracy.
- **`price` echo strips trailing zeros after the decimal point** (e.g. input `"9.40"` returned as `"9.4"`; input `"1000000"` returned as `"1000000.0"` because the unit precision is 1). Treat `price` as a decimal-equivalent string, not a canonical fixed-precision format.
- **Conditional ord_types resolve asynchronously.** `post_only` (cancelled if it would cross) and `ioc_limit` (cancelled remainder if it cannot fully match) both POST as `HTTP 201` with `state: "wait"` regardless of outcome. The matching engine then updates the state within ~tens of milliseconds. Confirmed terminal shape when the order is wholly cancelled by the conditional rule: `state: "cancel"`, `executed_volume: "0.0"`, `remaining_volume == volume`, `trades_count: 0`, and `GET /api/v3/order/trades` returns `[]`. **Clients cannot rely on the POST response alone** — always follow up with `GET /api/v3/order` (or a WebSocket subscription) to see the terminal state.
- **Duplicate `client_oid` is rejected.** A second POST that reuses an existing `client_oid` (active or closed, on the same account) returns `HTTP 400` with `code: 2002` and message `"Validation failed: Client oid duplicated"`. There is no upsert/replace semantics — pick a fresh `client_oid` per order.
- **Bulk DELETE returns snapshots, not terminal states.** Each item in the response is `{ error, order }` where the `order` is captured at acceptance time (`state: "wait"`). The cancel itself completes asynchronously like single DELETE — query the order back if the terminal state matters. Items are returned in the same order the underlying orders were created. To target a specific batch safely, place orders with a shared `group_id` and pass `market` + `group_id` to the bulk DELETE.

---

## Trade (Private)

**Endpoints:**
- `GET /api/v3/wallet/{wallet_type}/trades` → Trade[]
- `GET /api/v3/order/trades` → Trade[]

```
id: integer
order_id: integer
wallet_type: WalletType
price: string                   // exec price of this leg
volume: string                  // base filled in this leg
funds: string                   // price × volume (quote amount of this leg)
market: string
market_name: string              // human label, e.g. "MAX/TWD"
side: TradeSide                 // "bid" | "ask" | "self-trade"  ⚠️ NOT "buy"/"sell" (Order uses those)
fee: string | null              // ⚠️ null possible
fee_currency: string | null     // ⚠️ on a BUY (side="bid"), fee_currency is the BASE currency (e.g. "max"), not the quote
fee_discounted: boolean | null  // when true, the realised rate is lower than the VIP tier rate (~30% MAX-token discount observed)
liquidity: Liquidity            // "maker" | "taker"
created_at: integer             // unix ms
```

**Verified fee behavior**: VIP3 taker rate is 0.0009, but observed effective rate with `fee_discounted: true` was 0.00063 (~30% off) — do not back-compute fees from the advertised VIP rate, always read `fee` directly.

**Self-trade extra fields** (only present when `side == "self-trade"`):
```
self_trade_bid_fee: string | null
self_trade_bid_fee_currency: string | null
self_trade_bid_fee_discounted: boolean | null
self_trade_bid_order_id: integer | null
```

### Query Params
- `GET .../trades`: `market?`, `timestamp?`, `from_id?`, `order?` ("asc"/"desc"), `limit?` (1-1000) — see asc-cursor caveat at top of this file
- `GET /api/v3/order/trades`: `order_id?` (integer) or `client_oid?` (string)

---

## Deposit

**Endpoints:**
- `GET /api/v3/deposits` → Deposit[]
- `GET /api/v3/deposit` → Deposit

```
uuid: string
currency: string
network_protocol: string
amount: string
to_address: string
txid: string
created_at: integer             // unix ms
confirmations: integer
state: AsyncState               // "processing" | "failed" | "canceled" | "done"
state_reason: string
```

### Query Params
- `GET /api/v3/deposits`: `currency?`, `timestamp?`, `order?` ("asc"/"desc"), `limit?` (1-1000)
- `GET /api/v3/deposit`: `txid?` or `uuid?`
- `GET /api/v3/deposit_address`: `currency_version` → FundSource

---

## Withdrawal

**Endpoints:**
- `GET /api/v3/withdrawals` → Withdrawal[]
- `GET /api/v3/withdrawal` → Withdrawal
- `POST /api/v3/withdrawal` → Withdrawal (submit crypto, IP whitelist required)
- `POST /api/v3/withdrawal/twd` → Withdrawal (submit TWD bank, IP whitelist required)

```
uuid: string
currency: string
network_protocol: string | null
amount: string
fee: string
fee_currency: string
to_address: string
label: string
txid: string | null             // ⚠️ null until broadcast
created_at: integer             // unix ms
state: AsyncState
transaction_type: string
```

### Submit Params
- `POST /api/v3/withdrawal`: `withdraw_address_uuid`, `amount`
- `POST /api/v3/withdrawal/twd`: `amount`

### Query Params
- `GET /api/v3/withdrawals`: `currency?`, `state?` (AsyncState), `timestamp?`, `order?`, `limit?` (1-1000)
- `GET /api/v3/withdrawal`: `uuid`

---

## FundSource (Withdraw Address)

**Endpoint:** `GET /api/v3/withdraw_addresses` → FundSource[]

```
uuid: string
currency: string
network_protocol: string | null
address: string
extra_label: string
created_at: integer             // unix ms
is_internal: boolean
```

**Params:** `currency` (required), `limit?` (1-1000), `offset?`

---

## InternalTransfer

**Endpoint:** `GET /api/v3/internal_transfers` → InternalTransfer[]

```
uuid: string
currency: string
amount: string
created_at: integer             // unix ms
from: string
to: string
state: AsyncState
```

**Params:** `side` (required, "in"/"out"), `currency?`, `timestamp?`, `order?`, `limit?` (1-1000)

---

## Reward

**Endpoint:** `GET /api/v3/rewards` → Reward[]

```
uuid: string
currency: string
amount: string
created_at: integer             // unix ms
type: string                    // see RewardType enum
note: string
```

**Params:** `reward_type?` (RewardType), `currency?`, `timestamp?`, `order?`, `limit?` (1-1000)

---

## Convert (Flash Exchange)

**Endpoints:**
- `POST /api/v3/convert` → ConvertOrder (execute)
- `GET /api/v3/convert` → ConvertOrder (detail)
- `GET /api/v3/converts` → ConvertOrder[] (history)

```
sn: string                    // unique convert order ID
from_currency: string
to_currency: string
from_amount: string
to_amount: string
state: string
created_at: integer           // unix ms
```

**Submit Params:** `from_currency`, `to_currency`, `from_amount` or `to_amount`
**Query Params:** `sn` (for detail), `timestamp?`, `order?`, `limit?` (for history)
