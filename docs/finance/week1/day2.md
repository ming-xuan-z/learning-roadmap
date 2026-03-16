# Day 2: Yield Curves

The yield curve plots interest rates against maturity. It's one of the most information-dense charts in finance — it embeds expectations about future rates, inflation, monetary policy, and risk premiums simultaneously.

---

## Yield Curve Types

Three main yield curves exist simultaneously, and confusing them causes errors:

| Curve | Description | Built From |
|-------|-------------|------------|
| **Par yield curve** | Yield of bonds priced at par ($100) for each maturity | On-the-run Treasuries |
| **Spot (zero) curve** | Yield on zero-coupon bonds for each maturity | Bootstrapped from par curve |
| **Forward curve** | Implied future short rates | Derived from spot curve |

The par curve is what you observe in the market. The spot curve is what you need for discounting. The forward curve tells you what rates are expected to be.

---

## Normal, Inverted, and Flat Curves

**Normal (upward sloping)**: Long rates > short rates. Most common. Compensation for duration risk; expectations of higher growth/inflation.

**Inverted (downward sloping)**: Short rates > long rates. Historically precedes recessions. The market implies rates will fall (Fed will cut). The 2s10s spread (10Y - 2Y) going negative is the classic indicator.

**Flat**: All maturities at similar yields. Transition state; high uncertainty about future direction.

**Humped**: Medium rates highest. Often seen when the market expects a rate cycle peak followed by cuts.

---

## Bootstrapping the Spot Curve

Given coupon-bearing bond prices, we can extract zero-coupon (spot) rates. The idea: a coupon bond is just a portfolio of zero-coupon bonds.

```python
import numpy as np
from scipy.interpolate import CubicSpline

def bootstrap_spot_curve(maturities, coupon_rates, prices, face=100):
    """
    Bootstrap zero-coupon spot rates from par bond prices.
    
    maturities: [0.5, 1.0, 1.5, 2.0, ...] in years
    coupon_rates: annual coupon rates (semi-annual payment assumed)
    prices: observed market prices
    face: face value (default 100)
    """
    spot_rates = {}
    
    for i, T in enumerate(maturities):
        c = coupon_rates[i] / 2 * face  # semi-annual coupon
        P = prices[i]
        
        # Sum of PV of intermediate coupons using already-known spot rates
        pv_coupons = 0
        t = 0.5
        while t < T:
            r_t = spot_rates[t]
            pv_coupons += c * np.exp(-r_t * t)
            t += 0.5
        
        # Solve for the spot rate at maturity T
        # P = pv_intermediate_coupons + (c + face) * exp(-r_T * T)
        r_T = -np.log((P - pv_coupons) / (c + face)) / T
        spot_rates[T] = r_T
    
    return spot_rates

# Example: bootstrapping from Treasury par yields
maturities = [0.5, 1.0, 1.5, 2.0, 3.0, 5.0, 7.0, 10.0]
# Hypothetical par yields (coupon = yield for par-priced bonds)
par_yields = [0.052, 0.051, 0.050, 0.048, 0.046, 0.043, 0.042, 0.042]

# For par bonds: price = face value (100)
prices = [100.0] * len(maturities)

spot = bootstrap_spot_curve(maturities, par_yields, prices)
print("Maturity  Par Yield  Spot Rate")
for T, y in zip(maturities, par_yields):
    print(f"  {T:5.1f}y     {y*100:.2f}%     {spot[T]*100:.4f}%")
```

Note: spot rates typically diverge from par yields, especially at longer maturities.

---

## The Expectations Hypothesis

The pure expectations hypothesis says the long-term rate is the geometric average of expected future short rates:

$$(1 + r_{long})^T = (1 + E[r_{short,1}]) \cdot (1 + E[r_{short,2}]) \cdots$$

Under this theory:
- Upward-sloping curve → market expects rates to rise
- Inverted curve → market expects rates to fall

**But**: this theory consistently fails empirically. Long rates don't just reflect rate expectations — they also include:

1. **Term premium**: compensation for duration risk (holding long bonds is riskier)
2. **Liquidity premium**: long bonds are less liquid than short bonds
3. **Convexity adjustment**: long zero-coupon bonds have more convexity (favorable for buyers)

---

## Term Premium

The **term premium** is the extra yield investors demand for holding long-duration bonds vs rolling short bonds:

```
10-year yield = Average expected short rates over 10 years + Term premium
```

The ACM (Adrian, Crump, Moench) model, published by the NY Fed, estimates the term premium. You can download their data:

