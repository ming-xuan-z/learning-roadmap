# Week 1: Modern C++ (Phase 2)

**Duration**: 5 days
**Goal**: Master the C++11/14/17 features that show up constantly in systems code — not as a checklist, but with genuine mechanical understanding.

## Schedule

| Day | Topic | Core Concepts |
|-----|-------|---------------|
| [Day 1](day1.md) | Move Semantics | lvalues/rvalues, `std::move`, perfect forwarding |
| [Day 2](day2.md) | Smart Pointers | `unique_ptr`, `shared_ptr`, `weak_ptr`, ownership |
| [Day 3](day3.md) | Lambdas + `std::function` | captures, closures, type erasure, `std::bind` |
| [Day 4](day4.md) | RAII + Rule of Five | destructors, copy/move special members, `= delete` |
| [Day 5](day5.md) | Practice Problems | integration, debugging, design questions |

## Key Mental Models

**Ownership is everything**. Every C++ object has an owner. Smart pointers make ownership explicit in the type system. Move semantics let you transfer ownership cheaply.

**Value categories determine what operations are valid**. An expression is either an lvalue (has identity, potentially movable) or an rvalue (no identity, safe to steal from). Understanding this unlocks `std::move` and `std::forward`.

**RAII is the C++ answer to resource management**. Wrap every resource — memory, file handles, locks, network connections — in an object whose destructor releases it. Then let scope do the cleanup automatically.

## Prerequisites

- Comfortable with C (pointers, structs, manual memory management)
- Basic familiarity with C++ classes and templates
- Know what a constructor and destructor are

## Build Setup

All examples compile with:

```bash
g++ -std=c++17 -O2 -Wall -Wextra -o example example.cpp
```

Or with clang:

```bash
clang++ -std=c++17 -O2 -Wall -Wextra -o example example.cpp
```

Use `-fsanitize=address,undefined` during development to catch memory errors.
