# Week 1: Order Book Structure + Bid-Ask Spread

**Duration**: 5 days
**Goal**: Build a precise mental model of how a limit order book works, what determines the bid-ask spread, and why these mechanics are the foundation of every market-making and execution strategy.

## Schedule

| Day | Topic | Core Concepts |
|-----|-------|---------------|
| [Day 1](day1.md) | Order Book Fundamentals | LOB structure, order types, queue priority, depth |
| [Day 2](day2.md) | Bid-Ask Spread Decomposition | inventory costs, order processing costs, adverse selection |
| [Day 3](day3.md) | Market Impact | temporary vs permanent impact, square-root law, Almgren-Chriss |
| [Day 4](day4.md) | Market Maker Models Intro | Avellaneda-Stoikov framework, indifference price, reservation price |
| [Day 5](day5.md) | Adverse Selection + Informed Traders | Glosten-Milgrom model, PIN, toxicity metrics |

## Key Mental Models

**The order book is a two-sided auction**. Every trade is a match between a passive order (a resting limit order providing liquidity) and an aggressive order (a market order or marketable limit order consuming liquidity). Understanding who's on each side — and why — is the whole game.

**The spread is not free money**. Market makers earn the spread by taking on inventory risk and adverse selection risk. The spread is compensation for the probability that the person hitting your bid knows something you don't.

**Every order has information content**. A large aggressive buy order could be uninformed (index rebalancing, liquidity need) or informed (someone who knows the stock is going up). The market maker can't tell which — the spread and quote size reflect this uncertainty.

## Key Formulas This Week

| Formula | Meaning |
|---------|---------|
| `spread = ask - bid` | Realized spread (raw) |
| `mid = (ask + bid) / 2` | Mid-price as best estimate of fair value |
| `effective_spread = 2 * |trade_price - mid|` | Actual cost of a round trip |
| `realized_spread = 2 * (trade_price - mid_t+5min)` | Market maker's realized revenue |
| `adverse_selection = effective_spread - realized_spread` | Information component of spread |

## Reading

Primary: *Trading and Exchanges* — Larry Harris, Chapters 1–8. Cover these alongside Days 1–3.

Supplementary: *Algorithmic and High-Frequency Trading* — Cartea et al., Chapter 1 (market mechanics), Chapter 6 (market making intro).
