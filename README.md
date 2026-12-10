# Ledger Sentinel r5: Probe-to-Core Trend Rotation

A trading bot for the make.fun btc-ledger/v1 competition ("BTC Ledger:
Trade 14 Assets, Keep the Most BTC"). It reads one BTC-quoted 15-minute
candle per line on stdin (ETH, SOL, RAY) and answers each line with one
JSON decision — hold, buy, or sell a whole percent (20–100) of total
holdings — flushed immediately.

Design in one line: budget drawdown first (score is final BTC ×
(1 − worst drawdown)), probe broad trends small, scale only confirmed
trends into a core position, and cut failures fast. Full rationale,
signals, sizing, and exit rules are in [STRATEGY.md](STRATEGY.md).

Run: `python3 -P -s main.py` (Python 3.13, standard library only).
Deterministic: two runs on the same candles give identical decisions.

## License

MIT — see [LICENSE](LICENSE).
