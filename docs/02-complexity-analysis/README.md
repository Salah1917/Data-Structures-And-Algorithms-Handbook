# Complexity Analysis

> **Lesson 02 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — Complexity analysis describes how an algorithm's running time and
> memory grow as the input size `n` grows. We express this with Big-O notation,
> which upper-bounds growth while ignoring constants and lower-order terms.

## Table of Contents

- [1. Intuition](#1-intuition)
- [2. Visual Model](#2-visual-model)
- [3. Formal Definition](#3-formal-definition)
- [4. The Big-O Family](#4-the-big-o-family)
- [5. Analyzing Code (C++)](#5-analyzing-code-c)
- [6. Space Complexity](#6-space-complexity)
- [7. Amortized Analysis](#7-amortized-analysis)
- [8. Worked Examples](#8-worked-examples)

---

## 1. Intuition

Imagine two people searching for a word in a 1,000-page dictionary.

- **Alice** reads every page from start to finish. If the book doubles in size,
  she takes roughly twice as long.
- **Bob** opens the book in the middle, decides whether the word comes before or
  after, and discards half the book. If the book doubles, he needs **one extra
  comparison**.

Both eventually find the word, but their *growth rates* differ enormously.
Complexity analysis is the tool that lets us predict which one wins **before**
running them on a real, huge input.

> [!NOTE]
> Complexity is about **growth**, not raw speed. A slow O(1) operation can still
> beat a fast O(n) one for tiny `n` — but for large `n`, the growth class dominates.

## 2. Visual Model

The chart below compares common growth classes. The vertical axis is the number
of operations; the horizontal axis is input size `n`.

```mermaid
flowchart LR
    subgraph Slow["Grows FAST (avoid at scale)"]
        direction TB
        E["O(n!) — factorial"]
        D["O(2^n) — exponential"]
        C["O(n²) — quadratic"]
    end
    subgraph Fast["Grows SLOWLY (scales well)"]
        direction TB
        B["O(n log n)"]
        A1["O(n) — linear"]
        A2["O(log n) — logarithmic"]
        A3["O(1) — constant"]
    end
    C --> D --> E
    A3 --> A2 --> A1 --> B
```

*Figure 1 — Growth classes ordered from best (bottom) to worst (top).*

A more quantitative view (operation counts for a few values of `n`):

```mermaid
xychart-beta
    title "Operations vs input size n (log scale intuition)"
    x-axis [10, 100, 1000, 10000]
    y-axis "relative cost" 0 --> 100
    line "O(1)"      [1, 1, 1, 1]
    line "O(log n)"  [3, 7, 10, 13]
    line "O(n)"      [10, 100, 100, 100]
    line "O(n log n)"[33, 664, 9966, 100000]
```

*Figure 2 — Same input sizes, wildly different costs.*

## 3. Formal Definition

Let `f(n)` be the number of elementary operations an algorithm performs on an
input of size `n`.

| Notation | Name | Meaning | Intuition |
|----------|------|---------|-----------|
| **O(f(n))** | Big-O | `T(n) ≤ c·f(n)` for large `n` | Upper bound (worst case) |
| **Ω(f(n))** | Big-Omega | `T(n) ≥ c·f(n)` for large `n` | Lower bound (best case) |
| **Θ(f(n))** | Big-Theta | `c₁f(n) ≤ T(n) ≤ c₂f(n)` | Tight bound (exact class) |

Formally, `T(n) = O(f(n))` if there exist constants `c > 0` and `n₀` such that
`T(n) ≤ c·f(n)` for all `n ≥ n₀`. In plain words: **beyond some point, `f(n)`
scaled by a constant is always at least as big as the real cost.**

### The three rules of simplification

1. **Drop constants:** `O(2n)` → `O(n)`, `O(n/2)` → `O(n)`.
2. **Drop lower-order terms:** `O(n² + n + 10)` → `O(n²)`.
3. **Keep the dominant term:** when adding, the fastest-growing term wins.

> [!TIP]
> Cousins of Big-O you'll see in the wild: **little-o** `o(f)` (strictly smaller,
> like `<` vs `≤`), **little-ω** `ω(f)` (strictly larger), and **soft-O**
> `Õ(f)` (Big-O ignoring logarithmic factors).

## 4. The Big-O Family

| Class | Name | Typical source | Example |
|-------|------|----------------|---------|
| O(1) | Constant | Indexing, hash lookup | `a[i]` |
| O(log n) | Logarithmic | Halving the space | Binary search |
| O(n) | Linear | One pass | Finding the max |
| O(n log n) | Linearithmic | Divide & conquer, good sorts | Merge sort |
| O(n²) | Quadratic | Nested loops over `n` | Bubble sort |
| O(n³) | Cubic | Triple nesting | Naive matrix multiply |
| O(2ⁿ) | Exponential | All subsets | Naive subset-sum |
| O(n!) | Factorial | All permutations | Brute-force TSP |

**Reading the family as a race:** `O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!)`.

## 5. Analyzing Code (C++)

The recipe: **count how many times the innermost statement runs as a function of `n`.**

### 5.1 Sequential statements — O(n) + O(n²) = O(n²)

```cpp
#include <vector>
using namespace std;

int dominant(const vector<int>& a) {
    int n = a.size();
    int sum = 0;
    for (int x : a) sum += x;          // O(n)

    for (int i = 0; i < n; ++i)         // O(n^2) dominates
        for (int j = 0; j < n; ++j)
            sum += a[i] * a[j];

    return sum;
}
```

The second loop runs `n²` times, so it dominates: total **O(n²)**.

### 5.2 Halving loops — O(log n)

```cpp
int logLoop(int n) {
    int count = 0;
    for (int i = 1; i < n; i *= 2) ++count;  // 1, 2, 4, 8, ...
    return count;                             // runs ~log2(n) times
}
```

Each iteration doubles `i`, so it reaches `n` in `log₂ n` steps → **O(log n)**.

### 5.3 Triangular loops — O(n²)

```cpp
int triangular(int n) {
    int count = 0;
    for (int i = 0; i < n; ++i)
        for (int j = i; j < n; ++j)  // n + (n-1) + ... + 1 = n(n+1)/2
            ++count;
    return count;                    // O(n^2)
}
```

`n(n+1)/2` is still quadratic after dropping the `/2` → **O(n²)**.

### 5.4 Recursion — solve the recurrence

For `T(n) = 2·T(n/2) + O(n)` (merge sort), each level does `O(n)` work and the
recursion has `log n` levels → **O(n log n)**.

```mermaid
flowchart TD
    L0["n work  (level 0)"] --> L1["n/2 + n/2 = n work  (level 1)"]
    L1 --> L2["n/4 x4 = n work  (level 2)"]
    L2 --> DOTS["... log n levels ..."]
    DOTS --> LK["n total work x log n levels = O(n log n)"]
```

*Figure 3 — The recursion tree for merge sort.*

## 6. Space Complexity

Space complexity counts **extra** memory beyond the input.

- **In-place** algorithm → O(1) auxiliary space (e.g. iterative reverse of an array).
- **Merge sort** → O(n) auxiliary space (the temporary merge buffer).
- **Recursion** → O(depth) stack space. A naive recursive Fibonacci has depth `n`
  → O(n) stack, even though it returns one number.

> [!WARNING]
> Recursion depth *is* memory. A recursive tree traversal on a degenerate tree
> with `n` nodes uses O(n) call-stack space.

## 7. Amortized Analysis

Some operations are occasionally expensive but cheap on average across a
sequence. `std::vector::push_back` is the classic example.

```mermaid
sequenceDiagram
    participant V as vector
    Note over V: size 1 → capacity 1
    V->>V: push_back (grow to cap 2)
    V->>V: push_back (grow to cap 4)
    V->>V: push_back (grow to cap 8)
    Note over V: doubling ⇒ O(1) amortized per push
```

*Figure 4 — Geometric growth makes each `push_back` O(1) amortized.*

Total cost of `n` appends is `O(n)`, so each append is **O(1) amortized** even
though an individual append that triggers a resize costs O(n).

## 8. Worked Examples

### Example 1 — Which loop dominates?

1. **Problem:** Find the time complexity:
   ```cpp
   void mystery(int n) {
       for (int i = 0; i < n; ++i)          // outer
           for (int j = 0; j < 100; ++j)    // inner, CONSTANT 100
               work();
   }
   ```
2. **Intuition:** The inner loop does not depend on `n`.
3. **Approach:** Inner is O(100) = O(1); outer runs `n` times.
4. **Solution:** Total = `n · 1` = **O(n)**. A common wrong answer is O(n²) —
   the inner bound is a constant, not `n`.
5. **Complexity:** O(n) time, O(1) space.
6. **Edge cases:** `n = 0` → zero iterations.

### Example 2 — Log inside a loop

1. **Problem:** Complexity of:
   ```cpp
   int two(int n) {
       int count = 0;
       for (int i = 0; i < n; ++i)          // O(n)
           for (int j = 1; j < n; j *= 2)   // O(log n)
               ++count;
       return count;
   }
   ```
2. **Intuition:** An O(log n) loop nested inside an O(n) loop **multiplies**.
3. **Approach:** multiply the bounds: `n · log n`.
4. **Solution:** **O(n log n)**.
5. **Complexity:** O(n log n) time, O(1) space.
6. **Edge cases:** `n ≤ 1` → at most one outer iteration.

---

> **Next:** [Practice — Complexity Analysis](practice.md)