```python
import pandas as pd

# FRED data: 10-year term premium (ACM model)
# Series: THREEFYTP10 (not always available; use ACM directly)
# NY Fed publishes the ACM estimates at:
# https://www.newyorkfed.org/research/data_indicators/term-premia-on-10-year-us-treasury-notes

# Simplified: estimate term premium from survey data
# Market 10y yield vs survey of expected short rates over 10 years
def implied_term_premium(yield_10y: float, expected_avg_short_rate: float) -> float:
    return yield_10y - expected_avg_short_rate

# Example: 10y yield = 4.2%, survey says avg Fed funds over 10y = 3.0%
tp = implied_term_premium(0.042, 0.030)
print(f"Implied term premium: {tp*100:.2f}%")  # 1.20%
```

---

## Analyzing the Curve: Key Spreads

Practitioners watch specific spreads as indicators:

```python
import numpy as np
import matplotlib.pyplot as plt
from datetime import datetime

def analyze_curve(yields: dict) -> dict:
    """
    yields: {maturity_years: rate} e.g. {2: 0.046, 10: 0.042}
    Returns key spread metrics.
    """
    metrics = {}
    
    if 2 in yields and 10 in yields:
        metrics['2s10s'] = yields[10] - yields[2]
        
    if 3/12 in yields and 10 in yields:
        metrics['3m10y'] = yields[10] - yields[3/12]
    
    if 2 in yields and 5 in yields:
        metrics['2s5s'] = yields[5] - yields[2]
    
    if 5 in yields and 30 in yields:
        metrics['5s30s'] = yields[30] - yields[5]
    
    # Butterfly: 5y - 0.5*(2y + 10y)  
    if 2 in yields and 5 in yields and 10 in yields:
        metrics['butterfly_2_5_10'] = yields[5] - 0.5 * (yields[2] + yields[10])
    
    return metrics

# Example yield curve
curve = {0.25: 0.052, 0.5: 0.051, 1: 0.049, 2: 0.046,
         3: 0.045, 5: 0.043, 7: 0.042, 10: 0.042, 30: 0.044}

metrics = analyze_curve(curve)
for k, v in metrics.items():
    signal = "INVERTED" if v < 0 else "normal"
    print(f"{k:20s}: {v*100:+.2f}% ({signal})")
```

**2s10s** is the most watched: negative = inversion, historically a recession signal 12-18 months out with varying reliability.

---

## Building and Interpolating the Curve

Market trades happen at specific tenors (3M, 6M, 1Y, 2Y, 5Y, 10Y, 30Y). For off-the-run maturities, you need to interpolate:

```python
from scipy.interpolate import CubicSpline
import numpy as np

tenors = np.array([0.25, 0.5, 1, 2, 3, 5, 7, 10, 30])
yields = np.array([5.20, 5.10, 4.90, 4.60, 4.50, 4.30, 4.20, 4.20, 4.40]) / 100

# Cubic spline interpolation (smooth, but can oscillate at boundaries)
cs = CubicSpline(tenors, yields)

# Price a 4.5-year bond
T = 4.5
r_4_5y = cs(T)
print(f"Interpolated 4.5y rate: {r_4_5y*100:.4f}%")

# Plot full curve
import matplotlib.pyplot as plt
T_fine = np.linspace(0.25, 30, 300)
fig, ax = plt.subplots(figsize=(10, 5))
ax.plot(T_fine, cs(T_fine) * 100, 'b-', label='Cubic spline')
ax.scatter(tenors, yields * 100, color='red', zorder=5, label='Market quotes')
ax.set_xlabel('Maturity (years)')
ax.set_ylabel('Yield (%)')
ax.set_title('US Treasury Yield Curve')
ax.legend()
ax.grid(True, alpha=0.3)
plt.tight_layout()
plt.savefig('yield_curve.png', dpi=100)
```

Other interpolation methods: log-linear (in discount factors), Nelson-Siegel (parametric, widely used by central banks).

---

## Key Takeaways

- **Par / Spot / Forward** are three distinct curves; always know which you're talking about
- Bootstrapping extracts zero-coupon spot rates from coupon bond prices via no-arbitrage
- The **expectations hypothesis** is a useful starting point but empirically fails — term premium is real
- **2s10s** inversion has historically (imperfectly) predicted recessions 12-18 months out
- For pricing, use spot rates (discount factors) — par yields include coupon reinvestment assumptions

---

## Thought Questions

1. The pure expectations hypothesis implies that under a flat yield curve, the expected return from holding any maturity bond for one year is identical. Is this true in practice? What additional factors would make a 10-year bond's one-year return different from a 1-year bond's?

2. A corporate bond trades at a yield of 5.8% while the equivalent-maturity Treasury yields 4.2%. The 1.6% difference is the "credit spread." How would you decompose this spread into its components? What does each component tell you?
