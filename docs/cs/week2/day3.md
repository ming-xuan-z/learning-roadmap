# Day 3: Lambdas + std::function

Lambdas are anonymous function objects. Combined with `std::function`, higher-order algorithms, and closures, they enable expressive functional-style C++ that's still fast when used correctly.

---

## Lambda Syntax

```
[ capture-list ] ( parameters ) -> return-type { body }
```

The capture list and return type are optional:

```cpp
auto add = [](int a, int b) { return a + b; };
std::cout << add(3, 4) << "\n";  // 7
```

A lambda creates an anonymous struct (the **closure type**) with an `operator()`. The compiler generates something like:

```cpp
// What the compiler sees for: auto sq = [](int x) { return x * x; };
struct __lambda_1 {
    int operator()(int x) const { return x * x; }
};
auto sq = __lambda_1{};
```

---

## Capture Modes

The capture list specifies which local variables the lambda can access:

```cpp
int x = 10, y = 20;

auto f1 = []()          { /* can't access x or y */ };
auto f2 = [x]()         { return x; };          // capture x by copy
auto f3 = [&x]()        { x++; };               // capture x by reference
auto f4 = [=]()         { return x + y; };      // capture all by copy
auto f5 = [&]()         { x++; y++; };          // capture all by reference
auto f6 = [=, &x]()     { x++; return y; };     // y by copy, x by ref
auto f7 = [x, &y]()     { return x + y; };      // x by copy, y by ref
```

**Critical**: capturing by reference creates a dangling reference if the lambda outlives the captured variable:

```cpp
std::function<int()> make_adder() {
    int n = 42;
    return [&n]() { return n; };  // DANGER: n is on the stack, gone after return
}

std::function<int()> make_adder_safe() {
    int n = 42;
    return [n]() { return n; };   // OK: n copied into the closure
}
```

**C++14 generalized capture**: move a value into the closure:

```cpp
auto ptr = std::make_unique<Widget>(1);
auto f = [p = std::move(ptr)]() {
    // p owns the Widget
    return p->id;
};
// ptr is now null
```

---

## Mutable Lambdas

By default, copies captured by value are `const` inside the lambda. Use `mutable` to modify them:

```cpp
int count = 0;
auto counter = [count]() mutable {
    return ++count;   // modifies the lambda's own copy, not the original
};
std::cout << counter() << "\n"; // 1
std::cout << counter() << "\n"; // 2
std::cout << count    << "\n"; // 0 — original unchanged
```

---

## Lambdas with STL Algorithms

The canonical use case: replacing verbose function objects.

```cpp
#include <algorithm>
#include <vector>

std::vector<int> v = {5, 2, 8, 1, 9, 3};

// Sort descending
std::sort(v.begin(), v.end(), [](int a, int b) { return a > b; });

// Filter + transform
std::vector<int> evens;
std::copy_if(v.begin(), v.end(), std::back_inserter(evens),
             [](int x) { return x % 2 == 0; });

// Accumulate with custom op
int product = std::accumulate(v.begin(), v.end(), 1,
                              [](int acc, int x) { return acc * x; });

// Find first element matching predicate
auto threshold = 7;
auto it = std::find_if(v.begin(), v.end(),
                       [threshold](int x) { return x > threshold; });
```

---

## Generic Lambdas (C++14)

Use `auto` parameters for polymorphic lambdas:

```cpp
auto print = [](auto x) { std::cout << x << "\n"; };
print(42);        // int
print(3.14);      // double
print("hello");   // const char*

// Generic comparator
auto less_by_abs = [](auto a, auto b) { return std::abs(a) < std::abs(b); };
```

Under the hood, each unique call type instantiates a separate `operator()` template — same as a regular template.

---

## `std::function` — Type Erasure for Callables

`std::function<R(Args...)>` can hold any callable with the right signature: lambdas, function pointers, `std::bind` results, or functor objects.

```cpp
#include <functional>

std::function<int(int, int)> op;

op = [](int a, int b) { return a + b; };
std::cout << op(3, 4) << "\n";  // 7

op = std::multiplies<int>{};
std::cout << op(3, 4) << "\n";  // 12

int (*fp)(int, int) = [](int a, int b) { return a - b; };
op = fp;
std::cout << op(3, 4) << "\n";  // -1
```

**The cost of type erasure**: `std::function` uses type erasure internally — typically a vtable or a small buffer optimization with a potential heap allocation for large callables. It's not free:

```cpp
// Fast: direct call, compiler can inline
auto f = [](int x) { return x * 2; };
auto result = f(5);

// Slower: virtual dispatch through type-erased wrapper
std::function<int(int)> g = [](int x) { return x * 2; };
auto result2 = g(5);
```

Use `std::function` for storing heterogeneous callables (e.g., callback maps, event systems). Don't use it in hot loops where the call overhead matters.

---

## `std::bind` vs Lambdas

`std::bind` was the pre-C++11 way to partially apply functions. Lambdas are almost always clearer:

```cpp
void log(int level, const std::string& msg);

// std::bind approach (verbose, hard to read)
auto warn = std::bind(log, 2, std::placeholders::_1);

// Lambda approach (clear)
auto warn = [](const std::string& msg) { log(2, msg); };
```

Prefer lambdas. `std::bind` has subtle interaction with overloads and perfect forwarding.

---

## Practical Patterns

**Callback registration**:

```cpp
class EventBus {
    std::unordered_map<std::string, std::vector<std::function<void(int)>>> handlers_;
public:
    void subscribe(const std::string& event, std::function<void(int)> cb) {
        handlers_[event].push_back(std::move(cb));
    }
    void publish(const std::string& event, int data) {
        for (auto& cb : handlers_[event]) cb(data);
    }
};
```

**Deferred execution**:

```cpp
// RAII guard that runs a callback on scope exit
struct ScopeExit {
    std::function<void()> fn;
    ~ScopeExit() { if (fn) fn(); }
};

void risky_operation() {
    ScopeExit guard{[]{ cleanup(); }};
    // ... if we throw, cleanup() still runs
}
```

**Strategy pattern without inheritance**:

```cpp
struct PricingEngine {
    std::function<double(double, double)> model;
    
    double price(double S, double K) { return model(S, K); }
};

PricingEngine bs_engine{[](double S, double K) { return bs_formula(S, K); }};
PricingEngine mc_engine{[&sim](double S, double K) { return sim.price(S, K); }};
```

---

## Key Takeaways

- Lambdas are anonymous closures — syntactic sugar for a compiler-generated struct with `operator()`
- Capture by value (`[x]`) copies; capture by reference (`[&x]`) can dangle if lambda outlives scope
- `mutable` lets lambdas modify their value-captured copies without affecting the original
- Generic lambdas with `auto` parameters are template `operator()` under the hood
- `std::function` provides type erasure at a cost: avoid in hot paths, use for callbacks/event systems
- Prefer lambdas over `std::bind` — clearer, better with overloads, better optimized

---

## Thought Questions

1. A lambda that captures by value and a lambda that captures nothing have different closure types. Why can a captureless lambda be implicitly converted to a function pointer, but a capturing lambda cannot?

2. You're building a callback system that fires thousands of events per second. You benchmarked `std::function` and found it's adding measurable latency. What are your alternatives, and what are the trade-offs of each?
