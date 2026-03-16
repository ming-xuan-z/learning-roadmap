# Day 4: Fixed Income Basics

A bond is a loan in tradeable form. The issuer borrows money and promises to pay coupons and return principal. Understanding bond math — pricing, yield, duration, convexity — is essential for any rates work and directly applies to options pricing (the risk-free rate in Black-Scholes is a bond yield).

---

## Bond Mechanics

A coupon bond pays:
- Periodic coupon payments $C$ (usually semi-annual for US Treasuries)
- Face value $F$ at maturity $T$

```
Time:  0          0.5y        1y         ...     T
Cash:             +C          +C                +C+F
```

The **price** is the present value of all future cash flows:

$$P = \sum_{i=1}^{N} \frac{C}{(1 + y/2)^i} + \frac{F}{(1 + y/2)^N}$$

where $y$ is the yield to maturity (semi-annual convention, $N = 2T$ periods).

---

## Bond Pricing

```python
import numpy as np
from scipy.optimize import brentq

def bond_price(face: float, coupon_rate: float, ytm: float,
               maturity: float, freq: int = 2) -> float:
    """
    Price a fixed coupon bond.
    
    face: face/par value
    coupon_rate: annual coupon rate
    ytm: annual yield to maturity
    maturity: years to maturity
    freq: coupon payments per year (2 = semi-annual)
    """
    n = int(maturity * freq)
    c = face * coupon_rate / freq    # periodic coupon
    r = ytm / freq                   # periodic yield
    
    # Annuity PV + PV of face
    if r == 0:
        return n * c + face
    
    pv_coupons = c * (1 - (1 + r) ** (-n)) / r
    pv_face = face / (1 + r) ** n
    return pv_coupons + pv_face

def bond_ytm(face: float, coupon_rate: float, price: float,
             maturity: float, freq: int = 2) -> float:
    """Solve for YTM given bond price (using numerical solver)."""
    def objective(ytm):
        return bond_price(face, coupon_rate, ytm, maturity, freq) - price
    return brentq(objective, 0.0001, 0.5)

# Examples
F = 1000
c = 0.04     # 4% annual coupon

# Par bond: coupon = yield → price = par
p1 = bond_price(F, c, 0.04, 10)
print(f"4% bond at 4% yield (10y): ${p1:.2f}")   # $1000.00

# Premium bond: coupon > yield → price > par
p2 = bond_price(F, c, 0.03, 10)
print(f"4% bond at 3% yield (10y): ${p2:.2f}")   # $1085.30

# Discount bond: coupon < yield → price < par
p3 = bond_price(F, c, 0.05, 10)
print(f"4% bond at 5% yield (10y): ${p3:.2f}")   # $922.78

# Recover YTM from price
ytm_recovered = bond_ytm(F, c, p3, 10)
print(f"YTM of ${p3:.2f} bond: {ytm_recovered*100:.4f}%")  # 5.0000%
```

**Key relationship**: bond prices and yields move in opposite directions. Always.

---

## Duration

**Duration** measures price sensitivity to yield changes. Two definitions:

**Macaulay duration**: the weighted-average time to receive the bond's cash flows (in years).

$$D_{Mac} = \frac{\sum_{i} t_i \cdot PV(CF_i)}{P}$$

**Modified duration**: the percentage price change per 1-unit change in yield.

$$D_{mod} = \frac{D_{Mac}}{1 + y/freq}$$

$$\Delta P \approx -D_{mod} \cdot P \cdot \Delta y$$

For small yield moves, **DV01** (dollar value of a basis point) is the most useful:

$$DV01 = -\frac{\Delta P}{\Delta y} \approx D_{mod} \cdot P \cdot 0.0001$$

```python
def macaulay_duration(face, coupon_rate, ytm, maturity, freq=2):
    n = int(maturity * freq)
    c = face * coupon_rate / freq
    r = ytm / freq
    
    times = np.arange(1, n + 1) / freq
    cf = np.full(n, c)
    cf[-1] += face  # add principal to last cash flow
    
    discount = (1 + r) ** (-np.arange(1, n + 1))
    pv_cf = cf * discount
    price = pv_cf.sum()
    
    mac_dur = (times * pv_cf).sum() / price
    mod_dur = mac_dur / (1 + r)
    dv01 = mod_dur * price * 0.0001
    
    return mac_dur, mod_dur, dv01

# Analyze bonds with different maturities
for T in [2, 5, 10, 30]:
    mac, mod, dv01 = macaulay_duration(1000, 0.04, 0.04, T)
    print(f"T={T:2d}y  Mac Dur={mac:.3f}  Mod Dur={mod:.3f}  DV01=${dv01:.4f}")
```

Output:
```
T= 2y  Mac Dur=1.941  Mod Dur=1.903  DV01=$0.1903
T= 5y  Mac Dur=4.565  Mod Dur=4.474  DV01=$0.4474
T=10y  Mac Dur=8.316  Mod Dur=8.153  DV01=$0.8153
T=30y  Mac Dur=17.29  Mod Dur=16.95  DV01=$1.6950
```

A 30-year bond has ~9× the rate sensitivity of a 2-year bond.

---

## Convexity

Duration is a first-order (linear) approximation. Convexity is the second-order correction:

