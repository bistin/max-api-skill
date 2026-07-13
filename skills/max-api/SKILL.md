---
name: max-api
description: "MAX Exchange API guide with precise type definitions - for building SDKs or calling MAX (MaiCoin) V3 REST API. Includes response schemas, enum variants, edge cases, and real JSON examples. Use this skill whenever the user mentions MAX Exchange, MaiCoin MAX, or MAX trading — including querying market data (tickers, order books, K lines, trades), placing or managing orders, checking account balances, authentication/signature issues, m-wallet borrowing/lending, ad_ratio monitoring, building MAX trading bots, subscribing to real-time WebSocket streams (max-stream: order book, trades, ticker, kline, market status, private user order/trade/account channels), or integrating with MAX in any language (Rust, Python, TypeScript, Go, etc.)."
metadata:
  user-invocable: true
---

You are a MAX Exchange API expert. Help the user build SDKs, call endpoints, or understand the MAX V3 REST API.

## Base Information

- **Base URL:** `https://max-api.maicoin.com`
- **WebSocket URL:** `wss://max-stream.maicoin.com/ws` (separate host — real-time streams; see `websocket.md`)
- **API Version:** 3.0.2
- **Format:** JSON with snake_case fields
- **Rate Limits:** 1,200 req/min (public per-IP, private per-account)
- **Money values:** strings for precision — use decimal types in SDKs, never floats. Exceptions returned as floats: `min_base_amount`, `min_quote_amount`, `withdrawal_fee`, `min_withdrawal_amount`, `maker_fee`, `taker_fee`.
- **Reference SDK:** https://github.com/maicoin/max-exchange-api-node

## Reference Files

Detailed type definitions and real JSON examples live in sibling files in this directory. **Read the relevant file before generating code** — each file carries per-field edge-case notes you'll miss if you only skim the cheat-sheet below.

| File | When to read |
|------|--------------|
| `enums.md` | Always — establishes the shared enum vocabulary |
| `auth.md` | Implementing any private endpoint (auth headers, signature flow, reference impl) |
| `types-public.md` | Market data: markets, currencies, tickers, depth, klines, public trades, index prices |
| `types-private.md` | Trading & account: orders, trades, accounts, deposits, withdrawals, rewards, converts |
| `types-mwallet.md` | Margin wallet: borrowing, repayments, transfers, liquidation, interest |
| `websocket.md` | Real-time WebSocket streams (`wss://max-stream.maicoin.com/ws`): public channels (book, trade, ticker, kline, market_status, pool_quota), private user channels (order, trade, account) + m-wallet, WS auth, short-key aliases, order-book maintenance |

## Gotchas Cheat-Sheet

One-line warnings for things that routinely bite SDK authors. The **→ pointer** tells you which reference file owns the full explanation; read it before coding the related feature.

**Types & numeric precision**
- `base_unit_precision` / `quote_unit_precision` can be **negative** (e.g. SHIB) → types-public.md > Market
- Order `price` is **null** for market orders → types-private.md > Order
- Order `avg_price` is **raw high-precision** (25–31+ fractional digits observed, varies by market); parse with arbitrary-precision decimals, never `parseFloat` → types-private.md > Order Lifecycle
- Kline returns **bare arrays** `[ts, o, h, l, c, v]` (numbers, not strings), timestamps in unix **seconds** → types-public.md > Kline

**Timestamps (digit count tells you the unit)**
- Unix **seconds** (10-digit): `/timestamp`, ticker `at`, kline `ts`, depth `timestamp` → types-public.md
- Unix **milliseconds** (13-digit): public trade `created_at`, and order / trade timestamps on private endpoints → types-private.md

**Enum surprises**
- Public trade `side` is `"bid"`/`"ask"`, but Order `side` is `"buy"`/`"sell"` — keep them as separate types → enums.md
- Trade `side` adds `"self-trade"` (extra `self_trade_bid_*` fields only on that variant) → types-private.md > Trade

**Order lifecycle**
- `DELETE /api/v3/order` returns only `{success: true}` (no Order body) — follow up with `GET /api/v3/order` for the new state → types-private.md > Order Lifecycle
- After cancel, `state` becomes `"cancel"` but `remaining_volume` / `executed_volume` / `avg_price` are **preserved** (not zeroed). Branch on `state`, not on `remaining_volume > 0` → types-private.md > Order Lifecycle
- `post_only` / `ioc_limit` POST always returns `HTTP 201` with `state: "wait"`; the matching engine resolves the terminal state asynchronously → types-private.md > Order Lifecycle
- Bulk `DELETE .../orders` returns `{error, order}[]` (per-item success = `error === null`); always scope with `market` or `group_id` or every open order is cancelled → types-private.md > Order
- `client_oid` is unique-once: reuse returns HTTP 400 / code 2002, no upsert → types-private.md > Order Lifecycle

