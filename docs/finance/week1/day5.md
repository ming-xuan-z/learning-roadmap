# Day 5: Review + Synthesis

Integration day. The goal is to connect all five concepts into a coherent view of how macro, rates, and bond pricing interact — and to practice using them together.

---

## The Week in One Picture

```
Federal Reserve
    │
    ├── Sets overnight rate (FFR)
    │       │
    │       ▼
    │   Short end of yield curve (0-2y)
    │   reflects rate expectations
    │
    └── QE/QT
            │
            ▼
        Long end of yield curve (10-30y)
        reflects: expected future rates
                 + term premium
                 + inflation expectations

Yield Curve
    │
    ├── Spot rates → discount factors → bond prices
    │
    ├── Duration + convexity → risk metrics
    │
    └── Forward rates → implied future rates
```

---

## Problem 1: Building a Complete Rate Model

Build a complete model that goes from FOMC meeting outcomes → yield curve → bond portfolio P&L.

```python
import numpy as np
from scipy.optimize import brentq
from scipy.interpolate import CubicSpline

# Step 1: Model two scenarios for the Fed path
def build_yield_curve(fed_path: list, term_premium: float = 0.01) -> dict:
    """
    Build a stylized yield curve given expected Fed path.
    
    fed_path: list of (months_from_now, rate) tuples
    term_premium: annual term premium to add per year of maturity
    """
    # Short end: OIS-like, closely tracks expected FFR path
    # Long end: adds term premium proportional to maturity
    
    # Convert path to average expected rates
    def avg_rate_to_maturity(T_years):
        T_months = T_years * 12
        total = 0
        prev_t, prev_r = 0, fed_path[0][1]
        for t, r in fed_path:
            if t >= T_months:
                total += (T_months - prev_t) * prev_r
                break
            total += (t - prev_t) * prev_r
            prev_t, prev_r = t, r
        else:
            total += (T_months - prev_t) * prev_r
        return total / T_months
    
    maturities = [0.25, 0.5, 1, 2, 3, 5, 7, 10, 20, 30]
    curve = {}
    for T in maturities:
        avg_expected = avg_rate_to_maturity(T)
        tp = term_premium * T  # simple linear term premium
        curve[T] = avg_expected + tp
    return curve

# Current scenario: FFR at 5.25%, two 25bp cuts in 2024, then stable
current_path = [(0, 0.0525), (6, 0.0500), (12, 0.0475), (24, 0.0450),
                (36, 0.0425), (60, 0.0400), (120, 0.0375)]

# Bull scenario: 4 cuts in 2024
bull_path = [(0, 0.0525), (3, 0.0500), (6, 0.0475), (9, 0.0450),
             (12, 0.0425), (24, 0.0375), (60, 0.0350), (120, 0.0325)]

current_curve = build_yield_curve(current_path)
bull_curve = build_yield_curve(bull_path)

print("Maturity  Current  Bull  Difference")
for T in [0.5, 1, 2, 5, 10, 30]:
    diff = (bull_curve[T] - current_curve[T]) * 100
    print(f"  {T:5.1f}y  {current_curve[T]*100:.2f}%  {bull_curve[T]*100:.2f}%  {diff:+.0f}bp")
```

---

## Problem 2: Portfolio Scenario Analysis

Analyze how a bond portfolio performs in different rate scenarios.

