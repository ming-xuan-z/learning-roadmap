# Day 4: False Sharing and Cache Line Alignment

You've eliminated data races and written correct concurrent code. Now you hit a subtler performance problem: two threads writing to completely different variables — with no logical sharing — still cause each other to slow down. The culprit is false sharing.

---

## What a Cache Line Is

CPUs don't transfer individual bytes between cores and caches. They move **cache lines** — fixed-size chunks of memory, typically **64 bytes on x86/ARM** (check with `getconf LEVEL1_DCACHE_LINESIZE`). This is the atomic unit of cache coherency.

```
Memory address: 0x1000
Cache line:     [0x1000 ... 0x103F]  ← 64 bytes fetched as a unit
```

When a core reads any byte in the range `[0x1000, 0x103F]`, the entire 64-byte line is loaded into its L1 cache. When it writes, the entire line is marked dirty and must be coordinated with other cores that hold copies.

The cache coherence protocol (MESI on x86) ensures that only one core can hold a cache line in **Modified** state at a time. When Core A writes a line held by Core B, Core B's copy is **Invalidated** and Core A must flush the updated line before Core B can read it.

```
Core A writes → line transitions: S→I for Core B, S→M for Core A
Core B reads  → Core A flushes, Core B fetches updated line
              → ~100–300 cycles wasted on each bounce
```

---

## False Sharing: The Problem

False sharing occurs when two threads access **logically independent** variables that happen to occupy the same cache line.

```cpp
struct Counters {
    int64_t a;  // used by Thread 0
    int64_t b;  // used by Thread 1
};

Counters c;
// c.a is at offset 0, c.b is at offset 8 — same 64-byte cache line
```

Even though threads never read each other's data, the hardware doesn't know that. Every write to `c.a` invalidates the cache line on the core running Thread 1, and vice versa. The line bounces back and forth between cores — **cache line ping-pong**.

The effect is severe: what should be independent, parallel increments devolve into a sequential bottleneck constrained by the speed of cache-to-cache transfers (~100–300 cycles on modern Intel).

```
Without false sharing:   ~10M increments/sec per thread (limited by L1)
With false sharing:      ~1–2M increments/sec per thread (limited by coherence RTT)
Slowdown:                5–15×
```

This is especially damaging in HFT where you have tight loops on per-thread state — counters, sequence numbers, ring buffer indices — running at millions of iterations per second.

---

## Detecting False Sharing

**Hardware performance counters** are the right tool. On Linux:

```bash
# Look for L2/LLC hits caused by other cores (HIT_OTHER_CORE events)
perf stat -e \
  mem_load_l3_hit_retired.xsnp_hitm,\
  mem_load_retired.l2_hit,\
  mem_load_retired.l3_hit \
  ./your_binary

# Higher-level: look at cache misses under contention vs. single-threaded
perf stat -e cache-misses,cache-references ./your_binary
```

The key metric is `HITM` (Hit Modified): a load that hits a cache line that another core has modified. High HITM counts with low per-instruction work is a strong signal of false sharing.

You can also use **Intel VTune** or **AMD uProf** for a visual breakdown, or on Linux with `perf c2c`:

```bash
# perf c2c: cache-to-cache transfer analysis (Linux 4.10+)
perf c2c record -- ./your_binary
perf c2c report
```

The output shows which cache lines are being bounced between cores and which source lines are responsible.

---

## Fix: Padding to Cache Line Size

The fix is to ensure each independently-written variable occupies its own cache line:

```cpp
// Before: false sharing — a and b share a cache line
struct Counters {
    int64_t a;
    int64_t b;
};

// After: each field is on its own cache line
struct alignas(64) PaddedCounter {
    int64_t value;
    // Implicit: remaining 56 bytes are padding due to alignas(64)
    // On the next PaddedCounter, .value starts at the next 64-byte boundary
};

PaddedCounter counters[NUM_THREADS];
// counters[0].value and counters[1].value are now on different cache lines
```

The `alignas(64)` attribute tells the compiler to align the struct to a 64-byte boundary. When placed in an array, each element starts on its own cache line.

For structs with mixed hot/cold fields, you can use explicit padding:

```cpp
struct ThreadState {
    // Hot path: written frequently by this thread
    int64_t sequence_num;
    int64_t msg_count;
    char _pad[64 - 2 * sizeof(int64_t)];  // explicit: fill to 64 bytes

    // Cold path: rarely written, could be on same line as other cold data
    int64_t total_bytes;
    int64_t error_count;
};
```

---

## `std::hardware_destructive_interference_size` (C++17)

Hardcoding 64 is brittle — cache line size varies by architecture (128 bytes on some Apple M-series cores, historically 32 bytes on older hardware). C++17 provides a portable constant:

```cpp
#include <new>

struct alignas(std::hardware_destructive_interference_size) PaddedCounter {
    std::atomic<int64_t> value{0};
};
```

`std::hardware_destructive_interference_size`: the minimum offset between two objects to avoid false sharing (use for padding/alignment).
`std::hardware_constructive_interference_size`: the maximum size for two objects to fit on one cache line (use when you *want* things co-located for locality).

```cpp
// Keep these two together — accessed together in the hot path
struct alignas(std::hardware_constructive_interference_size) HotPair {
    static_assert(2 * sizeof(int32_t) <= std::hardware_constructive_interference_size);
    int32_t head;
    int32_t tail;
};

// Keep these apart — written by different threads
struct alignas(std::hardware_destructive_interference_size) PerThreadData {
    std::atomic<int64_t> counter{0};
};
```

