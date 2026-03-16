# Day 4: Market Maker Models — Avellaneda-Stoikov

The Avellaneda-Stoikov (2008) model is the foundational mathematical framework for high-frequency market making. It formalizes the market maker's problem as stochastic optimal control: given a mid-price process and inventory risk, find the optimal bid and ask quotes that maximize expected PnL minus inventory risk.

---

## The Setup

A market maker continuously posts bid and ask quotes around a reference price (the mid). Their goal: maximize expected terminal wealth while penalizing inventory accumulation.

**State variables**:
- `S(t)`: mid-price (exogenous, follows Brownian motion)
- `q(t)`: current inventory (shares held, signed)
- `W(t)`: current wealth (cash)

**Mid-price process**:
```
dS = σ dW
```
Simple arithmetic Brownian motion with volatility `σ`.

**Order arrival process**:
Orders arrive as Poisson processes. The arrival rate of market orders depends on the market maker's quote distance from mid:

```
λ_a(δ_a) = A * exp(-κ * δ_a)   # asks (buy orders hitting our ask)
λ_b(δ_b) = A * exp(-κ * δ_b)   # bids (sell orders hitting our bid)
```

where `δ_a = ask - mid` and `δ_b = mid - bid` are the distances from mid, `A` is a baseline arrival rate, and `κ` controls how sensitive order flow is to quote distance.

The further you set your quote from mid, the less likely you are to get filled (lower `λ`) but the more you earn per fill.

---

## The Reservation Price

The key insight of Avellaneda-Stoikov: the market maker's **reservation price** (their private fair value given current inventory) differs from the mid-price because of inventory risk.

If you're long, you don't want to buy more — your private valuation is lower than the mid. If you're short, your private valuation is higher. This is quantified as:

```
r(s, q, t) = s - q * γ * σ² * (T - t)
```

where:
- `s`: current mid-price
- `q`: current inventory (signed)
- `γ`: risk aversion coefficient
- `σ`: mid-price volatility
- `T - t`: time remaining in the trading session

The reservation price is the mid-price **minus an inventory adjustment**. If `q > 0` (long), `r < s` — you effectively value the asset less because you don't want more of it.

---

## The Optimal Spread

Given the reservation price, the optimal half-spread (distance from reservation price to each quote) is:

```
δ* = γ * σ² * (T - t) / 2  +  (1/κ) * ln(1 + γ/κ)
```

This is the spread you need to charge on each side to break even given inventory risk and adverse selection.

**Total spread**:
```
spread* = 2 * δ* = γ * σ² * (T - t)  +  (2/κ) * ln(1 + γ/κ)
```

Two components:
1. `γ * σ² * (T - t)`: inventory risk component — wider spread needed when more time remains and volatility is high
2. `(2/κ) * ln(1 + γ/κ)`: order flow component — depends on how quickly order flow drops off with distance

---

## Optimal Bid and Ask

```
ask* = r + δ* = s - q * γ * σ² * (T - t) + δ*
bid* = r - δ* = s - q * γ * σ² * (T - t) - δ*
```

The quotes are symmetric around the **reservation price** (not the mid-price). This is how inventory skewing arises naturally from the model.

```python
import numpy as np

def avellaneda_stoikov_quotes(
    s: float,      # current mid-price
    q: float,      # current inventory (signed shares)
    t: float,      # current time (fraction of trading day)
    T: float,      # end of trading day
    sigma: float,  # mid-price volatility (per unit time)
    gamma: float,  # risk aversion
    kappa: float,  # order arrival sensitivity to spread
    A: float,      # baseline order arrival rate
) -> tuple[float, float]:
    """
    Compute optimal bid and ask quotes using Avellaneda-Stoikov model.
    Returns: (bid, ask)
    """
    time_remaining = T - t

    # Reservation price: adjust mid for inventory risk
    reservation_price = s - q * gamma * sigma**2 * time_remaining

    # Optimal half-spread
    delta = (gamma * sigma**2 * time_remaining / 2 +
             (1 / kappa) * np.log(1 + gamma / kappa))

    bid = reservation_price - delta
    ask = reservation_price + delta

    return bid, ask


# Example: market maker with long inventory near end of day
bid, ask = avellaneda_stoikov_quotes(
    s=100.0,      # mid at 100
    q=500,        # long 500 shares
    t=0.8,        # 80% through trading day
    T=1.0,
    sigma=0.02,   # 2% daily vol
    gamma=0.1,    # moderate risk aversion
    kappa=1.5,    # order flow sensitivity
    A=140.0,      # baseline arrival rate
)
print(f"Bid: {bid:.4f}, Ask: {ask:.4f}, Spread: {ask-bid:.4f}")
print(f"Mid: {100.0:.4f}, Quote mid: {(bid+ask)/2:.4f}")
# Quote mid < 100 because we're long and want to reduce inventory
```

