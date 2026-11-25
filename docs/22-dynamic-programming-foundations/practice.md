# Dynamic Programming Foundations — Practice

> **Lesson 22 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [8. Warm-Up Questions](#8-warm-up-questions)
- [9. Guided Exercises](#9-guided-exercises)
- [10. Practice Problems](#10-practice-problems)
- [11. Complexity Review](#11-complexity-review)
- [12. Common Mistakes](#12-common-mistakes)
- [13. Key Takeaways](#13-key-takeaways)

---

## 8. Warm-Up Questions

Answer these from memory before checking the explanation.

- **Q.** How do you tell whether a problem needs DP vs. greedy? **A.** Try greedy
  first; if no local choice is provably optimal, and subproblems overlap, use DP.
- **Q.** Difference between memoization and tabulation? **A.** Both cache; top-down
  is lazy recursion (only reachable states, `O(depth)` stack), bottom-up is eager
  iteration (all states, `O(1)` stack, easy space optimization).
- **Q.** How do you optimize DP space? **A.** Keep only the previous row/column
  when the recurrence permits, or roll to a handful of scalars (Fibonacci, house
  robber).
- **Q.** What is optimal substructure? **A.** The property that an optimal global
  solution can be assembled from optimal solutions to its subproblems.

## 9. Guided Exercises

### Example 1 — Fibonacci three ways

1. **Problem:** Compute `fib(n)` three times over: naive recursion, memoized
   recursion, and bottom-up tabulation.
2. **Intuition:** The naive recursion recomputes the same states exponentially
   often. A memo stores each answer the first time it is computed; tabulation
   fills the same answers iteratively in dependency order.
3. **Approach:** Start from the naive recurrence, add a cache to get top-down,
   then flip the recursion into a loop — the mechanical progression from
   [Section 4 of the explanation](README.md#4-formulating-a-dp).
4. **Solution:**
   ```cpp
   // Exponential: O(2^n) time, O(n) stack. Shown only to motivate DP.
   long long fibNaive(int n) {
       if (n <= 1) return n;
       return fibNaive(n - 1) + fibNaive(n - 2);
   }

   // Top-down: each state computed once. O(n) time, O(n) space.
   long long fibMemo(int n, std::vector<long long>& memo) {
       if (n <= 1) return n;
       if (memo[n] != -1) return memo[n];          // cache hit
       return memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
   }

   // Bottom-up with a rolling pair: O(n) time, O(1) space.
   long long fibTab(int n) {
       if (n <= 1) return n;
       long long prev = 0, cur = 1;
       for (int i = 2; i <= n; ++i) {
           long long next = prev + cur;
           prev = cur;
           cur = next;
       }
       return cur;
   }
   ```
5. **Complexity:** O(2ⁿ) time for naive; O(n) time for both memo and tab; O(n)
   space for memo, O(1) for the rolling tabulation.
6. **Edge cases:** `n ≤ 1` returns `n` directly in every version — that is the
   base case anchoring all three.

### Example 2 — Climbing stairs

1. **Problem:** You climb either 1 or 2 steps at a time. How many distinct ways
   to reach step `n`?
2. **Intuition:** The last move is either a 1-step from `n-1` or a 2-step from
   `n-2`, so the ways add — the same recurrence as Fibonacci.
3. **Approach:** `dp[i] = dp[i-1] + dp[i-2]`, rolled into two scalars.
4. **Solution:**
   ```cpp
   // Climbing stairs: dp[i] = dp[i-1] + dp[i-2]. Rolling O(1) space.
   int climbStairs(int n) {
       int prev = 1, cur = 1;                      // ways to reach step 0 and 1
       for (int i = 2; i <= n; ++i) {
           int next = prev + cur;
           prev = cur;
           cur = next;
       }
       return cur;
   }
   ```
5. **Complexity:** O(n) time, O(1) space.
6. **Edge cases:** `n = 0` or `n = 1` → `1` way (the seeded `cur = 1`).

### Example 3 — House robber

1. **Problem:** Given house values in a row, maximize loot without robbing two
   adjacent houses.
2. **Intuition:** At each house the decision is skip or take; taking forces the
   previous house to be skipped, so the best at `i` is
   `max(best at i-1, best at i-2 + value)`.
3. **Approach:** Roll two scalars: `prev2` = best up to `i-2`, `prev1` = best up
   to `i-1`.
4. **Solution:**
   ```cpp
   // House robber: you cannot pick two adjacent houses.
   int rob(const std::vector<int>& nums) {
       int prev2 = 0, prev1 = 0;                   // best up to i-2 and i-1
       for (int x : nums) {
           int cur = std::max(prev1, prev2 + x);
           prev2 = prev1;
           prev1 = cur;
       }
       return prev1;
   }
   ```
5. **Complexity:** O(n) time, O(1) space.
6. **Edge cases:** Empty input → `0`; a single house → its value; for
   `{2, 7, 9, 3, 1}` the answer is `12` (houses 2 + 9 + 1).

## 10. Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Climbing Stairs | Easy | 1D recurrence, rolling |
| 2 | House Robber | Easy | 1D DP with skip/take |
| 3 | Maximum Subarray | Easy | Kadane |
| 12 | Rod Cutting | Medium | Unbounded interval split |

## 11. Complexity Review

| Problem | Time (naive → DP) | Space (before → after) | Recurrence |
|---------|-------------------|------------------------|------------|
| Fibonacci | O(2ⁿ) → O(n) | O(n) → O(1) | `f(n)=f(n-1)+f(n-2)` |
| Climbing stairs | O(2ⁿ) → O(n) | O(n) → O(1) | `dp[i]=dp[i-1]+dp[i-2]` |
| House robber | O(2ⁿ) → O(n) | O(n) → O(1) | `dp[i]=max(dp[i-1], dp[i-2]+x)` |
| Rod cutting | O(2ⁿ) → O(n²) | O(n) → O(n) | `dp[len]=max(price[k]+dp[len-k])` |

Remember the master formula: DP complexity is **the number of states × the work
per state**. The full DP cheatsheet appears in
[Lesson 23 — Classic Dynamic Programming — Practice](../23-classic-dynamic-programming/practice.md).

## 12. Common Mistakes

> [!WARNING]
> **Mistake 1 — Wrong base case.** Setting `dp[0] = 1` instead of `0` for coin
> change, or forgetting `dp[i][0] = i` in edit distance, poisons every dependent
> cell. Always validate the base cases against the smallest inputs.

> [!WARNING]
> **Mistake 3 — Off-by-one in loop bounds.** `dp` is usually sized `n + 1` /
> `m + 1` to hold the empty prefix. Indexing `a[i]` instead of `a[i - 1]` inside a
> 1-based loop reads one character too far.

> [!WARNING]
> **Mistake 4 — Recomputing without memoizing.** A top-down function that never
> stores its result is just exponential recursion in disguise. Every branch must
> read *and write* the cache.

> [!WARNING]
> **Mistake 6 — Rolling away a needed layer.** A rolling array only works when a
> state depends on the immediately previous layer. If it needs `dp[i-2][*]`, keep
> two rows.

## 13. Key Takeaways

- DP = **recursion + caching**; it needs **optimal substructure** and
  **overlapping subproblems**.
- Specify every DP with four pieces: **state, transition, base cases, answer**.
- **Top-down** is easier to derive; **bottom-up** is faster and easier to
  space-optimize.
- Complexity = **states × work per state**.
- **Rolling arrays** cut space by a dimension; direction of iteration encodes
  whether an item may be reused.
- The same recurrence powers a whole family: knapsack, subset sum, LCS, edit
  distance, LIS, matrix chain, TSP.
- Recognize DP from "count ways", "min/max cost", "can we reach exactly X", and
  repeated subproblems.

---

> **Next:** [Lesson 23 — Classic Dynamic Programming](../23-classic-dynamic-programming/README.md)
