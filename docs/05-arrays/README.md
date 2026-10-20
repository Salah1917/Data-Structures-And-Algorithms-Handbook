# Arrays

> **Lesson 05 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — An array stores its elements back-to-back in memory, so reading
> `a[i]` is O(1) by pure address arithmetic: `address = base + i · sizeof(T)`.
> Inserting or deleting in the middle costs O(n) because the tail must shift,
> while growing a dynamic array is O(1) **amortized**. Master **prefix sums**,
> **difference arrays**, and **Kadane** and you can answer range queries and
> maximum-subarray problems in a single O(n) pass.

## Table of Contents

- [1. Intuition](#1-intuition)
- [2. Visual Model](#2-visual-model)
- [3. Formal Definition](#3-formal-definition)
- [4. Core Operations](#4-core-operations)
- [5. Implementation (C++)](#5-implementation-c)
- [6. Complexity Analysis](#6-complexity-analysis)
- [7. Common Patterns](#7-common-patterns)
- [8. Worked Examples](#8-worked-examples)

---

## 1. Intuition

Picture a row of numbered lockers bolted to the same wall, each exactly the same
size. Because the wall is a straight line, anyone can walk directly to locker
number `i` — no need to open lockers `0, 1, 2, ...` first. That is an **array**.

Now try to squeeze a new locker into the middle. Every locker after the gap has
to be unbolted and slid one position over. That physical shifting is why
**inserting in the middle of an array is O(n)**. Adding at the very end is cheap
*if there is empty wall space left* — and when there isn't, the whole row is
rebuilt somewhere bigger (a **resize**).

> [!NOTE]
> The row-of-lockers analogy explains both the superpower (O(1) random access)
> and the weakness (O(n) middle insertion) of arrays. Any structure with cheap
> random access usually pays for it at insertion time, and vice versa.

## 2. Visual Model

An array of five `int` values (4 bytes each) occupying one contiguous block:

```mermaid
flowchart LR
    subgraph Block["Contiguous block — base address 0x1000, sizeof(int) = 4"]
        direction LR
        A0["a[0]<br/>0x1000"]
        A1["a[1]<br/>0x1004"]
        A2["a[2]<br/>0x1008"]
        A3["a[3]<br/>0x100C"]
        A4["a[4]<br/>0x1010"]
    end
    A0 --- A1 --- A2 --- A3 --- A4
```

*Figure 1 — Five ints packed with no gaps; each cell is exactly one `int` away from the next.*

Because the cells are equally spaced, the address of any element is a one-line
computation — no scanning:

```mermaid
flowchart TD
    Q["Need element at index i"] --> M["address = base + i x sizeof(T)"]
    M --> R["One multiply + one add -> O(1) random access"]
```

*Figure 2 — Address arithmetic turns an index into a memory location in constant time.*

A dynamic array (`std::vector`) keeps a `size` and a `capacity`. When `size`
reaches `capacity`, it allocates a **larger** block (commonly double) and copies
the old elements over:

```mermaid
flowchart LR
    S1["size 4<br/>cap 4 — full"] -->|"push_back triggers grow"| S2["size 5<br/>cap 8 — new block"]
    S2 -->|"copy old 4 elements"| S3["old block freed"]
```

*Figure 3 — Geometric growth: doubling keeps the average (amortized) cost of an append constant.*

## 3. Formal Definition

- **Array** — a fixed-size, ordered collection of elements of the *same type*,
  stored in contiguous memory and addressed by a zero-based integer **index**.
- **Base address** — the memory address of `a[0]`.
- **Length / size** — the number of elements currently stored.
- **Capacity** — how many elements fit before the backing block must grow
  (dynamic arrays only; `size ≤ capacity`).
- **Static array** — length fixed at creation (`std::array`, C array). No resize.
- **Dynamic array** — grows on demand (`std::vector`, `List<T>`).
- **Subarray** — a *contiguous* slice `a[l..r]`. A **subsequence** need not be
  contiguous — do not confuse the two.

**Key invariants**

1. `0 ≤ i < size` for every valid access; anything else is undefined behavior.
2. For a dynamic array, `size ≤ capacity` always holds.
3. Elements are contiguous: `address(a[i+1]) = address(a[i]) + sizeof(T)`.

## 4. Core Operations

| Operation | Description | Average | Worst | Space |
|-----------|-------------|---------|-------|-------|
| Access `a[i]` | Read/write by index | O(1) | O(1) | O(1) |
| Search (unsorted) | Linear scan for a value | O(n) | O(n) | O(1) |
| Search (sorted) | Binary search | O(log n) | O(log n) | O(1) |
| Push back (`push_back`) | Append at the end | O(1)* | O(n) | O(1) amortized |
| Insert middle | Shift tail right, write | O(n) | O(n) | O(1) |
| Delete middle | Shift tail left | O(n) | O(n) | O(1) |
| Pop back | Remove last element | O(1) | O(1) | O(1) |
| Resize (grow) | Reallocate + copy | O(n)† | O(n) | O(n) |
| Reverse / Rotate | `std::reverse` / `std::rotate` | O(n) | O(n) | O(1) |
| Merge two sorted | `std::merge` | O(n + m) | O(n + m) | O(n + m) |

\* Amortized constant — see [Chapter 01 — Amortized Analysis](../02-complexity-analysis/README.md).
† A single resize is O(n); across `n` appends the total is O(n).

## 5. Implementation (C++)

A complete, compilable program exercising the three "array-ish" containers and
the standard algorithms you will use constantly:

```cpp
#include <algorithm>     // reverse, rotate, merge, remove
#include <array>         // std::array (fixed size)
#include <iostream>
#include <iterator>      // std::back_inserter
#include <string>
#include <string_view>   // non-owning string slice
#include <vector>        // std::vector (dynamic)

int main() {
    // Fixed-size: length is part of the type; lives on the stack.
    std::array<int, 5> fixed{10, 20, 30, 40, 50};
    static_assert(fixed.size() == 5);

    // Dynamic: grows on demand. push_back is O(1) amortized.
    std::vector<int> dyn{1, 2, 3};
    dyn.push_back(4);
    dyn.push_back(5);

    // std::string owns its buffer and knows its length.
    std::string greeting = "hello";
    greeting += ", world";

    // string_view is a zero-copy window over an existing string.
    std::string_view view{greeting};
    std::cout << view.substr(0, 5) << '\n';   // "hello"

    // In-place reverse and rotate (rotate-left by one).
    std::reverse(dyn.begin(), dyn.end());
    std::rotate(dyn.begin(), dyn.begin() + 1, dyn.end());

    // Merge two sorted ranges into a new vector.
    std::vector<int> left{1, 3, 5}, right{2, 4, 6}, merged;
    std::merge(left.begin(), left.end(),
               right.begin(), right.end(),
               std::back_inserter(merged));

    // Erase-remove idiom: remove every 8 without reallocating.
    std::vector<int> v{5, 2, 8, 8, 1};
    auto newEnd = std::remove(v.begin(), v.end(), 8);
    v.erase(newEnd, v.end());                 // v == {5, 2, 1}

    for (int x : merged) std::cout << x << ' ';
    std::cout << '\n';
    return 0;
}
```

**Reading an array safely.** Prefer range-`for` or `.at()` when you want bounds
checking:

```cpp
for (int x : dyn) { /* read-only copy of each element */ }
int safe = dyn.at(0);      // throws std::out_of_range if index is invalid
// int danger = dyn[999];  // NO check — undefined behavior. Never do this.
```

## 6. Complexity Analysis

**Why indexing is O(1).** The compiler turns `a[i]` into `*(base + i * sizeof(T))`.
The cost is one multiply and one add — independent of `i` and of `n`.

**Why middle insertion is O(n).** Inserting at index `i` means shifting the
`n − i` elements from `i` to `n−1` one slot to the right. In the worst case
(`i = 0`) that is `n` moves. Deleting is symmetric.

**Why `push_back` is O(1) amortized.** Each resize copies `size` elements, but
because capacity *doubles*, resizes happen at sizes `1, 2, 4, 8, ...`. The total
copy work across `n` appends is `n + n/2 + n/4 + ... < 2n = O(n)`. Divide by `n`
appends and each is O(1) on average. See
[Amortized Analysis](../02-complexity-analysis/README.md#7-amortized-analysis).

**Space.** Arrays use O(n) to store `n` elements and O(1) extra. Algorithms that
build a prefix-sum array or a hash map pay O(n) auxiliary space.

## 7. Common Patterns

### 7.1 Prefix sums — O(1) range queries

Precompute `pre[i]` = sum of the first `i` elements. Then any range sum
`a[l..r]` is `pre[r+1] − pre[l]` in constant time. Build the array once (O(n)),
answer `q` queries in O(q) total instead of O(n·q).

```mermaid
flowchart LR
    subgraph Build["pre[i+1] = pre[i] + a[i]"]
        direction LR
        P0["pre[0]=0"] --> P1["pre[1]=3"] --> P2["pre[2]=4"] --> P3["pre[3]=8"] --> P4["pre[4]=9"] --> P5["pre[5]=14"]
    end
```

*Figure 4 — Building `pre` for `a = [3, 1, 4, 1, 5]`; each bar is a running total.*

```cpp
std::vector<long long> prefixSums(const std::vector<int>& a) {
    std::vector<long long> pre(a.size() + 1, 0);
    for (std::size_t i = 0; i < a.size(); ++i)
        pre[i + 1] = pre[i] + a[i];
    return pre;
}

// Inclusive sum of a[l..r].
long long rangeSum(const std::vector<long long>& pre, int l, int r) {
    return pre[r + 1] - pre[l];
}
```

### 7.2 Difference arrays — O(1) range updates

The mirror image of prefix sums. To add `delta` to a whole range `[l, r]`, bump
`d[l] += delta` and `d[r+1] -= delta`. A single prefix-sum pass at the end
materializes every update at once — O(1) per range update.

```mermaid
flowchart LR
    U["add +5 to a[1..3]"] --> D1["d[1] += 5"]
    U --> D2["d[4] -= 5"]
    D1 --> F["prefix-sum scan -> final array"]
    D2 --> F
```

*Figure 5 — Two boundary marks encode a whole range update; the scan applies them all.*

```cpp
// Apply many [l, r] += delta updates, then read the result.
class DiffArray {
public:
    explicit DiffArray(int n) : d_(n + 1, 0) {}
    void addRange(int l, int r, int delta) {   // inclusive [l, r]
        d_[l] += delta;
        d_[r + 1] -= delta;
    }
    std::vector<long long> build() const {
        std::vector<long long> a(d_.size() - 1, 0);
        long long run = 0;
        for (std::size_t i = 0; i < a.size(); ++i) { run += d_[i]; a[i] = run; }
        return a;
    }
private:
    std::vector<long long> d_;
};
```

### 7.3 Kadane's algorithm — maximum subarray sum

At each element you choose: **extend** the current run, or **restart** from this
element alone. Track the best `cur` seen. One pass, O(1) space.

```mermaid
flowchart TD
    S["At index i with value x"] --> Q{"cur + x  vs  x"}
    Q -->|"cur + x is larger"| Extend["Extend: cur = cur + x"]
    Q -->|"x alone is larger"| Restart["Restart here: cur = x"]
    Extend --> Best["best = max(best, cur)"]
    Restart --> Best
```

*Figure 6 — The only decision in Kadane: is the running sum still helping?*

```cpp
long long maxSubarray(const std::vector<int>& a) {
    long long best = a[0], cur = a[0];
    for (int i = 1; i < static_cast<int>(a.size()); ++i) {
        cur = std::max(static_cast<long long>(a[i]), cur + a[i]);
        best = std::max(best, cur);
    }
    return best;
}
```

Tracing `a = [-2, 1, -3, 4, -1, 2, 1, -5, 4]`:

| i | a[i] | cur (extend vs restart) | best |
|---|------|-------------------------|------|
| 0 | -2 | -2 | -2 |
| 1 | 1 | max(1, -1) = 1 | 1 |
| 2 | -3 | max(-3, -2) = -2 | 1 |
| 3 | 4 | max(4, 2) = 4 | 4 |
| 4 | -1 | max(-1, 3) = 3 | 4 |
| 5 | 2 | max(2, 5) = 5 | 5 |
| 6 | 1 | max(1, 6) = 6 | 6 |
| 7 | -5 | max(-5, 1) = 1 | 6 |
| 8 | 4 | max(4, 5) = 5 | 6 |

The answer is **6**, from the subarray `[4, -1, 2, 1]`.

## 8. Worked Examples

### Example 1 — Subarray sum equals K (prefix sums + hash map)

1. **Problem:** Count the contiguous subarrays whose elements sum to exactly `k`.
   (Values may be negative, so a pure sliding window does not work.)
2. **Intuition:** A subarray `(j, i]` sums to `k` exactly when
   `pre[i] − pre[j] == k`, i.e. when an earlier prefix sum equal to
   `pre[i] − k` exists. Count those earlier prefixes.
3. **Approach:** Sweep once, maintaining the running sum and a hash map from
   prefix-sum value to how many times it has occurred. Seed the map with
   `{0: 1}` for the empty prefix. Add `map[sum − k]` to the answer, then
   increment `map[sum]`.
4. **Solution:**
   ```cpp
   long long subarraySumK(const std::vector<int>& a, long long k) {
       std::unordered_map<long long, int> seen{{0, 1}};  // prefix -> count
       long long sum = 0, total = 0;
       for (int x : a) {
           sum += x;
           total += seen[sum - k];   // operator[] default-inserts 0 if absent
           ++seen[sum];
       }
       return total;
   }
   ```
5. **Complexity:** O(n) average time, O(n) space for the map.
6. **Edge cases:** negative numbers are fine (that's why we avoid two pointers);
   `k = 0` counts zero-sum subarrays; sums can overflow `int`, so widen to
   `long long`.

### Example 2 — Maximum subarray sum (Kadane)

1. **Problem:** Find the largest sum of any non-empty contiguous subarray.
2. **Intuition:** A negative running sum can only hurt the future, so abandon it
   and start fresh at the current element whenever that is better.
3. **Approach:** Keep `cur` (best sum ending here) and `best` (global best).
   For each element set `cur = max(a[i], cur + a[i])`, then `best = max(best, cur)`.
4. **Solution:**
   ```cpp
   long long maxSubarray(const std::vector<int>& a) {
       long long best = a[0], cur = a[0];
       for (int i = 1; i < static_cast<int>(a.size()); ++i) {
           cur = std::max(static_cast<long long>(a[i]), cur + a[i]);
           best = std::max(best, cur);
       }
       return best;
   }
   ```
5. **Complexity:** O(n) time, O(1) space. The best known algorithm for the
   problem.
6. **Edge cases:** a single element → that element; all-negative input → the
   largest (least negative) element, because the subarray must be non-empty.

---

> **Next:** [Practice — Arrays](practice.md)
