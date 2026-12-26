# Quantitative Trading System

**Case study · Personal system**

A research and paper-trading system for FX, gold, and index CFDs. Every idea is tested against historical data, and every order passes hard risk limits before it reaches a paper account.

| | |
| --- | --- |
| **Role** | Builder and researcher |
| **Markets** | FX, gold, and index CFDs |
| **Stack** | Python, pandas, NumPy, DuckDB, Parquet, MQL5, MetaTrader 5 |
| **Status** | Private research system with paper trading and monitoring. No client funds and no public signals. |

## The problem

Trading ideas are easy to generate and hard to trust. A spreadsheet can hold a signal, but it cannot enforce position limits, keep research data point-in-time, or show whether a result survives a different market regime. Manual trading adds another failure mode: the rules live in the trader's head instead of the system.

The goal was a repeatable loop: form a hypothesis, test it on clean data, pass it through risk checks, run it on paper, and compare live behaviour with the backtest.

## How it works

```mermaid
flowchart LR
    A[Market data] --> B[(DuckDB / Parquet)]
    B --> C[Research and backtests]
    C --> D{Risk checks}
    D -- approved --> E[Paper account via MetaTrader 5 / MQL5]
    D -- rejected --> F[Log for review]
    E --> G[Monitoring and reconciliation]
    G --> C
```

1. **Data layer.** Market data is ingested, normalised, and stored as columnar research tables in DuckDB and Parquet. Backtests read from snapshots, so a test cannot use information that was unavailable at decision time.
2. **Research and backtests.** Signals and portfolio rules are tested in Python with pandas and NumPy. Each experiment records its assumptions and is judged out of sample. Backtests are treated as evidence for or against a rule, and are not read as forecasts.
3. **Risk layer.** Size, exposure, and loss limits sit between the signal and the order. They are enforced in code as hard limits, so a strategy cannot widen them when a trade looks attractive.
4. **Execution and monitoring.** MetaTrader 5 and MQL5 provide the market and paper-trading bridge. Positions, feed health, and deviations from expected behaviour are monitored, so a stalled strategy or broken data feed is visible quickly.

## Design choices

- **Risk is separate from alpha.** A signal only describes an opportunity. Position sizing, exposure caps, and loss limits belong to a layer that every strategy goes through.
- **Data hygiene comes before model complexity.** Point-in-time tables and reproducible queries remove a large class of backtest errors before any model is tuned.
- **Paper trading is a real test.** A strategy is not considered ready because a chart looks good. It has to survive the same pipeline it will use in paper trading, with the same limits and logging.
- **Keep strategy code small.** Most of the engineering effort goes into data quality, execution assumptions, and monitoring, where silent failures are most likely.

## What I would improve next

- Run more walk-forward tests across market regimes and stress periods, with explicit cost and slippage assumptions.
- Add daily reconciliation reports and clearer alerting for drift between backtest assumptions and paper-trading behaviour.
- Separate research notebooks from the runtime that monitors paper accounts, so experiments cannot disturb a live session.

## Scope and omissions

This note is a sanitized overview. Strategy parameters, exact entry and exit rules, backtest returns, broker details, and account data are intentionally omitted. Nothing here is investment advice or a solicitation to trade.
