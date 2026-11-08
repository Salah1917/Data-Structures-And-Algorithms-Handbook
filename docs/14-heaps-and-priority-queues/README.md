# Heaps and Priority Queues

> **Lesson 14 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — A **binary heap** is a *complete* tree stored in an array that gives
> O(1) peek at the minimum/maximum and O(log n) insert/extract, powering priority
> queues, heapsort, top-K, and streaming medians. Building a heap is **O(n)** via
> bottom-up heapify, and a heap is **not** a BST — it only orders each parent
> against its children.

## Table of Contents

- [1. Intuition](#1-intuition)
- [2. Formal Definitions](#2-formal-definitions)
- [3. Binary Heaps](#3-binary-heaps)
- [4. Heap Operations](#4-heap-operations)
- [5. Priority Queues](#5-priority-queues)
- [6. Complexity Analysis](#6-complexity-analysis)
- [7. Common Patterns and Applications](#7-common-patterns-and-applications)
- [8. Worked Examples](#8-worked-examples)

---

## 1. Intuition

A **binary heap** is a *complete* binary tree with the heap property, and it is
stored in a plain array — no pointers at all. Completeness is what makes the
array layout work: because the tree fills left to right, a node's position in the
array encodes its parent and children by pure arithmetic. Because the extremum
always sits at the root, a heap is the natural engine behind every **priority
queue**: "give me the smallest (or largest) element so far, fast."

## 2. Formal Definitions

| Term | Definition |
|------|-----------|
| **Complete binary tree** | All levels full except possibly the last, which fills left to right. |
| **Binary heap** | A *complete* binary tree satisfying the heap property: in a **min-heap**, every parent ≤ its children; in a **max-heap**, every parent ≥ its children. |

Key invariant to remember:

- **Heap invariant:** parent dominates both children (there is *no* left/right
  ordering — a heap is **not** a BST).

## 3. Binary Heaps

A **binary heap** is a *complete* binary tree with the heap property, and it is
stored in a plain array — no pointers at all. Completeness is what makes the
array layout work: because the tree fills left to right, a node's position in the
array encodes its parent and children by pure arithmetic.

For a **0-indexed** array:

| Relationship | Formula |
|--------------|---------|
| Parent of `i` | `(i − 1) / 2` (integer division) |
| Left child of `i` | `2·i + 1` |
| Right child of `i` | `2·i + 2` |

```mermaid
flowchart LR
    subgraph TREE["Min-heap as a tree"]
        direction TB
        T0["idx 0 · 1"] --> T1["idx 1 · 3"]
        T0 --> T2["idx 2 · 6"]
        T1 --> T3["idx 3 · 5"]
        T1 --> T4["idx 4 · 9"]
        T2 --> T5["idx 5 · 8"]
    end
    subgraph ARR["Same heap as an array"]
        direction LR
        A0["[0]=1"] --> A1["[1]=3"] --> A2["[2]=6"] --> A3["[3]=5"] --> A4["[4]=9"] --> A5["[5]=8"]
    end
    TREE -.-> ARR
```

*Figure 1 — A complete min-heap: the tree on the left is stored verbatim in the array on the right, with index formulas for parent/child navigation.*

> [!WARNING]
> The formulas change for **1-indexed** arrays (common in textbooks): parent is
> `i / 2`, children are `2·i` and `2·i + 1`. Mixing a 0-indexed array with
> 1-indexed formulas is a classic source of silent bugs — pick one convention and
> stick to it. The C++ code here is **0-indexed**.

## 4. Heap Operations

Only two primitives are needed: **sift-up** (bubble a node toward the root) and
**sift-down** (bubble a node toward the leaves). Everything else composes them.

### Sift-up (used by insert)

Append the new value at the end of the array, then swap it upward while it is
smaller than its parent (for a min-heap).

```mermaid
flowchart TD
    S0["insert 2 → array 1, 3, 6, 5, 9, 8, 2"] --> S1["2 at idx 6; parent idx 2 holds 6"]
    S1 --> S2["2 < 6 → swap → 1, 3, 2, 5, 9, 8, 6"]
    S2 --> S3["now at idx 2; parent idx 0 holds 1"]
    S3 --> S4["2 > 1 → stop. Heap valid again"]
```

*Figure 2 — Sift-up: the new element rises while it beats its parent, in O(log n) swaps.*

### Sift-down (used by extract-min)

Replace the root with the last element, shrink the array, then repeatedly swap
with the *smaller* child until the heap property is restored.

```mermaid
flowchart TD
    D0["extract-min: remove 1, move last (6) to root"] --> D1["array 6, 3, 2, 5, 9, 8"]
    D1 --> D2["children of idx 0 are 3 and 2; smaller is 2 (idx 2)"]
    D2 --> D3["6 > 2 → swap → 2, 3, 6, 5, 9, 8"]
    D3 --> D4["at idx 2; only child is 8 (idx 5)"]
    D4 --> D5["6 < 8 → stop. Min is 2, heap valid"]
```

*Figure 3 — Sift-down: the root sinks toward the leaves by swapping with its smaller child, in O(log n) swaps.*

### Build-heap in O(n) via heapify

Naively, inserting `n` elements one at a time is O(n log n). But building a heap
by sifting down **from the last internal node up to the root** costs only **O(n)**.

Why? Sift-down cost is proportional to a node's height. In a complete tree there
are ~`n/2` leaves (height 0), ~`n/4` nodes of height 1, ~`n/8` of height 2, and so
on. The total work is the sum `Σ (n / 2^{h+1}) · h`, which converges to a
constant times `n` — **O(n)**, not O(n log n).

```cpp
#include <vector>
#include <algorithm>

// Bottom-up heapify: O(n). Array is a min-heap on return.
void heapify(std::vector<int>& a) {
    int n = static_cast<int>(a.size());
    for (int i = n / 2 - 1; i >= 0; --i) {   // last internal node → root
        // siftDown(i)
        int j = i;
        while (true) {
            int smallest = j;
            int l = 2 * j + 1, r = 2 * j + 2;
            if (l < n && a[l] < a[smallest]) smallest = l;
            if (r < n && a[r] < a[smallest]) smallest = r;
            if (smallest == j) break;
            std::swap(a[j], a[smallest]);
            j = smallest;
        }
    }
}
```

### A complete min-heap class

```cpp
#include <vector>
#include <stdexcept>

class MinHeap {
    std::vector<int> data;

    int parent(int i) const { return (i - 1) / 2; }
    int left(int i)   const { return 2 * i + 1; }
    int right(int i)  const { return 2 * i + 2; }

    void siftUp(int i) {
        while (i > 0 && data[i] < data[parent(i)]) {
            std::swap(data[i], data[parent(i)]);
            i = parent(i);
        }
    }
    void siftDown(int i) {
        int n = static_cast<int>(data.size());
        while (true) {
            int smallest = i;
            int l = left(i), r = right(i);
            if (l < n && data[l] < data[smallest]) smallest = l;
            if (r < n && data[r] < data[smallest]) smallest = r;
            if (smallest == i) break;
            std::swap(data[i], data[smallest]);
            i = smallest;
        }
    }

public:
    void push(int x) {
        data.push_back(x);
        siftUp(static_cast<int>(data.size()) - 1);
    }
    int top() const {
        if (data.empty()) throw std::runtime_error("heap is empty");
        return data[0];
    }
    int pop() {
        int result = top();
        data[0] = data.back();
        data.pop_back();
        if (!data.empty()) siftDown(0);
        return result;
    }
    bool empty() const { return data.empty(); }
    int  size()  const { return static_cast<int>(data.size()); }
};
```

## 5. Priority Queues

`std::priority_queue` is the standard "heap" container. By default it is a
**max-heap**; pass `std::greater<>` to get a **min-heap**.

```cpp
#include <queue>
#include <vector>
#include <functional>
#include <iostream>

int main() {
    // Max-heap (default): largest element on top.
    std::priority_queue<int> maxHeap;
    maxHeap.push(3); maxHeap.push(1); maxHeap.push(4);
    std::cout << maxHeap.top();          // 4

    // Min-heap: smallest element on top.
    std::priority_queue<int, std::vector<int>, std::greater<int>> minHeap;
    minHeap.push(3); minHeap.push(1); minHeap.push(4);
    std::cout << minHeap.top();          // 1
}
```

> [!TIP]
> For a **custom** priority, supply a comparator — either a functor struct or a
> lambda. The comparator's `operator()` must return `true` when its *first*
> argument has **lower** priority than its second (i.e. it may end up deeper in
> the heap).

```cpp
// A min-heap of nodes keyed by `dist`, ordered "closest first".
struct Item { int dist; int id; };
struct CompareDist {
    bool operator()(const Item& a, const Item& b) const { return a.dist > b.dist; }
};
std::priority_queue<Item, std::vector<Item>, CompareDist> pq;
```

In **.NET**, `PriorityQueue<TElement, TPriority>` is a **min-heap** by default
(smallest priority dequeues first); pass a custom `IComparer<TPriority>` for a
max-heap.

```csharp
// .NET 6+: min-heap by default.
var pq = new PriorityQueue<string, int>();
pq.Enqueue("low", 5);
pq.Enqueue("high", 1);
Console.WriteLine(pq.Dequeue());     // "high" (priority 1 comes out first)

// Max-heap via a reversed comparer.
var maxHeap = new PriorityQueue<string, int>(Comparer<int>.Create((a, b) => b.CompareTo(a)));
maxHeap.Enqueue("a", 1);
maxHeap.Enqueue("b", 9);
Console.WriteLine(maxHeap.Dequeue()); // "b"
```

> [!NOTE]
> `SortedSet<T>` is a different tool: it is a self-balancing (red-black) tree that
> keeps elements fully **sorted**, supporting ordered iteration, `Min`/`Max`,
> `GetViewBetween`, and O(log n) add/remove/contains. Use a heap when you only
> need the extreme element; use `SortedSet<T>` when you need *all* elements in
> order or range queries.

## 6. Complexity Analysis

| Operation | Time | Note |
|-----------|------|------|
| `top` (peek min/max) | **O(1)** | The extremum is always at index 0. |
| `push` (insert) | **O(log n)** | Sift-up: height is `log n`. |
| `pop` (extract) | **O(log n)** | Sift-down from the root. |
| `build-heap` | **O(n)** | Bottom-up heapify — *not* O(n log n). |
| Heapsort | **O(n log n)** | O(n) build + `n` extracts at O(log n). |
| Search arbitrary value | **O(n)** | Heaps order parents vs. children, not siblings. |
| Merge two heaps | O(n) | Concatenate and heapify. |

> [!NOTE]
> **Amortization aside.** `build-heap`'s O(n) is a genuine worst-case bound, not
> amortized. The sum `Σ h·(n / 2^{h+1})` is dominated by the many low-height nodes
> and converges to `2n` swaps — a constant times `n`.

## 7. Common Patterns and Applications

- **Heapsort** — build a heap, then extract the max `n` times into the array's
  tail. Full treatment in
  [Sorting Algorithms](../19-sorting-algorithms/README.md).
- **Top-K / kth largest** — keep a size-`k` heap; anything smaller than the top is
  irrelevant. O(n log k).
- **Merge k sorted streams** — a k-way merge with a min-heap of the k current
  heads. O(N log k) for N total elements.
- **Streaming median** — a max-heap for the lower half plus a min-heap for the
  upper half. O(log n) per element.
- **Task scheduling / Dijkstra** — repeatedly pull the best candidate with a
  priority queue. See [Graph Algorithms](../18-graph-algorithms/README.md).
- **Event simulation, Huffman coding** — greedy algorithms driven by a priority
  queue. See [Greedy Algorithms](../24-greedy-algorithms/README.md).

> [!TIP]
> "Kth largest" and "top-K" are really the *same* pattern: maintain a bounded heap
> whose size is `k`. When the heap exceeds `k`, pop the weakest element. This
> keeps memory at O(k) and time at O(n log k) — far better than sorting O(n log n)
> when `k ≪ n`.

## 8. Worked Examples

### Example 1 — Kth Largest Element in an Array

1. **Problem:** Given an unsorted array and an integer `k`, return the `k`-th
   largest element (e.g. `nums = [3,2,1,5,6,4]`, `k = 2` → `5`).
2. **Intuition:** The `k` largest elements are all that matter. A **min-heap of
   size `k`** keeps exactly those, with the smallest of them sitting on top —
   which is precisely the answer.
3. **Approach:**
   - Push each element onto a min-heap.
   - If the heap grows beyond `k`, pop the smallest.
   - After the pass, the heap holds the `k` largest, and `top()` is the `k`-th
     largest.
4. **Solution:**
   ```cpp
   #include <vector>
   #include <queue>
   #include <functional>

   int findKthLargest(const std::vector<int>& nums, int k) {
       std::priority_queue<int, std::vector<int>, std::greater<int>> minHeap;
       for (int x : nums) {
           minHeap.push(x);
           if (static_cast<int>(minHeap.size()) > k)
               minHeap.pop();               // evict the weakest
       }
       return minHeap.top();                // == kth largest
   }
   ```
5. **Complexity:** O(n log k) time, O(k) space. Sorting by comparison instead
   would be O(n log n).
6. **Edge cases:** `k == n` → returns the minimum (heap holds everything).
   `k == 1` → returns the maximum. Duplicate values are fine; a value equal to the
   current top is a valid candidate.

### Example 2 — Merge k Sorted Lists

1. **Problem:** Given `k` sorted linked lists, merge them into one sorted list.
2. **Intuition:** At any moment, the next output element is the smallest of the
   `k` current list heads. A **min-heap of `k` heads** finds that minimum in
   O(log k) instead of scanning all `k` heads.
3. **Approach:**
   - Push the head of each non-empty list into a min-heap.
   - Repeatedly pop the smallest node, append it, and push its `next` if any.
4. **Solution:**
   ```cpp
   #include <vector>
   #include <queue>

   struct ListNode {
       int val;
       ListNode* next;
       explicit ListNode(int v) : val(v), next(nullptr) {}
   };

   ListNode* mergeKLists(std::vector<ListNode*>& lists) {
       // Min-heap ordered by node value.
       auto cmp = [](ListNode* a, ListNode* b) { return a->val > b->val; };
       std::priority_queue<ListNode*, std::vector<ListNode*>, decltype(cmp)> pq(cmp);

       for (ListNode* node : lists)
           if (node) pq.push(node);

       ListNode dummy(0);
       ListNode* tail = &dummy;
       while (!pq.empty()) {
           ListNode* smallest = pq.top();
           pq.pop();
           tail->next = smallest;
           tail = smallest;
           if (smallest->next) pq.push(smallest->next);
       }
       return dummy.next;
   }
   ```
5. **Complexity:** O(N log k) time for `N` total nodes, O(k) space for the heap.
6. **Edge cases:** Empty `lists` → returns `nullptr`. Lists with `nullptr` heads
   are skipped. A `k` of 1 degenerates to returning that list unchanged.

### Example 3 — Median of a Data Stream

1. **Problem:** Design a structure that supports `addNum(int)` and
   `findMedian()` (the median of everything added so far).
2. **Intuition:** Split the data into a **lower half** and an **upper half**. A
   max-heap holds the lower half (so its top is the largest small value); a
   min-heap holds the upper half (its top is the smallest large value). The
   median is at the tops.
3. **Approach:** Keep the two halves balanced (`low.size() ∈ {high.size(),
   high.size() + 1}`). On insert, push into `low`, move `low`'s top into `high`,
   then move back if `high` overgrew. Median = `low.top()` (odd count) or the
   average of the two tops (even count).
4. **Solution:**
   ```cpp
   #include <queue>
   #include <vector>
   #include <functional>

   class MedianFinder {
       std::priority_queue<int> low;                                    // max-heap
       std::priority_queue<int, std::vector<int>, std::greater<int>> high; // min-heap

   public:
       void addNum(int num) {
           low.push(num);                 // tentatively into the lower half
           high.push(low.top());          // push the largest "low" upward
           low.pop();                     // keep halves ordered
           if (high.size() > low.size()) { // rebalance sizes
               low.push(high.top());
               high.pop();
           }
       }
       double findMedian() const {
           if (low.size() > high.size()) return low.top();
           return (low.top() + high.top()) / 2.0;
       }
   };
   ```
5. **Complexity:** O(log n) per `addNum`, O(1) per `findMedian`, O(n) space.
6. **Edge cases:** `findMedian` before any insert is undefined (guard it). Negative
   numbers and duplicates work fine. Use `2.0` (not `2`) so integer division does
   not truncate the average.

```mermaid
flowchart LR
    subgraph LOW["low: max-heap (lower half)"]
        L3["5"] --> L1["2"] --> L0["1"]
    end
    subgraph HIGH["high: min-heap (upper half)"]
        H6["6"] --> H8["8"] --> H9["9"]
    end
    LOW -.->|"median between the two tops"| HIGH
```

*Figure 4 — The two-heaps trick: the median lives between the max of the lower half and the min of the upper half.*

---

> **Next:** [Practice — Heaps and Priority Queues](practice.md)
