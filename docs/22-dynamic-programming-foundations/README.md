# Dynamic Programming Foundations

> **Lesson 22 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — Dynamic Programming (DP) solves a problem by breaking it into
> **overlapping subproblems** with **optimal substructure**, solving each
> subproblem **once**, and storing the answer. The same recurrence can be written
> **top-down** (recursion + memoization) or **bottom-up** (iterative tabulation).

## Table of Contents

- [1. Intuition](#1-intuition)
- [2. Visual Model](#2-visual-model)
- [3. Formal Definition](#3-formal-definition)
- [4. Formulating a DP](#4-formulating-a-dp)
- [5. Implementation (C++)](#5-implementation-c)
- [6. Complexity Analysis](#6-complexity-analysis)
- [7. Common Patterns](#7-common-patterns)

---

## 1. Intuition

Imagine you must compute `fib(5)`. A naive recursion computes `fib(3)` twice,
`fib(2)` three times, and so on — the same work repeated over and over. A plain
recursive Fibonacci on `n = 50` performs on the order of `10¹⁰` calls, yet there
are only 51 **distinct** answers. Almost all the work is wasted.

DP is the discipline of **solving each distinct subproblem once and remembering
the result**. Two ideas make it possible:

- **Optimal substructure** — the best answer to the whole problem is built from
  best answers to smaller subproblems. ("The shortest path to *C* goes through the
  best path to some neighbor of *C*.")
- **Overlapping subproblems** — those smaller subproblems repeat. If they were
  all unique (like in merge sort), caching would buy nothing.

A useful mental model: **DP = recursion + a notepad.** You still think
recursively — "what is the best answer here?" — but before recomputing anything
you check the notepad, and after computing you write it down.

> [!TIP]
> If the subproblems never overlap, you do not need DP — plain divide-and-conquer
> (like quicksort or merge sort) is enough. DP earns its keep only when the same
> subproblem shows up again and again.

## 2. Visual Model

### 2.1 Overlapping subproblems

The Fibonacci recursion tree is full of duplicates. Every repeated node is a
subproblem that caching would eliminate.

```mermaid
flowchart TD
    F5["fib(5)"] --> F4a["fib(4)"]
    F5 --> F3a["fib(3)"]
    F4a --> F3b["fib(3) (REPEAT)"]
    F4a --> F2a["fib(2)"]
    F3a --> F2b["fib(2) (REPEAT)"]
    F3a --> F1a["fib(1)"]
    F2a --> F1b["fib(1) (REPEAT)"]
    F2a --> F0a["fib(0)"]
    classDef dup fill:#ffe0e0,stroke:#cc3333,color:#000;
    classDef first fill:#e0f0ff,stroke:#1565c0,color:#000;
    class F3b,F2b,F1a,F1b dup;
    class F3a,F2a first;
```

*Figure 1 — The recursion tree for `fib(5)`. Red nodes are recomputations; caching the blue nodes turns exponential work into linear work.*

### 2.2 Top-down vs bottom-up

The two styles compute the same table but in different orders.

```mermaid
flowchart LR
    subgraph TD["Top-down (memoization)"]
        direction TB
        A1["Ask for the target state"] --> A2["Recurse into sub-states it needs"]
        A2 --> A3["Compute once, cache in a table"]
        A3 --> A4["Later calls return the cache"]
    end
    subgraph BU["Bottom-up (tabulation)"]
        direction TB
        B1["Seed the base cases"] --> B2["Fill the table in dependency order"]
        B2 --> B3["Every cell reads already-computed cells"]
        B3 --> B4["Read the answer from the target cell"]
    end
```

*Figure 2 — Top-down follows the demands of the recursion; bottom-up fills a table in an order that guarantees dependencies are ready.*

## 3. Formal Definition

A problem is a good fit for DP when it has:

| Property | Meaning | Counter-example |
|----------|---------|-----------------|
| **Optimal substructure** | An optimal solution is composed of optimal solutions to subproblems | Longest simple path (choosing the best sub-path can break simplicity) |
| **Overlapping subproblems** | The recursion revisits the same states many times | Merge sort (subproblems are disjoint) |

A DP formulation is fully specified by four ingredients:

1. **State** — the minimum set of variables that identifies a subproblem,
   written `dp[...]`. Example: `dp[i][w]` = best value using the first `i` items
   with capacity `w`.
2. **Transition** — how a state is computed from smaller states. Example:
   `dp[i][w] = max(dp[i-1][w], dp[i-1][w-wᵢ] + vᵢ)`.
3. **Base cases** — states whose answer is known directly, anchoring the
   recursion. Example: `dp[0][w] = 0`.
4. **Answer** — which state holds the final result. Example: `dp[n][W]`.

### 3.1 Memoization vs tabulation

| Aspect | Top-down (memoization) | Bottom-up (tabulation) |
|--------|------------------------|------------------------|
| Structure | Recursive function + cache | Loops filling a table |
| Order | Computed on demand | Explicit, dependency-safe order |
| Solves | Only reachable states | Possibly unreachable states too |
| Stack depth | `O(depth)` recursion | `O(1)` (iterative) |
| Space optimization | Harder (needs the table) | Rolling arrays are natural |
| Best when | State space is sparse | Dense table and tight loops |

Both are equally correct. Start top-down when learning (the recurrence is
transparent), then convert to bottom-up when you need speed or less memory.

## 4. Formulating a DP

A reliable four-step recipe:

1. **Define the state.** "What do I need to know to make the next decision?"
   Keep it as small as possible — extra dimensions mean extra memory.
2. **Write the transition.** Express `dp[state]` in terms of strictly smaller
   states. This *is* the recurrence.
3. **Nail the base cases.** The most common source of bugs. Verify each one by
   hand before trusting the recurrence.
4. **Decide the order and the answer.** Top-down gets order for free; bottom-up
   must fill (and might roll) in a direction where dependencies already exist.

The progression from brute force to an efficient DP is mechanical:

```mermaid
flowchart LR
    R["Naive recursion"] -->|add a cache| M["Memoized recursion"]
    M -->|flip to iterative| T["Bottom-up table"]
    T -->|drop duplicate dimension| O["Rolling-array / 1D DP"]
```

*Figure 3 — The standard path: recursion to memo to iterative, then squeeze the space.*

> [!NOTE]
> The *state* is the subproblem's identity, and the *transition* is the recurrence
> between states. If you can state the problem as "the answer at state S equals a
> combination of answers at smaller states", you have a DP.

> [!WARNING]
> A wrong base case silently corrupts every dependent cell. Always trace a tiny
> input (size 0 and 1) by hand before trusting the table.

## 5. Implementation (C++)

The complete program below contains every core function discussed across this
lesson and [Lesson 23 — Classic Dynamic Programming](../23-classic-dynamic-programming/README.md),
ending with a `main()` that demonstrates each one. Begin with the warm-up
(Fibonacci three ways) and the one-dimensional family — the rest is classic
territory covered next lesson.

```cpp
#include <algorithm>
#include <climits>
#include <iostream>
#include <string>
#include <vector>

// ---------------------------------------------------------------------------
// 5.1 Warm-up: Fibonacci three ways
// ---------------------------------------------------------------------------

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

// ---------------------------------------------------------------------------
// 5.2 One-dimensional DP
// ---------------------------------------------------------------------------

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

// Rod cutting: price[len] is the price of a rod of length len (1-indexed).
int rodCutting(const std::vector<int>& price, int n) {
    std::vector<int> dp(n + 1, 0);
    for (int len = 1; len <= n; ++len)
        for (int cut = 1; cut <= len; ++cut)
            dp[len] = std::max(dp[len], price[cut] + dp[len - cut]);
    return dp[n];
}

// ---------------------------------------------------------------------------
// 5.3 Knapsack family
// ---------------------------------------------------------------------------

// 0/1 knapsack: each item at most once. Descending loop enforces "once".
int knapsack01(const std::vector<int>& weight, const std::vector<int>& value,
               int cap) {
    std::vector<int> dp(cap + 1, 0);
    for (std::size_t i = 0; i < weight.size(); ++i)
        for (int c = cap; c >= weight[i]; --c)
            dp[c] = std::max(dp[c], dp[c - weight[i]] + value[i]);
    return dp[cap];
}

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

// ---------------------------------------------------------------------------
// 5.4 String DP
// ---------------------------------------------------------------------------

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

// ---------------------------------------------------------------------------
// 5.5 Sequence DP
// ---------------------------------------------------------------------------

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

// Maximum subarray (Kadane). DP over "best subarray ending here".
int maxSubarray(const std::vector<int>& a) {
    int best = INT_MIN, cur = 0;
    for (int x : a) {
        cur = std::max(x, cur + x);
        best = std::max(best, cur);
    }
    return best;
}

// ---------------------------------------------------------------------------
// 5.6 Grid DP and interval DP
// ---------------------------------------------------------------------------

// Unique paths in an m x n grid moving only right or down.
int uniquePaths(int m, int n) {
    std::vector<int> dp(n, 1);                      // first row all ones
    for (int i = 1; i < m; ++i)
        for (int j = 1; j < n; ++j)
            dp[j] += dp[j - 1];                     // top + left
    return dp[n - 1];
}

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

// ---------------------------------------------------------------------------
// 5.7 Advanced teaser: Held-Karp TSP with bitmask states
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

int main() {
    std::vector<long long> memo(64, -1);
    std::cout << "fib(30)   memo=" << fibMemo(30, memo) << " tab=" << fibTab(30)
              << "\n";
    std::cout << "stairs(5) = " << climbStairs(5) << "\n";           // 8
    std::cout << "rob{2,7,9,3,1} = " << rob({2, 7, 9, 3, 1}) << "\n"; // 12
    std::cout << "coins(11) = " << coinChange({1, 2, 5}, 11) << "\n"; // 3
    std::cout << "knap01(cap=5) = " << knapsack01({2, 3, 4, 5}, {3, 4, 5, 6}, 5)
              << "\n";                                                // 7
    std::cout << "edit(kitten->sitting) = "
              << editDistance("kitten", "sitting") << "\n";           // 3
    std::cout << "lcs(ABCBDAB,BDCABA) = "
              << lcs("ABCBDAB", "BDCABA") << "\n";                    // 4
    std::cout << "LIS{10,9,2,5,3,7,101,18} = "
              << lisPatience({10, 9, 2, 5, 3, 7, 101, 18}) << "\n";   // 4
    std::cout << "maxSubarray{-2,1,-3,4,-1,2,1,-5,4} = "
              << maxSubarray({-2, 1, -3, 4, -1, 2, 1, -5, 4}) << "\n"; // 6
    return 0;
}
```

A brief C# illustration (memoized coin change using a dictionary cache):

```csharp
// C#: top-down memoization with a Dictionary cache.
int CoinChange(int[] coins, int amount, Dictionary<int, int> memo) {
    if (amount == 0) return 0;
    if (amount < 0) return -1;
    if (memo.TryGetValue(amount, out int cached)) return cached;
    int best = int.MaxValue;
    foreach (int c in coins) {
        int sub = CoinChange(coins, amount - c, memo);
        if (sub >= 0) best = Math.Min(best, sub + 1);
    }
    int result = best == int.MaxValue ? -1 : best;
    memo[amount] = result;
    return result;
}
```

## 6. Complexity Analysis

DP complexity is **the number of states × the work per state**.

| Problem | Time (naive → DP) | Space (before → after) | Recurrence |
|---------|-------------------|------------------------|------------|
| Fibonacci | O(2ⁿ) → O(n) | O(n) → O(1) | `f(n)=f(n-1)+f(n-2)` |
| Climbing stairs | O(2ⁿ) → O(n) | O(n) → O(1) | `dp[i]=dp[i-1]+dp[i-2]` |
| House robber | O(2ⁿ) → O(n) | O(n) → O(1) | `dp[i]=max(dp[i-1], dp[i-2]+x)` |
| Coin change | O(aⁿ) → O(n·A) | O(A) → O(A) | `dp[w]=1+min(dp[w-c])` |
| Rod cutting | O(2ⁿ) → O(n²) | O(n) → O(n) | `dp[len]=max(price[k]+dp[len-k])` |
| 0/1 knapsack | O(2ⁿ) → O(n·W) | O(n·W) → O(W) | `dp[i][w]=max(skip, take)` |
| Subset sum | O(2ⁿ) → O(n·S) | O(S) → O(S) | boolean knapsack |
| LCS | O(2ⁿ) → O(n·m) | O(n·m) → O(m) | match extends diagonal |
| Edit distance | O(3ⁿ) → O(n·m) | O(n·m) → O(m) | min of three moves |
| Longest pal. subseq. | O(2ⁿ) → O(n²) | O(n²) → O(n²) | interval DP |
| LIS (quadratic) | O(2ⁿ) → O(n²) | O(n) → O(n) | `dp[i]=1+max(dp[j])` |
| LIS (patience) | O(2ⁿ) → O(n log n) | O(n) → O(n) | binary search on tails |
| Max subarray | O(n²) → O(n) | O(n) → O(1) | Kadane |
| Unique paths | O(2^(m+n)) → O(m·n) | O(m·n) → O(n) | `dp[j]+=dp[j-1]` |
| Min path sum | O(2^(m+n)) → O(m·n) | O(m·n) → O(n) | grid DP |
| Matrix chain | O(2ⁿ) → O(n³) | O(n²) → O(n²) | interval DP |
| TSP (Held-Karp) | O(n!) → O(2ⁿ·n²) | O(2ⁿ·n) → O(2ⁿ·n) | bitmask DP |

Rolling arrays reduce one dimension to the previous row/column. This is safe
**only when** a state depends on the previous layer, never on two layers back.

## 7. Common Patterns

### 7.1 State design: dimensions and meaning

The number of dimensions equals the number of independent quantities the
decision needs. Pick the *smallest* sufficient state.

| Shape | State | Example problems |
|-------|-------|------------------|
| 1D prefix | `dp[i]` over a prefix of an array | stairs, rob, LIS |
| 1D capacity | `dp[w]` over a budget/target | coin change, knapsack, subset sum |
| 2D sequences | `dp[i][j]` over two prefixes | LCS, edit distance |
| 2D interval | `dp[i][j]` over a subarray `[i, j]` | LPS, matrix chain |
| 2D grid | `dp[i][j]` over grid coordinates | unique paths, min path sum |
| Bitmask | `dp[mask][i]` over a subset | TSP, assignment |
| Digit | `dp[pos][tight][...]` over digit positions | counting numbers in a range |
| Tree | `dp[node][choice]` via post-order DFS | tree DP |

### 7.2 Rolling arrays for space

When `dp[i][*]` depends only on `dp[i-1][*]`, keep one row instead of all rows.

```cpp
// Full table: O(n*m) space
std::vector<std::vector<int>> dp(n + 1, std::vector<int>(m + 1, 0));

// Rolling: O(m) space
std::vector<int> prev(m + 1, 0), cur(m + 1, 0);
```

For some problems (0/1 knapsack, subset sum) the 1D array is even simpler, but
you must iterate the capacity **downward** so each item is used at most once.

### 7.3 Advanced DP families (teasers)

- **Bitmask DP (TSP):** encode a *subset* as bits. With `n ≤ 20`, `2ⁿ` states are
  feasible. `dp[mask][i]` = best tour visiting `mask` ending at `i`.
- **Interval DP:** solve ranges `[i, j]`, expanding length. Used for matrix chain,
  optimal BST, and palindrome problems.
- **DP on trees:** two values per node (take / skip), combined in post-order.
  Classic: maximum-weight independent set on a tree.
- **Digit DP:** count numbers in `[0, N]` satisfying a digit property. State is
  `(position, tight, lastDigit)`, and `tight` says whether the prefix equals
  `N`'s prefix.
- **DP with bitmask of small dimension:** e.g. profile DP for tiling a board.

### 7.4 Pattern recognition

Recognize a DP problem by these clues:

- "**Count the number of ways**" or "**minimum / maximum** cost to reach…"
- Choices made **in sequence**, where each choice affects the remaining budget.
- A **recursive** solution whose subproblems **repeat**.
- "**Can we achieve exactly X?**" (subset sum / partition).
- Two sequences compared or transformed (edit distance, LCS).
- Something like `n ≤ 20` (bitmask), `n ≤ 500` with `O(n²)` (interval/quadratic),
  or `n ≤ 5000` with `O(n log n)` (LIS).

> [!TIP]
> If a greedy choice works, use greedy. If not, and the subproblems overlap —
> that is your signal for DP. Compare with [Greedy Algorithms](../24-greedy-algorithms/README.md).

---

> **Next:** [Practice — Dynamic Programming Foundations](practice.md)
