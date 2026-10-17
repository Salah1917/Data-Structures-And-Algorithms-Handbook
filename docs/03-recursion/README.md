# Recursion

> **Lesson 03 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — **Recursion** solves a problem by calling itself on a *smaller* input
> until it reaches a **base case** that can be answered directly. A recursive
> definition is well-founded when every call moves strictly toward that base case;
> miss it and you get infinite recursion.

## Table of Contents

- [1. Intuition](#1-intuition)
- [2. Visual Model](#2-visual-model)
- [3. Formal Definition](#3-formal-definition)
- [4. The Call Stack & Memory](#4-the-call-stack--memory)
- [5. Recursion Trees](#5-recursion-trees)
- [6. Tail Recursion & Mutual Recursion](#6-tail-recursion--mutual-recursion)
- [7. Divide and Conquer](#7-divide-and-conquer)
- [8. Implementation (C++)](#8-implementation-c)
- [9. Complexity Analysis](#9-complexity-analysis)
- [10. Common Patterns](#10-common-patterns)
- [11. Worked Examples](#11-worked-examples)

---

## 1. Intuition

Picture a set of **Russian nesting dolls**. To count how many dolls there are, you
open the outer one and ask, "how many are inside?" — then you add one. You don't
count them all at once. You solve a **smaller copy of the same problem**, and the
smaller answer tells you the bigger one.

A **mirror facing a mirror** is the same idea: each reflection contains a smaller
copy of the whole scene, until the copies fade to nothing.

Recursion has exactly two moving parts:

- A **base case** — a small input whose answer you know immediately (the innermost
  doll, the faded reflection).
- A **recursive case** — an input you answer by *delegating* to a smaller input.

The magic is the **recursive leap of faith**: while writing the recursive case you
**assume the smaller call already works** and just use its result. You never trace
all the calls in your head — you trust them, exactly as you trust a function you
didn't write.

> [!NOTE]
> If you find yourself "running the recursion in your head" for every input, stop.
> Design the base case, design how `n` reduces to smaller `n`, and **trust** the rest.

## 2. Visual Model

The classic first recursion is the factorial: `n! = n × (n-1)!`, with `0! = 1`.

```mermaid
flowchart TD
    A["factorial(4)"] --> B["4 * factorial(3)"]
    B --> C["3 * factorial(2)"]
    C --> D["2 * factorial(1)"]
    D --> E["1 * factorial(0)"]
    E --> F["factorial(0) = 1  <- base case"]
```

*Figure 1 — Each call hands a smaller problem to the next until the base case is hit.*

The recursion stops only because `n` shrinks every call. If it never reached a base
case, the calls would never end — this is how a **stack overflow** happens (Section 4).

## 3. Formal Definition

| Term | Meaning |
|------|---------|
| **Recursive function** | A function that calls itself. |
| **Base case** | Input(s) solved without recursion; the termination guarantee. |
| **Recursive case** | Input solved by combining results of smaller recursive calls. |
| **Recursive leap of faith** | Assuming smaller calls are correct and using their results. |
| **Stack frame** | The block of memory holding one call's parameters, locals, and return address. |
| **Recursion depth** | The number of active (unfinished) calls at the deepest point. |

A recursive definition is **well-founded** when every recursive call is on a
strictly *smaller* input that eventually reaches a base case. Skip that and you get
infinite recursion.

**The recursion template:**

```text
solve(problem):
    if problem is a base case:
        return the direct answer
    smaller = shrink(problem)          // MUST make progress toward the base
    return combine(solve(smaller))
```

> [!TIP]
> Every recursive function answers three questions: **(1)** What is the smallest
> case? **(2)** How do I make the problem smaller? **(3)** How do I combine the
> smaller answer into mine?

## 4. The Call Stack & Memory

When a function calls itself, the CPU does **not** create a new copy of the code —
it creates a new **stack frame** on the call stack. Each frame stores that call's
arguments, local variables, and where to return when it finishes.

```mermaid
sequenceDiagram
    participant Main
    participant F4 as "factorial(4)"
    participant F3 as "factorial(3)"
    participant F2 as "factorial(2)"
    participant F1 as "factorial(1)"
    Main->>F4: call
    F4->>F3: call (n = 3)
    F3->>F2: call (n = 2)
    F2->>F1: call (n = 1)
    Note over F1: base case, return 1
    F1-->>F2: 1
    F2-->>F3: 2 * 1
    F3-->>F4: 3 * 2
    F4-->>Main: 4 * 6
```

*Figure 2 — Frames pile up on the way down and unwind on the way back up.*

Two consequences follow directly from this picture:

- **Recursion costs memory.** Keeping `n` frames alive is O(n) space, even if the
  function returns a single number.
- **Stack overflow.** The call stack is finite (typically a few MB). If the depth
  exceeds the limit, the program crashes — `std::stack` overflow, not a caught
  exception. Naive recursion on `n = 100,000` will very likely overflow.

> [!WARNING]
> A missing or unreachable base case is the number-one cause of stack overflow.
> Always confirm the recursive call strictly shrinks the problem.

## 5. Recursion Trees

A **recursion tree** draws every call as a node and every recursive call as an
edge. Reading it teaches you both the correctness and the cost.

Below is naive `fib(n) = fib(n-1) + fib(n-2)`, which branches **twice** per call:

```mermaid
flowchart TD
    A["fib(4)"] --> B["fib(3)"]
    A --> C["fib(2)"]
    B --> D["fib(2)"]
    B --> E["fib(1)"]
    C --> F["fib(1)"]
    C --> G["fib(0)"]
    D --> H["fib(1)"]
    D --> I["fib(0)"]
```

*Figure 3 — The Fibonacci recursion tree: note `fib(2)` and `fib(1)` computed more than once.*

**How to read a recursion tree:**

1. **Width** = how many calls happen at each level.
2. **Height** = the maximum recursion depth (⇒ stack space).
3. **Number of nodes** = total work (⇒ time).

Here the tree is nearly full binary, so there are ≈ `2ⁿ` nodes — **O(2ⁿ) time**.
The repeated `fib(2)` nodes reveal the waste; caching them (**memoization**) turns
the tree into a line, giving **O(n) time**. That is the seed of Chapter 14.

## 6. Tail Recursion & Mutual Recursion

A recursive call is in **tail position** when it is the *last* thing the function
does — nothing happens to its result afterward.

```cpp
// NOT tail recursive: multiply happens AFTER the call returns.
int factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}

// Tail recursive: the call's result is returned immediately.
int factorialTail(int n, int acc = 1) {
    if (n <= 1) return acc;
    return factorialTail(n - 1, acc * n);
}
```

In the tail version the frame is no longer needed after the call, so a compiler can
**reuse it** — this is **tail-call optimization (TCO)**. It turns the recursion into
a loop with **O(1) stack space**.

> [!WARNING]
> C++ does **not** *guarantee* TCO. GCC/Clang often apply it at `-O2`, but you
> cannot rely on it for portable, standard-compliant code. When guaranteed O(1)
> stack matters, write the loop yourself.

**Mutual recursion** is when two or more functions call each other:

```cpp
bool isEven(int n);   // forward declaration

bool isOdd(int n) {
    if (n == 0) return false;
    return isEven(n - 1);
}

bool isEven(int n) {
    if (n == 0) return true;
    return isOdd(n - 1);
}
```

Each call still reduces the problem, so it terminates. Recursive-descent parsers
and state machines are common real uses.

## 7. Divide and Conquer

**Divide and conquer** is recursion's most powerful shape: instead of shrinking the
input by *one*, cut it into *independent* subproblems, solve each, and **merge**.

```mermaid
flowchart TD
    A["problem of size n"] --> B["size n/2"]
    A --> C["size n/2"]
    B --> D["size n/4"]
    B --> E["size n/4"]
    C --> F["size n/4"]
    C --> G["size n/4"]
    D --> H["base cases"]
    E --> H
    F --> H
    G --> H
    H --> M["merge results upward"]
```

*Figure 4 — Divide and conquer: split, recurse on halves, combine on the way up.*

The three steps are **Divide → Conquer → Combine**. Merge sort and binary search in
Chapter 12 are its most famous members; the running time is captured by a recurrence
like `T(n) = 2T(n/2) + O(n)` (Section 9).

## 8. Implementation (C++)

### 8.1 Factorial, Fibonacci, and GCD

```cpp
#include <iostream>
#include <vector>

// n! for small n. Time O(n), stack O(n). Overflows fast: use 64-bit or big ints.
long long factorial(int n) {
    if (n <= 1) return 1;          // base case
    return n * factorial(n - 1);   // recursive case
}

// Naive Fibonacci: O(2^n) time — the recursion tree explodes.
long long fibNaive(int n) {
    if (n <= 1) return n;
    return fibNaive(n - 1) + fibNaive(n - 2);
}

// Memoized Fibonacci: O(n) time, O(n) space. Turns the tree into a line.
long long fibMemo(int n, std::vector<long long>& memo) {
    if (n <= 1) return n;
    if (memo[n] != -1) return memo[n];                        // already solved
    return memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
}

// Euclidean GCD: shrinks fast, O(log min(a,b)) time.
long long gcd(long long a, long long b) {
    return b == 0 ? a : gcd(b, a % b);     // base when b == 0
}

int main() {
    std::cout << factorial(5) << '\n';     // 120
    std::cout << fibNaive(10) << '\n';     // 55
    std::vector<long long> memo(50, -1);
    std::cout << fibMemo(40, memo) << '\n'; // fast
    std::cout << gcd(48, 36) << '\n';      // 12
    return 0;
}
```

### 8.2 Tower of Hanoi

```cpp
#include <iostream>

// Move `n` disks from `from` to `to`, using `via` as a spare peg.
void hanoi(int n, char from, char to, char via) {
    if (n == 0) return;              // base case: nothing to move
    hanoi(n - 1, from, via, to);     // move n-1 on top out of the way
    std::cout << "Move disk " << n << " from " << from << " to " << to << '\n';
    hanoi(n - 1, via, to, from);     // move them back on top
}

int main() {
    hanoi(3, 'A', 'C', 'B');
    // 7 = 2^3 - 1 moves
    return 0;
}
```

### 8.3 Reversing a string

```cpp
#include <string>
#include <utility>

void reverseInPlace(std::string& s, int lo, int hi) {
    if (lo >= hi) return;                 // base case: 0 or 1 char left
    std::swap(s[lo], s[hi]);              // restore the outer pair
    reverseInPlace(s, lo + 1, hi - 1);    // recurse on the inside
}
```

### 8.4 Generating permutations and the power set

```cpp
#include <vector>
#include <algorithm>

// All permutations of a[lo..]; swap-based backtracking.
void permutations(std::vector<int>& a, int lo, std::vector<std::vector<int>>& out) {
    if (lo == static_cast<int>(a.size())) {  // base: one full arrangement
        out.push_back(a);
        return;
    }
    for (int i = lo; i < static_cast<int>(a.size()); ++i) {
        std::swap(a[lo], a[i]);
        permutations(a, lo + 1, out);
        std::swap(a[lo], a[i]);              // undo (backtrack)
    }
}

// All subsets of nums: at each index, either include or exclude it.
void powerSet(const std::vector<int>& nums, int i,
              std::vector<int>& cur, std::vector<std::vector<int>>& out) {
    if (i == static_cast<int>(nums.size())) {   // base: decided every element
        out.push_back(cur);
        return;
    }
    powerSet(nums, i + 1, cur, out);            // exclude nums[i]
    cur.push_back(nums[i]);
    powerSet(nums, i + 1, cur, out);            // include nums[i]
    cur.pop_back();                             // backtrack
}
```

## 9. Complexity Analysis

Recursion's space cost **includes the call stack**, not just the return value.

| Algorithm | Time | Space (incl. stack) | Why |
|-----------|------|---------------------|-----|
| Factorial | O(n) | O(n) | One call per `n`; `n` frames deep. |
| Fibonacci (naive) | O(2ⁿ) | O(n) | Binary tree of calls; depth `n`. |
| Fibonacci (memoized) | O(n) | O(n) | Each state solved once; memo table. |
| Tower of Hanoi | O(2ⁿ) | O(n) | `T(n)=2T(n-1)+1` ⇒ `2ⁿ-1` moves. |
| Euclidean GCD | O(log min(a,b)) | O(log min(a,b)) | Remainder shrinks by ≥ half. |
| Reverse a string | O(n) | O(n) | One frame per character pair. |
| Permutations | O(n! · n) | O(n) | `n!` leaves, `O(n)` to record each. |
| Power set | O(2ⁿ · n) | O(n) | `2ⁿ` subsets, `O(n)` to copy each. |

> [!NOTE]
> "Space" here is **auxiliary** space. Hanoi's `O(n)` is the recursion depth, not the
> number of printed moves (`O(2ⁿ)`); we count the algorithm's *memory*, not its output.

## 10. Common Patterns

- **Shrink by one:** `f(n)` calls `f(n-1)` — factorials, GCD, list length.
- **Divide in half:** `f(n)` calls `f(n/2)` — binary search, fast exponentiation.
- **Divide and conquer:** two or more half-size calls plus a merge — merge sort.
- **Branch and explore:** try every choice, recurse, then undo — permutations and
  the power set (this is the **backtracking** pattern of Chapter 13).
- **Overlapping subproblems:** the same state recurs, so cache it — the on-ramp to
  dynamic programming (Chapter 14).

## 11. Worked Examples

### Example 1 — Tower of Hanoi

1. **Problem:** Move `n` disks from peg `A` to peg `C` using spare peg `B`. You may
   move one disk at a time, and a larger disk may never sit on a smaller one.
2. **Intuition:** To move `n` disks to `C`, first move the top `n-1` disks out of the
   way (`A → B`), move the biggest disk (`A → C`), then move the `n-1` back on top
   (`B → C`). Each sub-move is the *same problem*, one disk smaller.
3. **Approach:** Two recursive calls plus one direct move per level:

   ```mermaid
   flowchart LR
       S["hanoi(3, A, C, B)"] --> L1["hanoi(2, A, B, C)"]
       S --> M["move disk 3: A to C"]
       S --> R1["hanoi(2, B, C, A)"]
   ```

   *Figure 5 — One Hanoi call splits into two smaller Hanoi calls around a single move.*
4. **Solution:** see `hanoi` in Section 8.2.
5. **Complexity:** `T(n) = 2T(n-1) + O(1)` ⇒ `T(n) = O(2ⁿ)` time (exactly `2ⁿ-1`
   moves) and `O(n)` stack space. This is the minimum — no algorithm beats `2ⁿ`.
6. **Edge cases:** `n = 0` returns immediately; `n = 64` needs ~585 billion moves.

> [!WARNING]
> Hanoi is doubly exponential in *feel* but the recursion depth is only `n`. The
> huge number is the *work*, not the *stack*. Don't confuse time with space.

### Example 2 — Generate the power set

1. **Problem:** Given distinct integers `nums`, return **all** subsets (the power set).
2. **Intuition:** For each element you make one binary decision: *include it* or
   *skip it*. `n` decisions give `2ⁿ` subsets — a perfect recursion tree.
3. **Approach:** recurse on index `i`, first excluding `nums[i]`, then including it,
   and **undo** the inclusion when you return (backtracking):

   ```mermaid
   flowchart TD
       R["i = 0, {}"] --> E["exclude 1"]
       R --> I["include 1"]
       E --> E2["exclude 2"]
       E --> I2["include 2"]
       I --> E3["exclude 2"]
       I --> I3["include 2"]
   ```

   *Figure 6 — Each index doubles the number of leaves: 2^n subsets in total.*
4. **Solution:** see `powerSet` in Section 8.4.
5. **Complexity:** `2ⁿ` subsets, each of size up to `n`, so **O(2ⁿ · n)** time and
   `O(n)` stack space (plus output storage).
6. **Edge cases:** empty input → one subset, the empty set `{}`. Duplicate values
   require sorting and skipping equal branches.

---

> **Next:** [Practice — Recursion](practice.md)
