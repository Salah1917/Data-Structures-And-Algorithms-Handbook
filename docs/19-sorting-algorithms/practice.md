# Sorting Algorithms — Practice

> **Lesson 19 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [12. Guided Exercises](#12-guided-exercises)
- [13. Warm-Up Questions](#13-warm-up-questions)
- [14. Common Mistakes](#14-common-mistakes)
- [15. Complexity Review](#15-complexity-review)
- [16. Key Takeaways](#16-key-takeaways)
- [17. Practice Problems](#17-practice-problems)
- [18. Further Reading](#18-further-reading)

---

## 12. Guided Exercises

Work each problem on your own first, then compare against the solution.

### Example 1 — Implement merge sort

1. **Problem:** Sort an integer array with merge sort in `O(n log n)`, stable.
2. **Intuition:** Sorting two sorted halves is the easy part; recurse until the
   halves are single elements (trivially sorted), then merge upward.
3. **Approach:**
   - Base case: a range of 0 or 1 element is sorted.
   - Recurse on `[lo, mid]` and `[mid+1, hi]`.
   - Merge using a buffer, always taking the smaller front; on ties take the
     **left** half to preserve stability.
4. **Solution:**
   ```cpp
   static void merge(std::vector<int>& a, int lo, int mid, int hi,
                     std::vector<int>& buf) {
       for (int k = lo; k <= hi; ++k) buf[k] = a[k];
       int i = lo, j = mid + 1;
       for (int k = lo; k <= hi; ++k) {
           if (i > mid)             a[k] = buf[j++];
           else if (j > hi)         a[k] = buf[i++];
           else if (buf[j] < buf[i]) a[k] = buf[j++];   // <  => stable
           else                     a[k] = buf[i++];
       }
   }
   void mergeSort(std::vector<int>& a) {
       if (a.empty()) return;
       std::vector<int> buf(a.size());
       mergeSortRec(a, 0, static_cast<int>(a.size()) - 1, buf);
   }
   ```
5. **Complexity:** `O(n log n)` time; `O(n)` auxiliary space for the buffer.
6. **Edge cases:** empty array, one element, all-equal keys (stable), already
   sorted (still `O(n log n)` — merge sort is not adaptive).

### Example 2 — Quicksort with pointer trace

1. **Problem:** Sort `[3, 7, 8, 5, 2, 1, 9, 5, 4]` with Lomuto quicksort. Trace
   the first partition (pivot = last element, `4`).
2. **Intuition:** A single left-to-right scan moves every element `≤ 4` behind a
   moving boundary `i`. The pivot then lands at its final position.
3. **Approach / trace** (pivot `4`, `i = -1`; `j` scans):

   | `j` | `a[j]` | `a[j] <= 4`? | action | array |
   |-----|--------|:------------:|--------|-------|
   | 0 | 3 | yes | `i=0`, swap 0↔0 | `[3, 7, 8, 5, 2, 1, 9, 5, 4]` |
   | 1 | 7 | no | skip | `[3, 7, 8, 5, 2, 1, 9, 5, 4]` |
   | 2 | 8 | no | skip | `[3, 7, 8, 5, 2, 1, 9, 5, 4]` |
   | 3 | 5 | no | skip | `[3, 7, 8, 5, 2, 1, 9, 5, 4]` |
   | 4 | 2 | yes | `i=1`, swap 1↔4 | `[3, 2, 8, 5, 7, 1, 9, 5, 4]` |
   | 5 | 1 | yes | `i=2`, swap 2↔5 | `[3, 2, 1, 5, 7, 8, 9, 5, 4]` |
   | 6 | 9 | no | skip | `[3, 2, 1, 5, 7, 8, 9, 5, 4]` |
   | 7 | 5 | no | skip | `[3, 2, 1, 5, 7, 8, 9, 5, 4]` |

   Finally swap `a[i+1] = a[3]` with pivot `a[8] = 4`:

   ```
   [3, 2, 1, 4, 7, 8, 9, 5, 5]   // pivot 4 is now at its final index 3
   ```

   Recurse on `[3, 2, 1]` and `[7, 8, 9, 5, 5]`.

4. **Solution:** see `lomutoPartition` / `quickSortLomuto` in §8.5.
5. **Complexity:** average `O(n log n)`, worst `O(n²)`; `O(log n)` stack space.
6. **Edge cases:** pivot equals other keys (handled — equals go left); sorted
   input with last-element pivot is the `O(n²)` trap.

### Example 3 — K-th largest via quickselect

1. **Problem:** Find the `k`-th largest element in `O(n)` average time.
2. **Intuition:** You don't need a full sort — just the element that would land
   at index `n-k`. Partition once and recurse **only** into the side that
   contains that index.
3. **Approach:** Use Lomuto partition; compare the pivot's final index `p` with
   target `target = n - k`. Stop when `p == target`. Expected work
   `n + n/2 + n/4 + … = O(n)`.
4. **Solution:**
   ```cpp
   #include <vector>
   #include <algorithm>
   #include <iostream>

   int quickselect(std::vector<int>& a, int lo, int hi, int k) {
       if (lo == hi) return a[lo];
       int p = lomutoPartition(a, lo, hi);
       if (k == p)      return a[p];
       else if (k < p)  return quickselect(a, lo, p - 1, k);
       else             return quickselect(a, p + 1, hi, k);
   }

   int kthLargest(std::vector<int> a, int k) {
       int n = static_cast<int>(a.size());
       return quickselect(a, 0, n - 1, n - k);   // O(n) average
   }

   int main() {
       std::vector<int> v = {3, 2, 1, 5, 6, 4};
       std::cout << kthLargest(v, 2) << '\n';    // 5
       return 0;
   }
   ```
   Equivalent one-liner with the library:
   ```cpp
   std::nth_element(v.begin(), v.begin() + (n - k), v.end());
   int ans = v[n - k];
   ```
5. **Complexity:** `O(n)` average, `O(n²)` worst; `O(log n)` stack space.
6. **Edge cases:** `k = 1` (max), `k = n` (min), duplicate keys, `n = 1`.

### Example 4 — Sorting with a custom comparator (multi-key)

1. **Problem:** Sort people by age ascending; break ties by name ascending.
2. **Intuition:** Encode the two keys in one strict-weak-ordering comparator.
3. **Approach:** Compare age; if equal compare name; otherwise return `a < b`.
4. **Solution:**
   ```cpp
   #include <algorithm>
   #include <string>
   #include <vector>

   struct Person { std::string name; int age; };

   void sortPeople(std::vector<Person>& people) {
       std::sort(people.begin(), people.end(), [](const Person& a, const Person& b) {
           if (a.age != b.age) return a.age < b.age;   // primary key
           return a.name < b.name;                     // secondary key
       });
   }
   ```
5. **Complexity:** `O(n log n)` comparisons; `O(log n)` stack space.
6. **Edge cases:** equal age **and** name (comparator returns `false` both ways —
   correct for a strict weak ordering); never use `<=`.

## 13. Warm-Up Questions

Answer these from memory before checking the explanation.

- **Q.** Which sort is stable and `O(n log n)` in the worst case? **A.** Merge
  sort (and `std::stable_sort`).
- **Q.** Why is quicksort usually faster than merge sort despite the same average
  complexity? **A.** Better cache locality and fewer data movements (in-place),
  with a small constant factor.
- **Q.** When is insertion sort the right choice? **A.** Small arrays or nearly
  sorted input — it is adaptive (`O(n)` best) and the base case of hybrid sorts.
- **Q.** How do you find the `k`-th largest element in `O(n)`? **A.** Quickselect
  or `std::nth_element` — partition and recurse into one side only.
- **Q.** Can sorting ever be faster than `O(n log n)`? **A.** Only non-comparison
  sorts, when keys are bounded integers or map to a small range.
- **Q.** Why does radix sort sort LSD first? **A.** Because each digit pass is a
  **stable** counting sort, so earlier (less significant) decisions survive later
  passes.

## 14. Common Mistakes

> [!WARNING]
> **Unstable sort when stability is required.** Using `std::sort` (quicksort
> based) or selection sort for a multi-key sort silently scrambles ties. Use
> `std::stable_sort` or merge sort when equal keys carry meaning.

> [!WARNING]
> **Quicksort worst case on sorted input.** With a fixed last (or first) pivot,
> already-sorted or reverse-sorted input splits `0 : n-1` every time, degrading
> to `O(n²)` recursion. Randomize the pivot or use median-of-three.

> [!WARNING]
> **Unstable / inconsistent pivot or comparator.** A comparator that returns
> `true` for equal elements (e.g. `a <= b`) is not a strict weak ordering and
> causes undefined behavior — `std::sort` may crash or corrupt memory.

> [!WARNING]
> **Integer overflow in midpoint.** `int mid = (lo + hi) / 2` overflows for large
> indices. Always use `mid = lo + (hi - lo) / 2`.

> [!WARNING]
> **Recursing on the pivot itself (Hoare).** Hoare partition returns a split
> boundary, not the pivot index. Recursing `(lo, p-1)` / `(p+1, hi)` can loop
> forever; use `(lo, p)` / `(p+1, hi)`.

> [!WARNING]
> **Assuming non-comparison sorts are general.** Counting/radix sort require
> bounded non-negative integer keys; bucket sort assumes uniform distribution.
> Feeding them arbitrary keys wastes memory or crashes.

## 15. Complexity Review

| Operation | Time | Space |
|-----------|------|-------|
| `std::sort` | O(n log n) | O(log n) |
| `std::stable_sort` | O(n log n) | O(n) |
| `std::partial_sort` | O(n log k) | O(1) |
| `std::nth_element` | O(n) avg | O(log n) |
| Quickselect (k-th) | O(n) avg | O(log n) |
| Best possible (comparison) | Ω(n log n) | — |

Assumptions: `k` = key range / number of buckets, `d` = number of digits.
Quicksort space is the recursion stack (average `O(log n)`, worst `O(n)`).

## 16. Key Takeaways

- Comparison sorts are lower-bounded by `Ω(n log n)`; non-comparison sorts break
  it only with bounded integer keys.
- Elementary `O(n²)` sorts are simple and in-place; insertion sort is adaptive
  and shines on small or nearly sorted data.
- Merge sort is stable but needs `O(n)` space; quicksort is in-place and fast but
  unstable with an `O(n²)` worst case; heap sort is in-place with a guaranteed
  `O(n log n)`.
- **Stability** matters for multi-key sorting; verify it before relying on it.
- The library (`std::sort`, `std::stable_sort`, `std::nth_element`) uses hybrid
  algorithms and should be your default.
- Use quickselect/`nth_element` for order statistics instead of a full sort.

## 17. Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Implement bubble, selection, and insertion sort | Easy | Elementary sorts |
| 2 | Sort an array of 0s, 1s, and 2s (Dutch national flag) | Medium | Partitioning |
| 3 | Merge two sorted arrays in place | Easy | Merge step |
| 4 | Implement merge sort and count inversions | Medium | Divide & conquer |
| 5 | Find the k-th largest element | Medium | Quickselect |
| 6 | Sort a nearly sorted array (each element ≤ k away) | Medium | Adaptive / heap |
| 7 | Sort an array of strings by length, then lexicographically | Medium | Custom comparator |
| 8 | Sort colors/sort a list with a custom object key | Medium | Stability |
| 9 | Radix sort non-negative integers | Hard | Non-comparison sorts |
| 10 | Sort a 10 GB file with limited RAM | Hard | External merge sort |

## 18. Further Reading

- [cppreference — `std::sort`](https://en.cppreference.com/w/cpp/algorithm/sort)
- [cppreference — `std::stable_sort`](https://en.cppreference.com/w/cpp/algorithm/stable_sort)
- [cppreference — `std::nth_element`](https://en.cppreference.com/w/cpp/algorithm/nth_element)
- [Wikipedia — Sorting algorithm](https://en.wikipedia.org/wiki/Sorting_algorithm)
- [Wikipedia — Quicksort](https://en.wikipedia.org/wiki/Quicksort)
- [Wikipedia — Timsort](https://en.wikipedia.org/wiki/Timsort)
- CLRS, *Introduction to Algorithms*, Chapters 2 (Getting Started), 6 (Heapsort),
  7 (Quicksort), 8 (Sorting in Linear Time).
- Sedgewick & Wayne, *Algorithms*, Chapter 2 (Sorting).
- [Lesson 14 — Heaps & Priority Queues](../14-heaps-and-priority-queues/README.md)
- [Lesson 20 — Searching Algorithms](../20-searching-algorithms/README.md)

---

> **Next:** [Lesson 20 — Searching Algorithms](../20-searching-algorithms/README.md)
