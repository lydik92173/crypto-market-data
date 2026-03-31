# Crypto Market Data

Historical market data exported from crypto trading system.

## Files

- `market_snapshots_2026-03-30_31.csv.gz` — 2.4M rows, 247MB (split into 3 parts)
- `orderbook_history_2026-03-30_31.csv.gz` — 2.4M rows, 168MB (split into 2 parts)

## Period

2026-03-30 08:27 UTC → 2026-03-31 19:46 UTC (~1.5 days)

## Restore

```bash
cat market_snapshots_part_* > market_snapshots_2026-03-30_31.csv.gz
cat orderbook_part_* > orderbook_history_2026-03-30_31.csv.gz
gunzip *.gz
```

## Schema

### market_snapshots
- time (timestamptz), symbol, price, bid_1, ask_1, spread_pct, imbalance, liquidity, walls, OHLCV (1m/5m), CVD, indicators...

### orderbook_history
- time (timestamptz), symbol, bids (JSONB), asks (JSONB), imbalance, spread...
