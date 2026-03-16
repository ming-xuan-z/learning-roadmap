# Day 5: Week 1 Practice Problems — Concurrency

Integration day. These problems cover the full week: memory model, threading primitives, atomics, and false sharing. Work through each problem before reading the reference solution.

---

## Problem 1: Lock-Free Counter with Correct Memory Ordering

Implement a counter shared between multiple producer threads and one consumer thread. Producers increment the counter; the consumer reads the final total after all producers finish.

**Spec**:
- `void increment()` — called by N producer threads concurrently
- `int64_t load()` — called by the consumer after all producers join

**Requirements**:
- No mutex
- The consumer must see all increments after joining the producer threads
- Use the weakest memory ordering that is still correct

```cpp
#include <atomic>
#include <thread>
#include <vector>

class AtomicCounter {
public:
    void increment();
    int64_t load() const;

private:
    std::atomic<int64_t> count_{0};
};

// Usage:
AtomicCounter c;
std::vector<std::thread> threads;
for (int i = 0; i < 8; ++i)
    threads.emplace_back([&] { for (int j = 0; j < 1'000'000; ++j) c.increment(); });
for (auto& t : threads) t.join();
assert(c.load() == 8'000'000);
```

**Hint**: `std::thread::join()` itself establishes a happens-before edge — the join synchronizes-with the thread's completion. What does that imply for the ordering needed on `increment()`?

<details>
<summary>Reference solution</summary>

```cpp
class AtomicCounter {
public:
    void increment() {
        // relaxed is sufficient: the happens-before for the final value
        // is established by join(), not by the atomic operation itself.
        // All increments happen-before join(), join() happens-before load().
        count_.fetch_add(1, std::memory_order_relaxed);
    }

    int64_t load() const {
        // relaxed is also sufficient here for the same reason:
        // join() has already established the synchronization.
        return count_.load(std::memory_order_relaxed);
    }

private:
    std::atomic<int64_t> count_{0};
};
```

**Why `relaxed` works here**: `std::thread::join()` guarantees a synchronizes-with relationship between the thread's last operation and the join returning. This creates a happens-before chain: all increments → thread exit → join() returns → consumer's load(). The atomic only needs to prevent torn reads/writes (which `std::atomic` guarantees regardless of ordering). No acquire/release is needed because the synchronization is provided by `join`.

**When you'd need stronger ordering**: if a producer stored a result *and* set a flag to signal the consumer (without join), you'd need release on the flag store and acquire on the flag load to make the result visible.

</details>

---

## Problem 2: Find and Fix the Race Condition

The following producer-consumer implementation has a race condition. Identify it and fix it using `std::condition_variable`. Do not change the interface.

```cpp
#include <queue>
#include <mutex>
#include <optional>

template<typename T>
class BoundedQueue {
    std::queue<T>     queue_;
    std::mutex        mu_;
    const size_t      capacity_;

public:
    explicit BoundedQueue(size_t cap) : capacity_(cap) {}

    // Returns false if queue is full
    bool push(T item) {
        std::lock_guard lock(mu_);
        if (queue_.size() >= capacity_) return false;
        queue_.push(std::move(item));
        return true;
    }

    // Busy-polls until an item is available — BUG: CPU waste + race
    T pop() {
        while (true) {
            std::lock_guard lock(mu_);
            if (!queue_.empty()) {
                T item = std::move(queue_.front());
                queue_.pop();
                return item;
            }
            // lock released here — another thread may push before we re-acquire
        }
    }
};
```

**Questions**:
1. What is the actual race condition (there is a logical one, beyond CPU waste)?
2. Rewrite `push` and `pop` to use `std::condition_variable` — `pop` should block until an item is available.
3. Add a `shutdown()` method that causes all blocked `pop` callers to return `std::nullopt`.

<details>
<summary>Reference solution</summary>

The race condition: there isn't a memory-safety race (the mutex protects the queue), but the busy-poll logic is fragile — a shutdown/stop signal can't be delivered while `pop` is spinning, and under high contention it wastes CPU and starves other threads. More critically, the original design has no way to wake blocked consumers or signal termination cleanly.

