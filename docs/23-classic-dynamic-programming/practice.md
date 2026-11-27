# Classic Dynamic Programming — Practice

> **Lesson 23 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [8. Warm-Up Questions](#8-warm-up-questions)
- [9. Guided Exercises](#9-guided-exercises)
- [10. Practice Problems](#10-practice-problems)
- [11. Complexity Review](#11-complexity-review)
- [12. Common Mistakes](#12-common-mistakes)
- [13. Key Takeaways](#13-key-takeaways)
- [14. Further Reading](#14-further-reading)

---

## 8. Warm-Up Questions

Answer these from memory before checking the explanation.

- **Q.** Why is 0/1 knapsack called "pseudo-polynomial"? **A.** Its `O(n·W)`
  runtime is polynomial in the *numeric value* of `W`, but exponential in the bit
  length of `W` (the actual input size).
- **Q.** Why is LIS `O(n log n)` possible? **A.** Because we only need the
  smallest tail per length; those tails are sorted, so binary search replaces a
  linear scan — the patience algorithm.
- **Q.** When does a bitmask DP make sense? **A.** When the state is a subset of a
  *small* universe (roughly `n ≤ 20`), like TSP with `2ⁿ` masks.
- **Q.** In which direction do you iterate capacity for 0/1 knapsack vs. coin
  change? **A.** Downward for 0/1 (each item used once); upward for coin change
  (unbounded reuse).
- **Q.** What are the base cases of edit distance? **A.** `dp[i][0] = i` (delete
  all of `a`) and `dp[0][j] = j` (insert all of `b`).

## 9. Guided Exercises

### Example 1 — 0/1 Knapsack by hand

1. **Problem:** Items `(w, v)` = `(2, 3), (3, 4), (4, 5), (5, 6)`, capacity 5.
   Maximize value with each item at most once.
2. **Intuition:** At each item, either skip it or take it if it fits; the best
   answer for capacity `c` is built from the best answers for smaller capacity.
3. **Approach:** Descending capacity loop with a 1D array — the form from
   [Section 1.1](README.md#11-01-knapsack).
4. **Trace:** Item `(2,3)`: `dp[5]=3, dp[4]=3, dp[3]=3, dp[2]=3`. Item `(3,4)`:
   `dp[5]=max(3, dp[2]+4)=7, dp[4]=max(3, dp[1]+4)=3+… → 4, dp[3]=4`. Items
   `(4,5)` and `(5,6)` do not beat these. Final `dp[5] = 7` (items of weight 2
   and 3).
5. **Complexity:** O(n·W) time, O(W) space.
6. **Edge cases:** capacity 0 → 0; an item heavier than `W` is never taken.

### Example 2 — Edit distance, three operations

1. **Problem:** Minimum single-character insertions, deletions, or
   substitutions to turn `a` into `b`.
2. **Intuition:** A match costs nothing and extends the diagonal; otherwise pay 1
   for the cheapest of delete, insert, replace.
3. **Approach:** Fill `dp[i][j]` for prefixes `a[0..i)` and `b[0..j)` —
   [Section 2](README.md#2-string-dp-lcs-and-edit-distance).
4. **Trace (kitten → sitting):** bases `dp[i][0]=i`, `dp[0][j]=j`; the table
   ends at `dp[6][7] = 3` (replace `k`→`s`, `e`→`i`, insert `g`).
5. **Complexity:** O(n·m) time, O(m) rolling space.
6. **Edge cases:** empty `a` → `m`; empty `b` → `n`; equal strings → 0.

### Example 3 — LIS: quadratic then patience

1. **Problem:** Longest strictly increasing subsequence of
   `{10, 9, 2, 5, 3, 7, 101, 18}`.
2. **Intuition:** Each position extends the best run ending at a smaller element;
   the fast version keeps the smallest tail per length.
3. **Approach:** Quadratic `dp[i]`, or patience `tails` with binary search —
   [Section 3](README.md#3-sequence-dp-lis).
4. **Trace (patience):** piles after the pass have tops `2, 3, 7, 18` → 4 piles
   → LIS length 4 (e.g. `2, 3, 7, 18` or `2, 5, 7, 101`).
5. **Complexity:** O(n²) quadratic; O(n log n) patience. Both O(n) space.
6. **Edge cases:** empty → 0; all equal → 1; strictly decreasing → 1. `tails`
   itself is **not** a valid LIS — only its length is.

## 10. Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 4 | Coin Change (min coins) | Medium | Unbounded knapsack |
| 5 | 0/1 Knapsack | Medium | Two-choice state |
| 6 | Subset Sum / Partition Equal Subset Sum | Medium | Boolean knapsack |
| 7 | Longest Common Subsequence | Medium | 2D string DP |
| 8 | Edit Distance | Medium | Three-way transition |
| 9 | Longest Increasing Subsequence | Medium | Quadratic then patience |
| 10 | Unique Paths / Minimum Path Sum | Medium | Grid DP, rolling |
| 11 | Longest Palindromic Subsequence | Medium | Interval DP |
| 13 | Coin Change II (count combinations) | Medium | Count ways, loop order |
| 14 | Matrix Chain Multiplication | Hard | Interval DP |
| 15 | Travelling Salesman (Held-Karp) | Hard | Bitmask DP |
| 16 | Digit DP count in range | Hard | Digit DP with tight flag |
| 17 | Tree DP: max-weight independent set | Hard | DP on trees |

## 11. Complexity Review

| Problem | Time | Space (optimized) |
|---------|------|-------------------|
| Coin change (min coins) | O(n·A) | O(A) |
| 0/1 knapsack | O(n·W) | O(W) |
| Unbounded knapsack | O(n·W) | O(W) |
| Subset sum | O(n·S) | O(S) |
| Partition equal subset | O(n·S) | O(S) |
| LCS | O(n·m) | O(m) |
| Edit distance | O(n·m) | O(m) |
| Longest palindromic subsequence | O(n²) | O(n²) |
| LIS (quadratic) | O(n²) | O(n) |
| LIS (patience) | O(n log n) | O(n) |
| Maximum subarray (Kadane) | O(n) | O(1) |
| Unique paths | O(m·n) | O(n) |
| Minimum path sum | O(m·n) | O(n) |
| Matrix chain multiplication | O(n³) | O(n²) |
| TSP (Held-Karp bitmask) | O(2ⁿ·n²) | O(2ⁿ·n) |

Rolling arrays reduce one dimension to the previous row/column. This is safe
**only when** a state depends on the previous layer, never on two layers back.

## 12. Common Mistakes

> [!WARNING]
> **Mistake 2 — Aliasing states with the wrong loop direction.** In 0/1
> knapsack and subset sum you **must** iterate capacity **downward**; an upward
> loop silently turns them into unbounded knapsack. Coin change *is* unbounded, so
> its capacity loop goes upward.

> [!WARNING]
> **Mistake 5 — `INF` overflow.** When adding 1 to "infinity", pick
> `INF = amount + 1` or `INT_MAX / 2` so arithmetic cannot overflow.

## 13. Key Takeaways

- The classic families share one recipe: **state, transition, base cases,
  answer** — only the state shape changes (capacity, two prefixes, interval,
  grid cell, bitmask).
- **Loop direction encodes reuse:** downward = 0/1, upward = unbounded.
- **String DPs** (LCS, edit distance) roll to O(m) space; **interval DPs** need
  the full table.
- **Patience LIS** reaches O(n log n) by maintaining the smallest tail per
  length — but `tails` is not itself an LIS.
- **Bitmask DP** makes subset states explicit; feasible for `n ≤ 20`.
- Complexity = **states × work per state**; pseudo-polynomial runtimes depend on
  numeric magnitudes (`W`, `A`, `S`), not just input length.

## 14. Further Reading

- [cp-algorithms — Dynamic Programming](https://cp-algorithms.com/dynamic_programming/intro-to-dp.html)
- [Wikipedia — Dynamic programming](https://en.wikipedia.org/wiki/Dynamic_programming)
- [Wikipedia — Longest increasing subsequence](https://en.wikipedia.org/wiki/Longest_increasing_subsequence)
- [Wikipedia — Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance)
- [Wikipedia — Knapsack problem](https://en.wikipedia.org/wiki/Knapsack_problem)
- [Wikipedia — Held–Karp algorithm](https://en.wikipedia.org/wiki/Held%E2%80%93Karp_algorithm)
- CLRS, *Introduction to Algorithms*, Chapter 15 (Dynamic Programming).
- Bellman, *Dynamic Programming* (1957) — the original monograph.

See also [Lesson 21 — Backtracking](../21-backtracking/README.md) and
[Lesson 24 — Greedy Algorithms](../24-greedy-algorithms/README.md).

---

> **Next:** [Lesson 24 — Greedy Algorithms](../24-greedy-algorithms/README.md)
