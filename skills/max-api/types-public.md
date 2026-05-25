# MAX API - Public Response Types

All public endpoints require no authentication.
Numeric values (prices, volumes) are returned as **strings** for precision — use decimal types in SDKs, not float.

---

## Market

**Endpoint:** `GET /api/v3/markets` → Market[]

```
id: string                    // e.g. "btcusdt"
status: MarketStatus          // "active" | "suspended" | "cancel-only"
base_unit: string             // e.g. "btc"
base_unit_precision: integer  // ⚠️ CAN BE NEGATIVE (e.g. -3 for shibtwd)
min_base_amount: float        // ⚠️ float, not string
quote_unit: string            // e.g. "usdt"
quote_unit_precision: integer // ⚠️ CAN BE NEGATIVE
min_quote_amount: float       // ⚠️ float, not string
m_wallet_supported: boolean
```

**Example response (single element):**
```json
{
  "id": "btcusdt",
  "status": "active",
  "base_unit": "btc",
  "base_unit_precision": 6,
  "min_base_amount": 0.0001,
  "quote_unit": "usdt",
  "quote_unit_precision": 2,
  "min_quote_amount": 8.0,
  "m_wallet_supported": true
}
```

**Edge case — negative precision (SHIB):**
```json
{
  "id": "shibtwd",
  "status": "active",
  "base_unit": "shib",
  "base_unit_precision": -3,
  "min_base_amount": 1300650.0,
  "quote_unit": "twd",
  "quote_unit_precision": 7,
  "min_quote_amount": 250.0,
  "m_wallet_supported": false
}
```

---

## Currency

**Endpoint:** `GET /api/v3/currencies` → Currency[]

```
currency: string                // e.g. "btc"
type: CurrencyType              // "crypto" | "fiat"
precision: integer
m_wallet_supported: boolean
m_wallet_mortgageable: boolean
m_wallet_borrowable: boolean
min_borrow_amount: string | null  // null if not borrowable, string like "0.001"
networks: CurrencyNetwork[]
staking: Staking | null
```

### CurrencyNetwork (nested)
```
id: string                      // e.g. "btc", "bscbtc", "arbeth"
network_protocol: string        // e.g. "bitcoin", "bsc-bep20", "ethereum", "arbitrum-one"
token_contract_address: string | null
precision: integer
network_congested: boolean
deposit_confirmations: integer
withdrawal_fee: float           // ⚠️ float, not string
min_withdrawal_amount: float    // ⚠️ float, not string
withdrawal_enabled: boolean
deposit_enabled: boolean
need_memo: boolean
```

### Staking (nested)
```
stake_flag: boolean
unstake_flag: boolean
```

**Example response (single element):**
```json
{
  "currency": "btc",
  "type": "crypto",
  "precision": 8,
  "m_wallet_supported": true,
  "m_wallet_mortgageable": true,
  "m_wallet_borrowable": true,
  "min_borrow_amount": "0.001",
  "networks": [
    {
      "token_contract_address": null,
      "precision": 8,
      "id": "btc",
      "network_protocol": "bitcoin",
      "network_congested": false,
      "deposit_confirmations": 3,
      "withdrawal_fee": 1.6e-05,
      "min_withdrawal_amount": 3.2e-05,
      "withdrawal_enabled": true,
      "deposit_enabled": true,
      "need_memo": false
    },
    {
      "token_contract_address": "0x7130d2a12b9bcbfae4f2634d864a1ee1ce3ead9c",
      "precision": 8,
      "id": "bscbtc",
      "network_protocol": "bsc-bep20",
      "network_congested": false,
      "deposit_confirmations": 15,
      "withdrawal_fee": 1.0e-06,
      "min_withdrawal_amount": 3.2e-05,
      "withdrawal_enabled": true,
      "deposit_enabled": true,
      "need_memo": false
    }
  ],
  "staking": null
}
```

---

## Timestamp

**Endpoint:** `GET /api/v3/timestamp` → Timestamp

```
timestamp: integer    // unix SECONDS (not milliseconds)
```

**Example:**
```json
{"timestamp": 1773845700}
```

---

## Ticker

**Endpoint:** `GET /api/v3/ticker?market=btcusdt` → Ticker
**Endpoint:** `GET /api/v3/tickers?markets[]=btcusdt&markets[]=ethusdt` → Ticker[]

