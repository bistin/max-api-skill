# MAX API - M-Wallet Response Types

M-Wallet (margin wallet) endpoints for borrowing, repayment, transfers, and liquidation.
All require authentication (see auth.md).

---

## AdRatio

**Endpoint:** `GET /api/v3/wallet/m/ad_ratio` → AdRatio

```
ad_ratio: string          // asset-to-debt ratio as decimal string
asset_in_usdt: string
debt_in_usdt: string
```

---

## Debt (Loan)

**Endpoints:**
- `POST /api/v3/wallet/m/loan` → Debt (create)
- `GET /api/v3/wallet/m/loans` → Debt[] (history)

```
sn: string                // serial number
currency: string
amount: string
state: string
created_at: integer       // unix ms
interest_rate: string
```

### Create Params
- `currency` (required): string — e.g. "twd", "btc", "eth", "usdt"
- `amount` (required): string

### Query Params
- `currency` (required): string
- `timestamp` (optional): integer
- `order` (optional): "asc" | "desc"
- `limit` (optional): 1-1000

---

## ManualRepayment

**Endpoints:**
- `POST /api/v3/wallet/m/repayment` → ManualRepayment (create)
- `GET /api/v3/wallet/m/repayments` → ManualRepayment[] (history)

```
sn: string
currency: string
amount: string
principal: string
interest: string
state: string
created_at: integer       // unix ms
```

### Create Params
- `currency` (required): string
- `amount` (required): string

### Query Params
- `currency` (required): string
- `timestamp?`, `order?`, `limit?` (1-1000)

---

## BorrowingTransfer

**Endpoints:**
- `POST /api/v3/wallet/m/transfer` → BorrowingTransfer (create)
- `GET /api/v3/wallet/m/transfers` → BorrowingTransfer[] (history)

```
sn: string
side: TransferSide        // "in" (spot→m) | "out" (m→spot)
currency: string
amount: string
state: AsyncState         // "processing" | "failed" | "canceled" | "done"
created_at: integer       // unix ms
```

### Create Params
- `currency` (required): string
- `amount` (required): string
- `side` (required): "in" | "out"

### Query Params
- `currency` (required): string
- `side` (required): "in" | "out"
- `timestamp?`, `order?`, `limit?` (1-1000)

---

## Liquidation

**Endpoint:** `GET /api/v3/wallet/m/liquidations` → Liquidation[]

```
sn: string
ad_ratio: string
expected_ad_ratio: string
state: "processing" | "liquidated"
created_at: integer       // unix ms
```

**Params:** `timestamp?`, `order?`, `limit?` (1-1000)

---

## LiquidationDetail

**Endpoint:** `GET /api/v3/wallet/m/liquidation?sn=...` → LiquidationDetail

Extends Liquidation with:
```
repayments: Repayment[]
liquidations: ForcedLiquidation[]
```

### Repayment (nested)
```
currency: string
amount: string
principal: string
interest: string
sn: string
state: string
created_at: integer       // unix ms
```

### ForcedLiquidation (nested)
```
market: string
type: "sell" | "buy"
price: string
volume: string
fee: string
fee_currency: string
repayment: Repayment
```

---

## Interest

**Endpoint:** `GET /api/v3/wallet/m/interests` → Interest[]

```
currency: string
amount: string
interest_rate: string
principal: string
created_at: integer       // unix ms
```

**Params:** `currency?`, `timestamp?`, `order?`, `limit?` (1-1000)
