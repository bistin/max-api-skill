# MAX API Enums

All enum values used across the API. Use these to define strict types in SDKs.

## WalletType
```
"spot" | "m"
```

## MarketStatus
```
"active" | "suspended" | "cancel-only"
```

## CurrencyType
```
"crypto" | "fiat"
```

## OrderSide (for placing orders)
```
"buy" | "sell"
```

## TradeSide (in trade results)
```
"bid" | "ask" | "self-trade"
```

## OrdType
```
"limit" | "market" | "stop_limit" | "stop_market" | "post_only" | "ioc_limit"
```

## OrderState
```
"wait" | "done" | "cancel" | "convert"
```

## TransferSide
```
"in" | "out"
```
- `in`: spot → m-wallet
- `out`: m-wallet → spot

## AsyncState (deposits, withdrawals, transfers)
```
"processing" | "failed" | "canceled" | "done"
```

## LiquidationState
```
"processing" | "liquidated"
```

## OrderBy
```
"asc" | "desc" | "asc_updated_at" | "desc_updated_at"
```

## Liquidity
```
"maker" | "taker"
```

## RewardType
```
"vip_rebate" | "staking_reward" | "redemption_reward" | "commission" | "airdrop_reward" | "trading_reward" | "mining_reward" | "holding_reward" | "yield" | "savings_interest"
```
- `savings_interest`: "閒置資產收益 / Yield Reward" — distinct from `yield`, observed in production responses

## KlinePeriod (minutes)
```
1 | 5 | 15 | 30 | 60 | 120 | 240 | 360 | 720 | 1440 | 4320 | 10080
```
