# MAX API - WebSocket (max-stream)

Real-time streaming service. Separate host from the REST API.

- **Endpoint:** `wss://max-stream.maicoin.com/ws`
- **Reference SDK:** `src/ws/index.ts` + `src/ws/book.ts` in https://github.com/maicoin/max-exchange-api-node
- **Docs:** https://maicoin.github.io/max-websocket-docs/

Every price / volume is a **string** (parse with a decimal type, never float). Every timestamp and `depth` is a **number**. Timestamps are unix **milliseconds** (13-digit) — note this differs from several REST public endpoints which use seconds.

---

## ⚠️ Response key aliases (read this first)

To shrink payloads, **every streamed message uses short keys**, not the REST field names. This is the #1 thing that trips up SDK authors coming from REST. Build a decode layer keyed off this table:

| abbr | meaning | | abbr | meaning | | abbr | meaning |
|------|---------|-|------|---------|-|------|---------|
| `e` | event | | `p` | price | | `S` | state |
| `E` | errors (array) | | `v` | volume **or** version¹ | | `R` | resolution (kline) |
| `c` | channel | | `O` | open | | `cu` | currency |
| `i` | id | | `C` | close | | `fc` | fee currency |
| `s` | subscription | | `H` | high | | `fd` | fee discounted |
| `T` | at / created_at | | `L` | low | | `av` | available |
| `TU` | updated_at | | `V` | volume in BTC | | `l` | locked |
| `ST` | startTime | | `tk` | ticker | | `f` | fee |
| `ET` | endTime | | `o` | orders | | `oi` | order id (in trade) |
| `k` | kline | | `t` | trades | | `ti` | trade id / last trade id |
| `a` | asks | | `sd` | side | | `ci` | client oid |
| `b` | bids | | `ot` | ord_type | | `gi` | group id |
| `M` | market | | `sp` | stop_price | | `tr` | trend (public trade) |
| `ms` | markets | | `ap` | avg_price | | `co` | code (error) |
| `m` | maker | | `tc` | trade_count | | `fi` | first update id (book) |
| `B` | balances | | `rv` | remaining_volume | | `li` | last update id (book) |
| `qv` | quote_volume (kline) | | `ev` | executed_volume | | `fn` | funds (quote used in trade) |

¹ `v` means **volume** everywhere except inside a `book` event, where `v` at the top level is the **version** (the per-level `[price, volume]` arrays still use volume as the 2nd element).

`side` values on streams are `"bid"` / `"ask"` (like REST public trades / private trades), **not** `"buy"` / `"sell"`.

---

## WS short key → REST field mapping

The user (`c:"user"`) entities are deliberately aligned with the REST API (changelog 1.3.0: "align json fields of open orders with MAX Rest API"), so each short key maps to a specific REST `snake_case` field. Use these tables to decode a stream straight into the same struct your REST code already uses — no second cross-reference needed. ⚠️ marks a real gotcha, not a rename.

**Order** — WS `order_snapshot`/`order_update` `o[]`  ↔  REST `Order` (types-private.md > Order)

| WS | REST field | | WS | REST field |
|----|-----------|-|----|-----------|
| `i` | `id` | | `rv` | `remaining_volume` |
| `sd` | `side` ⚠️ | | `ev` | `executed_volume` |
| `ot` | `ord_type` | | `S` | `state` |
| `p` | `price` (null on market) | | `M` | `market` |
| `sp` | `stop_price` | | `tc` | `trades_count` |
| `ap` | `avg_price` | | `T` | `created_at` |
| `v` | `volume` | | `TU` | `updated_at` |
| | | | `gi` | `group_id` |
| | | | `ci` | `client_oid` |

⚠️ `sd` maps to REST `side`, **but the value vocabulary differs**: WS order side is `"bid"`/`"ask"`; REST `Order.side` is `"buy"`/`"sell"`. Translate the value, not just the key.

**Trade** — WS `trade_*` / `mwallet_trade_*` `t[]`  ↔  REST `Trade` (types-private.md > Trade)

