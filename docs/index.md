# Quant Developer Learning Roadmap

Welcome. This site tracks a structured self-study program for deepening **CS systems knowledge** and **financial engineering** — skills directly applicable to quant development and personal asset management.

## Why This Exists

Working in quant development requires fluency in two domains that rarely overlap in standard curricula:

- **Systems-level CS**: memory models, concurrency, low-latency I/O — the machinery under trading systems
- **Financial engineering**: derivatives pricing, market microstructure, portfolio theory — what the systems are actually computing

This roadmap attacks both in parallel with a bias toward depth over breadth.

---

## Tracks at a Glance

=== "CS Track"

    | Phase | Topic | Duration | Key Book |
    |-------|-------|----------|----------|
    | 1 | Modern C++ | 5 weeks | Effective Modern C++ — Meyers |
    | 2 | High-Performance Concurrency | 6 weeks | C++ Concurrency in Action — Williams |
    | 3 | OS + Networking | 5 weeks | OSTEP + Stevens TCP/IP |
    | 4 | Distributed Systems | 6 weeks | Designing Data-Intensive Applications — Kleppmann |

=== "Finance Track"

    | Phase | Topic | Duration | Key Book |
    |-------|-------|----------|----------|
    | 1 | Macro Foundations | 3 weeks | Mishkin |
    | 2 | Market Microstructure | 4 weeks | Harris + Cartea |
    | 3 | Derivatives + Options | 4 weeks | Hull |
    | 4 | Greeks + Vol Surface | 6 weeks | Hull + Natenberg |
    | 5 | Portfolio Management | 4 weeks | — |
    | 6 | Financial Engineering Theory | 6 weeks | Shreve |

---

## Current Progress

!!! tip "Active Weeks"
    - **CS**: Week 1 — Modern C++ (Move Semantics, Smart Pointers, Lambdas, RAII)
    - **Finance**: Week 1 — Macro Foundations (Interest Rates, Yield Curves, Central Banks, Fixed Income)

---

## How to Use This Site

- **[Full Roadmap](roadmap.md)** — all phases with rationale and sequencing
- **[CS Track](cs/index.md)** — systems-level C++ through distributed systems
- **[Finance Track](finance/index.md)** — macro through stochastic calculus

Each day page has concept explanations, working code examples, key takeaways, and thought questions. Treat it as a structured notebook, not a textbook.
