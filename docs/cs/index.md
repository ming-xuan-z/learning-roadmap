# CS Track Overview

Focused on the systems-level knowledge that separates a good programmer from a great one in a performance-critical environment. The arc runs from modern C++ idioms through concurrency, OS internals, networking, and distributed systems.

## Track Structure

| Phase | Topic | Duration | Status |
|-------|-------|----------|--------|
| 1 | [High-Performance Concurrency](week1/index.md) | 6 weeks | Active |
| 2 | [Modern C++](week2/index.md) | 5 weeks | Upcoming |
| 3 | OS + Networking | 5 weeks | Upcoming |
| 4 | Distributed Systems | 6 weeks | Upcoming |

## Phase 1: High-Performance Concurrency — Week 1

The first week builds the mental model for concurrent C++: what the hardware actually does with threads, and how the C++ memory model exposes that to you.

- **[Day 1](week1/day1.md)**: C++ Memory Model Intro — happens-before, visibility guarantees, why races are UB
- **[Day 2](week1/day2.md)**: `std::thread` + `std::mutex` + `std::condition_variable` — the POSIX threading layer
- **[Day 3](week1/day3.md)**: Atomics and Memory Ordering — `acquire`/`release`/`seq_cst` from first principles
- **[Day 4](week1/day4.md)**: Lock-Free Data Structures Intro — lock-free stack and SPSC queue
- **[Day 5](week1/day5.md)**: False Sharing + Cache Line Alignment — the hidden cost killing your concurrent code

## Reading

Primary: *C++ Concurrency in Action* — Anthony Williams. Work through Chapters 1–5 alongside this week.

Supplementary: Herb Sutter's "atomic Weapons" CppCon talk; cppreference.com `std::atomic` and memory_order docs.
