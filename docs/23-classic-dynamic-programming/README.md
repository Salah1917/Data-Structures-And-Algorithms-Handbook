# Classic Dynamic Programming

> **Lesson 23 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — The same four-piece recipe (state, transition, base cases, answer)
> powers a whole family of classic DPs: **knapsack**, **coin change**, **LCS**,
> **edit distance**, **LIS**, **grid DP**, and **interval DP**. Learn the state
> shape of each family and most "hard" DP problems reduce to filling a table.

## Table of Contents

- [1. The Knapsack Family](#1-the-knapsack-family)
- [2. String DP: LCS and Edit Distance](#2-string-dp-lcs-and-edit-distance)
- [3. Sequence DP: LIS](#3-sequence-dp-lis)
- [4. Grid DP](#4-grid-dp)
- [5. Interval DP](#5-interval-dp)
- [6. Worked Examples](#6-worked-examples)
- [7. Advanced Teaser: Bitmask DP](#7-advanced-teaser-bitmask-dp)

---

## 1. The Knapsack Family

Every knapsack cell is the better of "skip" and (if it fits) "take".

```mermaid
flowchart TD
    I["State: item i, remaining capacity w"] --> SKIP["Leave item i"]
    I --> TAKE{"weight i <= w ?"}
    TAKE -->|yes| TAKEIT["Take item i, gain its value"]
    TAKE -->|no| NOPE["Cannot take it"]
    SKIP --> BEST["dp i w = max of the choices"]
    TAKEIT --> BEST
    NOPE --> BEST
```

*Figure 1 — Every knapsack cell is the better of "skip" and (if it fits) "take".*

### 1.1 0/1 knapsack

Given `n` items with weights `wᵢ` and values `vᵢ` and capacity `W`, maximize
total value with each item taken **at most once**.

- **State:** `dp[i][w]` = max value using the first `i` items and capacity `w`.
- **Transition:** `dp[i][w] = max(dp[i-1][w], dp[i-1][w-wᵢ] + vᵢ)` when
  `wᵢ ≤ w`, else `dp[i-1][w]`.
- **Base:** `dp[0][w] = 0` for all `w`.
- **Answer:** `dp[n][W]`.
- **Optimization:** keep one row and iterate capacity **downward** — the
  descending loop enforces "once".

```cpp
// 0/1 knapsack: each item at most once. Descending loop enforces "once".
int knapsack01(const std::vector<int>& weight, const std::vector<int>& value,
               int cap) {
    std::vector<int> dp(cap + 1, 0);
    for (std::size_t i = 0; i < weight.size(); ++i)
        for (int c = cap; c >= weight[i]; --c)
            dp[c] = std::max(dp[c], dp[c - weight[i]] + value[i]);
    return dp[cap];
}
```

Complexity: O(n·W) time, O(W) space with the rolling array. Pseudo-polynomial —
it depends on the numeric capacity `W`, not just `n`. Edge cases: capacity 0 →
0; an item heavier than `W` is never taken; negative weights are not allowed.

### 1.2 Unbounded knapsack

Items may repeat. Ascending loop allows reuse:

```cpp
// Unbounded knapsack: items may repeat. Ascending loop allows reuse.
int knapsackUnbounded(const std::vector<int>& weight,
                      const std::vector<int>& value, int cap) {
    std::vector<int> dp(cap + 1, 0);
    for (int c = 1; c <= cap; ++c)
        for (std::size_t i = 0; i < weight.size(); ++i)
            if (weight[i] <= c)
                dp[c] = std::max(dp[c], dp[c - weight[i]] + value[i]);
    return dp[cap];
}
```

**Coin change (minimum coins)** is the unbounded "minimize count" variant:
`dp[w] = 1 + min(dp[w-c])` over coins `c`, with `dp[0] = 0` and an `INF` of
`amount + 1` so arithmetic cannot overflow. Coins may be reused, so the capacity
loop runs upward.

```cpp
// Coin change: minimum number of coins that sum to amount, or -1.
// Unbounded: a coin may be reused, so the inner loop runs upward.
int coinChange(const std::vector<int>& coins, int amount) {
    const int INF = amount + 1;
    std::vector<int> dp(amount + 1, INF);
    dp[0] = 0;
    for (int c : coins)
        for (int w = c; w <= amount; ++w)
            dp[w] = std::min(dp[w], dp[w - c] + 1);
    return dp[amount] >= INF ? -1 : dp[amount];
}
```

**Rod cutting** is the same unbounded split pattern over lengths:
`dp[len] = max(price[k] + dp[len-k])`.

```cpp
// Rod cutting: price[len] is the price of a rod of length len (1-indexed).
int rodCutting(const std::vector<int>& price, int n) {
    std::vector<int> dp(n + 1, 0);
    for (int len = 1; len <= n; ++len)
        for (int cut = 1; cut <= len; ++cut)
            dp[len] = std::max(dp[len], price[cut] + dp[len - cut]);
    return dp[n];
}
```

### 1.3 Subset sum and partition

Subset sum is a **boolean** 0/1 knapsack — can we hit the target exactly?

```cpp
// Subset sum: can we hit target exactly? A boolean 0/1 knapsack.
bool subsetSum(const std::vector<int>& nums, int target) {
    if (target < 0) return false;
    std::vector<bool> dp(target + 1, false);
    dp[0] = true;
    for (int x : nums)
        for (int s = target; s >= x; --s)
            dp[s] = dp[s] || dp[s - x];
    return dp[target];
}

// Partition equal subset sum: split the array into two equal-sum halves.
bool canPartition(const std::vector<int>& nums) {
    int total = 0;
    for (int x : nums) total += x;
    if (total % 2 != 0) return false;
    return subsetSum(nums, total / 2);
}
```

> [!WARNING]
> In 0/1 knapsack and subset sum you **must** iterate capacity **downward**; an
> upward loop silently turns them into unbounded knapsack. Coin change *is*
> unbounded, so its capacity loop goes upward.

## 2. String DP: LCS and Edit Distance

Each cell of the LCS table depends on three neighbors. The dependency order
matters — a cell is only valid once its neighbors exist.

```mermaid
flowchart TD
    D["dp i-1 j-1 (diagonal)"] --> C["dp i j"]
    U["dp i-1 j (up)"] --> C
    L["dp i j-1 (left)"] --> C
    C --> Q{"a i == b j ?"}
    Q -->|yes| EQ["dp i j = diagonal + 1"]
    Q -->|no| NE["dp i j = max of up and left"]
```

*Figure 2 — A match extends the diagonal; a mismatch inherits the better neighbor.*

**Longest common subsequence:** match extends the diagonal, mismatch takes the
max of up and left. Rolling to two rows gives O(n·m) time, O(m) space.

```cpp
// Longest common subsequence, rolling to two rows.
int lcs(const std::string& a, const std::string& b) {
    int n = static_cast<int>(a.size()), m = static_cast<int>(b.size());
    std::vector<int> prev(m + 1, 0), cur(m + 1, 0);
    for (int i = 1; i <= n; ++i) {
        for (int j = 1; j <= m; ++j) {
            if (a[i - 1] == b[j - 1])
                cur[j] = prev[j - 1] + 1;
            else
                cur[j] = std::max(prev[j], cur[j - 1]);
        }
        std::swap(prev, cur);
    }
    return prev[m];
}
```

Turning one string into another offers exactly three local moves.

```mermaid
flowchart LR
    S["dp i j"] -->|"delete a i"| A["dp i-1 j + 1"]
    S -->|"insert b j"| B["dp i j-1 + 1"]
    S -->|"replace or match"| C["dp i-1 j-1 + cost"]
```

*Figure 3 — Delete, insert, or replace; the answer is the cheapest of the three.*

**Edit distance (Levenshtein):** each subproblem is "transform prefix `a[0..i)`
into prefix `b[0..j)`". Bases: `dp[i][0] = i` (delete all), `dp[0][j] = j`
(insert all). Answer: `dp[n][m]`.

```cpp
// Levenshtein edit distance (insert, delete, replace each cost 1).
int editDistance(const std::string& a, const std::string& b) {
    int n = static_cast<int>(a.size()), m = static_cast<int>(b.size());
    std::vector<int> prev(m + 1), cur(m + 1);
    for (int j = 0; j <= m; ++j) prev[j] = j;      // base: empty a -> j inserts
    for (int i = 1; i <= n; ++i) {
        cur[0] = i;                                 // base: delete all of a
        for (int j = 1; j <= m; ++j) {
            if (a[i - 1] == b[j - 1])
                cur[j] = prev[j - 1];
            else
                cur[j] = 1 + std::min({prev[j], cur[j - 1], prev[j - 1]});
        }
        std::swap(prev, cur);
    }
    return prev[m];
}
```

Edge cases: empty `a` → `m` insertions; empty `b` → `n` deletions; equal strings
→ 0. For `"kitten" → "sitting"` the distance is 3.

## 3. Sequence DP: LIS

The `O(n log n)` LIS algorithm plays a solitaire-like game: place each number on
the leftmost pile whose top is larger, or start a new pile.

```mermaid
flowchart LR
    subgraph Seq["Process the sequence"]
        direction LR
        X1["10"] --> X2["9"] --> X3["2"] --> X4["5"] --> X5["3"] --> X6["7"] --> X7["101"] --> X8["18"]
    end
    subgraph Piles["Pile tops after the pass"]
        direction LR
        P1["2"] --> P2["3"] --> P3["7"] --> P4["18"]
    end
    Seq --> Piles
```

*Figure 4 — The number of piles (here 4) equals the LIS length; each pile stores the smallest possible tail of an increasing run of that length.*

**Quadratic state:** `dp[i]` = LIS ending at index `i`. Transition:
`dp[i] = 1 + max(dp[j])` over `j < i` with `a[j] < a[i]`. Answer: `max(dp)`.

**`O(n log n)` patience:** keep `tails`, sorted. For each `x`, binary-search the
leftmost tail `≥ x` and replace it; if none, append. The answer is
`tails.size()`. `tails` itself is **not** a valid LIS — only its length is.

```cpp
// LIS, quadratic: dp[i] = longest increasing subsequence ending at i.
int lisQuadratic(const std::vector<int>& a) {
    int n = static_cast<int>(a.size()), best = 0;
    std::vector<int> dp(n, 1);
    for (int i = 0; i < n; ++i) {
        for (int j = 0; j < i; ++j)
            if (a[j] < a[i]) dp[i] = std::max(dp[i], dp[j] + 1);
        best = std::max(best, dp[i]);
    }
    return best;
}

// LIS, O(n log n): tails[k] is the smallest tail of an increasing run of
// length k+1. lower_bound finds the leftmost tail >= x.
int lisPatience(const std::vector<int>& a) {
    std::vector<int> tails;
    for (int x : a) {
        auto it = std::lower_bound(tails.begin(), tails.end(), x);
        if (it == tails.end()) tails.push_back(x);
        else *it = x;
    }
    return static_cast<int>(tails.size());
}
```

Complexity: O(n²) time / O(n) space for the quadratic version; O(n log n) time /
O(n) space for patience. Use `upper_bound` instead of `lower_bound` for
*non-decreasing* subsequences. Edge cases: empty array → 0; all equal → 1;
strictly decreasing → 1. For `{10, 9, 2, 5, 3, 7, 101, 18}` the answer is 4.

The same "best answer ending here" shape gives **Kadane's maximum subarray**:
`cur = max(x, cur + x)`, `best = max(best, cur)` — O(n) time, O(1) space.

```cpp
// Maximum subarray (Kadane). DP over "best subarray ending here".
int maxSubarray(const std::vector<int>& a) {
    int best = INT_MIN, cur = 0;
    for (int x : a) {
        cur = std::max(x, cur + x);
        best = std::max(best, cur);
    }
    return best;
}
```

## 4. Grid DP

Grid DP fills `dp[i][j]` over grid coordinates; each cell reads a fixed set of
neighbors (here: top and left), so a single rolling row suffices.

**Unique paths** in an `m × n` grid moving only right or down: seed the first
row with ones, then `dp[j] += dp[j - 1]` (top + left).

```cpp
// Unique paths in an m x n grid moving only right or down.
int uniquePaths(int m, int n) {
    std::vector<int> dp(n, 1);                      // first row all ones
    for (int i = 1; i < m; ++i)
        for (int j = 1; j < n; ++j)
            dp[j] += dp[j - 1];                     // top + left
    return dp[n - 1];
}
```

**Minimum path sum:** same shape, but each cell adds its own grid value and takes
the min of its neighbors.

```cpp
// Minimum path sum from top-left to bottom-right of a grid.
int minPathSum(const std::vector<std::vector<int>>& grid) {
    int m = static_cast<int>(grid.size());
    int n = static_cast<int>(grid[0].size());
    std::vector<int> dp(n, 0);
    dp[0] = grid[0][0];
    for (int j = 1; j < n; ++j) dp[j] = dp[j - 1] + grid[0][j];
    for (int i = 1; i < m; ++i) {
        dp[0] += grid[i][0];
        for (int j = 1; j < n; ++j)
            dp[j] = std::min(dp[j], dp[j - 1]) + grid[i][j];
    }
    return dp[n - 1];
}
```

Both are O(m·n) time, O(n) rolling space.

## 5. Interval DP

Interval DP solves ranges `[i, j]`, expanding by length. The classic examples are
the **longest palindromic subsequence** (over substrings) and **matrix chain
multiplication** (over split points).

```cpp
// Longest palindromic subsequence (interval DP over substrings).
int longestPalindromicSubsequence(const std::string& s) {
    int n = static_cast<int>(s.size());
    if (n == 0) return 0;
    std::vector<std::vector<int>> dp(n, std::vector<int>(n, 0));
    for (int i = 0; i < n; ++i) dp[i][i] = 1;
    for (int len = 2; len <= n; ++len)
        for (int i = 0; i + len - 1 < n; ++i) {
            int j = i + len - 1;
            if (s[i] == s[j]) dp[i][j] = dp[i + 1][j - 1] + 2;
            else dp[i][j] = std::max(dp[i + 1][j], dp[i][j - 1]);
        }
    return dp[0][n - 1];
}

// Matrix chain multiplication: p has n+1 dimensions for n matrices.
int matrixChain(const std::vector<int>& p) {
    int n = static_cast<int>(p.size()) - 1;
    if (n <= 1) return 0;
    std::vector<std::vector<int>> dp(n, std::vector<int>(n, 0));
    for (int len = 2; len <= n; ++len)
        for (int i = 0; i + len - 1 < n; ++i) {
            int j = i + len - 1;
            dp[i][j] = INT_MAX;
            for (int k = i; k < j; ++k) {
                int cost = dp[i][k] + dp[k + 1][j] + p[i] * p[k + 1] * p[j + 1];
                dp[i][j] = std::min(dp[i][j], cost);
            }
        }
    return dp[0][n - 1];
}
```

LPS is O(n²) time and space; matrix chain is O(n³) time, O(n²) space. Interval
DP is also used for optimal BST and palindrome problems.

## 6. Worked Examples

### Example 1 — 0/1 Knapsack

1. **Problem:** Given `n` items with weights `wᵢ` and values `vᵢ`, and a knapsack
   of capacity `W`, choose a subset of items with total weight at most `W` that
   maximizes total value. Each item may be taken at most once.
2. **Intuition:** Process items one at a time. For each item and each capacity,
   deciding is a simple fork — take it (if it fits) or leave it. The best answer
   for larger capacity is built from the best answers for smaller capacity.
3. **Approach:**
   - **State:** `dp[i][w]` = max value using the first `i` items and capacity `w`.
   - **Transition:** `dp[i][w] = max(dp[i-1][w], dp[i-1][w-wᵢ] + vᵢ)` when
     `wᵢ ≤ w`, else `dp[i-1][w]`.
   - **Base:** `dp[0][w] = 0` for all `w`.
   - **Answer:** `dp[n][W]`.
   - **Optimization:** keep one row and iterate capacity **downward**.
4. **Solution:**
   ```cpp
   int knapsack01(const std::vector<int>& w, const std::vector<int>& v, int W) {
       std::vector<int> dp(W + 1, 0);
       for (std::size_t i = 0; i < w.size(); ++i)
           for (int c = W; c >= w[i]; --c)      // descending: item used once
               dp[c] = std::max(dp[c], dp[c - w[i]] + v[i]);
       return dp[W];
   }
   ```
5. **Complexity:** O(n·W) time, O(W) space with the rolling array (O(n·W)
   with the full table). Pseudo-polynomial — it depends on the numeric capacity
   `W`, not just `n`.
6. **Edge cases:** capacity 0 → 0; an item heavier than `W` is never taken;
   negative weights are not allowed.

### Example 2 — Edit Distance (Levenshtein)

1. **Problem:** Find the minimum number of single-character insertions,
   deletions, or substitutions to turn string `a` into string `b`.
2. **Intuition:** Compare the strings from the end. If the last characters match,
   no cost is added; otherwise the cheapest of three operations applies. Each
   subproblem is "transform prefix `a[0..i)` into prefix `b[0..j)`".
3. **Approach:**
   - **State:** `dp[i][j]` = edit distance between `a[0..i)` and `b[0..j)`.
   - **Transition:**
     - match: `dp[i][j] = dp[i-1][j-1]`
     - else: `dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])`
       (delete, insert, replace).
   - **Base:** `dp[i][0] = i` (delete all), `dp[0][j] = j` (insert all).
   - **Answer:** `dp[n][m]`.
4. **Solution:**
   ```cpp
   int editDistance(const std::string& a, const std::string& b) {
       int n = a.size(), m = b.size();
       std::vector<int> prev(m + 1), cur(m + 1);
       for (int j = 0; j <= m; ++j) prev[j] = j;
       for (int i = 1; i <= n; ++i) {
           cur[0] = i;
           for (int j = 1; j <= m; ++j) {
               if (a[i - 1] == b[j - 1]) cur[j] = prev[j - 1];
               else cur[j] = 1 + std::min({prev[j], cur[j - 1], prev[j - 1]});
           }
           std::swap(prev, cur);
       }
       return prev[m];
   }
   ```
5. **Complexity:** O(n·m) time, O(m) space with two rolling rows (O(n·m) full).
6. **Edge cases:** empty `a` → `m` insertions; empty `b` → `n` deletions; equal
   strings → 0. For `"kitten" → "sitting"` the distance is 3.

### Example 3 — Longest Increasing Subsequence

1. **Problem:** Given an array, find the length of the longest strictly
   increasing subsequence (elements need not be contiguous).
2. **Intuition:** For each position, ask "what is the longest increasing run
   ending here?"; a run ending at `i` extends any run ending at a smaller element
   `j < i`. A faster method maintains the smallest possible tail for every length.
3. **Approach:**
   - **Quadratic state:** `dp[i]` = LIS ending at index `i`.
     Transition: `dp[i] = 1 + max(dp[j])` over `j < i` with `a[j] < a[i]`.
     Answer: `max(dp)`.
   - **`O(n log n)` patience:** keep `tails`, sorted. For each `x`, binary-search
     the leftmost tail `≥ x` and replace it; if none, append. The answer is
     `tails.size()`. `tails` itself is **not** a valid LIS — only its length is.
4. **Solution:**
   ```cpp
   int lisQuadratic(const std::vector<int>& a) {
       int n = a.size(), best = 0;
       std::vector<int> dp(n, 1);
       for (int i = 0; i < n; ++i) {
           for (int j = 0; j < i; ++j)
               if (a[j] < a[i]) dp[i] = std::max(dp[i], dp[j] + 1);
           best = std::max(best, dp[i]);
       }
       return best;
   }

   int lisPatience(const std::vector<int>& a) {
       std::vector<int> tails;
       for (int x : a) {
           auto it = std::lower_bound(tails.begin(), tails.end(), x);
           if (it == tails.end()) tails.push_back(x);
           else *it = x;
       }
       return tails.size();
   }
   ```
5. **Complexity:** O(n²) time / O(n) space for the quadratic version; O(n log n)
   time / O(n) space for patience. Use `upper_bound` instead of `lower_bound` for
   *non-decreasing* subsequences.
6. **Edge cases:** empty array → 0; all equal → 1; strictly decreasing → 1.
   For `{10, 9, 2, 5, 3, 7, 101, 18}` the answer is 4.

## 7. Advanced Teaser: Bitmask DP

With `n ≤ 20`, a subset fits in an integer mask and `2ⁿ` states are feasible.
Held-Karp TSP uses `dp[mask][u]` = cheapest tour visiting exactly the set `mask`
and ending at `u` — O(2ⁿ·n²) time, O(2ⁿ·n) space, versus `O(n!)` brute force.

```cpp
// ---------------------------------------------------------------------------
// Advanced teaser: Held-Karp TSP with bitmask states
// dp[mask][u] = cheapest tour visiting exactly the set mask and ending at u.
// ---------------------------------------------------------------------------
int travellingSalesman(const std::vector<std::vector<int>>& dist) {
    int n = static_cast<int>(dist.size());
    if (n <= 1) return 0;
    const int INF = INT_MAX / 2;
    std::vector<std::vector<int>> dp(1 << n, std::vector<int>(n, INF));
    dp[1][0] = 0;                                   // start at city 0
    for (int mask = 1; mask < (1 << n); ++mask)
        for (int u = 0; u < n; ++u) {
            if (!(mask & (1 << u)) || dp[mask][u] == INF) continue;
            for (int v = 0; v < n; ++v) {
                if (mask & (1 << v)) continue;
                int next = mask | (1 << v);
                dp[next][v] = std::min(dp[next][v], dp[mask][u] + dist[u][v]);
            }
        }
    int best = INF;
    for (int u = 1; u < n; ++u)
        best = std::min(best, dp[(1 << n) - 1][u] + dist[u][0]);
    return best;
}
```

Bitmask enumeration itself is covered in
[Lesson 25 — Bit Manipulation](../25-bit-manipulation/README.md).

---

> **Next:** [Practice — Classic Dynamic Programming](practice.md)
