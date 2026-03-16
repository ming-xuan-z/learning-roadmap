# Day 3: Central Banks + Fed Policy

Central banks set the short end of the yield curve and influence the rest through expectations and asset purchases. Understanding how they operate — and how markets anticipate them — is essential for any rates-adjacent work.

---

## The Federal Reserve's Dual Mandate

The Fed has two statutory objectives:
1. **Maximum employment** (full employment, approximately 4% unemployment historically)
2. **Stable prices** (2% PCE inflation target, formally adopted 2012)

When these conflict — inflation rising while unemployment is high — the Fed makes a judgment call. Post-2022, the Fed prioritized inflation control even at the cost of employment risk.

**The third informal mandate**: financial stability. The Fed does not want to trigger a financial crisis through its rate actions.

---

## Policy Tools

### Federal Funds Rate (FFR)

The primary tool. Banks with excess reserves lend overnight to banks with deficits; the rate charged is the fed funds rate. The FOMC sets a **target range** (e.g., 5.25%-5.50%).

The Fed doesn't control this rate directly — it influences it through:
- **Interest on Reserve Balances (IORB)**: the rate paid on excess reserves. Banks won't lend below this.
- **Overnight Reverse Repo Rate (ON RRP)**: floor for the funds rate
- **Open market operations**: buying/selling Treasuries to adjust reserve supply

```
Rate corridor:
  ON RRP rate (floor)  ≤  FFR  ≤  IORB (ceiling)
```

### Quantitative Easing (QE) / Quantitative Tightening (QT)

When short rates hit zero (ZLB — zero lower bound), the Fed buys long-duration assets (Treasuries, MBS) to push down long yields. This is QE.

Mechanism:
1. Fed buys $100B in 10-year Treasuries
2. Prices rise → yields fall
3. Term premium compressed
4. Portfolio rebalancing: investors seek higher yields in riskier assets
5. Financial conditions ease → economy stimulated

QT is the reverse: letting the balance sheet shrink (not reinvesting maturing securities).

**Balance sheet size** (approximate):
- Pre-GFC 2008: ~$900B
- Post-QE1/2/3: ~$4.5T (2015)
- Post-COVID QE: ~$8.9T (peak 2022)
- Post-QT: ~$7T (2024)

---

## Transmission Mechanism

How does a Fed rate hike actually affect the economy?

```
Fed hikes FFR
    ↓
Short-term borrowing costs rise immediately (credit cards, HELOCs, short-term business loans)
    ↓
Longer-term rates rise if market believes the hike is persistent or more hikes follow
    ↓
Mortgage rates rise → housing market cools
Corporate borrowing costs rise → investment slows
    ↓
Consumer spending slows (wealth effect from housing + stocks falling)
Business hiring and investment slow
    ↓
Unemployment rises → inflation cools
```

The lag from rate hike to inflation impact is famously "long and variable" — Milton Friedman estimated 12-18 months; empirically it varies 6-24 months.

---

## Forward Guidance

The Fed uses language to shape expectations about future rate actions, since market participants price in expected future rates immediately:

- **Explicit calendar guidance**: "We expect rates to remain low until at least 2023"
- **State-contingent guidance**: "We will hold rates until inflation exceeds 2% for some time"
- **Dot plot**: FOMC members' projections for the fed funds rate — released quarterly

```python
import numpy as np
import matplotlib.pyplot as plt

# Stylized dot plot simulation
# Represents FOMC members' year-end FFR projections
np.random.seed(42)

years = ['2024', '2025', '2026', 'Longer Run']
n_participants = 19

# Hypothetical projections (centered around median path)
medians = [5.125, 3.875, 3.125, 2.875]  # percent
spreads = [0.25, 0.625, 0.75, 0.375]

fig, ax = plt.subplots(figsize=(10, 6))
for i, (year, median, spread) in enumerate(zip(years, medians, spreads)):
    dots = np.random.normal(median, spread, n_participants)
    dots = np.clip(dots, median - 2*spread, median + 2*spread)
    # Round to nearest 0.25% (dots are in 0.25% increments)
    dots = np.round(dots * 4) / 4
    
    # Jitter x position for overlapping dots
    x_positions = np.full(n_participants, i) + np.random.uniform(-0.05, 0.05, n_participants)
    ax.scatter(x_positions, dots, color='navy', s=100, alpha=0.7, zorder=3)
    ax.axhline(y=median, color='red', linestyle='--', alpha=0.3, xmin=i/4, xmax=(i+1)/4)

ax.set_xticks(range(len(years)))
ax.set_xticklabels(years)
ax.set_ylabel('Fed Funds Rate (%)')
ax.set_title('Stylized FOMC Dot Plot')
ax.grid(True, alpha=0.3)
plt.tight_layout()
plt.savefig('dot_plot.png', dpi=100)
```

