# Searching Algorithms

> **Lesson 20 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — **Linear search** scans every element in `O(n)` and needs no
> preconditions. **Binary search** finds a value in a **sorted** array in
> `O(log n)` by halving the search space each step. Master its invariants and it
> generalizes far beyond "find a number": first/last occurrence, bounds,
> searching on a **monotonic predicate** (the "search on the answer" pattern),
> and searching rotated or unimodal arrays.

## Table of Contents

- [1. Intuition](#1-intuition)
- [2. Visual Model](#2-visual-model)
- [3. Formal Definition](#3-formal-definition)
- [4. Linear Search](#4-linear-search)
- [5. Binary Search](#5-binary-search)
- [6. Binary Search Variants](#6-binary-search-variants)
- [7. Search on the Answer](#7-search-on-the-answer)
- [8. Searching Structured Arrays](#8-searching-structured-arrays)
- [9. Other Search Algorithms](#9-other-search-algorithms)
- [10. The Standard Library](#10-the-standard-library)
- [11. Complexity Analysis](#11-complexity-analysis)

---

## 1. Intuition

Suppose you are hunting for a name in a phone book (remember those).

- **Scan every page from the front.** You will eventually find it, but a book
  twice as thick takes twice as long. This is **linear search** — simple,
  works on anything, `O(n)`.
- **Open to the middle.** The name is either in the left half or the right half.
  Discard half the book, and repeat. A book twice as thick costs just **one more
  peek**. This is **binary search** — `O(log n)`, but it only works because the
  book is **alphabetically ordered**.

That ordering is the whole trick. Without it, "the middle" tells you nothing
about where to look next. Sorting is often the price you pay to unlock binary
search's speed — see [Lesson 19 — Sorting Algorithms](../19-sorting-algorithms/README.md).

The same "discard half" idea, applied to a **yes/no question that flips exactly
once**, lets you *search for an answer* rather than for an element: "what is the
smallest ship capacity that finishes in 5 days?" That pattern — **binary search
on the answer** — is the single most valuable generalization in this chapter.

Searching is everywhere in practice: **databases** descend B-tree and B+-tree
indexes with the same halving idea (a lookup touches `O(log n)` nodes);
**sorted files and logs** are searched by tools and the C library's `bsearch`;
and the childhood **guess-the-number game** ("too high / too low") is binary
search in disguise — it nails any number in `1..100` in at most 7 guesses.

> [!NOTE]
> Binary search is `O(log n)`: 1,000 elements take ~10 steps; a billion take ~30.
> Doubling the input adds exactly **one** comparison.

## 2. Visual Model

Searching algorithms fall into two families: those that ignore order (linear,
and structured-order searches) and those that exploit it (binary and its
relatives).

```mermaid
flowchart TD
    S["Searching algorithms"] --> L["Order-agnostic"]
    S --> O["Order-dependent"]
    L --> L1["Linear search O(n)"]
    O --> B["Binary search O(log n)"]
    O --> J["Jump search O(sqrt n)"]
    O --> I["Interpolation search O(log log n) avg"]
    O --> E["Exponential search O(log i)"]
    O --> T["Ternary search O(log n) unimodal"]
```

*Figure 1 — A taxonomy of searching algorithms by their precondition on order.*

Binary search repeatedly shrinks the window `[lo, hi]`:

```mermaid
flowchart TD
    A["lo=0 ... hi=9  size 10"] --> B{"mid = 4"}
    B -->|"target < a[4]"| C["keep left: lo=0, hi=3"]
    B -->|"target > a[4]"| D["keep right: lo=5, hi=9"]
    C --> E{"mid = 1"}
    D --> F{"mid = 7"}
    E --> G["... repeat until found or window empty ..."]
    F --> G
```

*Figure 2 — Each comparison discards half the remaining window.*

```mermaid
stateDiagram-v2
    [*] --> Full : window = n
    Full --> Half : compare mid
    Half --> Quarter : compare mid
    Quarter --> Eighth : compare mid
    Eighth --> Found : window exhausted or match
    Found --> [*]
```

*Figure 3 — The search space shrinks geometrically: n → n/2 → n/4 → ... → 1.*

## 3. Formal Definition

Let `a[0..n-1]` be an array and `target` a value we want to locate.

- **Search:** return an index `i` with `a[i] == target`, or a sentinel (`-1`)
  if absent. Variants instead return a **boundary** (first/last such index).
- **Sorted invariant:** `a` is sorted ascending when `a[i] ≤ a[i+1]` for all `i`.
  Binary search **requires** this.
- **Loop invariant:** a statement true before and after every loop iteration.
  For classic binary search with a closed window `[lo, hi]`, the invariant is:
  *"if `target` is present, some index in `[lo, hi]` holds it."*
- **Monotonic predicate:** a boolean function `P(x)` that is `false` for all `x`
  below some threshold and `true` for all `x` at or above it (or vice versa).
  Binary search finds the threshold in `O(log n)` evaluations.

> [!TIP]
> Two loop styles dominate. **Closed** (`while lo <= hi`, `hi = mid - 1`,
> `lo = mid + 1`) uses an inclusive window. **Half-open** (`while lo < hi`,
> `hi = mid`, `lo = mid + 1`) maintains `[lo, hi)` and is the natural fit for
> `lower_bound` and search-on-answer. Mixing them is a classic bug source.

## 4. Linear Search

Scan left to right, stop at the first match. No sorted order required, works on
arrays, linked lists, streams — anything you can iterate.

```cpp
#include <vector>

int linearSearch(const std::vector<int>& a, int target) {
    for (int i = 0; i < static_cast<int>(a.size()); ++i)
        if (a[i] == target) return i;   // first occurrence
    return -1;
}
```

**When linear search is the only option:**

- The data is **unsorted** and sorting costs more than a single scan.
- You need the **first** match in input order and there is no cheaper index.
- The container is a **linked list** (no random access to binary-search).
- The data is a **stream** or too large to hold in memory.
- You must inspect **every** element anyway (e.g. min, max, count, filter).

> [!NOTE]
> "Sorted + one query" is not automatically binary search: sorting is `O(n log n)`,
> so a single linear scan (`O(n)`) wins. Binary search pays off when the data is
> already sorted or queried **many** times.

## 5. Binary Search

### 5.1 Prerequisite: sortedness

Binary search only works because order lets a single comparison eliminate half
the candidates. On unsorted data the answer is **undefined**, not just slow.

### 5.2 Iterative version

```cpp
#include <vector>

// Returns an index of target, or -1. Requires a sorted ascending.
int binarySearch(const std::vector<int>& a, int target) {
    int lo = 0, hi = static_cast<int>(a.size()) - 1;   // closed window [lo, hi]
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;                   // overflow-safe midpoint
        if (a[mid] == target) return mid;
        if (a[mid] < target)  lo = mid + 1;             // search right half
        else                  hi = mid - 1;             // search left half
    }
    return -1;                                          // window empty: not found
}
```

### 5.3 Recursive version

```cpp
int binarySearchRec(const std::vector<int>& a, int lo, int hi, int target) {
    if (lo > hi) return -1;                             // base case: empty window
    int mid = lo + (hi - lo) / 2;
    if (a[mid] == target) return mid;
    if (a[mid] < target)  return binarySearchRec(a, mid + 1, hi, target);
    return binarySearchRec(a, lo, mid - 1, target);
}
```

Both are `O(log n)`; the recursive form costs `O(log n)` stack space and is only
worth it when recursion reads more clearly.

### 5.4 Avoiding overflow

`mid = (lo + hi) / 2` overflows 32-bit `int` when `lo + hi` exceeds
`INT_MAX` (indices above ~1.07 billion). Write the subtraction form instead:

```cpp
int mid = lo + (hi - lo) / 2;   // never overflows for valid non-negative indices
```

This is exactly the bug that lived in Java's `Arrays.binarySearch` for nine
years before being fixed in 2006.

### 5.5 The loop-invariant bug forms

Nearly every binary-search bug is one of two mismatches:

| Style | Loop | Shrink | Mid | Post-condition |
|-------|------|--------|-----|----------------|
| Closed `[lo, hi]` | `while (lo <= hi)` | `lo = mid+1`, `hi = mid-1` | `lo + (hi-lo)/2` | `-1` when empty |
| Half-open `[lo, hi)` | `while (lo < hi)` | `lo = mid+1`, `hi = mid` | `lo + (hi-lo)/2` | `lo` is the boundary |

> [!WARNING]
> **The infinite loop.** If you use `while (lo < hi)` but write `hi = mid - 1`,
> the window can stop shrinking (when `mid == lo`), and the loop never ends.
> Match the shrink rule to the loop condition: half-open pairs `hi = mid` with
> `lo < hi`; closed pairs `hi = mid - 1` with `lo <= hi`.

### 5.6 The BST link

A balanced **binary search tree** is binary search made dynamic. Each node stores
a key; everything in the left subtree is smaller, everything in the right is
larger. Searching descends one level per comparison — `O(log n)` on a balanced
tree, `O(n)` on a degenerate one. See
[Lesson 12 — Binary Search Trees](../12-binary-search-trees/README.md).
The array form and the tree form are the **same decision**: at each step, three
outcomes (equal, go left, go right).

```mermaid
flowchart TD
    R["root = 8"] -->|"target < 8"| L["left = 3"]
    R -->|"target > 8"| Rt["right = 10"]
    L -->|"target < 3"| L1["1"]
    L -->|"target > 3"| L2["6"]
    Rt -->|"target < 10"| R1["9"]
    Rt -->|"target > 10"| R2["14"]
```

*Figure 4 — Searching a BST: each node comparison discards an entire subtree.*

## 6. Binary Search Variants

The real power is finding **boundaries**, not just "some" match — invaluable
when duplicates exist.

```mermaid
flowchart TD
    A["sorted: [1, 2, 2, 2, 3]   target = 2"] --> B["lower_bound -> first index with a[i] >= 2  (index 1)"]
    A --> C["upper_bound -> first index with a[i] > 2  (index 4)"]
    B --> D["equal_range = [1, 4)   count of 2 = 4 - 1 = 3"]
    C --> D
```

*Figure 5 — `lower_bound` and `upper_bound` bracket the whole run of equal values.*

### 6.1 lower_bound / upper_bound

```cpp
#include <vector>

// First index i with a[i] >= target. Returns a.size() if none. Half-open [lo, hi).
int lowerBound(const std::vector<int>& a, int target) {
    int lo = 0, hi = static_cast<int>(a.size());
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] < target) lo = mid + 1;   // mid too small: go right
        else                 hi = mid;        // mid qualifies: shrink left
    }
    return lo;
}

// First index i with a[i] > target. Returns a.size() if none.
int upperBound(const std::vector<int>& a, int target) {
    int lo = 0, hi = static_cast<int>(a.size());
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] <= target) lo = mid + 1;   // <= : skip all equal values
        else                  hi = mid;
    }
    return lo;
}
```

### 6.2 First / last occurrence and count

- **First occurrence** of `target` = `lowerBound(target)` (if it points at `target`).
- **Last occurrence** of `target` = `upperBound(target) - 1`.
- **Count** of `target` = `upperBound(target) - lowerBound(target)`.

### 6.3 Search insert position, floor, ceil

- **Insert position** (LeetCode 35): the index where `target` would go to keep
  the array sorted — exactly `lowerBound(target)`.
- **Floor:** largest element `≤ target` — `upperBound(target) - 1`.
- **Ceil:** smallest element `≥ target` — `lowerBound(target)`.

```cpp
#include <vector>

int searchInsert(const std::vector<int>& a, int target) {
    return lowerBound(a, target);        // LeetCode 35
}

// Largest value <= target, or -1 if none. Requires sorted input.
int floorValue(const std::vector<int>& a, int target) {
    int i = upperBound(a, target) - 1;
    return (i >= 0) ? a[i] : -1;
}

// Smallest value >= target, or -1 if none.
int ceilValue(const std::vector<int>& a, int target) {
    int i = lowerBound(a, target);
    return (i < static_cast<int>(a.size())) ? a[i] : -1;
}
```

> [!TIP]
> Memorize the pair once: `lower_bound` uses `<` (finds the first `>=`),
> `upper_bound` uses `<=` (finds the first `>`). Swapping them by accident is
> the most common variant bug.

## 7. Search on the Answer

When the problem asks for the **minimum (or maximum) value satisfying a
condition**, and the condition is **monotonic** — once true, it stays true — you
can binary search the **answer space** instead of the input.

```mermaid
flowchart LR
    A["x=1 false"] --> B["x=2 false"] --> C["x=3 false"] --> D["x=4 true"] --> E["x=5 true"] --> F["x=6 true"]
    style D fill:#c6f6d5
```

*Figure 6 — A monotonic predicate: `false...false,true...true`. The boundary (here `x=4`) is the answer.*

**The template** (find the smallest feasible value):

```cpp
#include <functional>

// Returns the smallest x in [lo, hi] with feasible(x) == true.
// Assumes feasible is monotonic: false for small x, true for large x.
int minFeasible(int lo, int hi, const std::function<bool(int)>& feasible) {
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (feasible(mid)) hi = mid;      // mid works: try smaller
        else               lo = mid + 1;  // mid fails: must go bigger
    }
    return lo;                            // smallest feasible value
}
```

**Recipe:**

1. Identify the **answer range** `[lo, hi]` (the search space, not array indices).
2. Write `feasible(x)` — can the problem be solved with candidate `x`?
3. Verify it is **monotonic** (a flipped bit somewhere, not `T,F,T,F`).
4. Binary search for the flip point.

For "largest feasible value", invert the predicate (find the last feasible `x`).
Koko (worked example below), plus ship packages and split array in the practice
problems, all follow this exact template.

## 8. Searching Structured Arrays

### 8.1 Rotated sorted array

A sorted array rotated at an unknown pivot, e.g. `[4, 5, 6, 7, 0, 1, 2]`. It is
not globally sorted, but **at every midpoint, one half is sorted**.

```mermaid
flowchart TD
    A["Rotated array [4, 5, 6, 7, 0, 1, 2]"] --> B["At each mid, at least one half is sorted"]
    B --> C["Compare a[mid] with a[lo] to identify the sorted half"]
    C --> D{"Is target inside that sorted half?"}
    D -->|Yes| E["Binary search within it"]
    D -->|No| F["Recurse into the other half"]
```

*Figure 7 — In a rotated array, always recurse into the half the target can occupy.*

```cpp
#include <vector>

// Search in a rotated sorted array with DISTINCT values.
int searchRotated(const std::vector<int>& a, int target) {
    int lo = 0, hi = static_cast<int>(a.size()) - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] == target) return mid;

        if (a[lo] <= a[mid]) {                       // left half [lo, mid] sorted
            if (a[lo] <= target && target < a[mid]) hi = mid - 1;
            else                                    lo = mid + 1;
        } else {                                     // right half [mid, hi] sorted
            if (a[mid] < target && target <= a[hi]) lo = mid + 1;
            else                                    hi = mid - 1;
        }
    }
    return -1;
}
```

> [!NOTE]
> With **duplicates** (`[1, 1, 1, 3, 1]`), `a[lo] == a[mid]` cannot tell you
> which half is sorted. Degrade gracefully by shrinking one endpoint and fall
> back to `O(n)` worst case.

### 8.2 Find peak element

A **peak** is an index strictly greater than its neighbours. If `a[mid] < a[mid+1]`
you are on an uphill slope — a peak lies to the right; otherwise to the left.

```cpp
#include <vector>

// Returns the index of any peak. a[-1] and a[n] are treated as -infinity.
int findPeak(const std::vector<int>& a) {
    int lo = 0, hi = static_cast<int>(a.size()) - 1;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] < a[mid + 1]) lo = mid + 1;   // ascending: peak is to the right
        else                     hi = mid;        // descending: peak is here or left
    }
    return lo;
}
```

### 8.3 Minimum in a rotated array

The pivot (smallest element) can be found by comparing `a[mid]` with `a[hi]`.

```cpp
#include <vector>

// Minimum of a rotated sorted array with distinct values.
int findMinRotated(const std::vector<int>& a) {
    int lo = 0, hi = static_cast<int>(a.size()) - 1;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] > a[hi]) lo = mid + 1;   // min is strictly to the right
        else                hi = mid;        // min is here or to the left
    }
    return a[lo];
}
```

## 9. Other Search Algorithms

| Algorithm | Precondition | Time | Notes |
|-----------|--------------|------|-------|
| Linear | none | O(n) | works anywhere; the fallback |
| Binary | sorted, random access | O(log n) | the default on arrays |
| Jump | sorted | O(√n) | ~√n jumps + ~√n linear steps; good when backward seeks are costly |
| Interpolation | sorted + **uniformly distributed** | O(log log n) avg, O(n) worst | guesses position from values |
| Exponential | sorted | O(log i), `i` = answer index | great when target is **near the front** |
| Ternary | **unimodal** | O(log n) | finds max/min of a unimodal function |

**Jump search** — jump in blocks of `√n` until overshooting, then scan back.

```cpp
#include <vector>
#include <cmath>
#include <algorithm>

int jumpSearch(const std::vector<int>& a, int target) {
    int n = static_cast<int>(a.size());
    int step = static_cast<int>(std::sqrt(static_cast<double>(n)));
    int prev = 0;
    while (a[std::min(step, n) - 1] < target) {      // jump until overshoot
        prev = step;
        step += static_cast<int>(std::sqrt(static_cast<double>(n)));
        if (prev >= n) return -1;
    }
    while (a[prev] < target) {                        // linear scan the block
        if (++prev == std::min(step, n)) return -1;
    }
    return (a[prev] == target) ? prev : -1;
}
```

**Interpolation search** — estimate the index by linear interpolation of values.
Blazing on uniform data, degrades to `O(n)` on skewed data.

```cpp
#include <vector>

int interpolationSearch(const std::vector<int>& a, int target) {
    int lo = 0, hi = static_cast<int>(a.size()) - 1;
    while (lo <= hi && target >= a[lo] && target <= a[hi]) {
        if (a[lo] == a[hi]) return (a[lo] == target) ? lo : -1;
        long long pos = lo + static_cast<long long>(hi - lo)
                               * (target - a[lo]) / (a[hi] - a[lo]);
        int p = static_cast<int>(pos);
        if (a[p] == target) return p;
        if (a[p] < target) lo = p + 1;
        else               hi = p - 1;
    }
    return -1;
}
```

**Exponential search** — double the bound until you pass the target, then binary
search the bracket. Ideal for **unbounded** or effectively infinite arrays.

```cpp
#include <vector>
#include <algorithm>

int exponentialSearch(const std::vector<int>& a, int target) {
    int n = static_cast<int>(a.size());
    if (n == 0) return -1;
    if (a[0] == target) return 0;
    int bound = 1;
    while (bound < n && a[bound] < target) bound *= 2;
    int lo = bound / 2, hi = std::min(bound, n - 1);
    while (lo <= hi) {                                 // standard binary search
        int mid = lo + (hi - lo) / 2;
        if (a[mid] == target) return mid;
        if (a[mid] < target) lo = mid + 1;
        else                 hi = mid - 1;
    }
    return -1;
}
```

**Ternary search** — for a **unimodal** function (rises then falls), compare two
thirds-points and discard the outer third.

```cpp
#include <functional>

// Returns f's value at its maximum on [lo, hi]; f must be strictly unimodal.
double ternarySearch(double lo, double hi,
                     const std::function<double(double)>& f) {
    for (int i = 0; i < 200; ++i) {           // fixed iterations beat a float epsilon
        double m1 = lo + (hi - lo) / 3.0;
        double m2 = hi - (hi - lo) / 3.0;
        if (f(m1) < f(m2)) lo = m1;           // max is right of m1
        else               hi = m2;            // max is left of m2
    }
    return f((lo + hi) / 2.0);
}
```

> [!WARNING]
> Ternary search requires a **strictly unimodal** function. On data with plateaus
> or multiple peaks it converges to the wrong answer. Also, prefer binary search
> on the **derivative** (slope sign) when a discrete integer maximum is enough —
> it uses fewer evaluations.

## 10. The Standard Library

### 10.1 C++ `<algorithm>`

```cpp
#include <algorithm>
#include <vector>
#include <iostream>
#include <iterator>

int main() {
    std::vector<int> v = {1, 3, 3, 3, 5, 7};

    bool found = std::binary_search(v.begin(), v.end(), 3);   // true (bool only)

    auto lb = std::lower_bound(v.begin(), v.end(), 3);        // first >= 3  (idx 1)
    auto ub = std::upper_bound(v.begin(), v.end(), 3);        // first >  3  (idx 4)

    auto range = std::equal_range(v.begin(), v.end(), 3);     // {lb, ub}
    std::cout << std::distance(v.begin(), lb) << ' '          // 1
              << std::distance(v.begin(), ub) << '\n';        // 4

    // Insert 3 keeping order:
    v.insert(std::lower_bound(v.begin(), v.end(), 3), 3);
    return 0;
}
```

| Function | Returns | Complexity |
|----------|---------|------------|
| `std::binary_search` | `bool` — present? | O(log n) |
| `std::lower_bound` | iterator to first `>= value` | O(log n) |
| `std::upper_bound` | iterator to first `> value` | O(log n) |
| `std::equal_range` | pair `{lower, upper}` | O(log n) |

> [!WARNING]
> `std::binary_search` returns only a **bool**, never an index. If you need the
> position, use `lower_bound` and compare. All four assume the range is
> **partitioned** by the predicate (i.e. sorted for an ordering).

### 10.2 C# `Array.BinarySearch`

```csharp
using System;

int[] a = { 1, 3, 5, 7, 9 };
int idx = Array.BinarySearch(a, 5);        // 2 (found)
int miss = Array.BinarySearch(a, 4);       // negative: bitwise complement of insert pos

// Recover the lower_bound (insertion point) from the negative result:
int lb = miss < 0 ? ~miss : miss;          // ~(-3) == 2
Console.WriteLine(lb);                     // 2

// Compiled custom comparer:
int idx2 = Array.BinarySearch(a, 5, Comparer<int>.Default);
```

> [!NOTE]
> `Array.BinarySearch` returns the complement `~insertionPoint` when the value is
> absent — cheap way to get `lower_bound` without a second search. It also
> requires the array to be **already sorted**.

## 11. Complexity Analysis

| Algorithm | Best | Average | Worst | Space | Precondition |
|-----------|------|---------|-------|-------|--------------|
| Linear search | O(1) | O(n) | O(n) | O(1) | none |
| Binary search (iterative) | O(1) | O(log n) | O(log n) | O(1) | sorted, random access |
| Binary search (recursive) | O(1) | O(log n) | O(log n) | O(log n) | sorted, random access |
| `lower_bound` / `upper_bound` | O(1) | O(log n) | O(log n) | O(1) | sorted |
| Jump search | O(1) | O(√n) | O(√n) | O(1) | sorted |
| Interpolation search | O(1) | O(log log n) | O(n) | O(1) | sorted, uniform |
| Exponential search | O(1) | O(log i) | O(log n) | O(1) | sorted |
| Ternary search (unimodal) | O(1) | O(log n) | O(log n) | O(1) | unimodal |

**Why the numbers hold:**

- **Binary search** halves the window each step; the number of halvings to reach
  size 1 is `log₂ n`. The recursive form adds `O(log n)` call-stack space.
- **Jump search** uses `√n` jumps and then up to `√n` linear steps → `O(√n)`;
  it trades binary search's `log n` for fewer expensive random accesses.
- **Interpolation search** estimates the index; on uniform data the error shrinks
  superlinearly (`log log n`), but adversarial/skewed data forces `O(n)`.
- **Ternary search** removes a third per iteration ⇒ `log_{3/2} n`, still `O(log n)`
  (a constant-factor difference from binary search, not a class change).

---

> **Next:** [Practice — Searching Algorithms](practice.md)