```python
def bond_price(face, coupon_rate, ytm, maturity, freq=2):
    n = int(maturity * freq)
    c = face * coupon_rate / freq
    r = ytm / freq
    if r == 0:
        return n * c + face
    return c * (1 - (1 + r)**(-n)) / r + face / (1 + r)**n

def portfolio_pnl(positions, curve_shift_bp):
    """
    positions: list of (face, coupon_rate, maturity, base_ytm)
    curve_shift_bp: parallel shift in bps
    """
    total_pnl = 0
    dy = curve_shift_bp / 10000
    for face, coupon, T, ytm in positions:
        p_base = bond_price(face, coupon, ytm, T)
        p_new = bond_price(face, coupon, ytm + dy, T)
        total_pnl += p_new - p_base
    return total_pnl

# Portfolio: mixed duration
portfolio = [
    # (face,      coupon, maturity, ytm)
    (1_000_000,   0.04,   2,        0.046),   # 2y Treasury, $1M
    (2_000_000,   0.04,   10,       0.042),   # 10y Treasury, $2M
    (500_000,     0.04,   30,       0.044),   # 30y Treasury, $500K
]

print("Scenario Analysis — Parallel Shift")
print(f"{'Shift':>8}  {'P&L':>12}")
for shift_bp in [-100, -50, -25, 0, 25, 50, 100, 200]:
    pnl = portfolio_pnl(portfolio, shift_bp)
    print(f"{shift_bp:>+5}bp  ${pnl:>12,.0f}")
```

---

## Problem 3: The 2s10s as a Macro Indicator

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

# Simulate historical 2s10s spread with recession indicators
# In practice, download from FRED: series T10Y2Y and USREC
np.random.seed(42)

dates = pd.date_range('1990-01-01', '2024-01-01', freq='M')
n = len(dates)

# Simulate a stylized 2s10s spread (bps)
t = np.arange(n)
trend = np.sin(t / 60) * 150  # slow cycle
noise = np.random.normal(0, 30, n)
spread = trend + noise + 100  # centered around +100bps

# Mark recession periods (roughly matching history)
recessions = [
    ('1990-07', '1991-03'),
    ('2001-03', '2001-11'),
    ('2007-12', '2009-06'),
    ('2020-02', '2020-04'),
]

fig, ax = plt.subplots(figsize=(14, 5))

for start, end in recessions:
    ax.axvspan(pd.Timestamp(start), pd.Timestamp(end), 
               alpha=0.3, color='gray', label='Recession' if start == '1990-07' else '')

ax.plot(dates, spread, 'b-', linewidth=0.8, label='2s10s spread')
ax.axhline(y=0, color='red', linestyle='--', alpha=0.7, label='Zero (inversion)')
ax.fill_between(dates, spread, 0, where=(spread < 0), 
                alpha=0.3, color='red', label='Inverted')
ax.set_xlabel('Date')
ax.set_ylabel('Spread (bps)')
ax.set_title('2s10s Yield Curve Spread — Historical Pattern')
ax.legend()
ax.grid(True, alpha=0.3)
plt.tight_layout()
plt.savefig('2s10s.png', dpi=100)
```

**Key observation**: the yield curve inverts (2s10s < 0) before recessions because the Fed has raised short rates above where markets expect them to be long-term.

---

## Synthesis: Connecting the Week's Concepts

Work through this narrative to test your understanding:

**Scenario**: The Fed has raised the FFR from 0.25% to 5.25% over 2022-2023 to fight inflation. PCE inflation has fallen from 7.1% to 2.5%. Unemployment is at 3.8%.

**Question set**:

1. **Real rate calculation**: If nominal FFR = 5.25% and PCE = 2.5%, what is the approximate real interest rate? Is policy restrictive or accommodative?

2. **Yield curve shape**: Given markets expect the Fed to cut 3 times in 2024 (75bps total), what would you expect the shape of the 2s10s spread to be? Why?

3. **Bond P&L**: You hold $5M face of 10-year Treasury bonds (4% coupon, bought at par). The 10y yield falls 50bps due to the expected rate cuts. Estimate the P&L using duration only, then add the convexity correction.

4. **Forward rates**: If the 2y spot rate is 4.5% and the 10y spot rate is 4.2%, what is the 2y-to-10y (8-year) forward rate? Does this imply the market expects higher or lower rates in 2 years?

**Answers**:

```python
import numpy as np
from scipy.optimize import brentq

