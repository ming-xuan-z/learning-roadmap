# Day 1: Interest Rates

Interest rates are the price of time — what you pay to use money now rather than later, or what you earn for deferring consumption. Every asset price is ultimately a discounted cash flow, so getting rates right is foundational.

---

## Nominal vs Real Rates

The **nominal rate** is the stated rate. The **real rate** is what you earn after inflation eats its share.

**Fisher Equation**:
```
(1 + nominal) = (1 + real) × (1 + inflation)
```

Approximation (works for small numbers):
```
real ≈ nominal - inflation
```

Example: 10-year Treasury at 4.5%, CPI inflation at 2.5%  
Real rate ≈ 4.5% - 2.5% = 2.0%

The **real rate** matters for investment decisions — it's what you actually earn in purchasing power terms. The **nominal rate** matters for cash flow discounting.

---

## Compounding Conventions

Markets use different compounding conventions, and you need to convert fluently between them.

**Annual compounding**: $FV = PV \cdot (1 + r)^t$

**Continuous compounding**: $FV = PV \cdot e^{rt}$

**Semi-annual** (US Treasury convention): $FV = PV \cdot \left(1 + \frac{r}{2}\right)^{2t}$

Converting between conventions:
```
continuous r_c = ln(1 + r_annual)
r_annual = e^{r_c} - 1
```

```python
import numpy as np

# Convert between compounding conventions
def annual_to_continuous(r_annual):
    return np.log(1 + r_annual)

def continuous_to_annual(r_c):
    return np.exp(r_c) - 1

def semiannual_to_annual(r_semi):
    return (1 + r_semi / 2) ** 2 - 1

# Example: 5% annual -> continuous
r_ann = 0.05
r_cont = annual_to_continuous(r_ann)
print(f"Annual 5.00% = Continuous {r_cont:.4f} = {r_cont*100:.4f}%")
# Annual 5.00% = Continuous 0.0488 = 4.8790%

# Verify round-trip
assert abs(continuous_to_annual(r_cont) - r_ann) < 1e-10
```

---

## Discount Factors

A **discount factor** $D(0, T)$ is the present value of $1 received at time $T$:

$$D(0, T) = \frac{1}{(1 + r)^T} = e^{-r_c T}$$

Discount factors are the cleanest representation of rates — they're directly multiplicative and don't require conversion.

```python
import numpy as np
import matplotlib.pyplot as plt

def discount_factor(rate: float, T: float, continuous: bool = True) -> float:
    """Present value of $1 received at time T."""
    if continuous:
        return np.exp(-rate * T)
    else:
        return 1 / (1 + rate) ** T

# Build a discount curve for maturities 0.25 to 30 years
rates = {0.25: 0.052, 0.5: 0.051, 1: 0.049, 2: 0.046,
         5: 0.043, 10: 0.042, 30: 0.044}  # hypothetical

maturities = sorted(rates.keys())
dfs = [discount_factor(rates[T], T) for T in maturities]

for T, df in zip(maturities, dfs):
    pv = df * 100  # PV of $100 received at T
    print(f"T={T:5.2f}y  r={rates[T]*100:.2f}%  D={df:.4f}  PV($100)=${pv:.2f}")
```

Output:
```
T= 0.25y  r=5.20%  D=0.9871  PV($100)=$98.71
T= 0.50y  r=5.10%  D=0.9749  PV($100)=$97.49
T= 1.00y  r=4.90%  D=0.9521  PV($100)=$95.21
T= 2.00y  r=4.60%  D=0.9127  PV($100)=$91.27
T= 5.00y  r=4.30%  D=0.8077  PV($100)=$80.77
T=10.00y  r=4.20%  D=0.6570  PV($100)=$65.70
T=30.00y  r=4.40%  D=0.2671  PV($100)=$26.71
```

---

## Spot Rates, Forward Rates, and No-Arbitrage

A **spot rate** $r(0, T)$ is the rate from today to time T.

