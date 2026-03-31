# Crypto Market Data

Automated export of market data from crypto trading system.

## Structure

```
data/
├── trades/           # Tick-by-tick trades (95% of data)
├── market_snapshots/ # Aggregated snapshots
├── orderbook_history/
├── velocity_events/
├── decision_history/ # Trading decisions (7d retention)
└── ...
```

## Manifest

`manifest.json` tracks all exports:
- Export windows
- Row counts
- File locations
- SHA256 checksums
- Deletion status

## Restore

```bash
# Import single file
/home/clawuser/.market-export/import_to_db.sh trades data/trades/2026/03/trades_2026-03-30_00-06.csv.gz

# Combine split parts first
cat trades_2026-03-30_00-06_part*.csv.gz > trades_2026-03-30_00-06.csv.gz
gunzip trades_2026-03-30_00-06.csv.gz
/home/clawuser/.market-export/import_to_db.sh trades trades_2026-03-30_00-06.csv
```

## Automation

Exports run automatically via cron:
- trades: every 6 hours
- other tables: every 12 hours

Retention:
- trades: 6h (deleted after export)
- decision_history: 7 days
- market_snapshots: 24h

## Historical Data

First manual export (2026-03-30 to 2026-03-31):
- `market_snapshots_part_*` — 2.4M rows, 247MB (split into 3 parts)
- `orderbook_part_*` — 2.4M rows, 168MB (split into 2 parts)

Period: 2026-03-30 08:27 UTC → 2026-03-31 19:46 UTC (~1.5 days)

## Schema

### market_snapshots
- time (timestamptz), symbol, price, bid_1, ask_1, spread_pct, imbalance, liquidity, walls, OHLCV (1m/5m), CVD, indicators...

### orderbook_history
- time (timestamptz), symbol, bids (JSONB), asks (JSONB), imbalance, spread...
