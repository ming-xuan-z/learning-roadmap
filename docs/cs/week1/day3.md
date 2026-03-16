# Day 3: Atomics and Memory Ordering

`std::atomic` gives you thread-safe reads and writes without a mutex — but the hard part is the memory ordering. Getting it wrong produces code that compiles, passes most tests, and then silently corrupts state on specific hardware or under specific load.

---

## `std::atomic<T>` Basics

```cpp
#include <atomic>

std::atomic<int> counter{0};

void thread_a() { counter.fetch_add(1, std::memory_order_relaxed); }
void thread_b() { int val = counter.load(std::memory_order_relaxed); }
```

For simple types (`int`, `bool`, pointers), atomic operations are lock-free on all major architectures. For larger types, the implementation may use a hidden mutex (check `is_lock_free()`).

Common operations:

| Operation | Method |
|-----------|--------|
| Load | `counter.load(order)` |
| Store | `counter.store(val, order)` |
| Read-modify-write | `counter.fetch_add(n, order)`, `fetch_sub`, `fetch_or`, etc. |
| Compare-exchange (weak) | `counter.compare_exchange_weak(expected, desired, order)` |
| Compare-exchange (strong) | `counter.compare_exchange_strong(expected, desired, order)` |

---

## Memory Ordering Options

The `std::memory_order` enum controls how the atomic operation interacts with other memory operations on the same thread. From weakest to strongest:

### `memory_order_relaxed`

No ordering constraints. The operation is atomic (no torn reads/writes), but the compiler and CPU may reorder it with other loads and stores.

Use when: you only care about atomicity, not ordering. Example: a simple counter where you only read the final value after all threads finish.

```cpp
// Safe: atomic increment, don't care about ordering relative to other variables
stats_counter.fetch_add(1, std::memory_order_relaxed);
```

### `memory_order_release` (store) / `memory_order_acquire` (load)

The most important pair. Used to establish a happens-before relationship.

- **Release store**: all writes before this store are visible to a thread that does an acquire load of the same value
- **Acquire load**: all reads after this load see the writes that happened before the matching release store

```cpp
std::atomic<bool> ready{false};
int data = 0;

// Thread 1 (producer):
data = 42;                                  // (A) write data
ready.store(true, std::memory_order_release); // (B) release store

// Thread 2 (consumer):
while (!ready.load(std::memory_order_acquire)); // (C) acquire load
std::cout << data << "\n";                  // (D) guaranteed to see data == 42
```

The guarantee: if Thread 2 reads `ready == true` (the value stored by B), then A happens-before D. The release-acquire pair creates a synchronizes-with relationship.

### `memory_order_acq_rel`

For read-modify-write operations (like `fetch_add`) that need both acquire and release semantics. The load part is acquire, the store part is release.

### `memory_order_seq_cst`

The default and strongest ordering. All `seq_cst` operations form a single total order that every thread agrees on. This is the correct default when in doubt — it's also the most expensive.

```cpp
// Equivalent: all three are seq_cst
counter++;
counter.fetch_add(1);
counter.fetch_add(1, std::memory_order_seq_cst);
```

---

## Compare-Exchange: The Building Block of Lock-Free Code

`compare_exchange_weak(expected, desired)` atomically:
1. Reads the current value
2. If it equals `expected`, stores `desired` and returns `true`
3. If it doesn't, writes the current value into `expected` and returns `false`

This is the primitive that lock-free algorithms are built on:

```cpp
// Atomic max: store desired if it's greater than current
void atomic_max(std::atomic<int>& var, int candidate) {
    int current = var.load(std::memory_order_relaxed);
    while (candidate > current) {
        // Try to install candidate; if someone else changed var, retry
        if (var.compare_exchange_weak(current, candidate,
                                       std::memory_order_release,
                                       std::memory_order_relaxed)) {
            break;  // success
        }
        // current was updated with actual value by CAS failure — loop with new current
    }
}
```

`compare_exchange_weak` may fail spuriously (on some architectures, due to LL/SC instruction pairs). This is acceptable in a loop — always prefer `weak` in loops, `strong` when you're not retrying.

---

## The ABA Problem

CAS has a subtle bug when used with pointers:

1. Thread A reads pointer value `X`
2. Thread B changes it to `Y`, then back to `X`
3. Thread A's CAS succeeds — it sees `X == X` — but the structure has changed

Fix: pair the pointer with a version counter (a tagged pointer):

```cpp
struct TaggedPtr {
    void* ptr;
    uint64_t tag;  // increment on every CAS
};
std::atomic<TaggedPtr> head;
```

On x86-64, `CMPXCHG16B` can atomically compare-exchange 16 bytes, making this practical.

---

## Memory Fences

Fences provide ordering without being attached to a specific load or store:

```cpp
// Acquire fence: no loads/stores after this can be reordered above it
std::atomic_thread_fence(std::memory_order_acquire);

// Release fence: no loads/stores before this can be reordered below it
std::atomic_thread_fence(std::memory_order_release);
```

Fences are useful when you need ordering for non-atomic operations alongside atomic ones, but they're harder to reason about than operation-level ordering. Prefer operation-level memory orders where possible.

---

## Key Takeaways

- `relaxed`: atomicity only — no ordering constraints. Use for simple counters.
- `release`/`acquire`: the pair that creates happens-before. Essential for flag-based synchronization.
- `seq_cst`: total order for all operations. Default; most expensive; easiest to reason about.
- CAS (`compare_exchange_weak/strong`) is the primitive for lock-free algorithms
- The ABA problem bites CAS on pointer-based structures — use version tags
- On x86, `acquire`/`release` are essentially free (x86 TSO gives you this); on ARM they require barriers

---

## Thought Questions

1. Can you use `memory_order_relaxed` for both the store and load in the producer-consumer example above? What breaks, and why?

2. Why is `compare_exchange_weak` preferred over `compare_exchange_strong` in a CAS loop? Under what architecture does spurious failure actually occur?
