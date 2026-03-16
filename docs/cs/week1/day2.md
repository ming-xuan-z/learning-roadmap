# Day 2: `std::thread` + `std::mutex` + `std::condition_variable`

The standard threading primitives in C++11 are a thin, portable layer over POSIX threads (pthreads on Linux/macOS) and Win32 threads on Windows. Understanding their semantics — and costs — is the foundation for everything else.

---

## `std::thread`

```cpp
#include <thread>
#include <iostream>

void worker(int id) {
    std::cout << "thread " << id << " running\n";
}

int main() {
    std::thread t1(worker, 1);
    std::thread t2(worker, 2);

    t1.join();   // block until t1 finishes
    t2.join();
}
```

Key rules:
- A `std::thread` object must be either **joined** or **detached** before destruction — otherwise the destructor calls `std::terminate()`
- `join()` blocks the calling thread until the target thread exits
- `detach()` lets the thread run independently; you lose the ability to join it later
- In C++20, `std::jthread` auto-joins on destruction (prefer it when available)

Thread creation costs: on Linux, `std::thread` maps to `pthread_create`, which typically takes 10–30µs. In HFT contexts, threads are created at startup and reused — never in the hot path.

---

## `std::mutex`

A mutex ensures only one thread executes a critical section at a time.

| Type | Use Case |
|------|----------|
| `std::mutex` | Basic mutual exclusion |
| `std::recursive_mutex` | Same thread can lock multiple times |
| `std::timed_mutex` | Try-lock with timeout |
| `std::shared_mutex` | Multiple readers or one writer (C++17) |

Always lock via RAII wrappers — never call `lock()`/`unlock()` manually:

```cpp
#include <mutex>

std::mutex mu;
int shared_counter = 0;

void increment() {
    std::lock_guard<std::mutex> lock(mu);  // locks on construction, unlocks on destruction
    ++shared_counter;
}
```

`std::unique_lock` is more flexible — it can be unlocked early and is required by condition variables:

```cpp
void do_work() {
    std::unique_lock<std::mutex> lock(mu);
    // ... critical section ...
    lock.unlock();  // release early
    // ... non-critical work ...
    lock.lock();    // re-acquire if needed
}
```

### Avoiding Deadlock

Classic deadlock: Thread A holds lock 1 and waits for lock 2; Thread B holds lock 2 and waits for lock 1.

Fix: acquire multiple locks in a consistent order, or use `std::scoped_lock` (C++17):

```cpp
std::mutex m1, m2;

void transfer() {
    std::scoped_lock lock(m1, m2);  // acquires both atomically — no deadlock
    // ... both locks held ...
}
```

---

## `std::condition_variable`

Condition variables allow a thread to sleep until a condition becomes true, without busy-waiting.

```cpp
#include <mutex>
#include <condition_variable>
#include <queue>

std::mutex mu;
std::condition_variable cv;
std::queue<int> work_queue;

void produce(int item) {
    {
        std::lock_guard<std::mutex> lock(mu);
        work_queue.push(item);
    }
    cv.notify_one();  // wake one waiting consumer
}

void consume() {
    std::unique_lock<std::mutex> lock(mu);
    cv.wait(lock, [] { return !work_queue.empty(); });  // predicate form: spurious-wake safe
    int item = work_queue.front();
    work_queue.pop();
    lock.unlock();
    process(item);
}
```

### Spurious Wakes

Condition variables can wake up for no reason — permitted by the standard, happens on Linux due to signal delivery. **Always use the predicate form**:

```cpp
// WRONG: susceptible to spurious wakes
cv.wait(lock);

// RIGHT: re-checks predicate on every wake
cv.wait(lock, [] { return condition_is_true(); });
// desugars to:
while (!condition_is_true()) { cv.wait(lock); }
```

### `notify_one` vs `notify_all`

- `notify_one`: wakes exactly one waiter. Use when any one thread can handle the work.
- `notify_all`: wakes all waiters. Use for broadcast events (e.g., shutdown signal). Watch for thundering herd on high-contention queues.

---

## A Complete Thread-Safe Queue

```cpp
#include <queue>
#include <mutex>
#include <condition_variable>
#include <optional>

template<typename T>
class ThreadSafeQueue {
public:
    void push(T value) {
        {
            std::lock_guard<std::mutex> lock(mu_);
            queue_.push(std::move(value));
        }
        cv_.notify_one();
    }

    std::optional<T> pop() {
        std::unique_lock<std::mutex> lock(mu_);
        cv_.wait(lock, [this] { return !queue_.empty() || shutdown_; });
        if (queue_.empty()) return std::nullopt;
        T val = std::move(queue_.front());
        queue_.pop();
        return val;
    }

    void shutdown() {
        {
            std::lock_guard<std::mutex> lock(mu_);
            shutdown_ = true;
        }
        cv_.notify_all();
    }

private:
    std::queue<T> queue_;
    std::mutex mu_;
    std::condition_variable cv_;
    bool shutdown_ = false;
};
```

---

## Key Takeaways

- `std::thread` wraps OS threads — creation is expensive (10–30µs), reuse in production
- Always use RAII locks (`lock_guard`, `unique_lock`, `scoped_lock`) — never raw lock/unlock
- Avoid deadlock with consistent lock ordering or `std::scoped_lock` for multiple mutexes
- Condition variables require a predicate loop — spurious wakes are real and specified by the standard
- `notify_one` vs `notify_all` is a correctness decision, not just performance

---

## Thought Questions

1. `std::lock_guard` vs `std::unique_lock`: when does the added overhead of `unique_lock` justify the flexibility?

2. In the `ThreadSafeQueue` above, after `shutdown()` is called, a sleeping consumer wakes and checks the predicate. The predicate is `!queue_.empty() || shutdown_`. Walk through all possible states — is the consumer guaranteed to drain remaining items before stopping?
