# Day 5: Practice Problems

Integration day. The problems below require combining move semantics, smart pointers, lambdas, and RAII. Some have explicit correct answers; others are design problems with multiple valid solutions.

---

## Problem 1: Object Pool

Implement a fixed-size object pool that:
- Allocates `N` objects upfront
- Returns `unique_ptr`-like handles that automatically return objects to the pool when destroyed
- Is not copyable; handles are move-only

```cpp
template<typename T, size_t N>
class ObjectPool {
    // Your implementation here
public:
    // Returns a handle to a pooled object, or null if pool is exhausted
    // The handle returns the object to the pool when it goes out of scope
    struct Handle {
        // ...
    };
    
    Handle acquire();
};
```

**Hints**:
- Store a `std::array<T, N>` for the objects and a bitset or `std::stack<size_t>` for free indices
- The Handle needs a back-pointer to the pool and the index
- Custom deleter on a `unique_ptr` can call back into the pool

**Reference implementation**:

```cpp
#include <array>
#include <stack>
#include <memory>
#include <optional>

template<typename T, size_t N>
class ObjectPool {
public:
    ObjectPool() {
        for (size_t i = 0; i < N; ++i)
            free_.push(i);
    }

    struct Deleter {
        ObjectPool* pool;
        size_t index;
        void operator()(T* ptr) const {
            pool->release(index);
        }
    };

    using Handle = std::unique_ptr<T, Deleter>;

    std::optional<Handle> acquire() {
        if (free_.empty()) return std::nullopt;
        size_t idx = free_.top();
        free_.pop();
        return Handle(&storage_[idx], Deleter{this, idx});
    }

private:
    void release(size_t idx) {
        free_.push(idx);
    }

    std::array<T, N> storage_;
    std::stack<size_t> free_;
};

// Usage
ObjectPool<Widget, 8> pool;
auto h1 = pool.acquire();  // returns optional<Handle>
if (h1) {
    h1->value()->id = 42;
}  // h1 goes out of scope: Widget returned to pool
```

---

## Problem 2: Thread-Safe Callback Registry

Design a callback registry where:
- Subscribers register a `std::function<void(int)>` callback
- Subscribers get a token back; calling `unsubscribe(token)` removes the callback
- Publishing calls all active callbacks
- Thread-safe (protect with mutex)

```cpp
class EventBus {
public:
    using Token = size_t;
    
    Token subscribe(std::function<void(int)> cb);
    void unsubscribe(Token token);
    void publish(int data);
    
private:
    // your data members
};
```

**Discussion**: what should happen if a callback throws? If `unsubscribe` is called from within a callback?

---

## Problem 3: Move-Only Pipeline

Write a `Pipeline<T>` that:
- Stores a sequence of `std::function<T(T)>` transforms
- Supports `operator|` to chain transforms (returns a new Pipeline)
- Applies all transforms in sequence via `operator()`

```cpp
auto p = Pipeline<double>{}
    | [](double x) { return x * 2.0; }
    | [](double x) { return x + 1.0; }
    | [](double x) { return x * x; };

double result = p(3.0);  // ((3.0 * 2.0) + 1.0)^2 = 49.0
```

---

## Problem 4: RAII Transaction Guard

```cpp
class Database {
public:
    void begin_transaction();
    void commit();
    void rollback();
    void execute(const std::string& sql);
};

// Write a TransactionGuard RAII class that:
// - calls begin_transaction() on construction
// - calls commit() on destruction if commit() was explicitly called
// - calls rollback() on destruction otherwise (including exception path)
// - is not copyable, not movable

class TransactionGuard {
    // ...
};

// Usage should look like:
void transfer(Database& db, int from, int to, double amount) {
    TransactionGuard txn(db);
    db.execute("UPDATE accounts SET balance = balance - " + std::to_string(amount) 
               + " WHERE id = " + std::to_string(from));
    db.execute("UPDATE accounts SET balance = balance + " + std::to_string(amount)
               + " WHERE id = " + std::to_string(to));
    txn.commit();  // call this to commit; if not called, rollback on destruction
}
```

**Reference implementation**:

```cpp
class TransactionGuard {
public:
    explicit TransactionGuard(Database& db) : db_(db), committed_(false) {
        db_.begin_transaction();
    }

    ~TransactionGuard() {
        if (!committed_) db_.rollback();
    }

    void commit() {
        db_.commit();
        committed_ = true;
    }

    TransactionGuard(const TransactionGuard&) = delete;
    TransactionGuard& operator=(const TransactionGuard&) = delete;
    TransactionGuard(TransactionGuard&&) = delete;
    TransactionGuard& operator=(TransactionGuard&&) = delete;

private:
    Database& db_;
    bool committed_;
};
```

---

## Problem 5: Intrusive Reference-Counted String

Implement a copy-on-write string that:
- Shares the underlying buffer between copies (like `shared_ptr`)
- Copies the buffer on write (so writes don't affect other references)
- Uses intrusive ref counting (count stored with the data, not in a separate allocation)

This is the pattern used in many high-performance string implementations and how Qt's `QString` works.

```cpp
class CowString {
public:
    CowString(const char* s);
    CowString(const CowString& other);   // share buffer, inc ref count
    CowString(CowString&& other);        // steal pointer
    ~CowString();
    
    char operator[](size_t i) const;     // read: no copy needed
    char& operator[](size_t i);         // write: copy-on-write
    
private:
    struct Buffer {
        std::atomic<int> ref_count;
        size_t size;
        char data[];  // flexible array member
    };
    Buffer* buf_;
    
    void detach();  // ensure we have exclusive ownership before writing
};
```

---

## Debugging Exercise

The following code has several bugs. Identify them:

```cpp
class ResourceManager {
    int* data_;
    size_t size_;
public:
    ResourceManager(size_t n) : data_(new int[n]), size_(n) {}
    
    ~ResourceManager() { delete data_; }  // Bug 1
    
    ResourceManager(ResourceManager&& other) : data_(other.data_), size_(other.size_) {}  // Bug 2
    
    void process() {
        std::vector<int*> ptrs;
        for (size_t i = 0; i < size_; ++i)
            ptrs.push_back(&data_[i]);
        
        std::shared_ptr<ResourceManager> self(this);  // Bug 3
        // ... use self ...
    }
    
    ResourceManager doubled() {
        ResourceManager result(size_ * 2);
        std::copy(data_, data_ + size_, result.data_);
        return std::move(result);  // Bug 4 (minor)
    }
};
```

**Answers**:

1. `delete data_` should be `delete[] data_` — `data_` is an array
2. Move constructor doesn't null out `other.data_` — double free when `other` is destroyed
3. `std::shared_ptr<ResourceManager>(this)` creates a new control block unconnected to any existing `shared_ptr` — double free if another `shared_ptr` already owns this. Use `enable_shared_from_this` instead.
4. `return std::move(result)` disables NRVO — just `return result;`

---

## Key Takeaways

- RAII + custom deleters can implement resource pools, transactions, and other acquire/release patterns cleanly
- Move-only types (delete copy, implement move) express unique ownership at the type level
- Copy-on-write is a real pattern for sharing-with-modification semantics
- Common bugs: delete vs delete[], missing nullptr in move constructor, constructing `shared_ptr` from raw `this`

---

## Thought Questions

1. In the ObjectPool, the Handle uses a raw pointer `T*` internally and a custom deleter. Could you use `std::unique_ptr<T>` for the storage slots instead? What would change?

2. The TransactionGuard holds a reference to the database. What happens if the database is destroyed before the guard? How would you redesign to make this impossible?