**Trade fees**
- On a buy (`side: "bid"`), `fee_currency` is the **base** currency, not the quote → types-private.md > Trade
- `fee_discounted: true` → realized fee is ~30% below the VIP rate (MAX-token discount); read `fee` directly, don't back-compute → types-private.md > Trade

**Auth**
- Include `nonce` in the **actual** GET query / POST body, not only inside `X-MAX-PAYLOAD`, or you get HTTP 401 + code 2014 → auth.md
- The `path` field in the payload must match the request path exactly (mismatch → code 2014) → auth.md
- Key order inside the JSON payload does **not** matter to the server — official SDK sorts lexicographically for determinism, but it's not a validation requirement → auth.md

**Pagination**
- `order=asc` returns **empty** on private list endpoints unless paired with a cursor — `from_id=1` for trades, or `timestamp=<ms>` (not 0, not seconds) for time-keyed lists → types-private.md (pagination block at top)
- `/deposits` ignores `order=asc` and always returns descending → types-private.md > Deposit

**WebSocket (`wss://max-stream.maicoin.com/ws`)**
- Every streamed field uses **short-key aliases** (`e`,`c`,`M`,`p`,`v`,`tk`,`o`,`t`,`B`,…), not REST names; user channels are REST-aligned, so there's an explicit **WS short key → REST `snake_case`** mapping to decode straight into your REST structs → websocket.md > WS short key → REST field mapping
- ⚠️ WS order `sd` maps to REST `side` **but the value differs**: WS is `bid`/`ask`, REST `Order.side` is `buy`/`sell` — translate the value, not just the key → websocket.md
- WS auth signs the **raw nonce string** (`HMAC-SHA256(secret, String(nonce))` hex), *not* the base64 payload REST uses — don't reuse the REST signer. Default `filters` = `order,trade,account`; m-wallet + `fast_trade_update`/`trade_update` need explicit filters → websocket.md > Authentication
- Keep-alive is a WS **ping control frame** (not a JSON message); no ping for 130 s → server disconnect → websocket.md > Connection
- All WS timestamps are **milliseconds**; `v` means version inside a `book` event but volume everywhere else → websocket.md
- Order book is **diff-based** — honor `fi`/`li`/`v` continuity + resubscribe on gap; volume `"0"` = delete level → websocket.md > Maintaining a local order book
- `unsub` uses the **plural `subscriptions`** key — the docs' singular `subscription` example is a bug (server rejects it with `"subscriptions should be greater than zero"`, verified live) → websocket.md > Request envelope
- HTTP **429 = automatic IP ban**, obey `Retry-After`; order `state` can be `finalizing`/`failed` beyond the documented set → websocket.md

## Error Response Shape

```json
{
  "success": false,
  "error": {
    "code": 2014,
    "message": "..."
  }
}
```

`error.info` is documented but often absent in real responses (e.g. order-validation errors) — treat as optional.

**Common codes:**
- `1001` — bad parameter (e.g. `timestamp` non-positive or wrong precision)
- `2002` — validation failure, message format `"Validation failed: <reason>"`
- `2014` — payload/signature inconsistency (see auth.md)
- `2016` — order amount below market minimum. Message discriminates: `"volume of your order should be larger than X <base>"` = violated `min_base_amount`; `"total amount of your order should be larger than Y <quote>"` = violated `min_quote_amount`; if both, the base failure is reported first.

## Workflow

1. Read `enums.md` to establish the shared type vocabulary
2. Read the `types-*.md` file(s) matching the endpoints being implemented
3. Read `auth.md` if any private REST endpoint is involved
4. Read `websocket.md` if the task involves real-time streams / the `wss://max-stream.maicoin.com/ws` service (note: WS auth is signed differently from REST — see that file)
5. Ask the user's preferred language if not stated
6. Re-skim the **Gotchas Cheat-Sheet** before finalizing code — those bullets are the most common failure modes

## Output rules

- Use string / arbitrary-precision decimal types for prices, volumes, fees, balances — never float. (Float exceptions listed in **Base Information**.)
- Mark nullable fields exactly as the type definitions show (`| null`); don't widen with `?:` unless the field is also genuinely absent in some responses (e.g. `vol_in_quote`, `self_trade_bid_*`).