A **forward rate** $f(T_1, T_2)$ is the rate implied by the spot curve for borrowing from $T_1$ to $T_2$ in the future. It's derived from no-arbitrage:

$$e^{r(T_2) \cdot T_2} = e^{r(T_1) \cdot T_1} \cdot e^{f(T_1, T_2) \cdot (T_2 - T_1)}$$

Solving for the forward rate:

$$f(T_1, T_2) = \frac{r(T_2) \cdot T_2 - r(T_1) \cdot T_1}{T_2 - T_1}$$

```python
def forward_rate(r1: float, T1: float, r2: float, T2: float) -> float:
    """Continuously compounded forward rate between T1 and T2."""
    return (r2 * T2 - r1 * T1) / (T2 - T1)

# Example: 2y rate = 4.6%, 5y rate = 4.3%
r_2y = 0.046
r_5y = 0.043
f_2_5 = forward_rate(r_2y, 2, r_5y, 5)
print(f"2y spot: {r_2y*100:.2f}%")
print(f"5y spot: {r_5y*100:.2f}%")
print(f"2y->5y forward: {f_2_5*100:.2f}%")
# 2y->5y forward: 4.10% — market implies lower rates 2-5 years out
```

The forward rate is what you can lock in today for borrowing/lending starting at $T_1$ and ending at $T_2$. If the actual future short rate differs, there's profit to be made (or lost).

---

## The Risk-Free Rate in Practice

There isn't one "risk-free rate" — there are several, each used in different contexts:

| Rate | Used For | Characteristics |
|------|----------|-----------------|
| Federal Funds Rate | Overnight interbank lending | Set by the Fed |
| SOFR | Derivatives discounting (replaced LIBOR) | Secured overnight rate |
| Treasury yields | Discounting gov't cash flows, "risk-free" benchmark | No credit risk, liquidity premium |
| OIS (Overnight Index Swap) | Derivative collateral discounting | Near-riskless |

In options pricing (Black-Scholes), the "risk-free rate" is typically the short-term Treasury yield or OIS rate for the option's expiry.

---

## Real Rates and TIPS

**TIPS (Treasury Inflation-Protected Securities)** pay a real coupon — the principal adjusts with CPI. The yield on TIPS is therefore a direct market measure of the real interest rate.

**Breakeven inflation** = nominal yield - TIPS yield  
This is the market's implied inflation expectation for that maturity.

```python
# Breakeven inflation calculation
nominal_10y = 0.043   # 10-year Treasury yield
tips_10y = 0.018      # 10-year TIPS yield
breakeven = nominal_10y - tips_10y
print(f"10y nominal: {nominal_10y*100:.1f}%")
print(f"10y real:    {tips_10y*100:.1f}%")
print(f"10y breakeven inflation: {breakeven*100:.1f}%")
# Breakeven inflation: 2.5%
```

When you see breakeven inflation rise, the market is pricing in more inflation — which typically pressures central banks to raise rates.

---

## Key Takeaways

- **Nominal rate = real rate + inflation** (Fisher equation, approximately)
- **Discount factor** $D(T) = e^{-rT}$ is the PV of $1 at time T; the cleanest way to represent rates
- **Forward rates** are implied by spot rates via no-arbitrage — they represent market-implied future rates
- **SOFR** replaced LIBOR as the standard derivatives benchmark; Treasury yields remain the "risk-free" reference
- **TIPS breakeven** = market's inflation expectation = nominal yield − real yield

---

## Thought Questions

1. If the 1-year spot rate is 5% and the 2-year spot rate is 4.5%, what is the 1-year forward rate starting in 1 year? Is the market implying rates will be higher or lower next year? What economic conditions might explain an inverted-slope forward curve?

2. Central banks set the overnight rate, but they don't directly set the 10-year yield. Through what mechanism does a Fed rate hike affect the 10-year Treasury yield? Under what conditions might it not move at all?