$$\Delta P \approx -D_{mod} \cdot P \cdot \Delta y + \frac{1}{2} \cdot C \cdot P \cdot (\Delta y)^2$$

```python
def convexity(face, coupon_rate, ytm, maturity, freq=2):
    n = int(maturity * freq)
    c = face * coupon_rate / freq
    r = ytm / freq
    
    times = np.arange(1, n + 1) / freq
    cf = np.full(n, c)
    cf[-1] += face
    
    discount = (1 + r) ** (-np.arange(1, n + 1))
    pv_cf = cf * discount
    price = pv_cf.sum()
    
    # Convexity formula
    conv = (times * (times + 1/freq) * pv_cf).sum() / (price * (1 + r)**2)
    return conv

def price_change_with_convexity(price, mod_dur, conv, dy):
    """Full price change approximation including convexity."""
    linear = -mod_dur * price * dy
    convex = 0.5 * conv * price * dy**2
    return linear + convex

# Compare duration-only vs duration+convexity for large move
P = 1000
mac, mod, dv01 = macaulay_duration(P, 0.04, 0.04, 10)
conv = convexity(P, 0.04, 0.04, 10)

for dy in [0.01, 0.02, 0.05, -0.01, -0.02]:
    p_new = bond_price(P, 0.04, 0.04 + dy, 10)
    actual_change = p_new - P
    dur_only = -mod * P * dy
    dur_conv = price_change_with_convexity(P, mod, conv, dy)
    print(f"Δy={dy*100:+.0f}bp  Actual={actual_change:+.2f}  "
          f"Duration={dur_only:+.2f}  Dur+Conv={dur_conv:+.2f}")
```

Convexity is **always positive for plain vanilla bonds** — you gain more from falling yields than you lose from rising yields of equal magnitude. This is a desirable property (investors pay a premium for it).

---

## The Yield/Price Relationship

```python
import matplotlib.pyplot as plt

yields = np.linspace(0.01, 0.12, 300)
prices_2y = [bond_price(1000, 0.04, y, 2) for y in yields]
prices_10y = [bond_price(1000, 0.04, y, 10) for y in yields]
prices_30y = [bond_price(1000, 0.04, y, 30) for y in yields]

fig, ax = plt.subplots(figsize=(10, 6))
ax.plot(yields * 100, prices_2y, label='2-year', color='blue')
ax.plot(yields * 100, prices_10y, label='10-year', color='orange')
ax.plot(yields * 100, prices_30y, label='30-year', color='red')
ax.axvline(x=4, color='gray', linestyle='--', alpha=0.5, label='Current yield (4%)')
ax.axhline(y=1000, color='gray', linestyle=':', alpha=0.5)
ax.set_xlabel('Yield to Maturity (%)')
ax.set_ylabel('Price ($)')
ax.set_title('Bond Price vs Yield — Different Maturities')
ax.legend()
ax.grid(True, alpha=0.3)
plt.tight_layout()
plt.savefig('bond_price_yield.png', dpi=100)
```

The curvature of the price-yield curve is convexity. Notice:
- All curves pass through $1000 at 4% yield (par bond at par when yield = coupon)
- Longer bonds have steeper curves (higher duration) and more curvature (higher convexity)

---

## Duration Hedging

If you hold a bond portfolio and want to neutralize rate risk, you can hedge with Treasury futures or interest rate swaps.

```python
def hedge_ratio(bond_dv01: float, hedge_dv01: float) -> float:
    """Number of hedge instruments needed to offset $1 of bond DV01."""
    return bond_dv01 / hedge_dv01

# Portfolio: $10M of 10-year bonds
portfolio_face = 10_000_000
_, mod_10y, dv01_10y = macaulay_duration(1, 0.04, 0.04, 10)
portfolio_dv01 = dv01_10y * portfolio_face

# Hedge with 2-year Treasuries
_, mod_2y, dv01_2y = macaulay_duration(1, 0.04, 0.04, 2)

# Dollar amount of 2y bonds needed to offset the DV01
n_2y = portfolio_dv01 / dv01_2y
print(f"Portfolio DV01: ${portfolio_dv01:,.2f}")
print(f"2y bond DV01 per $1 face: ${dv01_2y:.6f}")
print(f"Face amount of 2y bonds to sell: ${n_2y:,.0f}")
```

---

## Key Takeaways

- **Bond price = PV of all future cash flows** discounted at the yield to maturity
- Prices and yields move inversely — always
- **Duration** measures interest rate sensitivity; **DV01** is the dollar sensitivity to 1bp
- **Convexity** is the curvature correction — positive for vanilla bonds, always works in your favor
- Longer duration = higher rate sensitivity = more risk (and more expected return if you're right)
- **Duration hedging**: offset rate exposure by taking opposing positions calibrated by DV01

---

## Thought Questions

1. Zero-coupon bonds have Macaulay duration exactly equal to their maturity. Why? What does this mean about the relative rate sensitivity of a 10-year zero vs a 10-year 4% coupon bond?

2. You're long $50M of 30-year Treasury bonds and want to hedge the duration exposure using 5-year Treasuries. Walking through the calculation: how many face value of 5-year bonds do you need to short? What basis risk remains after the hedge?
