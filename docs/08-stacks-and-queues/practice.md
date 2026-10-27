# Stacks & Queues — Practice

> **Lesson 08 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [1. Warm-Up Questions](#1-warm-up-questions)
- [2. Common Patterns](#2-common-patterns)
- [3. Worked Examples](#3-worked-examples)
- [4. Complexity Review](#4-complexity-review)
- [5. Common Mistakes](#5-common-mistakes)
- [6. Interview Questions](#6-interview-questions)
- [7. Key Takeaways](#7-key-takeaways)
- [8. Practice Problems](#8-practice-problems)
- [9. Further Reading](#9-further-reading)

---

## 1. Warm-Up Questions

Answer these before you start — each one is a habit you will reuse all lesson.

1. In one word, what does a **stack** remember, and what does a **queue** preserve?
2. Why does an array-backed queue need to **wrap indices with `%`**?
3. Why is `push` on a vector-backed stack described as **O(1) amortized** rather
   than O(1) worst case?
4. In a monotonic stack, why is each element **pushed and popped at most once**?

## 2. Common Patterns

### 2.1 When to reach for a stack

| Scenario | Why a stack |
|----------|-------------|
| Balanced/nested delimiters | the most recent opener must match the current closer |
| Undo/redo, back button | remember the *most recent* state |
| Function calls (recursion) | each call resumes where the caller left off — the *call stack* |
| Infix → postfix, postfix evaluation | operators wait for their operands (see 2.4) |
| Monotonic questions (next greater, …) | maintain a cleaned, ordered history (see 2.3) |
| DFS / backtracking | go deep, then return to inspect alternatives |

### 2.2 When to reach for a queue

| Scenario | Why a queue |
|----------|-------------|
| BFS over a graph | visit neighbors in arrival order, level by level (see [Graph Representation & Traversal](../17-graph-representation-and-traversal/README.md)) |
| Task scheduling / buffers | process jobs in the order they arrived |
| Fair sharing | oldest request gets served first |
| Sliding-window maxima | keep "the last `k` arrivals" with a deque (see 2.5) |

### 2.3 Monotonic stack

A **monotonic stack** keeps its elements strictly increasing or strictly decreasing
bottom to top. Before you `push`, you `pop` everything that violates the invariant:

```mermaid
flowchart LR
    subgraph before["Before a[i] = 6"]
        direction TB
        t8["8 (top)"] --> t7["7"] --> t5["5"] --> t3["3"]
    end
    subgraph after["Pop 5, 3 (both smaller), then push 6"]
        direction TB
        n6["6 (top)"] --> n7["7"] --> n8["8"]
    end
```

*Figure 3 — Maintaining a strictly-decreasing stack: `while (top < a[i]) pop`. Each
element is popped exactly once, so the whole pass is O(n).*

The same pattern solves a family of problems:

- **Next greater / smaller element.** Walk left to right; while `top` is smaller
  than `a[i]`, `a[i]` is that element's *next greater* — record and pop (Example 2).
  "Next smaller" is the mirror with `>`.
- **Daily temperatures** (LeetCode 739). Identical, but store the *index gap* in
  days instead of the value: `result[st.top()] = i - st.top()`.
- **Next greater element II** (LeetCode 503). Read `a[i % n]` so the circular
  wrap-around is handled for free.
- **Largest rectangle in a histogram** (LeetCode 84). Heights stay increasing on the
  stack; when a shorter bar arrives, every taller bar is "closed" and its rectangle
  width finalized. A sentinel height `0` at the end flushes the stack. Each bar is
  pushed and popped once, so despite two nested-looking loops it is **O(n)**.

### 2.4 Expression evaluation via a stack

Infix `(3 + 4) × 2` needs parentheses and precedence; postfix `3 4 + 2 ×` needs
neither, and evaluation is one clean pass: a number is pushed, an operator pops its
two operands and pushes the result.

```mermaid
flowchart LR
    A["'5' → push"] --> B["'3' → push"]
    B --> C["'+' → pop 3, 5 → push 8"]
    C --> D["'2' → push"]
    D --> E["'*' → pop 2, 8 → push 16"]
```

*Figure 4 — Evaluating `5 3 + 2 *`: the stack collapses two operands per operator.*

**Infix → postfix (shunting yard):** operands go straight to the output; operators
park on a stack. Pop an operator before pushing a new one when the new one has
*lower or equal* precedence; `(` is pushed and `)` pops up to the matching `(`.

```cpp
// Evaluate a single-digit postfix expression, e.g. "53+2*" -> 16.
std::stack<int> st;
for (char c : "53+2*") {
    if (c >= '0' && c <= '9') {
        st.push(c - '0');
    } else {
        int rhs = st.top(); st.pop();
        int lhs = st.top(); st.pop();
        if (c == '+') st.push(lhs + rhs);
        else if (c == '-') st.push(lhs - rhs);
        else if (c == '*') st.push(lhs * rhs);
        else st.push(lhs / rhs);
    }
}
// st.top() == 16
```

### 2.5 Monotonic deque — sliding window maximum

A **monotonic deque** keeps values strictly decreasing from front to back while a
window of size `k` slides. Each step: drop elements that left the window (front),
discard anything the new element dominates (back), then the front is the maximum.
Each element enters and leaves once → O(n) total, independent of the window size.

```mermaid
flowchart LR
    subgraph win["Window (k = 3): indices 1..3"]
        direction LR
        a["3"] --- b["-1"] --- c["-3"]
    end
    subgraph mono["Monotonic decreasing deque"]
        direction LR
        m["3 (front = max)"] --- n["-1"]
    end
    a --> m
```

*Figure 5 — The deque trims dominated values at the back; the front is always the
window's maximum.*

## 3. Worked Examples

### Example 1 — Balanced parentheses

1. **Problem:** Given a string of `()[]{}`, decide whether every opener has a
   matching closer of the same kind, correctly nested: `"{[()]}"` valid,
   `"{[(])}"` invalid.
2. **Intuition:** The most recent unmatched opener is the only one that can close
   right now — the "most recent wins" stack scenario.
3. **Approach:** Scan once. Openers push; on a closer, the top must match (then pop),
   else invalid. Valid iff the stack is empty at the end.
4. **Solution:**
   ```cpp
   #include <iostream>
   #include <stack>
   #include <string>

   bool isBalanced(const std::string& s) {
       std::stack<char> st;
       for (char c : s) {
           if (c == '(' || c == '[' || c == '{') {
               st.push(c);
           } else {
               if (st.empty()) return false;          // closer without opener
               char open = st.top();
               st.pop();
               bool match = (open == '(' && c == ')') ||
                            (open == '[' && c == ']') ||
                            (open == '{' && c == '}');
               if (!match) return false;              // wrong kind of closer
           }
       }
       return st.empty();                             // every opener closed
   }

   int main() {
       std::cout << std::boolalpha
                 << isBalanced("{[()]}") << '\n'      // true
                 << isBalanced("{[(])}") << '\n'      // false
                 << isBalanced("(()")    << '\n';     // false
   }
   ```
5. **Complexity:** O(n) time — each character pushed/popped at most once; O(n) space.
6. **Edge cases:** empty string (valid); lone closer `")"` (invalid); trailing
   openers `"((("` (invalid); wrong-kind closers.

### Example 2 — Next greater element (monotonic stack)

1. **Problem:** For each element find the first value to its right that is larger,
   else `-1`: `[4, 5, 2, 25]` → `[5, 25, 25, -1]`.
2. **Intuition:** Numbers sit on the stack *while they wait to be answered*; a new
   arriving value answers every smaller number still waiting.
3. **Approach:** Keep a stack of indices whose values strictly decrease bottom to
   top (Figure 3). For each `a[i]`, pop every index with a smaller value and record
   `a[i]`; then push `i`. Untouched indices keep `-1`.
4. **Solution:**
   ```cpp
   #include <iostream>
   #include <stack>
   #include <vector>

   std::vector<int> nextGreater(const std::vector<int>& a) {
       std::vector<int> result(a.size(), -1);
       std::stack<int> st;                            // indices awaiting an answer
       for (int i = 0; i < static_cast<int>(a.size()); ++i) {
           while (!st.empty() && a[st.top()] < a[i]) {
               result[st.top()] = a[i];               // found it
               st.pop();
           }
           st.push(i);
       }
       return result;                                 // leftovers keep -1
   }

   int main() {
       std::vector<int> input{4, 5, 2, 25};
       for (int x : nextGreater(input))
           std::cout << x << ' ';                     // 5 25 25 -1
       std::cout << '\n';
   }
   ```
5. **Complexity:** O(n) time (each index pushed and popped once), O(n) space. The
   naive nested loop is O(n²); the monotonic invariant collapses it.
6. **Edge cases:** empty and single-element arrays; decreasing input (all `-1`);
   duplicates — strict `<` means equals do not pop.
7. **Variant (daily temperatures):** store `i - st.top()` instead of the value.

### Example 3 — Implement a queue using two stacks

1. **Problem:** Build a FIFO queue using only LIFO stacks.
2. **Intuition:** Reversing a stack reverses its contents. Dedicate stack `in` to
   `push`; lazily pour everything into stack `out` only when a `pop`/`front` is
   needed — the transfer flips order so `out.top()` is the oldest element.
3. **Approach:** `push` always goes to `in`. On `pop`/`front`, if `out` is empty,
   transfer everything (amortized O(1)), then use `out.top()`.

   ```mermaid
   flowchart LR
       subgraph in["stack 'in'  (newest on top)"]
           direction TB
           ia["'a' (bottom)"] --> ib["'b'"] --> ic["'c' (top)"]
       end
       subgraph out["stack 'out'  (oldest on top)"]
           direction TB
           oa["'a' (top)"] --> ob["'b'"] --> oc["'c' (bottom)"]
       end
       in -->|"pour 'in' into 'out'"| out
       out -->|"front = 'a'"| res["dequeue → 'a'"]
   ```

   *Figure 6 — Pouring `in` into `out` reverses once, and the front appears on top.*

4. **Solution:**
   ```cpp
   #include <iostream>
   #include <stdexcept>
   #include <stack>

   template <typename T>
   class QueueByTwoStacks {
   public:
       void push(const T& value) { in_.push(value); }

       void pop() {
           if (empty()) throw std::logic_error("pop on empty queue");
           ensureOut();
           out_.pop();
       }

       const T& front() {
           if (empty()) throw std::logic_error("front on empty queue");
           ensureOut();
           return out_.top();
       }

       bool empty() const { return in_.empty() && out_.empty(); }

   private:
       void ensureOut() {
           if (out_.empty()) {
               while (!in_.empty()) {
                   out_.push(in_.top());
                   in_.pop();
               }
           }
       }

       std::stack<T> in_;       // newest elements
       std::stack<T> out_;      // oldest elements, reversed
   };

   int main() {
       QueueByTwoStacks<int> q;
       q.push(1); q.push(2);
       std::cout << q.front() << '\n';    // 1 (no transfer yet)
       q.push(3);
       q.pop();                           // transfer happens here
       q.pop();
       std::cout << q.front() << '\n';    // 3
   }
   ```
5. **Complexity:** O(1) amortized per operation — each element is pushed into `in`,
   moved to `out`, and popped once; the occasional O(n) flip is absorbed. A single
   worst-case `pop` is O(n).
6. **Edge cases:** `pop`/`front` on an empty queue (throw); interleaved pushes and
   pops that repeatedly empty and refill `out`. The mirror question — a *stack from
   two queues* — keeps `q1` as the body and cycles elements through `q2` on push.

## 4. Complexity Review

Use this table to sanity-check every implementation you write: the O(1) entries all
come from touching only an *end*, never the bulk of the data.

| Structure / Pattern | Operation | Time | Space |
|---------------------|-----------|------|-------|
| Stack (array or linked) | push / pop / top | O(1) | O(n) |
| Queue (circular or linked) | enqueue / dequeue / front | O(1) | O(n) |
| `std::stack<T>` / `std::queue<T>` | as above (adapters) | O(1) | O(n) |
| `std::deque<T>` | push/pop at ends, `operator[]` | O(1) | O(n) |
| `std::priority_queue<T>` | `top` | O(1) | O(n) |
| `std::priority_queue<T>` | `push` / `pop` | O(log n) | O(n) |
| Monotonic stack — next greater | one pass | O(n) | O(n) |
| Monotonic deque — sliding max | one pass | O(n) | O(k) |
| Balanced parentheses | one pass | O(n) | O(n) |
| Queue from two stacks | per-op amortized | O(1) amortized | O(n) |
| Search in a stack/queue | linear scan | O(n) | O(1) |

## 5. Common Mistakes

> [!WARNING]
> **Mistake 1 — `pop`/`top`/`dequeue`/`front` on an empty container.**
> The #1 crash and a favorite interview trap. Check `empty()` first (or catch the
> exception); when tracing, *always* ask "is anything actually on the stack?".

> [!WARNING]
> **Mistake 2 — Circular-queue off-by-one.** Forgetting `% capacity` on `head` or
> `tail` breaks the ring. Equally common: letting `head == tail` mean both "empty"
> and "full" — keep an explicit `size_` counter (5.1) to tell them apart.

> [!WARNING]
> **Mistake 3 — Stack overflow (the real one).** Deep recursion piles frames onto
> the *call* stack; unbounded recursion (naive `fib(40)`, a degenerate tree walk)
> crashes before finishing. In iterative code, a loop that reads `front()` without
> the simultaneous `pop()` is the queue sibling of the same bug.

> [!WARNING]
> **Mistake 4 — Breaking the monotonic invariant with `<=` vs `<`.** The wrong
> strictness keeps duplicate values alive (blowing up to O(n²)) or collapses the
> invariant. Decide the tie policy *before* writing the `while` condition.

## 6. Interview Questions

- **Q.** A stack and a queue both add in O(1). What actually differs? **A.** *Which
  end* you remove from — stack removes the newest (top), queue the oldest (front).
- **Q.** Detect balanced parentheses. **A.** Push openers; on a closer, verify the
  top matches and pop. Valid iff the stack is empty at the end.
- **Q.** Why is the monotonic-stack next-greater solution O(n), not O(n²)? **A.**
  Each element is pushed once and popped once: O(1) total work per element.
- **Q.** Implement a queue from two stacks. **A.** Push into `in`; on the first pop,
  transfer everything to `out` (reversing order), then pop `out.top()` — amortized
  O(1), worst-case single pop O(n).
- **Q.** Max of every `k`-size window in O(n)? **A.** Monotonic deque: drop dominated
  values from the back, expired indices from the front — the front is the max.
- **Q.** `std::stack<T>` vs `std::vector<T>`? **A.** `std::stack` is an adapter that
  hides everything but the LIFO surface; a vector allows indexing and mid-insertion
  — usually too much freedom for a "true" stack.

## 7. Key Takeaways

- A **stack solves "most recent wins"**; a **queue solves "first-arrived wins"**.
  Pick by the *order of service* the problem demands.
- `push`/`pop`/`top` and `enqueue`/`dequeue`/`front` are **O(1)** in both
  array-backed and linked-backed forms.
- An array-backed queue must **wrap indices with `%`** (circular buffer) and track
  an explicit `size` so "empty" and "full" never collide.
- **Monotonic stack/deque** turn O(n²)-looking problems into **O(n)** because each
  element is "killed" at most once — learn the invariant cold.
- `std::stack`/`std::queue` are **adapters**; `std::deque` gives O(1) at both ends;
  `std::priority_queue` is O(log n) per push/pop (details in
  [Heaps & Priority Queues](../14-heaps-and-priority-queues/README.md)).
- Recognize the family: balanced brackets, expression evaluation, undo/redo, call
  stacks, BFS, and every "next greater / nearest smaller / sliding best" question.

## 8. Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) | Easy | Stack matching |
| 2 | [Min Stack](https://leetcode.com/problems/min-stack/) | Easy | Auxiliary (monotonic) stack |
| 3 | [Implement Queue using Stacks](https://leetcode.com/problems/implement-queue-using-stacks/) | Easy | Two-stack transfer |
| 4 | [Next Greater Element I](https://leetcode.com/problems/next-greater-element-i/) | Easy | Monotonic stack |
| 5 | [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) | Medium | Monotonic stack (index gap) |
| 6 | [Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) | Medium | Postfix evaluation |
| 7 | [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) | Hard | Monotonic deque |
| 8 | [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/) | Hard | Monotonic stack |
| 9 | [Implement Stack using Queues](https://leetcode.com/problems/implement-stack-using-queues/) | Easy | The reverse construction |

## 9. Further Reading

- [cppreference — `std::stack`](https://en.cppreference.com/w/cpp/container/stack)
- [cppreference — `std::queue`](https://en.cppreference.com/w/cpp/container/queue)
- [cppreference — `std::deque`](https://en.cppreference.com/w/cpp/container/deque)
- [cppreference — `std::priority_queue`](https://en.cppreference.com/w/cpp/container/priority_queue)
- [Wikipedia — Stack (abstract data type)](https://en.wikipedia.org/wiki/Stack_(abstract_data_type))
- [Wikipedia — Queue (abstract data type)](https://en.wikipedia.org/wiki/Queue_(abstract_data_type))
- [Wikipedia — Circular buffer](https://en.wikipedia.org/wiki/Circular_buffer)
- CLRS, *Introduction to Algorithms*, Chapter 10 — Elementary Data Structures.
- Sedgewick & Wayne, *Algorithms*, Section 1.3 — Bags, Queues, and Stacks.

---

> **Next:** [Lesson 09 — Hashing & Collisions](../09-hashing-and-collisions/README.md)
