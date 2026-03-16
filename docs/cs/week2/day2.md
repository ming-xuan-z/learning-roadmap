# Day 2: Smart Pointers

Raw pointers have no ownership semantics — you can't tell from a pointer alone whether it owns its resource, who else might be pointing at it, or who's responsible for freeing it. Smart pointers encode ownership in the type system and enforce it at compile time.

---

## The Problem with Raw Pointers

```cpp
// Who owns this? When does it get freed? What if an exception throws?
Widget* create_widget();
void process(Widget* w);

Widget* w = create_widget();
process(w);
delete w;  // easy to forget, double-delete, or delete wrong pointer
```

Three ownership patterns cover nearly all cases: **unique**, **shared**, and **weak** (observer).

---

## `std::unique_ptr` — Exclusive Ownership

One owner. When the owner goes out of scope, the resource is freed. Cannot be copied, only moved.

```cpp
#include <memory>
#include <iostream>

struct Widget {
    int id;
    Widget(int i) : id(i) { std::cout << "Widget " << id << " created\n"; }
    ~Widget()              { std::cout << "Widget " << id << " destroyed\n"; }
};

void demonstrate_unique() {
    // Prefer make_unique over new — exception-safe and clearer
    auto w1 = std::make_unique<Widget>(1);
    
    // auto w2 = w1;               // ERROR: copy is deleted
    auto w2 = std::move(w1);    // OK: transfer ownership
    // w1 is now null — w2 owns the Widget
    
    std::cout << "w1 is " << (w1 ? "non-null" : "null") << "\n";
    
} // w2 goes out of scope here, Widget 1 is destroyed
```

**Custom deleters** let you manage non-memory resources:

```cpp
// RAII wrapper for a FILE*
auto file = std::unique_ptr<FILE, decltype(&fclose)>(
    fopen("data.bin", "rb"),
    &fclose
);
// file closes automatically when it goes out of scope
```

**Factory pattern**: return `unique_ptr` from factories. Callers can either keep it unique, or convert to `shared_ptr` if they need sharing.

```cpp
std::unique_ptr<Widget> make_widget(int id) {
    return std::make_unique<Widget>(id);
}

// Caller decides ownership model:
auto unique = make_widget(1);                        // unique ownership
std::shared_ptr<Widget> shared = make_widget(2);    // converts to shared
```

---

## `std::shared_ptr` — Shared Ownership

Reference-counted. Multiple owners; resource freed when last owner dies.

```cpp
#include <memory>

void demonstrate_shared() {
    auto sp1 = std::make_shared<Widget>(42);
    std::cout << "count: " << sp1.use_count() << "\n"; // 1

    {
        auto sp2 = sp1;  // copy: ref count incremented
        std::cout << "count: " << sp1.use_count() << "\n"; // 2
        
        auto sp3 = sp1;
        std::cout << "count: " << sp1.use_count() << "\n"; // 3
    } // sp2, sp3 go out of scope: count drops to 1

    std::cout << "count: " << sp1.use_count() << "\n"; // 1
} // sp1 goes out of scope: Widget destroyed
```

**Internals**: `make_shared` allocates the control block (ref count + weak count) and the object in a single allocation. `shared_ptr<T>(new T(...))` makes two allocations — prefer `make_shared`.

```
┌─────────────────────────────────┐
│  make_shared allocation         │
│  ┌────────────┬───────────────┐ │
│  │ Control    │   Object T    │ │
│  │ strong: 2  │               │ │
│  │ weak:   1  │               │ │
│  └────────────┴───────────────┘ │
└─────────────────────────────────┘
    ↑ sp1.ptr         ↑ sp2.ptr
```

**Thread safety**: incrementing/decrementing the ref count is atomic. But the object itself is not protected. Two threads holding a `shared_ptr` to the same object still need synchronization to access the object.

---

## `std::weak_ptr` — Non-Owning Observer

Holds a reference to a `shared_ptr`-managed object without contributing to the ref count. Used to break cycles and for cache-like patterns.

