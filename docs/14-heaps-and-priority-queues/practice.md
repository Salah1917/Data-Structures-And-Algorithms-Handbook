# Heaps and Priority Queues — Practice

> **Lesson 14 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [1. Warm-Up Questions](#1-warm-up-questions)
- [2. Guided Exercises](#2-guided-exercises)
- [3. Practice Problems](#3-practice-problems)
- [4. Complexity Review](#4-complexity-review)
- [5. Common Mistakes](#5-common-mistakes)
- [6. Interview Questions](#6-interview-questions)
- [7. Key Takeaways](#7-key-takeaways)
- [8. Further Reading](#8-further-reading)

---

## 1. Warm-Up Questions

- State the heap property for a min-heap and a max-heap.
- For a 0-indexed array, what are the parent and children of index `i`?
- Which primitive powers insert, and which powers extract?
- Why is bottom-up `build-heap` O(n) instead of O(n log n)?
- Is `std::priority_queue` a min-heap or a max-heap by default? How do you get the
  other?
- Why is a heap **not** a BST? What order does it guarantee, and what does it not?

## 2. Guided Exercises

1. **Array ↔ tree.** Given the array `[1, 3, 6, 5, 9, 8]`, draw the corresponding
   complete tree and verify the min-heap property at every node.
2. **Trace sift-up.** Insert `2` into the heap above, showing each swap and the
   parent comparison until the invariant is restored. Compare with Figure 2.
3. **Trace sift-down.** Extract the min from `[1, 3, 6, 5, 9, 8]`, showing the
   root replacement and each swap with the smaller child. Compare with Figure 3.
4. **Build vs repeated push.** Build a heap from `n` random values first with
   `heapify`, then with `n` `push` calls. Explain the cost difference.
5. **Bounded heap.** Given a stream, maintain the `k` largest values using a
   size-`k` min-heap. Which element do you evict, and what is the final `top()`?

## 3. Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Implement `build-heap` and verify it is faster than `n` pushes | Medium | Bottom-up heapify |
| 2 | Kth largest element in an array | Medium | Bounded min-heap |
| 3 | Merge k sorted lists | Medium | k-way heap merge |
| 4 | Find the k closest points to the origin | Medium | Bounded max-heap |
| 5 | Median of a number stream | Hard | Two heaps |
| 6 | Sliding-window median | Hard | Two heaps + lazy deletion |
| 7 | Reorganize string so no two adjacent chars match | Medium | Max-heap / greedy |
| 8 | Schedule tasks with a cooldown period | Medium | Heap + queue (see [Greedy Algorithms](../24-greedy-algorithms/README.md)) |
| 9 | Merge k sorted arrays of different lengths | Hard | Heap of iterators |

## 4. Complexity Review

| Operation | Time | Space |
|-----------|------|-------|
| Heap peek (min or max) | O(1) | O(1) |
| Heap insert (`push`) | O(log n) | O(1) |
| Heap extract (`pop`) | O(log n) | O(1) |
| Build-heap (`heapify`) | **O(n)** | O(1) extra |
| Heapsort | O(n log n) | O(1) extra |
| Top-K / kth largest | O(n log k) | O(k) |
| Merge k sorted lists | O(N log k) | O(k) |
| Streaming median (`addNum`) | O(log n) | O(n) |
| Streaming median (`findMedian`) | O(1) | O(1) |
| Search arbitrary value in a heap | O(n) | O(1) |

## 5. Common Mistakes

> [!WARNING]
> **Wrong child index (or off-by-one).** In a 0-indexed heap the children of `i`
> are `2i+1` and `2i+2`; in a 1-indexed heap they are `2i` and `2i+1`. Mixing the
> two produces a heap that *looks* sorted sometimes and silently corrupts others.
> State your indexing convention and verify `parent(left(i)) == i`.

> [!WARNING]
> **Confusing a heap with a BST.** A heap orders each parent against its children
> only — there is **no** left/right ordering. `[1, 3, 2]` and `[1, 2, 3]` are both
> valid min-heaps. In-order traversal of a heap does **not** yield sorted output,
> and you cannot binary-search a heap. A heap gives you the extreme; a BST gives
> you order.

> [!WARNING]
> **Assuming `build-heap` is O(n log n).** The bottom-up heapify is **O(n)**. Doing
> `n` individual `push` calls (each a sift-up) is the O(n log n) version — correct
> but slower to build.

> [!WARNING]
> **`std::priority_queue` default is a max-heap.** Reaching for it expecting a
> min-heap and forgetting `std::greater<>` silently reverses your results.

## 6. Interview Questions

- **Q.** How is a heap stored without pointers? **A.** As a complete tree in an
  array, with parent `(i−1)/2` and children `2i+1`, `2i+2`.
- **Q.** Difference between `build-heap` and repeated insertion? **A.**
  `build-heap` is O(n); repeated `push` is O(n log n).
- **Q.** Find the kth largest in O(n) average — how? **A.** Quickselect (partition
  around a pivot), O(n) average but O(n²) worst; the heap method is O(n log k) with
  a guaranteed bound.
- **Q.** Is `std::priority_queue` a min-heap or max-heap? **A.** Max-heap by
  default; use `std::greater<>` for a min-heap.

## 7. Key Takeaways

- A **binary heap** is a complete tree in an **array**: parent `(i−1)/2`, children
  `2i+1`/`2i+2`.
- **Sift-up** powers insert; **sift-down** powers extract; both are O(log n).
- **build-heap** via bottom-up heapify is **O(n)**.
- A heap is **not** a BST — it only guarantees parent-vs-child order.
- Bounded heaps solve **top-K / kth largest**; two heaps solve the **streaming
  median**; k-way heaps **merge sorted streams**.
- `std::priority_queue` is a **max-heap** by default; pass `std::greater<>` for a
  min-heap.

## 8. Further Reading

- CLRS, *Introduction to Algorithms* — Chapter 6 (Heapsort/Priority Queues).
- Sedgewick & Wayne, *Algorithms* (4th ed.) — Section 2.4 (Priority Queues).
- [cppreference — `std::priority_queue`](https://en.cppreference.com/w/cpp/container/priority_queue)
- [.NET `PriorityQueue<TElement, TPriority>`](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.priorityqueue-2)
- [.NET `SortedSet<T>`](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.sortedset-1)
- [Big-O Cheat Sheet](https://www.bigocheatsheet.com/)

---

> **Next:** [Lesson 15 — Tries](../15-tries/README.md)