```cpp
#include <queue>
#include <mutex>
#include <condition_variable>
#include <optional>

template<typename T>
class BoundedQueue {
    std::queue<T>           queue_;
    std::mutex              mu_;
    std::condition_variable cv_not_empty_;
    std::condition_variable cv_not_full_;
    const size_t            capacity_;
    bool                    shutdown_{false};

public:
    explicit BoundedQueue(size_t cap) : capacity_(cap) {}

    // Blocks if full; returns false if shutdown
    bool push(T item) {
        std::unique_lock lock(mu_);
        cv_not_full_.wait(lock, [&] {
            return queue_.size() < capacity_ || shutdown_;
        });
        if (shutdown_) return false;
        queue_.push(std::move(item));
        cv_not_empty_.notify_one();
        return true;
    }

    // Blocks until item available; returns nullopt on shutdown
    std::optional<T> pop() {
        std::unique_lock lock(mu_);
        cv_not_empty_.wait(lock, [&] {
            return !queue_.empty() || shutdown_;
        });
        if (queue_.empty()) return std::nullopt;  // shutdown
        T item = std::move(queue_.front());
        queue_.pop();
        cv_not_full_.notify_one();
        return item;
    }

    void shutdown() {
        {
            std::lock_guard lock(mu_);
            shutdown_ = true;
        }
        cv_not_empty_.notify_all();
        cv_not_full_.notify_all();
    }
};
```

**Key points**:
- `condition_variable::wait` takes a predicate to handle spurious wakeups
- Both conditions (`not_empty` and `not_full`) need separate CVs since producers and consumers wait on different states
- `shutdown_` must be checked inside the lock; `notify_all` must be called after releasing the lock (or the notified thread may immediately re-block)

</details>

---

## Problem 3: Implement a Lock-Free Sequence Number Generator

In HFT, order IDs and message sequence numbers must be unique and monotonically increasing across threads. Implement a generator that satisfies:

- `uint64_t next()` — returns a unique, strictly monotonically increasing sequence number
- No two calls to `next()` from any thread may return the same value
- No mutex
- As fast as possible

Then answer: what is the theoretical minimum latency of a call to `next()` under contention, and why?

```cpp
class SequenceGenerator {
public:
    uint64_t next();

private:
    // your implementation
};

// Must pass:
// Concurrent calls to gen.next() from N threads must all return distinct values.
```

**Hint**: A single `fetch_add` is both atomic and returns the pre-increment value. What memory order do you need?

<details>
<summary>Reference solution</summary>

```cpp
#include <atomic>
#include <new>

class SequenceGenerator {
public:
    uint64_t next() {
        // fetch_add is atomic: no two threads can get the same value.
        // relaxed is sufficient if callers only need uniqueness/monotonicity,
        // not visibility of other memory written before this call.
        // Use acq_rel if the sequence number is used as a synchronization point
        // (e.g., "message with seq N is ready to read").
        return seq_.fetch_add(1, std::memory_order_relaxed);
    }

private:
    alignas(std::hardware_destructive_interference_size)
        std::atomic<uint64_t> seq_{1};  // start at 1; 0 can be "invalid"
};
```

**Why `relaxed` suffices for uniqueness**: `fetch_add` is an RMW (read-modify-write) operation. Even with `relaxed`, the hardware guarantees the operation is indivisible — no two threads can read the same old value and add 1. The `relaxed` ordering only relaxes what *other* memory operations are ordered relative to this one, not the atomicity of the fetch_add itself.