```cpp
#include <memory>
#include <iostream>

void demonstrate_weak() {
    std::weak_ptr<Widget> weak;
    
    {
        auto sp = std::make_shared<Widget>(99);
        weak = sp;
        
        // To use a weak_ptr, lock() it — returns shared_ptr or null
        if (auto locked = weak.lock()) {
            std::cout << "Widget alive, id=" << locked->id << "\n";
        }
    } // sp destroyed, Widget freed
    
    // After sp is gone:
    if (auto locked = weak.lock()) {
        std::cout << "alive\n";  // won't print
    } else {
        std::cout << "Widget is gone\n";
    }
}
```

**Breaking reference cycles**: without `weak_ptr`, two objects pointing to each other with `shared_ptr` will never be freed.

```cpp
struct Node {
    std::shared_ptr<Node> next;    // OK
    std::weak_ptr<Node> prev;      // Use weak_ptr for back-pointers to break cycle
    int value;
};
```

---

## Ownership Guidelines

```cpp
// Function that uses but doesn't own: raw pointer or reference
void process(Widget* w);     // non-owning, can be null
void process(Widget& w);     // non-owning, cannot be null (prefer this)

// Function that takes ownership: unique_ptr by value
void store(std::unique_ptr<Widget> w);

// Function that shares ownership: shared_ptr by value
void register_handler(std::shared_ptr<Handler> h);

// Function that might use a shared object if still alive: weak_ptr
void maybe_notify(std::weak_ptr<Listener> listener);
```

---

## Performance Characteristics

| Operation | `unique_ptr` | `shared_ptr` |
|-----------|-------------|-------------|
| Size | 1 pointer (+ deleter if stateful) | 2 pointers (ptr + control block) |
| Construction | O(1), no allocation | O(1), but `make_shared` does 1 alloc |
| Copy | Deleted | O(1) atomic inc |
| Move | O(1) | O(1) |
| Destruction | O(1) | O(1) atomic dec; dealloc if count=0 |

The atomic operations in `shared_ptr` are not free. On a contested cache line, ref count updates can be surprisingly expensive. In tight loops, prefer to keep a `shared_ptr` alive by ref rather than copying it.

---

## Common Pitfalls

```cpp
// 1. Don't construct two shared_ptrs from same raw pointer — double free
Widget* raw = new Widget(1);
shared_ptr<Widget> sp1(raw);
shared_ptr<Widget> sp2(raw);  // WRONG: two independent ref counts, double free

// 2. Don't store raw this in a shared_ptr inside a member function
struct Foo : std::enable_shared_from_this<Foo> {
    void register_self(std::vector<std::shared_ptr<Foo>>& v) {
        // v.push_back(shared_ptr<Foo>(this));  // WRONG
        v.push_back(shared_from_this());         // CORRECT
    }
};

// 3. unique_ptr won't compile with incomplete types in headers if you use default
// destructor — declare ~Foo() in the header, define in .cpp where type is complete
```

---

## Key Takeaways

- `unique_ptr`: single owner, zero overhead vs raw pointer, cannot be copied
- `shared_ptr`: multiple owners via ref count, two-pointer overhead, thread-safe ref counting (not thread-safe object access)
- `weak_ptr`: non-owning observer, must `lock()` to use, breaks cycles
- Use `make_unique`/`make_shared` instead of `new` — exception-safe, single allocation for `make_shared`
- Pass by raw pointer/reference for non-ownership; by smart pointer for ownership transfer or sharing
- `shared_ptr` copies are not free — the atomic ref count update has real cost on hot paths

---

## Thought Questions

1. `std::shared_ptr<T>` is the size of two pointers — the object pointer and the control block pointer. If you store a `shared_ptr` in a vector and the vector reallocates, what happens? Is this safe? What about `weak_ptr`?

2. Why does `enable_shared_from_this` exist? What goes wrong without it if you need a `shared_ptr<Foo>` inside a `Foo` member function?
