# Day 3: Market Impact

When you execute a large order in a market, you move the price. This is market impact — the price change caused by your own trading. Understanding and minimizing market impact is the core problem of algorithmic execution.

---

## Temporary vs Permanent Impact

Market impact has two components:

**Permanent impact**: the lasting price change caused by your order conveying information to the market. If you buy 1M shares of AAPL, the market updates its estimate of fair value upward because you might know something. This price change persists after your order is complete.

**Temporary impact**: the transient price change caused by depleting liquidity in the order book. As you buy, you walk up the ask side, filling cheaper orders first. After you're done, liquidity replenishes and the price partially reverts.

```
Price
   │                    ┌──── temporary impact (reverts)
   │         ┌──────────┤
   │─────────┘          └──── permanent impact (stays)
   │
   └──────────────────────── Time
              ↑ order starts    ↑ order ends
```

A purely uninformed execution (e.g., index fund rebalancing) has mostly temporary impact — the market knows you don't have information, so it reverts. An informed execution has high permanent impact.

---

## The Square-Root Law

Empirically, market impact follows a square-root relationship with order size:

```
impact ≈ σ * √(Q / V)
```

where:
- `σ` = daily volatility
- `Q` = order size (shares)
- `V` = average daily volume (shares)
- Proportionality constant ≈ 0.1–0.3 depending on the instrument and market

This is the **Almgren et al. (2005)** empirical result, verified across many markets. It implies:

- Doubling order size increases impact by √2 ≈ 41%, not 2×
- Impact scales with volatility: illiquid, volatile names are costly to trade
- As a fraction of ADV: trading 1% of ADV costs ≈ 10bps × volatility

```python
import numpy as np

def square_root_impact(order_size: float, adv: float, daily_vol: float,
                        eta: float = 0.1) -> float:
    """
    Estimate market impact using the square-root law.
    order_size: shares to execute
    adv: average daily volume in shares
    daily_vol: daily return volatility (e.g., 0.02 for 2%)
    eta: market impact coefficient (typically 0.1-0.3)
    Returns: estimated price impact as a fraction of price
    """
    participation_rate = order_size / adv
    return eta * daily_vol * np.sqrt(participation_rate)

# Example: execute 50k shares of a stock with 500k ADV and 2% daily vol
impact_bps = square_root_impact(50_000, 500_000, 0.02) * 10_000
print(f"Estimated impact: {impact_bps:.1f} bps")  # ~14 bps
```

---

## Almgren-Chriss Optimal Execution

Almgren and Chriss (2000) formalized the execution optimization problem: given a large order to execute over time `[0, T]`, find the optimal trading schedule that minimizes a combination of market impact cost and execution risk.

**Setup**:
- Need to sell `X₀` shares over `N` trading periods
- `x_k` = remaining shares at period `k`
- `v_k = x_{k-1} - x_k` = shares sold in period `k`

**Cost function** (simplified):

```
Cost = Σ_k [permanent_impact(v_k) + temporary_impact(v_k)] + risk_penalty
     = γ * X₀ * Σ_k v_k + η * Σ_k v_k²  + λ * σ² * Σ_k x_k²
```

where:
- `γ`: permanent impact coefficient (price per share)
- `η`: temporary impact coefficient
- `λ`: risk aversion parameter (trade-off between impact and timing risk)
- `σ`: volatility per period

**Optimal solution**: TWAP (time-weighted average price) is optimal when there is no risk aversion (`λ = 0`). With risk aversion, the optimal schedule front-loads execution to reduce variance — trade faster at the start.

```python
import numpy as np

def almgren_chriss_schedule(X0: float, T: int, sigma: float,
                             eta: float, gamma: float, lam: float) -> np.ndarray:
    """
    Compute Almgren-Chriss optimal execution schedule.
    X0: initial shares to sell
    T: number of periods
    sigma: per-period volatility
    eta: temporary impact coefficient
    gamma: permanent impact coefficient
    lam: risk aversion (lambda)
    Returns: array of shares to sell in each period
    """
    # Kappa: characteristic time of optimal liquidation
    kappa_bar = np.sqrt(lam * sigma**2 / eta)
    kappa = np.arccosh(1 + (kappa_bar**2 / 2))

    t = np.arange(T + 1)
    # Optimal holdings schedule
    x = X0 * np.sinh(kappa * (T - t)) / np.sinh(kappa * T)

    # Trading rate: shares sold each period
    v = -np.diff(x)
    return v

# Example: sell 100k shares over 10 periods
schedule = almgren_chriss_schedule(
    X0=100_000, T=10, sigma=0.001, eta=0.1, gamma=0.01, lam=1e-6
)
print("Trades per period:", schedule.round(0))
```

The key insight: with higher risk aversion (larger `λ`), the optimal schedule executes more aggressively at the start, accepting higher impact cost to reduce timing risk (the risk that the price moves against you while you're still holding inventory).

---

## VWAP and TWAP Benchmarks

In practice, execution quality is measured relative to a benchmark:

| Benchmark | Formula | When to Use |
|-----------|---------|-------------|
| TWAP | Average of mid-prices over execution window | Time-sliced execution, predictable flow |
| VWAP | Volume-weighted average price over day | Large institutional orders |
| Arrival Price | Mid at time of order receipt | Most common for agency algo execution |
| Implementation Shortfall | Arrival price − execution price | The real cost metric |

**Implementation shortfall** is the most rigorous:

```
IS = (P_decision - P_avg_execution) * shares
   = market_impact + timing_risk + opportunity_cost
```

where `P_decision` is the price when the decision to trade was made, and `P_avg_execution` is the volume-weighted average price actually achieved.

```python
def implementation_shortfall(decision_price: float, fills: list[tuple],
                              final_mid: float) -> dict:
    """
    fills: list of (price, size) tuples
    Returns decomposed implementation shortfall.
    """
    total_shares = sum(s for _, s in fills)
    vwap_exec = sum(p * s for p, s in fills) / total_shares

    # Market impact: difference between decision price and execution VWAP
    market_impact_bps = (vwap_exec - decision_price) / decision_price * 1e4

    # Timing risk: how much mid moved from decision to end
    timing_risk_bps = (final_mid - decision_price) / decision_price * 1e4

    return {
        'market_impact_bps': market_impact_bps,
        'timing_risk_bps': timing_risk_bps,
        'total_is_bps': market_impact_bps + timing_risk_bps,
    }
```

---

## Key Takeaways

- Market impact = temporary (liquidity depletion, reverts) + permanent (information signal, stays)
- Square-root law: `impact ≈ σ * √(Q/V)` — empirically robust across markets
- Almgren-Chriss provides the optimal execution schedule as a function of risk aversion
- TWAP is optimal with zero risk aversion; risk-averse traders front-load execution
- Implementation shortfall is the correct cost metric: decision price minus achieved VWAP
- Participation rate (% of ADV) is the primary driver of impact — never exceed ~10–20% without accepting large costs

---

## Thought Questions

1. The square-root law implies impact grows as √Q, not linearly. Why does this make economic sense? What market mechanism causes sublinear impact?

2. A risk-neutral market maker (λ = 0) should always use TWAP. But in practice, even liquidity providers that claim to be risk-neutral deviate from TWAP. What real-world factors (inventory constraints, end-of-day position limits, intraday volatility patterns) would cause this?