| WS | REST field | | WS | REST field |
|----|-----------|-|----|-----------|
| `i` | `id` | | `fc` | `fee_currency` |
| `M` | `market` | | `fd` | `fee_discounted` |
| `sd` | `side` (both `bid`/`ask`) | | `fn` | `funds` |
| `p` | `price` | | `T` | `created_at` |
| `v` | `volume` | | `TU` | `updated_at` |
| `f` | `fee` | | `m` | `maker` |
| | | | `oi` | `order_id` |

(`fast_trade_update` drops `f`/`fc`/`fd`; the remaining keys map identically.)

**Account** — WS `account_*` `B[]`  ↔  REST `Account` (types-private.md > Account)

| WS | REST field | note |
|----|-----------|------|
| `cu` | `currency` | |
| `av` | `balance` | ⚠️ REST calls the available balance `balance`; WS calls it `av` (available) — same number, different name |
| `l` | `locked` | |
| `stk` | `staked` | |
| `TU` | — | ⚠️ WS adds a per-balance `updated_at`; REST `Account` has no equivalent |

**Ticker / Market status** — mostly renames, two caveats: ticker `C` (close) corresponds to REST ticker `last` (WS has no separate `buy`/`sell`/`last`); market_status keys map `M`→`id`, `st`→`status`, `bu`→`base_unit`, `bup`→`base_unit_precision`, `mba`→`min_base_amount`, `qu`→`quote_unit`, `qup`→`quote_unit_precision`, `mqa`→`min_quote_amount`, `mws`→`m_wallet_supported`.

---

## Connection & keep-alive

Keep the socket open by sending WebSocket **ping control frames** — this is a protocol-level ping frame, **not** a JSON message. The server replies with a pong frame. If the server receives no ping for **130 seconds** it closes the connection. Send one every ~30s.

```javascript
const WebSocket = require('ws');
const ws = new WebSocket('wss://max-stream.maicoin.com/ws');

ws.on('open', () => {
  setInterval(() => ws.ping('test'), 30000);   // control frame, not ws.send(...)
});
ws.on('pong', (data) => console.log('server pong', data.toString()));
```

Many client libraries send heartbeat pings for you — check yours before adding your own.

### Rate limits (per connection / IP)

- > 20 request messages / second
- > 200 request messages / minute
- > 600 connections / hour, > 1440 connections / day (per IP)

Exceeding them returns HTTP **429** and an **automatic IP ban**. The 429 carries a `Retry-After` header = unix **seconds** at which you may reconnect. Reconnecting before the penalty expires *resets and lengthens* the ban — always honor `Retry-After`.

---

## Request envelope

All client→server commands share one envelope. The optional `id` is echoed back in responses as `i` — use it to correlate.

```json
{ "action": "sub", "subscriptions": [ /* one or more */ ], "id": "client1" }
```

`action` ∈ `"sub"` | `"unsub"` | `"auth"`. Subscribe/unsubscribe carry `subscriptions: [...]`; auth carries credentials (see **Authentication**).

Unsubscribe uses the **same plural `subscriptions` key**:
```json
{ "action": "unsub", "subscriptions": [ {"channel":"trade","market":"btctwd"} ], "id": "client1" }
```

> ⚠️ **The official docs' unsubscribe example is wrong** — it shows a *singular* `"subscription"` key. Verified live: sending `subscription` (singular) is ignored and the server replies `error: "subscriptions should be greater than zero"`. Use plural `subscriptions` for both `sub` and `unsub` (the official Node SDK does; some third-party SDKs copied the docs' bug). To unsubscribe everything, the subscriptions array must match what you subscribed (same `channel`/`market`/`depth`).

**Subscribe / unsubscribe ack** (`e` = `"subscribed"` / `"unsubscribed"`):
```json
{ "e": "subscribed", "s": [ {"channel":"book","market":"btctwd","depth":1} ], "i": "client1", "T": 123456789 }
```

---

## Public channels

Each entry in `subscriptions` is a `{channel, market, ...}` object. Public channels need no auth. On subscribe you get a `snapshot` event, then a stream of `update` events. `e` discriminates snapshot vs update; `c` is the channel name.

