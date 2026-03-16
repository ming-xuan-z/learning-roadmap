# Week 1: Macro Foundations

**Duration**: 5 days  
**Goal**: Build solid intuition for interest rates and the yield curve — the foundation that underpins every other asset class valuation.

## Schedule

| Day | Topic | Core Concepts |
|-----|-------|---------------|
| [Day 1](day1.md) | Interest Rates | nominal vs real, compounding, discount factors, Fisher |
| [Day 2](day2.md) | Yield Curves | spot rates, forward rates, curve shapes, inversion |
| [Day 3](day3.md) | Central Banks + Fed | policy tools, transmission mechanism, QE, forward guidance |
| [Day 4](day4.md) | Fixed Income Basics | bond pricing, yield to maturity, duration, convexity |
| [Day 5](day5.md) | Review + Synthesis | connecting macro → rates → bond prices → asset pricing |

## Why Start Here

Everything in finance is discounted using some rate. Options, futures, corporate bonds, equity valuations — they all reference some yield curve. Getting the mechanics right now pays dividends (literally) throughout the rest of the curriculum.

Practically: as a quant, you'll frequently encounter:
- Rate sensitivity (DV01) in fixed income desks
- Discount factors in options pricing (the risk-free rate in Black-Scholes)
- Central bank events as the single biggest risk to rates portfolios

## Key Mental Models

**Time value of money**: A dollar today is worth more than a dollar tomorrow. By how much? That's what interest rates quantify.

**The yield curve is a snapshot of market expectations**: it embeds beliefs about future short rates, inflation, and risk premiums.

**Duration is leverage on rates**: a bond with duration 7 will lose approximately 7% of its price if rates rise 1%.

## Data Sources

For this week, use FRED (Federal Reserve Economic Data) for free US rate data:
- `DGS10`: 10-Year Treasury Constant Maturity Rate
- `DGS2`: 2-Year Treasury Rate  
- `T10Y2Y`: 10Y-2Y Spread (the most-watched yield curve spread)
- `DFII10`: 10-Year TIPS (inflation-protected, proxy for real rate)
