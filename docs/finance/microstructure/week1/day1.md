# Day 1: Order Book Fundamentals

The limit order book (LOB) is the central data structure of modern electronic markets. Understanding its mechanics precisely — not just intuitively — is the prerequisite for everything in market microstructure.

---

## What Is a Limit Order Book?

A limit order book is a priority queue of resting orders on both sides of a market:

- **Bids**: orders to buy at or below a specified price, sorted by price descending (best bid = highest)
- **Asks** (or offers): orders to sell at or above a specified price, sorted by price ascending (best ask = lowest)

The **best bid** and **best ask** define the **inside market**. The spread between them is the **bid-ask spread**.

```
    Price  | Bid Size | Ask Size
    -------|----------|---------
    100.05 |          |  500
    100.04 |          |  1200
    100.03 |          |  800     ← Best ask
    -------|----------|---------    (spread = 100.03 - 100.02 = $0.01)
    100.02 |   1000   |          ← Best bid
    100.01 |   2500   |
    100.00 |   3000   |
```

The mid-price is `(100.03 + 100.02) / 2 = 100.025` — the market's best estimate of fair value.

---

## Order Types

### Limit Orders

A limit order specifies a price and quantity. It rests in the book until matched, cancelled, or expired.

- **Buy limit at 100.02**: rests at the best bid. Executes only if someone hits it with a market/marketable order.
- **Sell limit at 100.03**: rests at the best ask.

Limit orders **provide liquidity** — they're already in the book when a trade happens.

### Market Orders

A market order executes immediately at the best available price, regardless of what that price is.

- A **buy market order** walks up the ask side, consuming liquidity at 100.03, 100.04, etc. until filled.
- A **sell market order** walks down the bid side.

Market orders **consume liquidity**. The cost is the spread (or more, for large orders that walk the book).

### IOC and FOK

- **IOC (Immediate-Or-Cancel)**: execute as much as possible immediately, cancel the rest
- **FOK (Fill-Or-Kill)**: execute the entire order immediately or cancel all of it

These are the orders used in algorithmic execution to avoid resting in the book.

### Iceberg Orders

An iceberg (or reserve) order shows only a portion of its total size in the visible book. When the visible portion executes, another "slice" is revealed. This is used to hide order size from the market.

---

## Queue Priority

Within a single price level, orders are typically prioritized by **Price-Time Priority** (FIFO):

1. **Price priority**: best price executes first
2. **Time priority**: at the same price, earlier orders execute first

This means the order queue at each price level matters enormously in HFT. If you're a market maker trying to get queue position at the best bid, you want to be the first order submitted at that price.

Some venues use **Pro-Rata allocation** instead: at a price level, orders are filled proportionally to their size, not by arrival time. This is common in options and some futures markets (Eurodollar futures on CME).

```python
# Price-time priority example
import collections

@dataclasses.dataclass
class Order:
    order_id: int
    price: float
    size: int
    timestamp: int  # nanoseconds

class PriceLevel:
    """FIFO queue at a single price level."""
    def __init__(self, price: float):
        self.price = price
        self.orders: collections.deque[Order] = collections.deque()
        self.total_size: int = 0

    def add(self, order: Order) -> None:
        self.orders.append(order)
        self.total_size += order.size

    def match(self, incoming_size: int) -> list[tuple[Order, int]]:
        """Match incoming order against resting orders FIFO."""
        fills = []
        remaining = incoming_size
        while self.orders and remaining > 0:
            front = self.orders[0]
            fill_qty = min(front.size, remaining)
            fills.append((front, fill_qty))
            remaining -= fill_qty
            front.size -= fill_qty
            self.total_size -= fill_qty
            if front.size == 0:
                self.orders.popleft()
        return fills
```

---

## Level 1 vs Level 2 vs Level 3 Data

| Feed | Content | Latency | Cost |
|------|---------|---------|------|
| Level 1 | Best bid/ask + size only | Low | Cheap |
| Level 2 (Market Depth) | Full order book, aggregated by price | Medium | Moderate |
| Level 3 (Order-by-Order) | Every individual order add/cancel/modify | Very low | Expensive |

HFT market makers subscribe to Level 3 (or proprietary direct feeds) to reconstruct the full order book in real time.

---

## Building a Simple Order Book in Python

```python
import heapq
from dataclasses import dataclass, field
from typing import Optional

@dataclass(order=True)
class BidOrder:
    price: float
    timestamp: int
    size: int = field(compare=False)
    order_id: int = field(compare=False)

    def __lt__(self, other):
        # Bids: higher price first, then earlier timestamp first
        if self.price != other.price:
            return self.price > other.price  # max-heap behavior
        return self.timestamp < other.timestamp

@dataclass(order=True)
class AskOrder:
    price: float
    timestamp: int
    size: int = field(compare=False)
    order_id: int = field(compare=False)

    def __lt__(self, other):
        # Asks: lower price first, then earlier timestamp first
        if self.price != other.price:
            return self.price < other.price
        return self.timestamp < other.timestamp

class OrderBook:
    def __init__(self, symbol: str):
        self.symbol = symbol
        self.bids: list[BidOrder] = []  # max-heap by price
        self.asks: list[AskOrder] = []  # min-heap by price

    def best_bid(self) -> Optional[float]:
        return self.bids[0].price if self.bids else None

    def best_ask(self) -> Optional[float]:
        return self.asks[0].price if self.asks else None

    def mid(self) -> Optional[float]:
        b, a = self.best_bid(), self.best_ask()
        if b and a:
            return (b + a) / 2
        return None

    def spread(self) -> Optional[float]:
        b, a = self.best_bid(), self.best_ask()
        if b and a:
            return a - b
        return None
```

---

## Key Takeaways

- The LOB is a priority queue of resting limit orders on both sides
- Limit orders provide liquidity; market orders consume it
- Price-time priority is the standard; pro-rata is used in some options/futures markets
- Mid-price `(bid + ask) / 2` is the canonical estimate of fair value
- Queue position at the best bid/ask is a competitive advantage in HFT
- Level 3 (order-by-order) data lets you reconstruct the full book state

---

## Thought Questions

1. A market maker resting at the best bid gets executed. Was this good or bad for them? What information does the execution give them about the direction of the market?

2. In a pro-rata allocation scheme, large orders at a price level receive proportionally larger fills. How does this change the incentives for where and when to submit orders compared to price-time priority?