### book — order book
```json
{ "channel": "book", "market": "btctwd", "depth": 1 }
```
`depth` optional ∈ **1, 5, 10, 20, 50** (default 50). `a`/`b` are arrays of `[price, volume]` string pairs.
```json
{ "c":"book", "e":"snapshot", "M":"btcusdt",
  "a":[["5337.3","0.1"]], "b":[["5333.3","0.5"]],
  "T":1591869939634, "fi":12141725, "li":12141725, "v":1725602999632 }
```
Update events look identical with `"e":"update"`. See **Maintaining a local order book** below.

### trade — public trades
```json
{ "channel": "trade", "market": "btctwd" }
```
```json
{ "c":"trade", "e":"snapshot", "M":"btctwd",
  "t":[{ "p":"5337.3", "v":"0.1", "T":123456789, "tr":"up" }], "T":123456789 }
```
`tr` (trend) ∈ `"up"` | `"down"`. Public trades expose only price/volume/time/trend — no side/id.

### ticker
```json
{ "channel": "ticker", "market": "btctwd" }
```
```json
{ "c":"ticker", "e":"snapshot", "M":"btctwd",
  "tk":{ "M":"btctwd", "O":"280007.1", "H":"280017.2", "L":"280005.3", "C":"280004.5", "v":"71.01", "V":"71.01" },
  "T":123456789 }
```
`O/H/L/C` = open/high/low/close, `v` = volume, `V` = volume in BTC.

### kline
```json
{ "channel": "kline", "market": "ethusdt", "resolution": "1m" }
```
`resolution` optional ∈ `1m 5m 15m 30m 1h 2h 4h 6h 12h 1d` (default `1m`).
```json
{ "c":"kline", "e":"snapshot", "M":"ethusdt", "T":1684743644396,
  "k":{ "ST":1684743600000, "ET":1684743659999, "M":"ethusdt", "R":"1m",
        "O":"1815.11", "H":"1815.11", "L":"1815.11", "C":"1815.11",
        "v":"0", "ti":58684589, "x":false } }
```
`ST`/`ET` = candle start/end (ms), `ti` = last trade id, `x` = **closed** (true once the candle is finalized). Unlike the REST kline (bare `[ts,o,h,l,c,v]` arrays in **seconds**), the WS kline is a keyed object in **milliseconds**.

### market_status — all markets' trading status
```json
{ "channel": "market_status" }
```
No `market` field. Emits an array `ms` of per-market status objects:
```json
{ "c":"market_status", "e":"snapshot",
  "ms":[{ "M":"btctwd", "st":"active", "bu":"btc", "bup":8, "mba":0.0004,
          "qu":"twd", "qup":1, "mqa":250, "mws":true }],
  "T":1659428472313 }
```
`st` ∈ `active` | `suspended` | `cancel-only`; `bup`/`qup` (unit precision) may be negative, mirroring REST; `mba`/`mqa` are **floats** (min base / quote amount); `mws` = m-wallet supported. (Docs show a `"snaptshot"` typo for the snapshot event — the real event string is `snapshot`.)

### pool_quota — m-wallet loanable pool quota
```json
{ "channel": "pool_quota", "currency": "usdt" }
```
```json
{ "c":"pool_quota", "e":"snapshot",
  "qta":{ "cu":"usdt", "av":"501353.81385068", "TU":1641551141618 }, "T":1641772933737 }
```

---

## Maintaining a local order book

`book` updates are diffs. To keep a correct book, use the `fi` (first update id), `li` (last update id) and `v` (version) fields:

1. Subscribe to the `book` channel and start **buffering** incoming events.
2. On a `snapshot`, build the book locally and store its `li` and `v`. A new snapshot **fully replaces** any existing local book.
3. Apply buffered/subsequent `update` events in order.
4. If an update's `v` differs from the local `v`, the book was reset server-side → **resubscribe** (go to step 1).
5. Drop any update where `fi <= local li` (already applied).
6. The first update you apply must satisfy `fi <= (local li + 1) <= li`; otherwise you missed events → **resubscribe**.
7. After applying, set local `li` = event `li`.

