# Day 2: Bid-Ask Spread Decomposition

Why does the bid-ask spread exist? The naive answer is "transaction costs." The precise answer is that the spread compensates market makers for three distinct costs. Understanding which component dominates in a given market tells you how to price and position quotes.

---

## The Three Components of the Spread

The bid-ask spread has three components, first decomposed formally by Stoll (1989):

### 1. Order Processing Costs

The fixed cost of running a trading operation: infrastructure, connectivity, staff, regulatory compliance. This component has collapsed to near-zero in electronic markets for liquid instruments — a market maker's marginal cost per trade is essentially zero at scale.

### 2. Inventory Carrying Costs

When a market maker fills an order, they take on a position — positive (long) if they sold to a buyer, negative (short) if they bought from a seller. Holding this inventory has a cost:

- **Directional risk**: the price might move against the position
- **Financing cost**: holding a long position requires capital

The market maker sets quotes to encourage trades that reduce inventory (moving quotes toward the direction they want to trade) and charges a premium for trades that increase inventory.

```
Market maker is long 1000 shares of AAPL and wants to reduce inventory.
→ Lower the ask (makes it easier for others to buy from MM)
→ Raise the bid (discourages others from selling to MM)
→ This is quote skewing: the mid of the MM's quotes ≠ the fair mid
```

### 3. Adverse Selection Cost

The most important component in HFT. When a market maker posts a bid, they're offering to buy. Who takes that offer?

- **Uninformed traders**: liquidity demanders who need to trade for reasons unrelated to the stock's fundamental value (index rebalancing, cash needs, portfolio hedging). Trading with them is profitable.
- **Informed traders**: people who know (or believe they know) that the stock is mispriced. Selling to a market maker when they know the stock is going up. Trading with them is losing.

The market maker can't tell which type is hitting their quote. The spread is the premium charged to break even across both types.

```
If P(informed) = 0.3, P(uninformed) = 0.7, adverse selection loss per informed trade = $0.10:

Expected profit on uninformed trade: spread/2
Expected loss on informed trade: -$0.10 + spread/2

Break-even spread:
0.7 * (spread/2) - 0.3 * ($0.10 - spread/2) = 0
0.7 * s/2 - 0.03 + 0.3 * s/2 = 0
s/2 = 0.03
s = $0.06
```

---

## The Realized Spread vs Effective Spread

The **effective spread** measures the actual cost paid by the liquidity consumer:

```
effective_spread = 2 * |trade_price - pre_trade_mid|
```

If you buy at the ask, you pay `ask - mid = spread/2` immediately.

The **realized spread** measures what the market maker actually earns:

```
realized_spread = 2 * direction * (trade_price - mid_{t+Δ})
```

where `direction = +1` for a buyer-initiated trade, `-1` for seller-initiated, and `Δ` is typically 5–30 minutes.

If the mid moves against the market maker after the trade (price went up after you sold to a buyer), the realized spread is less than the effective spread. The difference is the **adverse selection component**:

```
adverse_selection = effective_spread - realized_spread
```

---

## Measuring the Spread in Practice

```python
import pandas as pd
import numpy as np

def compute_spread_metrics(trades: pd.DataFrame, quotes: pd.DataFrame) -> pd.DataFrame:
    """
    trades: columns = [timestamp, price, size, direction]  # direction: +1 buy, -1 sell
    quotes: columns = [timestamp, bid, ask]
    """
    # Merge trade with prevailing quote (last quote before each trade)
    merged = pd.merge_asof(
        trades.sort_values('timestamp'),
        quotes.sort_values('timestamp'),
        on='timestamp',
        direction='backward'
    )
    merged['mid'] = (merged['bid'] + merged['ask']) / 2
    merged['effective_spread'] = 2 * abs(merged['price'] - merged['mid'])

    # Future mid: mid price 5 minutes after each trade
    future_quotes = quotes.copy()
    future_quotes['timestamp'] = future_quotes['timestamp'] - pd.Timedelta(minutes=5)
    merged_future = pd.merge_asof(
        merged.sort_values('timestamp'),
        future_quotes[['timestamp', 'bid', 'ask']].sort_values('timestamp'),
        on='timestamp',
        direction='forward',
        suffixes=('', '_future')
    )
    merged_future['mid_future'] = (
        merged_future['bid_future'] + merged_future['ask_future']
    ) / 2

    merged_future['realized_spread'] = 2 * merged_future['direction'] * (
        merged_future['price'] - merged_future['mid_future']
    )
    merged_future['adverse_selection'] = (
        merged_future['effective_spread'] - merged_future['realized_spread']
    )
    return merged_future[['timestamp', 'price', 'effective_spread',
                           'realized_spread', 'adverse_selection']]
```

---

## Kyle's Lambda: Price Impact

Kyle (1985) introduced λ (lambda) as the **price impact coefficient**: how much does the price move per unit of order flow?

```
Δmid = λ * signed_order_flow
```

where `signed_order_flow` is positive for buy-initiated volume and negative for sell-initiated. A high λ means the market is illiquid — large orders move the price. A low λ means deep liquidity.

In practice, λ is estimated by regressing mid-price changes on signed volume:

```python
import statsmodels.api as sm

def estimate_kyle_lambda(trades: pd.DataFrame, window: str = '1min') -> float:
    """Estimate Kyle's lambda via OLS regression."""
    # Aggregate to fixed time windows
    trades['signed_volume'] = trades['size'] * trades['direction']
    agg = trades.set_index('timestamp').resample(window).agg(
        signed_volume=('signed_volume', 'sum'),
        price_end=('price', 'last'),
        price_start=('price', 'first')
    ).dropna()
    agg['delta_mid'] = agg['price_end'] - agg['price_start']

    X = sm.add_constant(agg['signed_volume'])
    model = sm.OLS(agg['delta_mid'], X).fit()
    return model.params['signed_volume']  # this is lambda
```

---

## Inventory Risk and Quote Skewing

A market maker managing inventory adjusts their quotes away from the theoretical mid to control position. If they're long, they want to sell:

```python
def compute_skewed_quotes(mid: float, spread: float, inventory: int,
                           inventory_limit: int, skew_factor: float = 0.1) -> tuple:
    """
    Skew quotes based on inventory position.
    inventory > 0: long, want to sell → lower ask, raise bid cautiously
    inventory < 0: short, want to buy → lower bid, raise ask cautiously
    """
    skew = skew_factor * (inventory / inventory_limit)
    # Skew the reservation price down when long (to attract buys from us)
    reservation_mid = mid - skew
    bid = reservation_mid - spread / 2
    ask = reservation_mid + spread / 2
    return bid, ask
```

---

## Key Takeaways

- The spread has three components: order processing (negligible in electronic markets), inventory carrying cost, and adverse selection
- Adverse selection is the dominant component in liquid HFT markets
- Effective spread = cost to liquidity demander; realized spread = actual market maker revenue
- Adverse selection = effective spread − realized spread = cost of trading with informed parties
- Kyle's λ measures the price impact of order flow — the key metric of market liquidity
- Quote skewing lets market makers express inventory preferences without adjusting the spread itself

---

## Thought Questions

1. If adverse selection is the dominant spread component, what does this imply about how a market maker should respond to a surge in order flow from a single counterparty?

2. In a market with only uninformed traders (no informed traders), what would the spread converge to in a competitive market with zero infrastructure costs? What prevents this from being the equilibrium in reality?