```
market: string
at: integer             // unix seconds
buy: string             // best bid price
buy_vol: string         // volume at best bid
sell: string            // best ask price
sell_vol: string        // volume at best ask
open: string            // 24h open price
high: string            // 24h high
low: string             // 24h low
last: string            // last trade price
vol: string             // 24h base volume
vol_in_btc: string      // 24h volume in BTC
vol_in_quote: string    // 24h volume in quote currency (always present; "0.0" on zero-vol markets)
```

**Example:**
```json
{
  "market": "btcusdt",
  "at": 1773845120,
  "buy": "71534.49",
  "buy_vol": "0.270226",
  "sell": "71564.67",
  "sell_vol": "0.034821",
  "open": "74248.4",
  "low": "71500.0",
  "high": "74878.75",
  "last": "71500.0",
  "vol": "16.0957",
  "vol_in_btc": "16.0957",
  "vol_in_quote": "1150972.92523960876306090193"
}
```

---

## Depth (Order Book)

**Endpoint:** `GET /api/v3/depth?market=btcusdt&limit=3` → Depth

```
timestamp: integer              // unix seconds
last_update_version: integer
last_update_id: integer
asks: [string, string][]        // [[price, volume], ...] price ASCENDING (lowest first)
bids: [string, string][]        // [[price, volume], ...] price DESCENDING (highest first)
```

**Example:**
```json
{
  "timestamp": 1773845120,
  "last_update_version": 1773391974107,
  "last_update_id": 16925168,
  "asks": [
    ["71569.19", "0.068114"],
    ["71569.16", "0.013976"],
    ["71560.96", "0.034821"]
  ],
  "bids": [
    ["71534.49", "0.270226"],
    ["71529.49", "0.038634"],
    ["71505.9", "3.0"]
  ]
}
```

**Params:**
- `market` (required): string
- `limit` (optional): 1-300
- `sort_by_price` (optional): boolean

---

## PublicTrade

**Endpoint:** `GET /api/v3/trades?market=btcusdt&limit=2` → PublicTrade[]

```
id: integer
price: string
volume: string
funds: string             // price × volume
market: string
side: "bid" | "ask"       // ⚠️ NOT "buy"/"sell" — public trades use bid/ask
created_at: integer       // unix MILLISECONDS
```

**Example:**
```json
[
  {
    "id": 147766371,
    "price": "71500.0",
    "volume": "0.010068",
    "funds": "719.862",
    "market": "btcusdt",
    "side": "bid",
    "created_at": 1773845084521
  }
]
```

**Params:**
- `market` (required): string
- `limit` (optional): 1-1000
- `timestamp` (optional): integer — returns trades before this timestamp

---

## Kline (OHLCV)

**Endpoint:** `GET /api/v3/k?market=btcusdt&period=60&limit=2` → Kline[]

⚠️ **Returns bare arrays, not objects.**

```
[timestamp, open, high, low, close, volume]
```
- All values are **numbers** (not strings)
- `timestamp` is unix **seconds**
- `period` param is in minutes: 1, 5, 15, 30, 60, 120, 240, 360, 720, 1440, 4320, 10080

**Example:**
```json
[
  [1773838800, 72301.0, 72564.55, 72000.0, 72141.91, 0.7001],
  [1773842400, 72141.91, 72201.82, 71500.0, 71500.0, 2.256]
]
```

---

## IndexPrices

**Endpoint:** `GET /api/v3/wallet/m/index_prices` → `{ [market: string]: string }`

Returns a flat object mapping market IDs to price strings.

---

## HistoricalIndexPrice

**Endpoint:** `GET /api/v3/wallet/m/historical_index_prices?market=...&start_time=...&end_time=...` → IndexPrice[]

```
timestamp: integer    // unix ms
price: string
```

**Params:**
- `market` (required): string
- `start_time` (required): integer (unix ms, min: 1512950400000)
- `end_time` (required): integer (unix ms, max: 4102444800000)
- Range max 30 days

---

## BorrowingLimits

**Endpoint:** `GET /api/v3/wallet/m/limits` → `{ [currency: string]: string }`

---

## BorrowingInterestRates

**Endpoint:** `GET /api/v3/wallet/m/interest_rates` → `{ [currency: string]: InterestRates }`

### InterestRates (nested)
```
hourly_interest_rate: string
next_hourly_interest_rate: string
```