# 1. Real rate
nominal_ffr = 0.0525
pce = 0.025
real_rate = nominal_ffr - pce  # approx Fisher
print(f"1. Real FFR ≈ {real_rate*100:.2f}% — restrictive (above neutral r* ≈ 0.5-1.0%)")

# 2. Yield curve shape
# Short rates to fall by 75bps → short end (2y) will price in cuts → falls more than 10y
# Expected: 2s10s spread widens, possibly turns positive from inversion
print("2. Expect 2s10s to steepen (become less inverted or positive) as short end falls")

# 3. Bond P&L with duration + convexity
def bond_price(face, coupon_rate, ytm, maturity, freq=2):
    n = int(maturity * freq)
    c = face * coupon_rate / freq
    r = ytm / freq
    return c * (1 - (1 + r)**(-n)) / r + face / (1 + r)**n

def modified_duration(face, coupon_rate, ytm, maturity, freq=2):
    n = int(maturity * freq)
    r = ytm / freq
    times = np.arange(1, n+1)
    cf = np.full(n, face * coupon_rate / freq)
    cf[-1] += face
    discount = (1 + r) ** (-times)
    pv_cf = cf * discount
    price = pv_cf.sum()
    mac_dur = (times / freq * pv_cf).sum() / price
    return mac_dur / (1 + r), price

def bond_convexity(face, coupon_rate, ytm, maturity, freq=2):
    n = int(maturity * freq)
    r = ytm / freq
    times = np.arange(1, n+1)
    cf = np.full(n, face * coupon_rate / freq)
    cf[-1] += face
    discount = (1 + r) ** (-times)
    pv_cf = cf * discount
    price = pv_cf.sum()
    t_adj = times * (times + 1) / freq**2
    return (t_adj * pv_cf).sum() / (price * (1 + r)**2)

face = 5_000_000
ytm_initial = 0.04
dy = -0.005  # -50bps

mod_dur, price = modified_duration(face, 0.04, ytm_initial, 10)
conv = bond_convexity(face, 0.04, ytm_initial, 10)

pnl_dur = -mod_dur * price * dy
pnl_conv = 0.5 * conv * price * dy**2
pnl_total = pnl_dur + pnl_conv

actual_price_new = bond_price(face, 0.04, ytm_initial + dy, 10)
actual_pnl = actual_price_new - price

print(f"3. Duration P&L:       ${pnl_dur:>12,.0f}")
print(f"   Convexity add:      ${pnl_conv:>12,.0f}")
print(f"   Total approx:       ${pnl_total:>12,.0f}")
print(f"   Actual P&L:         ${actual_pnl:>12,.0f}")

# 4. Forward rate
r_2y = 0.045
r_10y = 0.042
T1, T2 = 2, 10
f_2_10 = (r_10y * T2 - r_2y * T1) / (T2 - T1)
print(f"4. 2y-10y forward rate: {f_2_10*100:.3f}%")
print(f"   This is < {r_2y*100:.1f}%, implying market expects rates to fall")
```

---

## Key Takeaways

- Macro macro → rates → bond prices is one continuous causal chain
- Rate expectations flow from Fed policy through the short end; term premiums dominate the long end
- Duration and convexity together give a good approximation for parallel yield curve shifts
- The 2s10s spread is a summary statistic for the entire monetary policy cycle
- Forward rates are the market's implied view on future rates — compare to your own view for trade ideas

---

## Thought Questions

1. You're constructing a barbell portfolio: half in 2-year bonds, half in 30-year bonds. Compare this to a bullet portfolio of only 10-year bonds, duration-matched to the barbell. In a parallel shift, the P&L should be similar. Under what curve movements will the barbell outperform? Underperform?

2. A pension fund has liabilities with duration 18. It currently holds an asset portfolio with duration 7. Describe qualitatively and quantitatively the risk exposure of this "duration gap." What market event would be most damaging? How would you hedge it?