Rules: a price level with **volume `"0"` is a deletion** — remove it. Receiving a delete for a level you don't have is normal (ignore). An **empty snapshot** (`a` and `b` both `[]`) means clear the local book and wait for the next snapshot. The official SDK's `Book`/`WebSocketBook` (`src/ws/book.ts`, red-black trees keyed by price) implements exactly this.

---

## Authentication

Private (user) channels require an auth handshake **before** you receive user data. The signing scheme is **different from REST**:

> **WS signature = `HMAC-SHA256(secret_key, String(nonce))` → hex.** You sign the nonce string itself — there is no base64 payload, no `path`, unlike the REST `X-MAX-PAYLOAD` flow in `auth.md`.

- `nonce` = unix **milliseconds**, must be within **30 seconds** of server time, and must not be reused.
- API key needs the right read permissions: Order/Trade read for `order`/`trade` data, Account read for `account` data.

```javascript
const crypto = require('crypto');
const nonce = Date.now();
const signature = crypto.createHmac('sha256', API_SECRET).update(String(nonce)).digest('hex');
```

**Auth command:**
```json
{ "action": "auth", "apiKey": "...", "nonce": 1591690054859, "signature": "....",
  "filters": ["order", "trade"], "id": "client-id" }
```

**Auth success** (`e` = `"authenticated"`):
```json
{ "e": "authenticated", "i": "client-id", "T": 1591686735192 }
```

### filters — which user channels to receive

`filters` selects the private streams. **If omitted/empty, you get `order`, `trade`, `account` by default.** M-wallet streams are **never** included by default — you must list them explicitly.

| filter | effect |
|--------|--------|
| `order` | order snapshot + updates |
| `trade` | trade snapshot (last 100) + updates |
| `trade_update` | trade updates **only, no snapshot** (use instead of `trade` to skip the 100-trade snapshot) |
| `fast_trade_update` | trade updates without fee fields (lower latency), no snapshot |
| `account` | balance snapshot + updates |
| `mwallet_order`, `mwallet_trade`, `mwallet_fast_trade_update`, `mwallet_account`, `ad_ratio`, `borrowing` | m-wallet equivalents (must be requested explicitly) |

---

## Private (spot) channels

All private messages carry `c: "user"`; the `e` (event) field discriminates. Snapshot arrives first (per its filter), then updates.

### order — `order_snapshot` / `order_update`
`o` is an array of orders. Fields: `i` id, `sd` side (`bid`/`ask`), `ot` ord_type (`limit`, `market`, `stop_limit`, `stop_market`, `post_only`, `ioc_limit`), `p` price, `sp` stop_price (`null` if none), `ap` avg_price, `v` volume, `rv` remaining_volume, `ev` executed_volume, `S` state, `M` market, `tc` trade_count, `T` created (ms), `TU` updated (ms), `gi` group id (`null`), `ci` client_oid (`null`).

`S` (state): the docs/REST vocabulary is `wait` / `done` / `cancel` / `convert`, but independent SDKs have observed **`finalizing`** and **`failed`** on the stream too (e.g. for `post_only`/`ioc_limit` orders resolving asynchronously) — treat the state enum as open and don't hard-fail on an unknown value.
```json
{ "c":"user", "e":"order_update", "o":[{
    "i":87, "sd":"bid", "ot":"limit", "p":"21499.0", "sp":"21499.0", "ap":"21499.0",
    "v":"0.2658", "rv":"0.0", "ev":"0.2658", "S":"done", "M":"ethtwd",
    "tc":1, "T":1521726960123, "TU":1521726960123, "gi":123, "ci":"client-oid-1" }],
  "T":1521726960357 }
```

### trade — `trade_snapshot` / `trade_update`
`t` is an array of trades. Fields: `i` id, `M` market, `sd` side, `p` price, `v` volume, `f` fee, `fc` fee_currency, `fd` fee_discounted (bool), `fn` funds (quote used), `T` created, `TU` updated, `m` maker (bool), `oi` order id.
```json
{ "c":"user", "e":"trade_update", "t":[{
    "i":68444, "M":"ethtwd", "sd":"bid", "p":"21499.0", "v":"0.2658",
    "f":"3.2", "fc":"twd", "fd":false, "fn":"5714.4342",
    "T":1659216053748, "TU":1659216054046, "m":true, "oi":3253823664 }],
  "T":1521726960357 }
```
As with REST trades, on a buy (`sd:"bid"`) the `fc` fee currency is the **base** unit.

