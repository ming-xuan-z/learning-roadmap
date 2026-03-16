# Week 1: High-Performance Concurrency (Phase 1)

**Duration**: 5 days
**Goal**: Build a mental model of the C++ memory model and threading primitives precise enough to reason about correctness in concurrent code — not just "use a mutex and hope".

## Schedule

| Day | Topic | Core Concepts |
|-----|-------|---------------|
| [Day 1](day1.md) | C++ Memory Model Intro | happens-before, data races, UB, `volatile` vs atomic |
| [Day 2](day2.md) | `std::thread` + Mutex + CV | thread lifecycle, `unique_lock`, condition variable spurious wakes |
| [Day 3](day3.md) | Atomics + Memory Ordering | `acquire`/`release`/`seq_cst`, store-load reordering, fences |
| [Day 4](day4.md) | Lock-Free Data Structures | CAS loops, ABA problem, lock-free SPSC queue |
| [Day 5](day5.md) | Practice Problems | memory ordering, false sharing, lock-free sequence numbers, race detection |

## Key Mental Models

**The memory model is a contract between you and the hardware**. Without it, the CPU and compiler are free to reorder your loads and stores arbitrarily. Atomics and fences establish visibility guarantees — they don't just make operations "atomic", they control ordering.

**Data races are undefined behavior** — not "sometimes wrong". A data race can manifest as wrong results, crashes, or silently correct behavior that breaks under a different compiler flag. The only safe options are: no sharing, immutable data, or synchronization.

**Lock-free ≠ wait-free ≠ faster**. Lock-free means *some* thread always makes progress. It does not mean low-latency. A poorly written lock-free queue can be slower than a mutex queue due to cache coherency traffic. Profile before optimizing.

## Prerequisites

- Comfortable with C++ classes, constructors, destructors
- Know what a pointer is and how stack/heap allocation works
- Some familiarity with multithreading concepts (threads, locks) at a conceptual level

## Build Setup

```bash
g++ -std=c++17 -O2 -Wall -Wextra -pthread -o example example.cpp
```

Enable thread sanitizer during development — it catches races that don't manifest in normal runs:

```bash
g++ -std=c++17 -O1 -fsanitize=thread -fno-omit-frame-pointer -pthread -o example example.cpp
```

!!! warning "TSan overhead"
    Thread sanitizer adds 5–15× slowdown. Run it on correctness tests, not benchmarks.
