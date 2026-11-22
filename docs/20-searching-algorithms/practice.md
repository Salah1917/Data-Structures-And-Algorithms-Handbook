# Searching Algorithms — Practice

> **Lesson 20 of 30** — [Explanation ←](README.md) · **Practice**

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

### Example 1 — First and last occurrence

1. **Problem:** Given a sorted array `a` and `target`, return the first and last
   index of `target`, or `[-1, -1]` if absent.
2. **Intuition:** Don't stop at any match — push the boundary left for the first
   index and right for the last. That is exactly `lower_bound` / `upper_bound`.
3. **Approach:** First = first index with `a[i] >= target` (must equal target);
   Last = (first index with `a[i] > target`) − 1.
4. **Solution:**
   ```cpp
   #include <vector>
   #include <iostream>
   #include <utility>

   int lowerBound(const std::vector<int>& a, int target) {
       int lo = 0, hi = static_cast<int>(a.size());
       while (lo < hi) {
           int mid = lo + (hi - lo) / 2;
           if (a[mid] < target) lo = mid + 1;
           else                 hi = mid;
       }
       return lo;
   }

   int upperBound(const std::vector<int>& a, int target) {
       int lo = 0, hi = static_cast<int>(a.size());
       while (lo < hi) {
           int mid = lo + (hi - lo) / 2;
           if (a[mid] <= target) lo = mid + 1;
           else                  hi = mid;
       }
       return lo;
   }

   std::pair<int, int> firstAndLast(const std::vector<int>& a, int target) {
       int first = lowerBound(a, target);
       if (first == static_cast<int>(a.size()) || a[first] != target)
           return {-1, -1};
       int last = upperBound(a, target) - 1;
       return {first, last};
   }

   int main() {
       std::vector<int> a = {5, 7, 7, 8, 8, 10};
       auto [f, l] = firstAndLast(a, 8);
       std::cout << f << ' ' << l << '\n';   // 3 4
       return 0;
   }
   ```
5. **Complexity:** `O(log n)` time per bound, `O(1)` space.
6. **Edge cases:** array empty; target absent (return `{-1, -1}`); target smaller
   than all or larger than all; single-element array.

### Example 2 — Search in a rotated sorted array

1. **Problem:** Given a rotated sorted array of **distinct** integers, return the
   index of `target`, or `-1`.
2. **Intuition:** You can't trust global order, but `a[lo] <= a[mid]` tells you
   the left half is sorted, so you can test whether `target` lies inside it.
3. **Approach / trace** on `[4, 5, 6, 7, 0, 1, 2]`, `target = 0`:

   | lo | hi | mid | a[mid] | sorted half | target inside? | next |
   |----|----|-----|--------|-------------|:--------------:|------|
   | 0 | 6 | 3 | 7 | left (4..7) | no | `lo = 4` |
   | 4 | 6 | 5 | 1 | right (1..2) | no (`0 < 1`) | `hi = 4` |
   | 4 | 4 | 4 | 0 | — | match | return 4 |

4. **Solution:** see `searchRotated` in §8.1.
5. **Complexity:** `O(log n)` time, `O(1)` space.
6. **Edge cases:** `n = 0` or 1; array not rotated (plain sorted) still works;
   target absent; duplicates (see warning in §8.1) break the log bound.

### Example 3 — Koko eating bananas (search on the answer)

1. **Problem:** Piles `[3, 6, 7, 11]`, `h = 8` hours. Each hour Koko eats up to
   `k` bananas from one pile. Return the **minimum** `k` that clears all piles
   within `h` hours.
2. **Intuition:** Faster `k` ⇒ fewer hours. "Finishes within `h` hours" is
   **monotonic**: once `k` is big enough, every larger `k` also works. Binary
   search the smallest feasible `k`.
3. **Approach:** Answer range `k ∈ [1, max(pile)]`. `feasible(k)` sums
   `ceil(pile / k)` over all piles and checks `≤ h`.
4. **Solution:**
   ```cpp
   #include <vector>
   #include <algorithm>
   #include <iostream>

   bool canFinish(const std::vector<int>& piles, int h, int speed) {
       long long hours = 0;
       for (int p : piles)
           hours += (p + speed - 1) / speed;   // ceil(p / speed) without floats
       return hours <= h;
   }

   int minEatingSpeed(const std::vector<int>& piles, int h) {
       int lo = 1, hi = *std::max_element(piles.begin(), piles.end());
       while (lo < hi) {
           int mid = lo + (hi - lo) / 2;
           if (canFinish(piles, h, mid)) hi = mid;   // works: try smaller
           else                          lo = mid + 1;
       }
       return lo;
   }

   int main() {
       std::vector<int> piles = {3, 6, 7, 11};
       std::cout << minEatingSpeed(piles, 8) << '\n';   // 4
       return 0;
   }
   ```
5. **Complexity:** `O(n log(max pile))` time — `O(log max)` search steps, each
   doing an `O(n)` feasibility check. `O(1)` extra space.
6. **Edge cases:** `h < n` is impossible (return -1 in the original problem);
   single pile; `h` exactly `n` forces `k = max(pile)`; all piles size 1.

## 13. Warm-Up Questions

Answer these from memory before checking the explanation.

- **Q.** What is the precondition for binary search? **A.** The range must be
  sorted (or partitioned by the predicate) — which is why unsorted input breaks it.
- **Q.** Why write `lo + (hi - lo) / 2` instead of `(lo + hi) / 2`? **A.** It
  avoids integer overflow for large indices.
- **Q.** How do you find the first and last occurrence of a value in a sorted
  array? **A.** `lower_bound` and `upper_bound - 1`; their difference is the count.
- **Q.** When does jump search beat binary search? **A.** When random/backward
  accesses are expensive (e.g. seek-heavy storage); it makes fewer jumps.
