# Day 1: Move Semantics

Move semantics is the single most important C++11 addition for performance-critical code. It enables transferring resources (heap memory, file handles, sockets) without copying — turning O(n) operations into O(1).

---

## Value Categories

Every C++ expression has a **type** and a **value category**. The category determines what you can do with it.

```
          expression
         /          \
      glvalue       rvalue
      /     \      /     \
  lvalue   xvalue   prvalue
```

In practice, the key distinction is:

- **lvalue**: has a persistent identity (you can take its address). Example: named variables.
- **rvalue**: temporary, no persistent identity. Safe to steal resources from. Example: return values, literals, `std::move(x)`.

```cpp
int x = 42;        // x is an lvalue
int* p = &x;       // OK: can take address of lvalue

int&& r = 42;      // 42 is a prvalue (rvalue); r is an lvalue that binds to it
// int* q = &42;   // ERROR: can't take address of rvalue
```

---

## The Problem Move Semantics Solves

Before C++11, returning large objects from functions was either slow (deep copy) or awkward (output parameters, heap allocation with pointer return).

```cpp
// Pre-C++11: this copies the entire vector
std::vector<int> make_data() {
    std::vector<int> v(1000000);
    // fill v...
    return v;  // triggers copy constructor: O(n) allocation + memcpy
}
```

---

## Move Constructor + Move Assignment

A **move constructor** transfers ownership of resources from the source (which is then left in a valid but unspecified state). No deep copy, just pointer swaps.

```cpp
#include <iostream>
#include <utility>

class Buffer {
public:
    explicit Buffer(size_t n) 
        : size_(n), data_(new int[n]) {
        std::cout << "construct " << n << "\n";
    }

    // Copy constructor: deep copy
    Buffer(const Buffer& other) 
        : size_(other.size_), data_(new int[other.size_]) {
        std::copy(other.data_, other.data_ + size_, data_);
        std::cout << "copy\n";
    }

    // Move constructor: steal the pointer
    Buffer(Buffer&& other) noexcept
        : size_(other.size_), data_(other.data_) {
        other.size_ = 0;
        other.data_ = nullptr;   // leave source in valid state
        std::cout << "move\n";
    }

    // Move assignment
    Buffer& operator=(Buffer&& other) noexcept {
        if (this != &other) {
            delete[] data_;
            size_ = other.size_;
            data_ = other.data_;
            other.size_ = 0;
            other.data_ = nullptr;
        }
        return *this;
    }

    ~Buffer() { delete[] data_; }

private:
    size_t size_;
    int* data_;
};

int main() {
    Buffer a(1000);          // construct 1000
    Buffer b = std::move(a); // move (not copy)
    // a.data_ is now nullptr — don't use a after move
}
```

---

## `std::move`

`std::move` doesn't move anything. It's a **cast to rvalue reference** — it signals "I'm done with this, you can steal from it."

```cpp
template<typename T>
typename std::remove_reference<T>::type&& move(T&& t) noexcept {
    return static_cast<typename std::remove_reference<T>::type&&>(t);
}
```

```cpp
std::string s = "hello";
std::string t = std::move(s);  // t gets "hello", s is now empty (valid but unspecified)
// DO NOT use s after this without reassigning
```

---

## `std::forward` and Perfect Forwarding

In a template function, you often want to pass arguments to another function **preserving their value category** — lvalues as lvalues, rvalues as rvalues. This is **perfect forwarding**.

```cpp
#include <utility>

template<typename T>
void wrapper(T&& arg) {          // T&& is a "forwarding reference" (not rvalue ref)
    process(std::forward<T>(arg)); // forward preserves the original category
}
```

The magic is in **reference collapsing**: if `T` is deduced as `int&`, then `T&&` becomes `int& &&` which collapses to `int&`. If `T` is deduced as `int`, then `T&&` stays `int&&`.

```cpp
#include <iostream>
#include <utility>

void process(int& x)  { std::cout << "lvalue\n"; }
void process(int&& x) { std::cout << "rvalue\n"; }

template<typename T>
void wrap(T&& arg) {
    process(std::forward<T>(arg));
}

int main() {
    int x = 5;
    wrap(x);            // prints: lvalue
    wrap(42);           // prints: rvalue
    wrap(std::move(x)); // prints: rvalue
}
```

---

## When to Use `std::move` in Practice

```cpp
// 1. Return local variables (RVO usually handles this, but explicit move doesn't hurt)
std::vector<int> make_vec() {
    std::vector<int> v = {1, 2, 3};
    return v;  // NRVO kicks in; no need for std::move here
}

// 2. Pass sink arguments (function takes ownership)
void store(std::unique_ptr<Widget> p);  // takes ownership
auto w = std::make_unique<Widget>();
store(std::move(w));  // transfer ownership

// 3. Moving into data structures
std::vector<std::string> names;
std::string s = "expensive string";
names.push_back(std::move(s));  // avoids copy

// 4. Swap-style operations
void swap_buffers(Buffer& a, Buffer& b) {
    Buffer tmp = std::move(a);
    a = std::move(b);
    b = std::move(tmp);
}
```

---

## Return Value Optimization (RVO/NRVO)

The compiler often eliminates copies/moves entirely through **copy elision**:

```cpp
std::vector<int> make() {
    std::vector<int> v(100);
    return v;  // compiler constructs v directly in the caller's stack frame
}

auto result = make();  // zero copies, zero moves
```

C++17 mandates RVO in many cases (prvalue return). Don't pessimize this by writing `return std::move(v)` — it can actually disable RVO.

---

## Key Takeaways

- **lvalue** = has identity (addressable); **rvalue** = temporary (stealable)
- **Move constructor/assignment** transfers resources instead of copying: O(1) vs O(n)
- `std::move` is a cast, not an operation — it enables the move but doesn't perform it
- **Perfect forwarding** with `T&&` + `std::forward<T>` preserves value category through template layers
- Don't use an object after `std::move`-ing from it (leave it in a valid but unspecified state)
- RVO/NRVO eliminates copies at function return — don't `return std::move(local)`, it disables this

---

## Thought Questions

1. If `std::move` is just a cast, why does moving a `std::string` actually free the original's memory? Where does the actual "move" happen?

2. Consider `std::vector<std::string> v; v.push_back(s);` vs `v.push_back(std::move(s));`. The second is faster — but what if `push_back` throws? What is the state of `s` in each case?
