# Sorting Algorithms

> **Lesson 19 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — Sorting arranges elements in a defined order. Comparison sorts
> (bubble, insertion, selection, merge, quick, heap) can never beat
> `Ω(n log n)` in the worst case, but non-comparison sorts (counting, radix,
> bucket) reach `O(n)` when keys are bounded integers. In practice you call
> `std::sort` — but you must understand the underlying algorithms to choose the
> right one, reason about stability, and survive interviews.

## Table of Contents

- [1. Intuition](#1-intuition)
- [2. Visual Model](#2-visual-model)
- [3. Formal Definition](#3-formal-definition)
- [4. Elementary Sorts — O(n²)](#4-elementary-sorts--on)
- [5. Divide & Conquer — O(n log n)](#5-divide--conquer--on-log-n)
- [6. The Comparison Lower Bound](#6-the-comparison-lower-bound)
- [7. Non-Comparison Sorts](#7-non-comparison-sorts)
- [8. Implementation (C++)](#8-implementation-c)
- [9. Complexity Analysis](#9-complexity-analysis)
- [10. Choosing a Sort](#10-choosing-a-sort)
- [11. The Standard Library](#11-the-standard-library)

---

## 1. Intuition

Imagine a librarian reshelving a cart of returned books. She could compare books
one pair at a time and swap them until the shelf is ordered (**bubble sort**),
repeatedly pull out the smallest remaining book and shelve it next (**selection
sort**), or take one book and slide it into its correct place among the already
shelved ones (**insertion sort**).

Better organized libraries use **divide and conquer**: split the cart in half,
sort each half independently, then merge the two ordered piles (**merge sort**),
or pick a "middle" book and file everything smaller to its left and everything
larger to its right, then recurse (**quicksort**).

Sorting matters because it unlocks faster algorithms downstream: binary search
needs it, merging intervals needs it, deduplication, median-finding, and
grouping all become easy once data is ordered. It is the most studied problem in
computer science — and one of the most asked in interviews.

> [!NOTE]
> Sorting is a **preprocessing** step. Spending `O(n log n)` once often turns a
> repeated `O(n)` query into `O(log n)`, paying for itself quickly.

## 2. Visual Model

Sorting algorithms split into two families. **Comparison sorts** learn about the
data only by asking "is `a` less than `b`?". **Non-comparison sorts** exploit the
actual numeric values of the keys.

```mermaid
flowchart TD
    S["Sorting algorithms"] --> C["Comparison sorts"]
    S --> N["Non-comparison sorts"]
    C --> C1["Elementary O(n²)"]
    C --> C2["Efficient O(n log n)"]
    C1 --> C1a["Bubble"]
    C1 --> C1b["Selection"]
    C1 --> C1c["Insertion"]
    C2 --> C2a["Merge sort"]
    C2 --> C2b["Quicksort"]
    C2 --> C2c["Heap sort"]
    N --> N1["Counting sort"]
    N --> N2["Radix sort LSD"]
    N --> N3["Bucket sort"]
```

*Figure 1 — A taxonomy of sorting algorithms.*

The single most useful mental model is the **divide-and-conquer tree**. Merge
sort sorts each half, then merges; quicksort partitions, then sorts each side.

```mermaid
flowchart TD
    A["[38, 27, 43, 3, 9, 82, 10]"] --> B["[38, 27, 43, 3]"]
    A --> C["[9, 82, 10]"]
    B --> D["[38, 27]"]
    B --> E["[43, 3]"]
    C --> F["[9, 82]"]
    C --> G["[10]"]
    D --> H["[38]"]
    D --> I["[27]"]
    E --> J["[43]"]
    E --> K["[3]"]
    F --> L["[9]"]
    F --> M["[82]"]
```

*Figure 2 — Merge sort divides the array down to single elements (the leaves), then merges upward.*

## 3. Formal Definition

Let `a[0..n-1]` be an array of records. A **key** is the field we order by; the
**record** is the whole element.

- **Sorted order:** `a` is sorted ascending iff `a[i] ≤ a[i+1]` for all `0 ≤ i < n-1`.
- **Comparison sort:** an algorithm whose only operation on keys is `<` (and
  its derivatives `>`, `=`, `≤`, `≥`). It never inspects a key's value directly.
- **Stability:** a sort is **stable** if records with equal keys keep their
  original relative order. Sorting `[(A,1), (B,1)]` by the number yields `A`
  before `B` when stable. This matters for **multi-key sorting**: sort by the
  primary key first, then stably by the secondary key.
- **In-place:** uses `O(1)` (or `O(log n)` for recursion) auxiliary space
  beyond the input.
- **Adaptive:** runs faster on partially sorted input (best case beats worst
  case), e.g. insertion sort `O(n)` when already sorted.

> [!TIP]
> Stability is a property of the **algorithm**, not of the result. Quicksort on
> this handbook's `Lomuto` scheme is *not* stable, so it must never be used when
> equal keys carry meaning.

## 4. Elementary Sorts — O(n²)

These three are simple, in-place, and fast enough for tiny or nearly sorted
arrays. They are the building blocks inside hybrid library sorts.

### 4.1 Bubble sort

Repeatedly walk the array, swapping adjacent out-of-order pairs. After pass `i`,
the largest `i` elements are "bubbled" to the end. With a swap flag, an already
sorted array finishes in one pass — this makes it **adaptive** (`O(n)` best).

> [!WARNING]
> Plain bubble sort without the early-exit flag is **not** adaptive and always
> does `Θ(n²)` comparisons. Prefer insertion sort for nearly sorted input.

### 4.2 Selection sort

Find the minimum of the unsorted suffix and swap it into place. Always
`Θ(n²)` comparisons regardless of input, so **not adaptive**, but it performs at
most `n-1` swaps — useful when writes are expensive.

> [!WARNING]
> The classic "swap minimum into place" selection sort is **not stable**. The
> long-distance swap can jump an equal key past another.

### 4.3 Insertion sort

Grow a sorted prefix: insert each new element into its correct position by
shifting larger elements right. On nearly sorted (or small) data this is close
to `O(n)`, which is why real libraries switch to insertion sort for small
partitions.

```mermaid
flowchart LR
    subgraph Before["Insert key = 3"]
        direction LR
        A1["2"] --> A2["5"] --> A3["7"] --> A4["3*"]
    end
    subgraph After["Shift 5, 7 right; place 3"]
        direction LR
        B1["2"] --> B2["3"] --> B3["5"] --> B4["7"]
    end
    Before --> After
```

*Figure 3 — Insertion sort: the key is slid left past every larger element.*

## 5. Divide & Conquer — O(n log n)

### 5.1 Merge sort

Split the array in half, sort each half recursively, then **merge** two sorted
halves in linear time. The merge is the key step: walk both halves with two
pointers, repeatedly taking the smaller front element.

- Recurrence: `T(n) = 2T(n/2) + O(n)` → **O(n log n)** by the Master Theorem.
- **Stable** if ties take from the left half first.
- Needs `O(n)` auxiliary space for the merge buffer.

```mermaid
flowchart TD
    P["[2, 5, 7]  and  [3, 9]"] --> Q{"Compare fronts"}
    Q -->|"2 < 3"| R["take 2"]
    R --> S{"Compare 5 vs 3"}
    S -->|"3 smaller"| T["take 3"]
    T --> U["... continue until both empty"]
    U --> V["merged: [2, 3, 5, 7, 9]"]
```

*Figure 4 — The merge step: always take the smaller current front.*

### 5.2 Quicksort

Choose a **pivot**, **partition** so smaller elements sit left and larger sit
right, then recursively sort both sides. Average `O(n log n)`, in-place, but
worst case `O(n²)` when partitions are maximally unbalanced.

**Lomuto partition** (simple, one directional scan, pivot at `hi`):

```
pivot = a[hi]
i = lo - 1
for j in lo..hi-1:
    if a[j] <= pivot: swap(a[++i], a[j])
swap(a[i+1], a[hi])   // pivot to its final place
return i + 1
```

**Hoare partition** (two pointers moving toward each other, fewer swaps):

```
pivot = a[mid]
i = lo - 1 ; j = hi + 1
loop:
    do i++ while a[i] < pivot
    do j-- while a[j] > pivot
    if i >= j: return j
    swap(a[i], a[j])
```

```mermaid
flowchart TD
    A["[7, 2, 9, 4, 3]  pivot = a[4] = 3"] --> B["a[0]=7  >3  skip"]
    B --> C["a[1]=2  <=3  place at i+1"]
    C --> D["a[2]=9  >3  skip"]
    D --> E["a[3]=4  >3  skip"]
    E --> F["swap pivot in: [2, 3, 9, 4, 7]"]
    F --> G["pivot index = 1, a[1] is fixed"]
```

*Figure 5 — Lomuto partition walks left-to-right, then drops the pivot into its final slot.*

> [!WARNING]
> Always-choose-last pivot degrades to `O(n²)` on **already sorted** input
> because every partition splits `0 : n-1`. Use random or median-of-three pivots
> to make the worst case astronomically unlikely.

### 5.3 Heap sort

Build a **max-heap** (`O(n)` bottom-up), then repeatedly swap the root (the max)
to the end and sift the reduced heap down. This ties directly to
[Lesson 14 — Heaps & Priority Queues](../14-heaps-and-priority-queues/README.md).

```mermaid
flowchart TD
    A["Build max-heap from array  O(n)"] --> B["Swap root with last element"]
    B --> C["Shrink heap by 1"]
    C --> D["Sift new root down  O(log n)"]
    D --> E{"Heap size > 1?"}
    E -->|Yes| B
    E -->|No| F["Array is sorted ascending"]
```

*Figure 6 — Heap sort: build once, then extract the maximum n-1 times.*

## 6. The Comparison Lower Bound

Any comparison sort is a **decision tree**: internal nodes branch on `a < b`
and leaves are the `n!` possible orderings. A binary tree with `n!` leaves has
height at least `log₂(n!)`.

By **Stirling's approximation**, `log₂(n!) = n log₂ n − O(n)`, so any comparison
sort needs **`Ω(n log n)`** comparisons in the worst case. This is why no
comparison sort can be asymptotically faster than merge/quick/heap sort, and why
counting/radix/bucket sort must **not** be comparison sorts — they cheat by
looking at the values directly.

```mermaid
flowchart TD
    R{"a < b ?"} -->|Yes| L["a < b ordering"]
    R -->|No| M{"a < c ?"}
    M -->|Yes| N["..."]
    M -->|No| O["... n! leaves total"]
```

*Figure 7 — Every comparison sort is such a decision tree; its height bounds the comparisons.*

## 7. Non-Comparison Sorts

These beat `O(n log n)` by assuming the keys are **small integers** (or map to
them).

### 7.1 Counting sort

Count occurrences of each key in a `count[]` array, then emit keys in order.
Time `O(n + k)` where `k` is the key range. Best when `k = O(n)`; terrible when
`k` is huge (e.g. sorting two numbers near `10⁹`).

```mermaid
flowchart LR
    A["input: [1, 4, 1, 2, 4, 1]"] --> B["count keys 0..4"]
    B --> C["count = [0,3,1,0,2]"]
    C --> D["emit: 1,1,1,2,4,4"]
```

*Figure 8 — Counting sort records frequencies, then reads them back in key order.*

### 7.2 Radix sort (LSD)

Sort digit by digit, least-significant first, using a **stable** counting sort
per digit. After `d` passes the array is sorted. Time `O(d·(n + k))` with digit
base `k` (`k = 10` decimal). Requires non-negative integer keys (or an offset).

### 7.3 Bucket sort

Distribute elements into `n` buckets by value, sort each bucket (often with
insertion sort), then concatenate. Average `O(n)` for **uniformly distributed**
floating-point keys; worst `O(n²)` if all elements land in one bucket.

> [!NOTE]
> These sorts are **data-distribution dependent**. They are faster only when the
> key assumptions hold; otherwise fall back to comparison sorts.

## 8. Implementation (C++)

All snippets are C++17, standard library only.

### 8.1 Bubble sort

```cpp
#include <vector>
#include <algorithm>

void bubbleSort(std::vector<int>& a) {
    int n = static_cast<int>(a.size());
    for (int i = 0; i < n - 1; ++i) {
        bool swapped = false;
        for (int j = 0; j < n - 1 - i; ++j) {
            if (a[j] > a[j + 1]) {
                std::swap(a[j], a[j + 1]);
                swapped = true;
            }
        }
        if (!swapped) break;   // adaptive: O(n) on already-sorted input
    }
}
```

### 8.2 Selection sort

```cpp
void selectionSort(std::vector<int>& a) {
    int n = static_cast<int>(a.size());
    for (int i = 0; i < n - 1; ++i) {
        int minIdx = i;
        for (int j = i + 1; j < n; ++j)
            if (a[j] < a[minIdx]) minIdx = j;
        if (minIdx != i) std::swap(a[i], a[minIdx]);   // <= n-1 swaps total
    }
}
```

### 8.3 Insertion sort

```cpp
void insertionSort(std::vector<int>& a) {
    int n = static_cast<int>(a.size());
    for (int i = 1; i < n; ++i) {
        int key = a[i];
        int j = i - 1;
        while (j >= 0 && a[j] > key) {   // shift larger elements right
            a[j + 1] = a[j];
            --j;
        }
        a[j + 1] = key;
    }
}
```

### 8.4 Merge sort

```cpp
#include <vector>

static void merge(std::vector<int>& a, int lo, int mid, int hi,
                  std::vector<int>& buf) {
    for (int k = lo; k <= hi; ++k) buf[k] = a[k];   // copy to buffer
    int i = lo, j = mid + 1;
    for (int k = lo; k <= hi; ++k) {
        if (i > mid)            a[k] = buf[j++];     // left exhausted
        else if (j > hi)        a[k] = buf[i++];     // right exhausted
        else if (buf[j] < buf[i]) a[k] = buf[j++];   // strict < keeps stability
        else                    a[k] = buf[i++];
    }
}

static void mergeSortRec(std::vector<int>& a, int lo, int hi,
                         std::vector<int>& buf) {
    if (lo >= hi) return;                       // base case: 0 or 1 element
    int mid = lo + (hi - lo) / 2;               // overflow-safe midpoint
    mergeSortRec(a, lo, mid, buf);
    mergeSortRec(a, mid + 1, hi, buf);
    merge(a, lo, mid, hi, buf);
}

void mergeSort(std::vector<int>& a) {
    if (a.empty()) return;
    std::vector<int> buf(a.size());
    mergeSortRec(a, 0, static_cast<int>(a.size()) - 1, buf);
}
```

### 8.5 Quicksort (Lomuto + Hoare)

```cpp
#include <vector>
#include <algorithm>

int lomutoPartition(std::vector<int>& a, int lo, int hi) {
    int pivot = a[hi];
    int i = lo - 1;
    for (int j = lo; j < hi; ++j)
        if (a[j] <= pivot) std::swap(a[++i], a[j]);
    std::swap(a[i + 1], a[hi]);   // place pivot at its final index
    return i + 1;
}

void quickSortLomuto(std::vector<int>& a, int lo, int hi) {
    if (lo >= hi) return;
    int p = lomutoPartition(a, lo, hi);
    quickSortLomuto(a, lo, p - 1);
    quickSortLomuto(a, p + 1, hi);
}

int hoarePartition(std::vector<int>& a, int lo, int hi) {
    int pivot = a[lo + (hi - lo) / 2];   // middle pivot
    int i = lo - 1, j = hi + 1;
    while (true) {
        do { ++i; } while (a[i] < pivot);
        do { --j; } while (a[j] > pivot);
        if (i >= j) return j;            // j is the split boundary
        std::swap(a[i], a[j]);
    }
}

void quickSortHoare(std::vector<int>& a, int lo, int hi) {
    if (lo >= hi) return;
    int p = hoarePartition(a, lo, hi);
    quickSortHoare(a, lo, p);            // note: (lo, p), not (lo, p-1)
    quickSortHoare(a, p + 1, hi);
}
```

> [!TIP]
> **Lomuto** is easier to teach and returns the pivot's final index.
> **Hoare** does fewer swaps (~3× fewer in practice) but returns a boundary, not
> the pivot index, so recursion is `(lo, p)` and `(p+1, hi)`.

### 8.6 Heap sort

```cpp
#include <vector>
#include <algorithm>

static void siftDown(std::vector<int>& a, int n, int i) {
    while (true) {
        int largest = i;
        int l = 2 * i + 1, r = 2 * i + 2;
        if (l < n && a[l] > a[largest]) largest = l;
        if (r < n && a[r] > a[largest]) largest = r;
        if (largest == i) break;
        std::swap(a[i], a[largest]);
        i = largest;
    }
}

void heapSort(std::vector<int>& a) {
    int n = static_cast<int>(a.size());
    for (int i = n / 2 - 1; i >= 0; --i) siftDown(a, n, i);  // build max-heap
    for (int end = n - 1; end > 0; --end) {
        std::swap(a[0], a[end]);   // max goes to its final position
        siftDown(a, end, 0);       // restore heap on the prefix
    }
}
```

### 8.7 Counting sort, radix sort, bucket sort

```cpp
#include <vector>
#include <algorithm>

// Keys in [0, maxVal].
std::vector<int> countingSort(const std::vector<int>& a, int maxVal) {
    std::vector<int> count(maxVal + 1, 0);
    for (int x : a) ++count[x];
    std::vector<int> out;
    out.reserve(a.size());
    for (int v = 0; v <= maxVal; ++v)
        for (int k = 0; k < count[v]; ++k) out.push_back(v);
    return out;
}

// One stable pass over digit position `exp` (1, 10, 100, ...).
static void countByDigit(std::vector<int>& a, int exp) {
    int n = static_cast<int>(a.size());
    std::vector<int> out(n);
    int count[10] = {0};
    for (int i = 0; i < n; ++i) ++count[(a[i] / exp) % 10];
    for (int d = 1; d < 10; ++d) count[d] += count[d - 1];  // prefix sums
    for (int i = n - 1; i >= 0; --i) {                      // right-to-left = stable
        int d = (a[i] / exp) % 10;
        out[--count[d]] = a[i];
    }
    a = out;
}

// Non-negative integers only.
void radixSort(std::vector<int>& a) {
    if (a.empty()) return;
    int maxVal = *std::max_element(a.begin(), a.end());
    for (int exp = 1; maxVal / exp > 0; exp *= 10)
        countByDigit(a, exp);
}

// Uniform doubles in [0, 1).
void bucketSort(std::vector<double>& a) {
    int n = static_cast<int>(a.size());
    if (n == 0) return;
    std::vector<std::vector<double>> buckets(n);
    for (double x : a) {
        int idx = static_cast<int>(x * n);
        if (idx == n) idx = n - 1;          // guard x == 1.0
        buckets[idx].push_back(x);
    }
    for (auto& b : buckets) std::sort(b.begin(), b.end());
    int idx = 0;
    for (auto& b : buckets)
        for (double x : b) a[idx++] = x;
}
```

### 8.8 C# — the built-in sorts

```csharp
// Array.Sort / List.Sort are introspective (introsort-like): O(n log n) avg.
int[] nums = { 7, 2, 9, 4, 3 };
Array.Sort(nums);                       // ascending, in place

var list = new List<int> { 7, 2, 9 };
list.Sort();                            // List<T>.Sort

// Stable sort via LINQ (does NOT mutate the source).
var stable = nums.OrderBy(x => x).ToArray();

// Reverse / custom comparators.
Array.Sort(nums, (x, y) => y.CompareTo(x));            // descending
Array.Sort(people, (a, b) => a.Age.CompareTo(b.Age));  // by key
```

## 9. Complexity Analysis

The **master table** below covers every sort in this chapter. "Stable" and
"In-place" are properties of the algorithm.

| Algorithm | Best | Average | Worst | Space | Stable | In-place | Adaptive |
|-----------|------|---------|-------|-------|:------:|:--------:|:--------:|
| Bubble sort | O(n) | O(n²) | O(n²) | O(1) | Yes | Yes | Yes |
| Selection sort | O(n²) | O(n²) | O(n²) | O(1) | No | Yes | No |
| Insertion sort | O(n) | O(n²) | O(n²) | O(1) | Yes | Yes | Yes |
| Merge sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes | No | No |
| Quicksort | O(n log n) | O(n log n) | O(n²) | O(log n) | No | Yes | No |
| Heap sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No | Yes | No |
| Counting sort | O(n + k) | O(n + k) | O(n + k) | O(n + k) | Yes | No | No |
| Radix sort (LSD) | O(d(n + k)) | O(d(n + k)) | O(d(n + k)) | O(n + k) | Yes | No | No |
| Bucket sort | O(n + k) | O(n + k) | O(n²) | O(n + k) | Yes | No | No |

Assumptions: `k` = key range / number of buckets, `d` = number of digits.
Quicksort space is the recursion stack (average `O(log n)`, worst `O(n)`).

**Why the numbers are what they are:**

- **Elementary sorts** do `Θ(n²)` comparisons because each of `n` elements is
  compared against up to `n` others. Insertion/bubble improve to `O(n)` when the
  input is already sorted (best case).
- **Merge sort** follows `T(n) = 2T(n/2) + O(n)`: `log n` levels each doing
  `O(n)` merge work.
- **Quicksort** is `O(n log n)` when the pivot splits near the middle and
  `O(n²)` when it splits `0 : n-1` every time (the sorted-input trap).
- **Heap sort** builds the heap in `O(n)` (bottom-up) and does `n-1` extractions
  at `O(log n)` each.
- **Non-comparison sorts** break the `Ω(n log n)` barrier by reading key values,
  but pay `O(k)` or `O(d·n)` memory/time in the key range.

## 10. Choosing a Sort

```mermaid
flowchart TD
    A["Need to sort"] --> B{"Is stability required?"}
    B -->|Yes| C["Merge sort or std::stable_sort"]
    B -->|No| D{"Are keys small bounded integers?"}
    D -->|Yes| E{"Wide range, few digits?"}
    E -->|Yes| F["Radix / Counting sort"]
    E -->|No| G["std::sort (introsort)"]
    D -->|No| H{"Is the data nearly sorted?"}
    H -->|Yes| I["Insertion sort"]
    H -->|No| J{"Need guaranteed worst case?"}
    J -->|Yes| K["Heap sort / merge sort"]
    J -->|No| L["std::sort (quicksort-based)"]
    A --> M{"Only need k-th element?"}
    M -->|Yes| N["nth_element / quickselect O(n)"]
```

*Figure 9 — A decision guide for picking a sort.*

**Hybrid sorts** combine the best of each family:

- **Introsort** (used by `std::sort`): quicksort, but switch to heap sort once
  recursion depth exceeds `2·log n` (guarantees `O(n log n)` worst case), and to
  insertion sort for small partitions.
- **Timsort** (Python, Java objects): detect existing runs and merge them; the
  best practical sort for real-world, partially ordered data.

> [!TIP]
> In production, **use `std::sort`** unless you need stability
> (`std::stable_sort`) or only a partial order (`std::partial_sort`,
> `std::nth_element`). Hand-rolled quicksort is a top source of bugs.

## 11. The Standard Library

| Function | What it does | Complexity | Stable |
|----------|--------------|------------|:------:|
| `std::sort` | Full sort (introsort) | `O(n log n)` avg/worst | No |
| `std::stable_sort` | Full sort, preserves order | `O(n log n)`, `O(n log² n)` worst | Yes |
| `std::partial_sort` | Sort the first `k` elements | `O(n log k)` | No |
| `std::nth_element` | Put the `n`-th element in place | `O(n)` average | No |
| `std::is_sorted` | Check ordering | `O(n)` | — |
| `std::sort` (C#: `Array.Sort`) | Full sort | `O(n log n)` avg | No |

```cpp
#include <algorithm>
#include <vector>
#include <iostream>

int main() {
    std::vector<int> v = {5, 1, 4, 2, 8, 0};

    std::sort(v.begin(), v.end());               // 0 1 2 4 5 8

    std::partial_sort(v.begin(), v.begin() + 3, v.end());  // smallest 3 sorted

    // The 3rd smallest (0-based index 2) at position 2; rest unordered.
    std::nth_element(v.begin(), v.begin() + 2, v.end());

    // Custom comparator: sort by absolute value.
    std::sort(v.begin(), v.end(),
              [](int x, int y) { return std::abs(x) < std::abs(y); });

    std::stable_sort(v.begin(), v.end());        // keeps equal keys' order
    return 0;
}
```

> [!WARNING]
> `std::sort` needs a **strict weak ordering**: the comparator must return
> `false` for equal elements (`a < b`, never `a <= b`). A comparator that is not
> strict suggests **undefined behavior** and can crash or corrupt the sort.

---

> **Next:** [Practice — Sorting Algorithms](practice.md)
