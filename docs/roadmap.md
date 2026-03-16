# Full Learning Roadmap

Two parallel tracks, designed to reinforce each other: the CS track gives you the systems intuition to build fast, correct code; the finance track gives you the domain knowledge to understand what you're building and why it matters.

---

## CS Track

### Phase 1: High-Performance Concurrency (6 weeks)

**Goal**: Understand the C++ memory model deeply enough to write correct lock-free code.

**Core Topics**:
- `std::thread`, `std::mutex`, `std::condition_variable`
- The C++11 memory model: `acquire`, `release`, `seq_cst`
- Atomics: `std::atomic<T>`, compare-exchange, ABA problem
- Lock-free data structures: queues, stacks
- False sharing, cache line alignment, `__builtin_expect`
- Thread pools, work stealing
- NUMA awareness basics

**Key Book**: *C++ Concurrency in Action* — Anthony Williams

**Why it matters**: The difference between a 10µs and 100µs round trip often lives in threading architecture and memory visibility. Knowing the memory model lets you reason about correctness without just hoping locks fix everything.

---

### Phase 2: Modern C++ (5 weeks)

**Goal**: Close the gap between C you learned in school and the C++ that runs modern trading systems.

**Core Topics**:
- Value categories: lvalues, rvalues, xvalues; `std::move` and `std::forward`
- Smart pointers: `unique_ptr`, `shared_ptr`, `weak_ptr` — ownership semantics
- Lambdas, `std::function`, and higher-order programming patterns
- RAII, Rule of Five, move constructors, move assignment
- Templates: type deduction, SFINAE basics, `if constexpr`
- `constexpr`, structured bindings, `std::optional`, `std::variant`

**Key Book**: *Effective Modern C++* — Scott Meyers

**Why it matters**: Low-latency C++ isn't just about algorithms — it's about zero-copy data flow, eliminating unnecessary allocations, and expressing ownership clearly. These patterns appear constantly in HFT codebases.

---

### Phase 3: OS + Networking (5 weeks)

**Goal**: Understand what happens below the application layer — the parts you can optimize.

**Core Topics**:
- Virtual memory: page tables, TLB, hugepages
- Process/thread scheduling: context switches and their costs
- File I/O: blocking vs non-blocking, `epoll`, `io_uring`
- TCP/IP internals: congestion control, Nagle, TIME_WAIT
- Kernel bypass: DPDK, RDMA, AF_XDP
- Network stack profiling and `perf` tooling

**Key Books**: *Operating Systems: Three Easy Pieces* (OSTEP) + *TCP/IP Illustrated* — Stevens

**Why it matters**: When you're squeezing microseconds out of market data feeds, you need to understand kernel bypass, interrupt coalescing, and network stack overhead — not just application logic.

---

### Phase 4: Distributed Systems (6 weeks)

**Goal**: Understand how systems stay consistent, available, and partition-tolerant at scale.

**Core Topics**:
- Consistency models: linearizability, sequential consistency, eventual consistency
- Consensus: Raft algorithm, Paxos family
- CAP theorem: what it actually says and doesn't say
- Distributed transactions: 2PC, 3PC, sagas
- Kafka: partitioning, replication, consumer groups, exactly-once semantics
- Clock synchronization: logical clocks, vector clocks, TrueTime

**Key Book**: *Designing Data-Intensive Applications* — Martin Kleppmann

**Why it matters**: Market data, order management, and risk systems are all distributed. Understanding why they fail — and how to make them not fail — is core quant infrastructure knowledge.

---

## Finance Track

### Phase 1: Macro Foundations (3 weeks)

**Goal**: Build intuition for how rates, currencies, and central banks interact.

**Core Topics**:
- Nominal vs real interest rates; Fisher equation
- Yield curves: shape, inversion, term premium
- Duration and convexity
- FX: spot, forward, covered interest parity
- Central bank mechanics: Fed funds rate, QE, reserve requirements
- Inflation dynamics: CPI, PCE, breakevens

**Key Book**: *The Economics of Money, Banking, and Financial Markets* — Mishkin

---

### Phase 2: Market Microstructure (4 weeks)

**Goal**: Understand how price is formed, how markets actually work at the millisecond level.

**Core Topics**:
- Order book mechanics: bid-ask, depth, queue priority
- Order types: limit, market, IOC, FOK, iceberg
- Price discovery and information asymmetry
- Adverse selection: the Glosten-Milgrom model
- Market maker models: Avellaneda-Stoikov framework
- VWAP/TWAP execution algorithms
- Latency arbitrage and co-location

**Key Books**: *Trading and Exchanges* — Larry Harris; *Algorithmic and High-Frequency Trading* — Cartea, Jaimungal, Penalva

---

### Phase 3: Derivatives + Options (4 weeks)

**Goal**: Derive and apply the core options pricing results from first principles.

**Core Topics**:
- Forwards, futures, swaps: pricing and arbitrage
- Put-call parity: derivation and violations
- Binomial model: one-period, multi-period, convergence to BSM
- Black-Scholes-Merton: assumptions, derivation sketch, formula
- Black-Scholes in practice: limitations, volatility smile
- American vs European options; early exercise

**Key Book**: *Options, Futures, and Other Derivatives* — John Hull

---

### Phase 4: Greeks + Vol Surface (6 weeks)

**Goal**: Use the Greeks to manage options risk; understand what the vol surface is really telling you.

**Core Topics**:
- Delta: hedging, delta-neutral portfolios
- Gamma: convexity, gamma scalping
- Theta: time decay, the theta-gamma tradeoff
- Vega: sensitivity to implied vol
- Rho: interest rate sensitivity
- Implied volatility: extraction from market prices
- Volatility surface: term structure, skew, smile
- Local vol, stochastic vol (Heston model intro)

**Key Books**: Hull + *Option Volatility and Pricing* — Natenberg

---

### Phase 5: Portfolio Management + Macro Allocation (4 weeks)

**Goal**: Apply options and macro knowledge to personal portfolio management.

**Core Topics**:
- Position sizing: Kelly criterion, fractional Kelly
- Risk exposure: portfolio delta, portfolio vega
- Correlation and diversification: Markowitz efficiency frontier
- Options strategies: covered calls, protective puts, collars, spreads
- Factor exposure: market beta, sector tilts
- Tail risk and hedging

---

### Phase 6: Financial Engineering Theory (6 weeks)

**Goal**: Build the mathematical foundation that underpins everything in quant finance.

**Core Topics**:
- Probability theory review: sigma-algebras, filtrations, martingales
- Brownian motion: properties, quadratic variation
- Ito's lemma: derivation and application
- Stochastic differential equations: GBM, Ornstein-Uhlenbeck
- Risk-neutral pricing: change of measure, Girsanov theorem
- Interest rate models: Vasicek, Hull-White, HJM framework
- Monte Carlo methods for derivatives pricing

**Key Book**: *Stochastic Calculus for Finance* (Vols I & II) — Shreve
