# Market Microstructure

**Phase 2 of the Finance Track**

Market microstructure is the study of how prices are actually formed in real markets — not in theory, but at the millisecond level. It's the domain where the CS and finance tracks converge: understanding the order book, adverse selection, and market maker models is inseparable from understanding the systems that implement them.

## Why This Matters

At Citadel Securities, you're not pricing options in equilibrium — you're continuously quoting bid and ask prices on thousands of instruments, managing inventory, handling adverse selection from informed traders, and optimizing execution latency. Every piece of market microstructure theory has a direct systems implementation.

The Avellaneda-Stoikov model tells you where to set quotes. The Glosten-Milgrom model tells you how to think about who you're trading against. VWAP/TWAP execution tells you how to minimize market impact when you need to move size.

## Track Structure

| Week | Topic | Duration | Status |
|------|-------|----------|--------|
| [Week 1](week1/index.md) | Order Book Structure + Bid-Ask Spread | 5 days | Active |
| Week 2 | Price Discovery + Market Impact | 5 days | Upcoming |
| Week 3 | Market Maker Models (Avellaneda-Stoikov) | 5 days | Upcoming |
| Week 4 | HFT Strategy Logic + Adverse Selection | 5 days | Upcoming |

## Core Books

**Primary**:
- *Algorithmic and High-Frequency Trading* — Cartea, Jaimungal, Penalva (2015). The graduate-level treatment of market making, optimal execution, and adverse selection with stochastic control.
- *Trading and Exchanges: Market Microstructure for Practitioners* — Larry Harris (2003). The practitioner's bible — explains market structure, order types, and trader behavior without requiring a math PhD.

**Supplementary**:
- *Market Microstructure Theory* — Maureen O'Hara. Academic treatment of information-based models (Kyle, Glosten-Milgrom).
- CFTC and SEC market structure reports for real-world context on US equity and futures markets.

## Python Setup

```bash
pip install numpy pandas matplotlib scipy statsmodels
```

Week 3+ examples use `scipy.optimize` for solving HJB equations numerically.

## Prerequisites

- Finance Track Phase 1 (Macro Foundations) — particularly interest rates and discounting
- Basic probability: expected value, variance, conditional expectation
- Comfortable with Python numerical code
