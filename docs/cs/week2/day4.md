# Day 4: RAII + Rule of Five

RAII (Resource Acquisition Is Initialization) is the foundational C++ idiom for resource management. The Rule of Five formalizes what you need to implement when your class manages a resource. Together, they make resource leaks and double-frees structurally impossible.

---

## RAII: The Core Idea

Bind a resource's lifetime to a C++ object's lifetime. Acquire the resource in the constructor; release it in the destructor. The language guarantees destructors run when objects go out of scope — even if an exception is thrown.

```cpp
// Without RAII: error-prone
void bad() {
    std::mutex* mtx = new std::mutex();
    mtx->lock();
    do_work();  // if this throws, mutex is never unlocked, memory is leaked
    mtx->unlock();
    delete mtx;
}

// With RAII: exception-safe by construction
void good() {
    std::lock_guard<std::mutex> lock(mtx);  // acquires on construction
    do_work();  // throw? Destructor runs, mutex released
}                // scope exit: lock destructor runs, mutex released
```

The insight: C++ guarantees stack unwinding during exceptions. Objects on the stack get their destructors called in reverse order of construction. RAII exploits this to make cleanup automatic.

---

## The Special Member Functions

C++ classes have six special member functions the compiler can generate:

1. Default constructor: `Foo()`
2. Copy constructor: `Foo(const Foo&)`
3. Copy assignment operator: `Foo& operator=(const Foo&)`
4. Move constructor: `Foo(Foo&&)`
5. Move assignment operator: `Foo& operator=(Foo&&)`
6. Destructor: `~Foo()`

The compiler generates them for you under certain conditions. The **Rule of Five** says: if you define any of (2)-(6), you probably need to define all five.

---

## Rule of Five in Practice

```cpp
#include <cstring>
#include <utility>
#include <stdexcept>

class StringBuffer {
public:
    // 1. Constructor
    explicit StringBuffer(const char* s = "") {
        size_ = std::strlen(s);
        data_ = new char[size_ + 1];
        std::memcpy(data_, s, size_ + 1);
    }

    // 2. Destructor
    ~StringBuffer() {
        delete[] data_;
    }

    // 3. Copy constructor (deep copy)
    StringBuffer(const StringBuffer& other)
        : size_(other.size_), data_(new char[other.size_ + 1]) {
        std::memcpy(data_, other.data_, size_ + 1);
    }

    // 4. Copy assignment (deep copy, handle self-assignment)
    StringBuffer& operator=(const StringBuffer& other) {
        if (this == &other) return *this;       // self-assignment guard
        
        char* new_data = new char[other.size_ + 1];  // allocate first
        std::memcpy(new_data, other.data_, other.size_ + 1);
        
        delete[] data_;                          // release old resource
        data_ = new_data;
        size_ = other.size_;
        return *this;
    }

    // 5. Move constructor (steal the resource)
    StringBuffer(StringBuffer&& other) noexcept
        : size_(other.size_), data_(other.data_) {
        other.size_ = 0;
        other.data_ = nullptr;
    }

    // 6. Move assignment (steal, release old resource)
    StringBuffer& operator=(StringBuffer&& other) noexcept {
        if (this == &other) return *this;
        
        delete[] data_;
        data_ = other.data_;
        size_ = other.size_;
        other.data_ = nullptr;
        other.size_ = 0;
        return *this;
    }

    size_t size() const { return size_; }
    const char* data() const { return data_; }

private:
    size_t size_;
    char* data_;
};
```

---

## Copy-and-Swap Idiom

An elegant alternative to separate copy + move assignments. Self-assignment safe, exception safe, and DRY:

```cpp
class StringBuffer {
public:
    // ... constructors and destructor same as before ...

    // Copy constructor: delegate to existing constructor
    StringBuffer(const StringBuffer& other) : StringBuffer(other.data_) {}

    // Move constructor: steal
    StringBuffer(StringBuffer&& other) noexcept
        : size_(0), data_(nullptr) {
        swap(*this, other);
    }

    // Single assignment operator handles both copy and move
    StringBuffer& operator=(StringBuffer other) noexcept {
        // 'other' is a copy (if called with lvalue) or a move (if called with rvalue)
        swap(*this, other);
        return *this;
    }

    friend void swap(StringBuffer& a, StringBuffer& b) noexcept {
        using std::swap;
        swap(a.size_, b.size_);
        swap(a.data_, b.data_);
    }
};
```