**Theoretical minimum latency under contention**: a `lock xadd` (x86's atomic fetch_add) takes ~5 cycles uncontended. Under contention with N threads, the operation serializes — the cache line holding `seq_` can only be in one core's Modified state at a time. Each thread must acquire exclusive ownership, perform the add, then release. With N threads spinning, latency grows roughly as N × cache-to-cache transfer time (~100–200 cycles). At 8 threads, expect ~800–1600 cycles per call under heavy contention, vs ~5 cycles uncontended.

**`alignas` note**: the sequence number is on its own cache line to prevent false sharing if other atomic variables are declared nearby.

</details>

---

## Problem 4: Identify the False Sharing

The following struct is used in a latency-critical path where Thread 0 writes `send_count` and `send_bytes`, Thread 1 writes `recv_count` and `recv_bytes`, and Thread 2 periodically reads all four fields for monitoring.

```cpp
struct Stats {
    int64_t send_count;   // written by Thread 0
    int64_t recv_count;   // written by Thread 1
    int64_t send_bytes;   // written by Thread 0
    int64_t recv_bytes;   // written by Thread 1
    int64_t timestamp;    // written by Thread 2 (monitoring)
    int64_t error_count;  // written by Thread 2 (monitoring)
};

Stats global_stats;
```

**Questions**:
1. Draw the cache line layout. Which threads cause false sharing with which others?
2. Redesign the struct to eliminate false sharing between the hot writers (Thread 0 and Thread 1), while keeping the monitoring fields together.
3. Thread 2 reads all fields occasionally (~1Hz). Does Thread 2's reading cause false sharing? Does its writing?

<details>
<summary>Reference solution</summary>

**1. Cache line layout** (`sizeof(int64_t)` = 8, cache line = 64 bytes):

```
Offset  0– 7:  send_count   ← written by Thread 0  ┐
Offset  8–15:  recv_count   ← written by Thread 1  │  Cache line 0 (bytes 0–63)
Offset 16–23:  send_bytes   ← written by Thread 0  │
Offset 24–31:  recv_bytes   ← written by Thread 1  │
Offset 32–39:  timestamp    ← written by Thread 2  │
Offset 40–47:  error_count  ← written by Thread 2  ┘
```

All six fields fit in one cache line. Every write by Thread 0, 1, or 2 invalidates the line on the other two cores — all three writers cause false sharing with each other.

**2. Redesigned struct**:

```cpp
#include <new>

constexpr size_t CL = std::hardware_destructive_interference_size;

struct alignas(CL) Stats {
    // Cache line 0: Thread 0's hot writes
    int64_t send_count{0};
    int64_t send_bytes{0};
    char _pad0[CL - 2 * sizeof(int64_t)];

    // Cache line 1: Thread 1's hot writes
    int64_t recv_count{0};
    int64_t recv_bytes{0};
    char _pad1[CL - 2 * sizeof(int64_t)];

    // Cache line 2: Thread 2's monitoring writes (cold path)
    int64_t timestamp{0};
    int64_t error_count{0};
    // No padding needed at end unless Stats is used in an array
};
```

Thread 0 and Thread 1 now write to different cache lines — no false sharing between hot writers. Thread 2's monitoring writes are on a third line, so they don't interfere with the hot path.

**3. Thread 2's reading vs. writing**:

- **Reading**: a read causes the cache line to enter Shared (S) state on Thread 2's core. This does *not* interfere with Thread 0 or Thread 1's reads. However, when Thread 0 writes `send_count`, Thread 2's shared copy of that line is invalidated. If Thread 2 reads infrequently (~1Hz), this invalidation cost is negligible.
- **Writing** (`timestamp`, `error_count`): Thread 2 needs exclusive (Modified) ownership of cache line 2 to write. Since those fields are on a separate cache line (per our redesign), Thread 2's writes don't touch Thread 0/1's lines — no false sharing on the hot path.

**Bottom line**: reads are cheap (Shared state is compatible with other readers); writes are what cause false sharing.

</details>

---

## Problem 5: Memory Ordering Puzzle

Given the following code, answer the questions below. Assume x86 (TSO) hardware unless specified.

```cpp
std::atomic<int> x{0}, y{0};
int r1 = 0, r2 = 0;

// Thread A:
void thread_a() {
    x.store(1, std::memory_order_relaxed);
    y.store(1, std::memory_order_relaxed);
}

// Thread B:
void thread_b() {
    r1 = y.load(std::memory_order_relaxed);
    r2 = x.load(std::memory_order_relaxed);
}
```

**Questions**:

1. After both threads complete, is the outcome `r1 == 1 && r2 == 0` possible? Why or why not on x86? On ARM?

2. Change Thread A's `y.store` to `memory_order_release` and Thread B's `r1 = y.load` to `memory_order_acquire`. Now is `r1 == 1 && r2 == 0` possible? Why?

3. What is the minimum change to the original code (both relaxed) that guarantees `r1 == 1 → r2 == 1`?

4. In an HFT context, a publisher thread writes a market data snapshot and then sets `ready.store(true, release)`. A subscriber reads `ready.load(acquire)` and then reads the snapshot. Which variables need acquire/release, and which can be relaxed?

<details>
<summary>Reference solution</summary>

**1. Can `r1 == 1 && r2 == 0` occur?**

This would mean Thread B sees `y == 1` but `x == 0` — it sees Thread A's second store but not the first.

- **x86 (TSO)**: x86's Total Store Order guarantees that a core's stores become visible to other cores in program order. Thread A's store to `x` must become globally visible before its store to `y`. So if Thread B reads `y == 1`, it is guaranteed to also read `x == 1`. **Not possible on x86.**

- **ARM**: ARM has a weaker memory model; stores can be reordered. The CPU may make `y = 1` visible before `x = 1`. **Possible on ARM** without explicit barriers.

**2. With release on `y.store` and acquire on `y.load`:**

The release/acquire pair on `y` establishes a happens-before: everything before `y.store(release)` in Thread A (including `x.store`) happens-before everything after `y.load(acquire)` in Thread B (including `r2 = x.load`).

So if `r1 == y.load() == 1`, the acquire has synchronized with the release, and Thread B is guaranteed to see `x == 1`.

**`r1 == 1 && r2 == 0` is not possible with release/acquire on `y`.**

**3. Minimum change to guarantee `r1 == 1 → r2 == 1`:**

Change Thread A's `y.store` to `memory_order_release` and Thread B's `r1 = y.load` to `memory_order_acquire`. No changes needed on `x`.

```cpp
// Thread A:
x.store(1, std::memory_order_relaxed);   // can stay relaxed
y.store(1, std::memory_order_release);   // ← release: publishes all prior stores

// Thread B:
r1 = y.load(std::memory_order_acquire);  // ← acquire: if y==1, x is visible
r2 = x.load(std::memory_order_relaxed);  // can stay relaxed
```

**4. HFT market data snapshot**:

```cpp
// Publisher:
snapshot.bid  = new_bid;   // plain write — sequenced before the release store
snapshot.ask  = new_ask;
snapshot.seq  = new_seq;
ready.store(true, std::memory_order_release);   // ← synchronization point

// Subscriber:
if (ready.load(std::memory_order_acquire)) {    // ← pairs with the release
    // All snapshot fields are now visible — can read them without acquire
    use(snapshot.bid, snapshot.ask, snapshot.seq);
}
```

Only `ready` needs acquire/release. The snapshot fields can be plain writes/reads because their visibility is guaranteed transitively by the release/acquire on `ready`. The acquire on `ready` acts as a gate — once it reads `true`, the entire snapshot write is visible.

In practice, snapshot fields would be `std::atomic` with `relaxed` ordering, or protected by a seqlock for readers that need snapshot consistency without blocking the writer.

</details>

---

## Key Takeaways

- `join()` establishes happens-before — you don't always need acquire/release on the shared data itself
- `condition_variable` is the right tool for blocking producers/consumers; always pair with a predicate to handle spurious wakeups
- `fetch_add` with `relaxed` is sufficient for unique counters/sequence numbers — atomicity is guaranteed regardless of ordering
- Separate fields written by different threads onto different cache lines — reading is cheap (Shared state), writing is expensive (Modified state)
- Release/acquire on a *flag* is the standard pattern for publishing a data structure: write data (relaxed), release-store flag; acquire-load flag, read data (relaxed)
