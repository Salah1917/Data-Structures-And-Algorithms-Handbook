# Stacks & Queues

> **Lesson 08 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — A **stack** is LIFO ("last in, first out"): inserts and removals both
> happen at one end. A **queue** is FIFO ("first in, first out"): you add at the
> back and remove from the front. Both give O(1) insertion/removal at their ends
> and underpin parsing, expression evaluation, recursion, BFS, and the monotonic
> stack/deque patterns.

## Table of Contents

- [1. Intuition](#1-intuition)
- [2. Visual Model](#2-visual-model)
- [3. Formal Definition](#3-formal-definition)
- [4. Core Operations](#4-core-operations)
- [5. Implementation (C++)](#5-implementation-c)
- [6. Complexity Analysis](#6-complexity-analysis)

---

## 1. Intuition

Two of the most physical metaphors in computer science:

- **Stack = a stack of plates.** You put a plate on top (push) and take the top one
  first (pop). The last plate in is the first plate out — **LIFO**.
- **Queue = a line at a checkout.** New people join at the **back** (enqueue); the
  person who waited longest is served **first** from the **front** (dequeue) — **FIFO**.

The one-word test: the **stack remembers the most recent thing**, so it is the home
of "undo the last step" logic (parentheses matching, document undo, expression
evaluation, recursion). The **queue preserves arrival order**, so it is the home of
"process things as they showed up" logic (task scheduling, BFS levels, buffering).

> [!NOTE]
> A stack or queue is an **abstract data type (ADT)**: defined by *behavior* (which
> operations you can call), not by *storage*. Many underlying containers can legally
> implement the same stack.

## 2. Visual Model

```mermaid
flowchart LR
    subgraph stack["STACK — LIFO"]
        direction TB
        c["'c' (top)"] --> b["'b'"] --> a["'a'"]
    end
    subgraph queue["QUEUE — FIFO"]
        direction TB
        q1["'b' (front)"] --> q2["'c'"] --> q3["'d'"]
    end
```

*Figure 1 — The only difference: *which end* you remove from.*

An array-backed stack stores elements left-to-right; `top` indexes the next free
slot, so `push` writes then increments. A naive array queue wastes space because its
`head` only moves forward — fix it by letting indices **wrap around** with `%`:

```mermaid
flowchart LR
    subgraph ring["Ring buffer, capacity 5 — head = 2, tail = 4"]
        direction LR
        r0["0 empty"] --- r1["1 empty"] --- r2["2 'x'"] --- r3["3 'y'"] --- r4["4 'z'"]
    end
    r1 -->|"head (dequeue side)"| r2
    r4 -.-> wrap["next slot = (tail + 1) % 5 = 0"]
    wrap --> r0
```

*Figure 2 — `tail` advances with `% capacity`, reusing slots 0 and 1.*

## 3. Formal Definition

**Stack (LIFO).** A collection with one exposed end, the **top**. `push` inserts at
the top, `pop` removes it, `top`/`peek` reads without removing.

**Queue (FIFO).** A collection with two exposed ends: **front** (oldest) and **back**
(newest). `enqueue` appends at the back, `dequeue` removes from the front, `front`
reads without removing.

**Useful invariants:**
- *Stack:* `top` tracks the next free slot (array) or the head node (linked); every
  `pop` must be preceded by a non-empty stack.
- *Circular queue:* `head` and `tail` advance with `(i + 1) % capacity`; `size == 0`
  means empty, `size == capacity` means full — "head touched tail" tells you nothing.
- *Monotonic stack:* values stay strictly ordered bottom to top, so each element is
  removed by its neighbors at most once — the source of O(n) total work.

## 4. Core Operations

### Stack

| Operation | Description | Array-backed | Linked-backed |
|-----------|-------------|--------------|---------------|
| `push(x)` | insert `x` at the top | O(1) | O(1) |
| `pop()` | remove the top element | O(1) | O(1) |
| `top()` | read the top element | O(1) | O(1) |
| `empty()` | test whether empty | O(1) | O(1) |
| `search(x)` | find `x` anywhere | O(n) | O(n) |

### Queue

| Operation | Description | Array (circular) | Linked |
|-----------|-------------|-----------------|--------|
| `enqueue(x)` | insert `x` at the back | O(1) | O(1) |
| `dequeue()` | remove the front element | O(1) | O(1) |
| `front()` | read the front element | O(1) | O(1) |
| `back()` | read the back element | O(1) | O(1) |
| `empty()` | test whether empty | O(1) | O(1) |
| `search(x)` | find `x` anywhere | O(n) | O(n) |

### Deque (double-ended queue)

| Operation | Description | Complexity |
|-----------|-------------|------------|
| `push_back` / `push_front` | insert at either end | O(1) |
| `pop_back` / `pop_front` | remove from either end | O(1) |
| `operator[]` | random access by index | O(1) |
| `front` / `back` | read either end | O(1) |

## 5. Implementation (C++)

### 5.1 Circular queue (array-backed, fixed capacity)

```cpp
#include <iostream>
#include <stdexcept>
#include <vector>

class CircularQueue {
public:
    explicit CircularQueue(std::size_t capacity)
        : buf_(capacity), head_(0), tail_(0), size_(0) {
        if (capacity == 0)
            throw std::invalid_argument("capacity must be > 0");
    }

    bool empty() const { return size_ == 0; }
    bool full()  const { return size_ == buf_.size(); }

    void enqueue(int value) {
        if (full()) throw std::overflow_error("queue is full");
        buf_[tail_] = value;
        tail_ = (tail_ + 1) % buf_.size();   // wrap: last slot -> slot 0
        ++size_;
    }

    int front() const {
        if (empty()) throw std::logic_error("front on empty queue");
        return buf_[head_];
    }

    void dequeue() {
        if (empty()) throw std::logic_error("dequeue on empty queue");
        head_ = (head_ + 1) % buf_.size();   // wrap around the ring
        --size_;
    }

private:
    std::vector<int> buf_;
    std::size_t head_ = 0;                   // index of the front element
    std::size_t tail_ = 0;                   // index where the next enqueue lands
    std::size_t size_ = 0;                   // distinguishes empty from full
};
```

A run of enqueues and dequeues on a capacity-4 queue prints `2 3 4 5`: the final inserts wrap `tail` from slot 3 back to slots 0 and 1 (Figure 2).

### 5.2 Linked stack & queue (linked-backed)

```cpp
#include <memory>
#include <stdexcept>

// A stack on a singly linked list; push/pop happen at the head.
template <typename T>
class LinkedStack {
    struct Node { T value; std::unique_ptr<Node> next; };

public:
    void push(const T& value) {
        top_ = std::make_unique<Node>(Node{value, std::move(top_)});
        ++size_;
    }
    void pop() {
        if (empty()) throw std::logic_error("pop on empty stack");
        top_ = std::move(top_->next);        // frees the old head
        --size_;
    }
    const T& top() const {
        if (empty()) throw std::logic_error("top on empty stack");
        return top_->value;
    }
    bool empty() const { return size_ == 0; }
    std::size_t size() const { return size_; }

private:
    std::unique_ptr<Node> top_ = nullptr;
    std::size_t size_ = 0;
};

// A FIFO queue on a singly linked list with head (front) and tail (back).
template <typename T>
class LinkedQueue {
    struct Node { T value; std::unique_ptr<Node> next; };

public:
    void enqueue(const T& value) {
        auto node = std::make_unique<Node>(Node{value, nullptr});
        Node* raw = node.get();              // tail_ borrows this pointer
        if (tail_) {
            tail_->next = std::move(node);   // append at the back
        } else {
            head_ = std::move(node);         // very first element
        }
        tail_ = raw;
        ++size_;
    }
    void dequeue() {
        if (empty()) throw std::logic_error("dequeue on empty queue");
        head_ = std::move(head_->next);      // frees the old front
        if (!head_) tail_ = nullptr;         // queue just became empty
        --size_;
    }
    const T& front() const {
        if (empty()) throw std::logic_error("front on empty queue");
        return head_->value;
    }
    bool empty() const { return size_ == 0; }
    std::size_t size() const { return size_; }

private:
    std::unique_ptr<Node> head_ = nullptr;   // front of the queue
    Node* tail_ = nullptr;                   // back of the queue (borrowed)
    std::size_t size_ = 0;
};
```

### 5.3 The standard containers

`std::stack<T>` and `std::queue<T>` are **adapters**: they wrap a container you
choose (default `std::deque<T>`) and expose only the LIFO/FIFO surface.

```cpp
#include <deque>
#include <iostream>
#include <queue>
#include <stack>
#include <vector>

int main() {
    std::stack<int> st;                      // adapts std::deque by default
    st.push(1); st.push(2);
    std::cout << st.top() << '\n';           // 2
    st.pop();

    std::queue<int> q;
    q.push(1); q.push(2);
    std::cout << q.front() << '\n';          // 1
    q.pop();

    // std::deque: O(1) push/pop at BOTH ends, plus O(1) random access.
    std::deque<int> dq;
    dq.push_back(10); dq.push_front(20);
    std::cout << dq[0] << ' ' << dq[1] << '\n';   // 20 10
    dq.pop_back(); dq.pop_front();

    // std::priority_queue: the LARGEST element leaves first.
    std::priority_queue<int> pq;
    pq.push(3); pq.push(7); pq.push(1);
    std::cout << pq.top() << '\n';           // 7
    pq.pop();
}
```

```csharp
// C# note — .NET ships Stack<T> and Queue<T>; there is no Deque<T>, so a deque is
// usually simulated with LinkedList<T>.
var stack = new Stack<int>();
stack.Push(2); stack.Push(5);
int top = stack.Peek();          // 5
stack.Pop();                     // removes the 5

var queue = new Queue<int>();
queue.Enqueue(3); queue.Enqueue(7);
int front = queue.Peek();        // 3
queue.Dequeue();                 // removes the 3

var deque = new LinkedList<int>();
deque.AddLast(1);                // enqueue at the back
deque.AddFirst(0);               // push at the front
int first = deque.First.Value;   // 0
```

## 6. Complexity Analysis

**The "one-index trick" is why everything is O(1).** An array-backed stack touches a
single slot at `top`; a circular queue touches only `head_` and `tail_`; a linked
implementation touches only end nodes. None scans the bulk of the data. Searching,
by contrast, must visit every element → O(n).

- **Amortization.** `std::vector<T>` grows geometrically (see
  [Complexity Analysis](../02-complexity-analysis/README.md)), so `push` on a vector-backed
  stack is **O(1) amortized**: an occasional resize costs O(n), but averages out
  across a long sequence. `std::deque` gives O(1) amortized at both ends by
  allocating blocks.
- **Space.** Every container holds O(n) for `n` elements. A non-wrapping
  hand-rolled queue wastes ever more empty slots as `head` climbs.
- **The monotonic pattern's magic.** A strictly-ordered stack lets each element be
  pushed once and popped once, so many "obviously O(n²)" problems finish in O(n) —
  more in [Practice — Common Patterns](practice.md#2-common-patterns).

---

> **Next:** [Practice — Stacks & Queues](practice.md)