The trick: `operator=` takes the parameter by value — the compiler applies either copy or move construction depending on what was passed. Then we just swap and let the old resource be destroyed with `other`.

---

## `= default` and `= delete`

```cpp
class NonCopyable {
public:
    NonCopyable() = default;
    ~NonCopyable() = default;
    
    NonCopyable(const NonCopyable&) = delete;
    NonCopyable& operator=(const NonCopyable&) = delete;
    
    // Still movable
    NonCopyable(NonCopyable&&) = default;
    NonCopyable& operator=(NonCopyable&&) = default;
};

class Singleton {
public:
    static Singleton& instance() {
        static Singleton inst;
        return inst;
    }
    
    Singleton(const Singleton&) = delete;
    Singleton& operator=(const Singleton&) = delete;
    Singleton(Singleton&&) = delete;
    Singleton& operator=(Singleton&&) = delete;
    
private:
    Singleton() = default;
};
```

---

## RAII Wrappers for Common Resources

```cpp
// RAII mutex lock
class MutexLock {
    std::mutex& mtx_;
public:
    explicit MutexLock(std::mutex& m) : mtx_(m) { mtx_.lock(); }
    ~MutexLock() { mtx_.unlock(); }
    MutexLock(const MutexLock&) = delete;
    MutexLock& operator=(const MutexLock&) = delete;
};

// RAII file handle
class FileHandle {
    FILE* file_;
public:
    explicit FileHandle(const char* path, const char* mode)
        : file_(fopen(path, mode)) {
        if (!file_) throw std::runtime_error("failed to open file");
    }
    ~FileHandle() { if (file_) fclose(file_); }
    FileHandle(const FileHandle&) = delete;
    FileHandle& operator=(const FileHandle&) = delete;
    
    // Move is fine
    FileHandle(FileHandle&& other) noexcept : file_(other.file_) {
        other.file_ = nullptr;
    }
    
    FILE* get() const { return file_; }
};

// Usage
void read_data(const char* path) {
    FileHandle f(path, "rb");
    // read from f.get()...
} // f's destructor closes the file, even if we throw
```

---

## `noexcept` on Move Operations

Move constructors and move assignment operators should be `noexcept` when possible. This is critical for performance:

- `std::vector::push_back` needs to grow. It can only use the move constructor to migrate elements if it's `noexcept` — otherwise it falls back to copy (because a throwing move would leave the vector in an inconsistent state).
- Check with `std::is_nothrow_move_constructible<T>::value`.

```cpp
// Without noexcept: vector will copy elements on resize, not move
MyClass(MyClass&&) { /* ... */ }

// With noexcept: vector will use the move constructor on resize
MyClass(MyClass&&) noexcept { /* ... */ }
```

---

## Key Takeaways

- **RAII**: acquire in constructor, release in destructor — makes cleanup automatic and exception-safe
- **Rule of Five**: if you define destructor, copy constructor, copy assignment, move constructor, or move assignment, you probably need all five
- **Copy constructor/assignment**: deep copy — both objects own independent resources after
- **Move constructor/assignment**: steal resources — source left in valid but empty state; mark `noexcept`
- **`= delete`**: prevent the operation at the type level (enforce non-copyability, non-movability)
- **Copy-and-swap**: elegant idiom for exception-safe assignment — takes argument by value, swaps internals
- Mark move operations `noexcept` — `std::vector` and other containers use this to optimize reallocation

---

## Thought Questions

1. In the copy-and-swap assignment operator, why does it help that the parameter is taken by value rather than by reference? Trace what happens when you assign an lvalue vs an rvalue using this idiom.

2. You write a class that wraps a network socket. What special member functions should it have? Which ones should be deleted, and which should use move semantics? What should the move-from state be?
