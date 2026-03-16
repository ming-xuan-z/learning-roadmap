# Finance Track Overview

A systematic progression from macro foundations to financial engineering theory, designed for someone who understands programming well and needs to build rigorous financial intuition.

## Track Structure

| Phase | Topic | Duration | Status |
|-------|-------|----------|--------|
| 1 | [Macro Foundations](week1/index.md) | 3 weeks | Active |
| 2 | [Market Microstructure](microstructure/index.md) | 4 weeks | Upcoming |
| 3 | Derivatives + Options | 4 weeks | Upcoming |
| 4 | Greeks + Vol Surface | 6 weeks | Upcoming |
| 5 | Portfolio Management + Macro Allocation | 4 weeks | Upcoming |
| 6 | Financial Engineering Theory | 6 weeks | Upcoming |

## Phase 1: Macro Foundations — Week 1

The first week builds intuition for the risk-free rate and the yield curve — the backbone of all asset pricing.

- **[Day 1](week1/day1.md)**: Interest Rates — nominal vs real, compounding, discount factors
- **[Day 2](week1/day2.md)**: Yield Curves — shapes, inversion, term premium, building a curve
- **[Day 3](week1/day3.md)**: Central Banks + Fed Policy — transmission mechanisms, QE, forward guidance
- **[Day 4](week1/day4.md)**: Fixed Income Basics — bond pricing, duration, convexity
- **[Day 5](week1/day5.md)**: Review + Synthesis — connecting macro to rates to markets

## Reading

Primary: *The Economics of Money, Banking, and Financial Markets* — Frederic Mishkin. Chapters 1-6 for Week 1.

Supplementary: Federal Reserve H.15 data releases; Bloomberg yield curve data (or FRED as a free substitute).

## Python Setup

Finance track examples use Python 3.10+:

```bash
pip install numpy pandas matplotlib scipy
```

Examples use `numpy` for math, `matplotlib` for visualizations, and occasionally `scipy` for optimization.