- **Q.** What is "binary search on the answer"? **A.** When a decision problem is
  monotonic in a numeric answer, binary search the answer range, testing
  feasibility at each step (Koko, ship packages, split array).
- **Q.** How do you search a rotated sorted array? **A.** At each step one half
  is sorted; test whether the target lies in it and recurse accordingly.
- **Q.** Why does interpolation search degrade on skewed data? **A.** Its index
  estimate assumes a uniform value distribution; skew makes the guess poor.

## 14. Common Mistakes

> [!WARNING]
> **Infinite loop from a bad mid update.** `while (lo < hi)` with `hi = mid - 1`
> can leave the window unchanged. Pair `lo < hi` only with `hi = mid`, and
> `lo <= hi` only with `hi = mid - 1`.

> [!WARNING]
> **Integer overflow in the midpoint.** `(lo + hi) / 2` overflows for indices
> past `INT_MAX / 2`. Always `mid = lo + (hi - lo) / 2`.

> [!WARNING]
> **Binary searching unsorted input.** The result is undefined — it may silently
> return a wrong index. Sort first, or confirm the array is sorted.

> [!WARNING]
> **Off-by-one in bounds.** Choosing `hi = n` vs `hi = n - 1`, or `<` vs `<=` in
> the loop, changes the invariant. Decide closed `[lo, hi]` or half-open `[lo, hi)`
> **before** writing a line, and stay consistent.

> [!WARNING]
> **Mixing `lower_bound` and `upper_bound`.** Swapping them silently shifts every
> boundary by one. Remember: lower uses `<`, upper uses `<=`.

> [!WARNING]
> **Assuming `std::binary_search` gives an index.** It returns a `bool`. For a
> position, use `std::lower_bound`.

## 15. Complexity Review

| Operation | Time | Space |
|-----------|------|-------|
| `std::binary_search` | O(log n) | O(1) |
| `std::lower_bound` / `upper_bound` | O(log n) | O(1) |
| `std::equal_range` | O(log n) | O(1) |
| First / last occurrence | O(log n) | O(1) |
| Count of a value | O(log n) | O(1) |
| Search insert position | O(log n) | O(1) |
| Rotated array search | O(log n) | O(1) |
| Find peak / min in rotated | O(log n) | O(1) |
| Search on the answer | O(log R · f(n)) | O(1) |
| Jump search | O(√n) | O(1) |
| Interpolation search | O(log log n) avg | O(1) |
| Exponential search | O(log i) | O(1) |
| Ternary search (unimodal) | O(log n) | O(1) |

`R` = size of the answer range; `f(n)` = cost of one feasibility check.

## 16. Key Takeaways

- **Linear search** is `O(n)` and needs no preconditions; it is the correct
  choice for one-off queries on unsorted data.
- **Binary search** is `O(log n)` and relies entirely on **sortedness** (or a
  partitioned predicate).
- Use `lower_bound` / `upper_bound` for **boundaries**, **first/last occurrence**,
  **count**, **insert position**, **floor**, and **ceil** — not `binary_search`.
- **Binary search on the answer** turns "minimize/maximize a value subject to a
  monotonic condition" into a logarithmic search over candidate answers.
- Rotated arrays, peaks, and minima are all solved by tracking **which region the
  answer must lie in**.
- Guard the two invariants: `lo + (hi - lo) / 2` for overflow, and a consistent
  closed-vs-half-open window to avoid infinite loops.

## 17. Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Implement iterative and recursive binary search | Easy | Loop invariants |
| 2 | Find the first and last occurrence of a value | Easy | `lower_bound`/`upper_bound` |
| 3 | Search insert position | Easy | Boundary search |
| 4 | Count occurrences of a value in a sorted array | Easy | Bounds difference |
| 5 | Find floor and ceil of a value | Easy | Bounds |
| 6 | Find peak element | Medium | Local slope |
| 7 | Search in a rotated sorted array | Medium | Sorted-half detection |
| 8 | Find minimum in a rotated sorted array | Medium | Pivot via `a[mid]` vs `a[hi]` |
| 9 | Koko eating bananas | Medium | Search on the answer |
| 10 | Capacity to ship packages in D days | Medium | Search on the answer |
| 11 | Split array largest sum | Hard | Search on the answer |
| 12 | Median of two sorted arrays | Hard | Binary search on partition |
| 13 | Allocate minimum number of pages | Hard | Monotonic feasibility |
| 14 | Aggressive cows / minimise maximum | Hard | Search on the answer |

## 18. Further Reading

- [cppreference — `std::binary_search`](https://en.cppreference.com/w/cpp/algorithm/binary_search)
- [cppreference — `std::lower_bound`](https://en.cppreference.com/w/cpp/algorithm/lower_bound)
- [cppreference — `std::upper_bound`](https://en.cppreference.com/w/cpp/algorithm/upper_bound)
- [cppreference — `std::equal_range`](https://en.cppreference.com/w/cpp/algorithm/equal_range)
- [cp-algorithms — Binary Search](https://cp-algorithms.com/num_methods/binary_search.html)
- [Wikipedia — Binary search algorithm](https://en.wikipedia.org/wiki/Binary_search_algorithm)
- [Wikipedia — Interpolation search](https://en.wikipedia.org/wiki/Interpolation_search)
- CLRS, *Introduction to Algorithms*, Chapter 2 (Getting Started, binary search).
- [Lesson 19 — Sorting Algorithms](../19-sorting-algorithms/README.md)
- [Lesson 12 — Binary Search Trees](../12-binary-search-trees/README.md)
- [Lesson 02 — Complexity Analysis](../02-complexity-analysis/README.md)

---

> **Next:** [Lesson 21 — Backtracking](../21-backtracking/README.md)
