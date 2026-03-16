# Day 5: Adverse Selection + Informed Traders

Adverse selection is the fundamental problem of market making: you don't know if the person trading against you knows more than you do. This day covers the formal models of adverse selection and the practical metrics used to detect and respond to informed order flow.

---

## The Adverse Selection Problem

A market maker posts a two-sided quote. When someone hits their bid (sells to them), there are two possibilities:

1. **Uninformed trader**: selling for reasons unrelated to the stock's value — cash needs, rebalancing, hedging. Trading with them is profitable: the MM buys at the bid, eventually sells at the ask, earns the spread.

2. **Informed trader**: selling because they know the price is going down. The MM buys at the bid; the price then falls below the bid; the MM is left holding a losing position.

The tragedy is that the informed trade and the uninformed trade look identical at the moment of execution. The market maker can't tell which is which — only the subsequent price movement reveals the truth.

---

## The Glosten-Milgrom Model

Glosten and Milgrom (1985) formalize this as a Bayesian learning model. The key setup:

- Asset has true value `V`, which is either `V_H` (high) or `V_L` (low)
- Market maker's prior: `P(V = V_H) = μ` (probability the asset is high value)
- Fraction `α` of traders are informed; fraction `1-α` are uninformed (noise traders)
- Informed traders buy when `V = V_H`, sell when `V = V_L`
- Uninformed traders buy or sell with equal probability `1/2`

**Market maker's ask price** (price they'll sell at) must satisfy zero-profit condition:

```
ask = E[V | buy order]
    = P(informed | buy) * V_H + P(uninformed | buy) * E[V | uninformed buy]
```

After Bayesian updating:

```
ask = (α * μ * V_H + (1-α) * 0.5 * (μ * V_H + (1-μ) * V_L)) /
      (α * μ + (1-α) * 0.5)
```

The **Glosten-Milgrom spread** is:

```
spread = ask - bid = α * (V_H - V_L) / (1 + ...terms...)
```

The spread is increasing in `α` (fraction of informed traders): more informed flow → wider spread as self-protection.

```python
def glosten_milgrom_spread(alpha: float, V_H: float, V_L: float,
                            mu: float) -> tuple[float, float, float]:
    """
    Compute bid, ask, and spread under Glosten-Milgrom model.
    alpha: fraction of informed traders [0, 1]
    V_H, V_L: high and low fundamental values
    mu: prior probability that V = V_H
    """
    E_V = mu * V_H + (1 - mu) * V_L  # unconditional expected value

    # Probability of a buy order coming from each type
    # P(buy | informed) = mu (informed buy only when V_H)
    # P(buy | uninformed) = 0.5
    p_buy = alpha * mu + (1 - alpha) * 0.5

    # Ask: expected value conditional on a buy order arriving
    ask = (alpha * mu * V_H + (1 - alpha) * 0.5 * E_V) / p_buy

    # Bid: expected value conditional on a sell order arriving
    p_sell = alpha * (1 - mu) + (1 - alpha) * 0.5
    bid = (alpha * (1 - mu) * V_L + (1 - alpha) * 0.5 * E_V) / p_sell

    return bid, ask, ask - bid

# Example: 30% informed traders, values $98 and $102
bid, ask, spread = glosten_milgrom_spread(
    alpha=0.30, V_H=102.0, V_L=98.0, mu=0.5
)
print(f"Bid: {bid:.3f}, Ask: {ask:.3f}, Spread: {spread:.3f}")
```

---

## Probability of Informed Trading (PIN)

Easley et al. (1996) developed PIN as an empirical measure of adverse selection:

```
PIN = α * μ / (α * μ + 2 * ε)
```

where:
- `α`: probability an information event occurred that day
- `μ`: arrival rate of informed trades (events per day)
- `ε`: arrival rate of uninformed trades per day

PIN is estimated by maximum likelihood using the daily counts of buys and sells. A high PIN day means a large fraction of trades came from informed traders — a dangerous environment for a market maker.

```python
import scipy.optimize as opt
import numpy as np

def pin_likelihood(params: list, buys: np.ndarray, sells: np.ndarray) -> float:
    """
    Log-likelihood for PIN model.
    params: [alpha, delta, mu, epsilon_b, epsilon_s]
    alpha: prob of information event
    delta: conditional prob event is bad news
    mu: informed trader arrival rate
    epsilon_b, epsilon_s: uninformed buy/sell arrival rates
    """
    alpha, delta, mu, eps_b, eps_s = params
    if any(p <= 0 for p in params) or alpha > 1 or delta > 1:
        return np.inf

    # Three scenarios each day: no event, good news, bad news
    # No event: buys ~ Poisson(eps_b), sells ~ Poisson(eps_s)
    # Good news: buys ~ Poisson(eps_b + mu), sells ~ Poisson(eps_s)
    # Bad news:  buys ~ Poisson(eps_b), sells ~ Poisson(eps_s + mu)

    from scipy.stats import poisson

    log_L = 0
    for b, s in zip(buys, sells):
        no_event   = (1 - alpha) * poisson.pmf(b, eps_b) * poisson.pmf(s, eps_s)
        good_news  = alpha * (1 - delta) * poisson.pmf(b, eps_b + mu) * poisson.pmf(s, eps_s)
        bad_news   = alpha * delta * poisson.pmf(b, eps_b) * poisson.pmf(s, eps_s + mu)
        log_L += np.log(no_event + good_news + bad_news + 1e-300)  # avoid log(0)

    return -log_L  # negative for minimization
```