### fast_trade — `fast_trade_update`
Same shape as `trade_update` but **without** the fee fields (`f`, `fc`, `fd`) — lower latency, no snapshot. Requires the `fast_trade_update` filter.

### account — `account_snapshot` / `account_update`
`B` is an array of balances. Fields: `cu` currency, `av` available, `l` locked, `stk` staked (`null` if not staking), `TU` updated (ms).
```json
{ "c":"user", "e":"account_update",
  "B":[{ "cu":"btc", "av":"123.4", "l":"0.5", "stk":null, "TU":1659390246343 }],
  "T":1659412100181 }
```

---

## M-wallet private channels

Same `c:"user"` envelope; events are prefixed `mwallet_`. Require the explicit filters above.

- **`mwallet_order_snapshot` / `_update`** — identical order shape to spot `order`.
- **`mwallet_trade_snapshot` / `_update`** — like spot `trade` (note: no `fd` field in docs' examples).
- **`mwallet_fast_trade_update`** — like `fast_trade_update`, no fee fields, no snapshot.
- **`mwallet_account_snapshot` / `_update`** — balances `B` with `cu`/`av`/`l`/`stk` (m-wallet account examples omit `TU`).
- **`ad_ratio_snapshot` / `_update`** — margin health. `ad` object: `ad` ad_ratio, `as` asset_in_usdt, `db` debt_in_usdt, `idxp` array of `{M market, p price}` index prices, `TU` updated.
  ```json
  { "c":"user", "e":"ad_ratio_update",
    "ad":{ "ad":"38.08306432", "as":"132071.22", "db":"3467.97775784",
           "idxp":[{ "M":"btcusdt", "p":"63190.045" }], "TU":1521726960300 },
    "T":1521726960357 }
  ```
- **`borrowing_snapshot` / `_update`** — `db` array of debts: `cu` currency, `dbp` debt_principal, `dbi` debt_interest, `TU` updated.

---

## Error responses

Errors arrive as an event with `e: "error"` and an **array** `E` of messages (`i` echoes your request id):
```json
{ "e":"error", "E":["E-1004: invalid action"], "i":"client1", "T":1678096431125 }
```

| code | meaning |
|------|---------|
| 1004 | invalid action (`action` not supported) |
| 1005 | invalid json |
| 1006 | invalid nonce (≥ 30 s off server time) |
| 1007 | authentication failed (check key/secret/signature) |
| 1012 | nonce already used |

---

## Gotchas cheat-sheet (WS-specific)

- **Short keys everywhere** — decode via the alias table; nothing on the stream uses REST field names.
- **WS auth signs the raw nonce string**, hex HMAC-SHA256 — *not* the base64 `X-MAX-PAYLOAD` scheme REST uses. Don't reuse the REST signer.
- **Keep-alive is a WS ping control frame**, not a JSON `{"action":"ping"}`. Silence > 130 s = server disconnect.
- **`v` is overloaded**: version at a `book` event's top level, volume everywhere else.
- **Timestamps are milliseconds** on every WS message (REST public endpoints often use seconds).
- **M-wallet & `fast_trade`/`trade_update` streams require explicit `filters`** — the default set is only `order`, `trade`, `account`.
- **Order book is diff-based** — honor the `fi`/`li`/`v` continuity rules and resubscribe on a gap; volume `"0"` = delete level; empty snapshot = clear book.
- **429 = automatic IP ban**; obey the `Retry-After` (unix seconds) or the ban lengthens.
- **`side` is `bid`/`ask`** on WS (matching REST trades), never `buy`/`sell`.
- **`unsub` needs the plural `subscriptions` key** — the docs' singular `subscription` example is a bug; the server rejects it with `"subscriptions should be greater than zero"` (verified live).
- **Order `state` can be `finalizing` / `failed`** beyond the documented `wait`/`done`/`cancel`/`convert` — keep the enum open.