---

## Fed Funds Futures: Market Pricing of Fed Actions

Fed funds futures (traded on CME) allow you to extract market expectations for the FFR at any future FOMC meeting. This is the cleanest measure of Fed expectations.

```python
def implied_ffr_from_futures(futures_price: float) -> float:
    """
    Fed funds futures price is 100 - expected_average_FFR.
    Returns the implied average effective FFR.
    """
    return (100 - futures_price) / 100

def probability_of_hike(
    current_rate: float,
    futures_price: float,
    hike_size: float = 0.0025  # 25 bps
) -> float:
    """
    Given futures-implied rate and current rate,
    estimate probability of a single hike at the next meeting.
    """
    implied_rate = implied_ffr_from_futures(futures_price)
    # implied = p * (current + hike_size) + (1-p) * current
    # implied - current = p * hike_size
    p = (implied_rate - current_rate) / hike_size
    return max(0, min(1, p))

# Example: March 2024 futures at 94.65, current FFR = 5.375%
price = 94.65
current = 0.05375
hike = 0.0025

implied = implied_ffr_from_futures(price)
p_hike = probability_of_hike(current, price, hike)
print(f"Futures-implied FFR: {implied*100:.3f}%")
print(f"Probability of 25bp hike: {p_hike*100:.0f}%")
```

---

## The Policy Rate Curve and OIS

**OIS (Overnight Index Swap)**: a swap where one party pays a fixed rate and receives the compounded overnight rate (SOFR in USD). The fixed rate in an OIS reflects the market's expected average overnight rate over the swap's tenor.

The **OIS curve** is therefore a "risk-free" proxy for market rate expectations:
- 1M OIS rate ≈ expected average SOFR over the next month
- 1Y OIS rate ≈ expected average SOFR over the next year

This is the curve used to discount collateralized derivatives (post-2008 reform).

---

## Interpreting Fed Communication

| Signal | Implication |
|--------|-------------|
| "Data-dependent" | No pre-commitment; watching CPI, PCE, payrolls |
| "Higher for longer" | No rate cuts anticipated soon |
| "Soft landing" | Inflation controlled without causing recession |
| "Behind the curve" | Rates too low relative to inflation |
| "Restrictive territory" | Rates above neutral (r*), actively cooling economy |

**R\*** (r-star): the neutral rate — neither stimulative nor restrictive. The Fed estimates it around 2.5% nominal (0.5% real) currently, but this is highly uncertain.

---

## Key Takeaways

- The Fed's dual mandate is full employment + price stability (2% PCE target)
- The Fed controls the FFR through IORB and ON RRP corridor; QE/QT affect the long end
- Monetary policy transmission to the real economy takes 12-24 months — the lag is "long and variable"
- Forward guidance moves long rates without changing the policy rate — it's real policy
- Fed funds futures price market expectations for the FFR; OIS curves show expected rate paths
- R\* is the neutral rate; policy above R\* is restrictive, below is accommodative — but R\* is unobservable

---

## Thought Questions

1. The Fed raised rates by 525 bps in 2022-2023 — the fastest tightening cycle in 40 years. Yet the 10-year yield rose much less (from ~1.5% to ~5%). What factors explain the difference in response between the short end and the long end of the curve?

2. During QE, the Fed expanded its balance sheet by buying Treasuries. This pushed down long yields. When the Fed does QT (shrinks the balance sheet by not reinvesting maturing bonds), why might the effect on yields be asymmetric — smaller than QE's effect?