---

## Order Flow Toxicity (VPIN)

Easley, López de Prado, and O'Hara (2012) introduced VPIN (Volume-synchronized PIN) as a real-time toxicity measure — computable without econometric estimation:

```
VPIN = |V_buy - V_sell| / V_total
```

computed over rolling volume buckets (not time windows). When buys and sells are imbalanced, it suggests informed one-sided flow is present.

```python
def compute_vpin(trades: pd.DataFrame, bucket_size: int = 50_000,
                  window: int = 50) -> pd.Series:
    """
    Compute VPIN using volume buckets.
    trades: DataFrame with columns [price, size, direction (+1/-1)]
    bucket_size: volume per bucket (shares)
    window: rolling window of buckets for VPIN calculation
    """
    trades = trades.copy()
    trades['cum_volume'] = trades['size'].cumsum()
    trades['bucket'] = (trades['cum_volume'] // bucket_size).astype(int)

    bucket_imbalance = trades.groupby('bucket').apply(
        lambda x: abs((x['size'] * x['direction']).sum()) / x['size'].sum()
    )

    return bucket_imbalance.rolling(window).mean()
```

---

## Detecting and Responding to Toxic Flow

In practice, market makers monitor several signals for informed order flow:

| Signal | What it indicates |
|--------|------------------|
| High VPIN | Unusual order imbalance — potentially informed |
| Quote stuffing | Many rapid order modifications — potential manipulation |
| Trade-to-quote ratio | High T/Q suggests aggressive activity |
| Short-term alpha of order flow | If hitting your bid predicts the next 1s price move, something's wrong |
| Repetitive counterparty | Same entity repeatedly hitting one side |

**Response to high toxicity**:
1. **Widen spreads**: charge more for the adverse selection risk
2. **Reduce size**: post smaller quantities to limit exposure per fill
3. **Increase quote frequency**: update quotes faster to stay ahead of information
4. **Step back**: temporarily stop quoting in a name where you're getting hurt

---

## The Adaptive Market Maker

The practical market maker is a Bayesian learning system that continuously updates its model of the trading environment:

```python
class AdaptiveQuoter:
    """Simplified adaptive quoting system."""

    def __init__(self, base_spread: float, vpin_threshold: float = 0.7):
        self.base_spread = base_spread
        self.vpin_threshold = vpin_threshold
        self.recent_fills: list = []

    def compute_short_term_alpha(self) -> float:
        """Measure if our fills predict subsequent price direction."""
        if len(self.recent_fills) < 10:
            return 0.0
        # Simplified: correlation between fill direction and next mid move
        directions = [f['direction'] for f in self.recent_fills[-20:]]
        mid_moves = [f['next_mid_move'] for f in self.recent_fills[-20:]]
        return float(np.corrcoef(directions, mid_moves)[0, 1])

    def adjusted_spread(self, current_vpin: float) -> float:
        alpha = self.compute_short_term_alpha()
        vpin_multiplier = 1.0 + max(0, (current_vpin - self.vpin_threshold) * 3)
        alpha_multiplier = 1.0 + abs(alpha) * 2  # widen if fills have predictive power
        return self.base_spread * vpin_multiplier * alpha_multiplier
```

---

## Week Summary

This week established the mechanical and theoretical foundation of market microstructure:

1. **Day 1**: Order book structure — the data structure underlying all price formation
2. **Day 2**: Spread decomposition — why the spread exists and how to measure its components
3. **Day 3**: Market impact — how large orders move prices, and how to minimize this
4. **Day 4**: Avellaneda-Stoikov — the stochastic control model for optimal quoting
5. **Day 5**: Adverse selection — the Glosten-Milgrom model, PIN, VPIN, and toxicity detection

The through-line: a market maker's profitability comes from earning the spread on uninformed flow, and the primary risk is adverse selection from informed flow. Every theoretical result and practical metric reduces to this fundamental tension.

---

## Key Takeaways

- Adverse selection is the core risk in market making: informed traders profit at the MM's expense
- Glosten-Milgrom formalizes this: spread = compensation for trading with informed parties
- PIN measures the fraction of informed trades; high PIN → dangerous market for MMs
- VPIN is a real-time toxicity measure using order imbalance in volume buckets
- Practical response: widen spreads, reduce size, or step back when detecting toxic flow

---

## Thought Questions

1. In Glosten-Milgrom, the spread widens as `α` (fraction of informed traders) increases. But the total trading volume might also drop (uninformed traders are discouraged by wide spreads). What is the equilibrium? Can a market maker ever be driven out of a market by adverse selection?

2. The Flash Crash of May 6, 2010 was partly attributed to market makers withdrawing liquidity simultaneously. Using the framework from this week, explain the mechanism: what signals would cause rational market makers to all step back at the same time?