!!! warning "Compiler support"
    `std::hardware_destructive_interference_size` requires `<new>` and C++17. GCC/Clang may emit a warning if the value differs from your hardcoded 64 — this is intentional, as it surfaces portability assumptions. Define `_GLIBCXX_USE_CXX14_ABI=1` or suppress the warning in build flags once you've audited the assumption.

---

## Thread-Local Storage as an Alternative

When each thread only needs its own copy of a variable (e.g., a counter that is periodically aggregated), `thread_local` is often cleaner than manual padding:

```cpp
// Each thread gets its own instance — no sharing, no false sharing
thread_local int64_t local_count = 0;

void worker() {
    for (int i = 0; i < ITERATIONS; ++i)
        ++local_count;
}

// Periodic aggregation (by one thread, or with a lock)
int64_t global_total() {
    // Not automatic — you need explicit aggregation logic
    // Common pattern: each thread registers its TLS pointer at startup
}
```

`thread_local` is ideal when:
- The value is written far more often than it's read globally
- Global reads can be batched (aggregate stats, periodic flush)
- You don't need real-time visibility into per-thread state

It avoids false sharing entirely because each thread's variable is allocated in separate memory (often in the thread's stack or a TLS segment).

---

## Real Example: Per-Thread Counters

A canonical HFT scenario: multiple threads each increment a counter in a tight loop. One thread aggregates them every millisecond.

```cpp
#include <atomic>
#include <array>
#include <thread>
#include <numeric>
#include <new>

constexpr int NUM_THREADS = 4;
constexpr int64_t ITERATIONS = 100'000'000;

// === Version 1: False sharing ===
struct NaiveCounters {
    int64_t val[NUM_THREADS];  // all 4 counters fit in ONE cache line
};

// === Version 2: Padded ===
struct alignas(std::hardware_destructive_interference_size) PaddedCounter {
    int64_t val{0};
};

// === Version 3: Thread-local ===
thread_local int64_t tls_counter = 0;

// Benchmark runner
template<typename IncrFn>
double run_bench(IncrFn incr) {
    std::array<std::thread, NUM_THREADS> threads;
    auto start = std::chrono::high_resolution_clock::now();
    for (int t = 0; t < NUM_THREADS; ++t)
        threads[t] = std::thread([&, t] {
            for (int64_t i = 0; i < ITERATIONS; ++i)
                incr(t);
        });
    for (auto& th : threads) th.join();
    auto end = std::chrono::high_resolution_clock::now();
    return std::chrono::duration<double>(end - start).count();
}

int main() {
    NaiveCounters naive{};
    PaddedCounter padded[NUM_THREADS];

    double t1 = run_bench([&](int t) { ++naive.val[t]; });
    double t2 = run_bench([&](int t) { ++padded[t].val; });
    double t3 = run_bench([&](int t) { ++tls_counter; });

    printf("Naive (false sharing): %.3f s\n", t1);
    printf("Padded (aligned):      %.3f s\n", t2);
    printf("Thread-local:          %.3f s\n", t3);
}
```

Typical results on a 4-core Skylake (100M iterations × 4 threads):

| Version | Time | Throughput | Notes |
|---------|------|------------|-------|
| Naive (false sharing) | ~1.8 s | ~220M inc/s total | Cache ping-pong dominates |
| Padded (`alignas(64)`) | ~0.18 s | ~2.2B inc/s total | L1 cache, no coherence traffic |
| Thread-local | ~0.16 s | ~2.5B inc/s total | Slightly better: no struct overhead |

The padded version is **10× faster** than the naive version. At HFT latencies where nanoseconds matter, false sharing in a hot loop is a critical bug, not a minor inefficiency.

---

## Summary: When False Sharing Matters

False sharing is a concern when:
- Multiple threads write to different fields of a shared struct in a tight loop
- Per-thread state (counters, sequence numbers, ring buffer indices) is packed together
- You're seeing high L3 HITM rates in `perf` but low actual sharing in the code

It is **not** a concern when:
- Variables are read-mostly (cache line stays in Shared state, no bouncing)
- Writes are infrequent relative to computation
- Threads operate on large, independent data structures

---

## Key Takeaways

- Cache lines are 64 bytes; coherence operates at this granularity — not per-variable
- False sharing causes cache line ping-pong between cores even when threads write different variables
- Detect with `perf c2c` or hardware `HITM` counters
- Fix with `alignas(std::hardware_destructive_interference_size)` or `thread_local`
- Typical speedup from fixing false sharing in a hot loop: 5–15×
- Read-mostly sharing is fine — false sharing only hurts when both threads write

---

## Thought Questions

1. The SPSC queue from Day 4 uses `alignas(64)` on both the `head_` and `tail_` indices. If you removed the `alignas(64)` and packed them together, why would this cause false sharing even though they are written by *different* threads (producer writes `tail_`, consumer writes `head_`)?

2. Padding to 64 bytes wastes 56 bytes per counter in the padded example. In a struct with many per-thread fields, you'd want to group all fields written by the same thread into one cache line. How would you redesign `ThreadState` if you had 6 fields (3 written by the thread, 3 read-only metadata) to minimize both false sharing and memory waste?

3. On a system where `std::hardware_destructive_interference_size` returns 128 (e.g., Apple M1/M2), would padding to 64 bytes fix the false sharing? What's the risk of hardcoding the cache line size?