---

## Simulating the Market Maker

```python
import numpy as np
import matplotlib.pyplot as plt

def simulate_market_maker(
    T: int = 500,      # time steps
    S0: float = 100.0,
    sigma: float = 0.02,
    gamma: float = 0.1,
    kappa: float = 1.5,
    A: float = 140.0,
    dt: float = 1/500,
) -> dict:
    S = np.zeros(T)
    q = np.zeros(T)  # inventory
    W = np.zeros(T)  # cash wealth
    S[0] = S0

    for t in range(1, T):
        s = S[t-1]
        time_remaining = 1.0 - (t * dt)

        # Compute optimal quotes
        bid, ask = avellaneda_stoikov_quotes(
            s, q[t-1], t * dt, 1.0, sigma, gamma, kappa, A
        )

        # Simulate order arrivals (Poisson)
        delta_a = ask - s
        delta_b = s - bid
        lambda_a = A * np.exp(-kappa * delta_a)
        lambda_b = A * np.exp(-kappa * delta_b)

        buy_arrival = np.random.poisson(lambda_a * dt)   # market buys hit our ask
        sell_arrival = np.random.poisson(lambda_b * dt)  # market sells hit our bid

        # Update inventory and wealth
        q[t] = q[t-1] - buy_arrival + sell_arrival
        W[t] = W[t-1] + ask * buy_arrival - bid * sell_arrival

        # Mid-price evolution
        S[t] = s + sigma * np.random.normal(0, np.sqrt(dt))

    # Terminal PnL: mark inventory to final mid
    pnl = W + q * S
    return {'S': S, 'q': q, 'W': W, 'pnl': pnl}
```

---

## Extensions and Limitations

**Model limitations**:
- Assumes mid-price is exogenous (unaffected by the MM's own quotes) — unrealistic in concentrated markets
- Arithmetic Brownian motion doesn't capture fat tails, jumps, or mean reversion
- Constant `A` and `κ` parameters — in practice these are highly dynamic and regime-dependent
- No adverse selection in the basic model — informed order flow is lumped into the spread

**Practical extensions**:
- Add a drift term to `dS` to incorporate short-term alpha signals
- Make `A` and `κ` time-varying (higher at open/close due to volume patterns)
- Add hard inventory limits and liquidation penalties
- Include transaction costs (exchange fees, clearing)

---

## Key Takeaways

- Avellaneda-Stoikov is the foundational stochastic control model for market making
- The reservation price `r = s - q * γ * σ² * (T-t)` is the MM's private valuation given inventory
- Optimal quotes are symmetric around the reservation price — this generates automatic inventory skewing
- The optimal spread has two terms: inventory risk (time-dependent) and order flow (stationary)
- Long inventory → lower quotes to attract sells and deter buys
- The model is a starting point; real HFT systems have dozens of additional signal inputs

---

## Thought Questions

1. In Avellaneda-Stoikov, the optimal spread increases as `T - t` increases (more time remaining). Is this counterintuitive? Why does having more time remaining cause the market maker to quote wider?

2. The model uses a single risk aversion parameter `γ` across the entire session. In practice, a market maker near their inventory limit behaves much more aggressively than when flat. How would you modify the model to capture hard position limits?
