# Day 1: C++ Memory Model Intro

Before you can write correct concurrent code, you need to understand what "correct" even means at the hardware level. The C++ memory model is the formal contract that defines it.

---

## Why Shared Memory Is Subtle

Modern CPUs don't read and write main memory directly. They have a hierarchy of caches (L1/L2/L3), store buffers, and out-of-order execution units. Two cores running simultaneously can see a different view of memory at any given instant.

The **C++ memory model** (introduced in C++11) defines the rules under which operations on memory are visible across threads. Without these rules, the compiler and CPU are free to:

- Reorder your loads and stores
- Eliminate reads/writes they consider redundant
- Propagate values through registers without flushing to memory

```cpp
// Thread 1:            // Thread 2:
x = 1;                  if (y == 1)
y = 1;                      assert(x == 1);  // can fire!
```

Even though Thread 1 writes `x` before `y`, there is no guarantee Thread 2 sees the write to `x` by the time it reads `y == 1`. The compiler may reorder them, or the CPU may not have flushed the store buffer yet.

---

## The Happens-Before Relation

The memory model is defined in terms of **happens-before**: operation A happens-before operation B if B is guaranteed to see the effects of A.

Happens-before is established by:

- **Sequenced-before**: within a single thread, statements execute in program order (A before B if A comes first in source)
- **Synchronizes-with**: a release store on an atomic synchronizes-with an acquire load that reads the stored value
- **Transitivity**: if A happens-before B and B happens-before C, then A happens-before C

If two operations on the same memory location have no happens-before relationship between them, and at least one is a write — you have a **data race**, and the program has **undefined behavior**.

---

## Data Races Are Undefined Behavior

This is not "implementation-defined" or "platform-specific." It is UB. The compiler is allowed to assume data races don't exist and optimize accordingly — which means a race can:

- Appear correct in debug builds, fail in release builds
- Disappear when you add a print statement (Heisenbugs)
- Corrupt unrelated memory
- Produce any output whatsoever

```cpp
// BAD: data race — undefined behavior
int counter = 0;

void thread_a() { counter++; }  // read-modify-write: 3 operations
void thread_b() { counter++; }  // same
```

`counter++` is not atomic. It compiles to a load, an add, and a store. Two threads can interleave these steps and lose an increment.

---

## `volatile` Does Not Help

A common misconception: `volatile` makes concurrent code safe. It does not.

`volatile` tells the compiler "don't optimize away accesses to this variable — it may change externally" (useful for memory-mapped I/O, signal handlers). It does **not**:

- Make operations atomic
- Establish any ordering guarantees between threads
- Prevent CPU reordering

```cpp
volatile int flag = 0;  // WRONG: not thread-safe

// Thread 1:
flag = 1;  // not guaranteed visible to Thread 2 immediately

// Thread 2:
while (!flag) {}  // may loop forever on some architectures
```

The correct tool is `std::atomic<int>`.

---

## The Three Requirements for Safe Sharing

To share mutable state between threads safely, you need all three:

1. **Atomicity**: the operation happens as a single indivisible unit (no partial reads/writes)
2. **Visibility**: a write by Thread A eventually becomes visible to Thread B
3. **Ordering**: operations happen in an order both threads agree on

`std::mutex` gives you all three (for the critical section). `std::atomic` gives you all three with finer-grained control. Raw shared variables give you none.

---

## What the Hardware Actually Does

On x86, stores are strongly ordered — a write by one core eventually propagates to all others in a predictable order. On ARM/POWER, the hardware is weaker — stores can be reordered with other stores, and loads can be hoisted before stores.

The C++ memory model abstracts over all of this. When you use `std::atomic` with the right memory ordering, the compiler inserts whatever memory fence instructions the target architecture needs.

```
x86:  acquire/release are cheap (no extra instructions for seq_cst loads/stores)
ARM:  acquire/release need dmb ish or ldar/stlr instructions
```

This is why lock-free code that runs fine on x86 can fail on ARM — x86's hardware is doing some of the ordering for you that ARM won't.

---

## Key Takeaways

- The C++ memory model defines when one thread's writes are visible to another
- Happens-before is the formal relation — without it, you have a potential data race
- Data races are UB — not just "sometimes wrong"
- `volatile` is for hardware registers and signal handlers, not thread synchronization
- `std::atomic` is the right tool for shared mutable state without a mutex
- x86 has stronger hardware ordering than ARM/POWER — bugs may only appear on weaker architectures

---

## Thought Questions

1. Consider two threads both doing `x++` on a `volatile int`. Why is this still a data race even if the compiler doesn't reorder anything?

2. On x86, a plain store is effectively a release and a plain load is effectively an acquire (because of TSO — Total Store Order). Does this mean atomic operations with `memory_order_relaxed` are safe on x86 for producer-consumer patterns?
