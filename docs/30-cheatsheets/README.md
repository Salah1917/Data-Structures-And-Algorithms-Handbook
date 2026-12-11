# Cheatsheets & Reference

> **Lesson 30 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — This lesson is the handbook's one-page reference: every
> complexity table, algorithm tradeoff, DP pattern, bit trick, math formula, and
> C++ STL operation you reach for mid-problem, condensed into tables you can
> scan in seconds. Read it as a lookup, not a tutorial.

## 1. How to Use This Cheatsheet

Skim the **Table of Contents**, then jump straight to the table you need. Each
table is self-contained and states its own conventions (average vs. worst case,
which structure assumes sorted input, and so on).

- **Deriving an algorithm?** Start with [§2](#2-big-o-and-input-size-guide) to
  check what's feasible, then [§3](#3-data-structure-complexity) to pick a structure.
- **Interview tomorrow?** Jump to [§4](#4-sorting-algorithms),
  [§6](#6-graph-algorithms), [§7](#7-dynamic-programming-patterns), and
  [§12](#12-c-stl-quick-reference).
- **Debugging a slow solution?** Read [§11](#11-complexity-analysis-quick-rules)
  and [§13 of the practice sheet](practice.md#5-common-pitfalls-checklist).

For the *why* behind any row, follow the links to the full lessons in
[further reading](practice.md#further-reading).

## Table of Contents

- [1. How to Use This Cheatsheet](#1-how-to-use-this-cheatsheet)
- [2. Big-O and Input-Size Guide](#2-big-o-and-input-size-guide)
- [3. Data Structure Complexity](#3-data-structure-complexity)
- [4. Sorting Algorithms](#4-sorting-algorithms)
- [5. Searching Algorithms](#5-searching-algorithms)
- [6. Graph Algorithms](#6-graph-algorithms)
- [7. Dynamic Programming Patterns](#7-dynamic-programming-patterns)
- [8. Bit Manipulation](#8-bit-manipulation)
- [9. Math Formulas](#9-math-formulas)
- [10. String Algorithms](#10-string-algorithms)
- [11. Complexity Analysis Quick Rules](#11-complexity-analysis-quick-rules)
- [12. C++ STL Quick Reference](#12-c-stl-quick-reference)
- [13. Master Cheatsheet](#13-master-cheatsheet)

---

## 2. Big-O and Input-Size Guide

**Notation:** `O` = upper bound, `Θ` (Theta) = tight bound, `Ω` (Omega) = lower
bound. Growth ignores constants and lower-order terms: `O(3n² + 5n)` → `O(n²)`.

| Growth class | Name | Source in practice | Example |
|--------------|------|--------------------|---------|
| O(1) | constant | indexing, hashing | `a[i]`, hash lookup |
| O(log n) | logarithmic | halving the space | binary search |
| O(√n) | root | sqrt decomposition, trial division | `isPrime(n)` |
| O(n) | linear | one pass | sum of an array |
| O(n log n) | linearithmic | divide & conquer, comparison sorts | merge sort |
| O(n²) | quadratic | all pairs, 2D DP | bubble sort |
| O(n³) | cubic | triple nesting, Floyd–Warshall | matrix multiply |
| O(2ⁿ) | exponential | every subset | brute-force subset sum |
| O(n!) | factorial | every permutation | brute-force TSP |

Ordering: `O(1) < O(log n) < O(√n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!)`.

### Growth in raw operations

| n | log₂ n | n | n log₂ n | n² | 2ⁿ |
|--------|--------|--------|----------|----------|------------|
| 10 | 3 | 10 | 33 | 100 | 1,024 |
| 100 | 7 | 100 | 664 | 10,000 | ≈ 1.3 × 10³⁰ |
| 1,000 | 10 | 1,000 | 9,966 | 1,000,000 | ≈ 10³⁰¹ |
| 10⁶ | 20 | 10⁶ | ≈ 2 × 10⁷ | 10¹² | astronomically large |

```mermaid
xychart-beta
    title "Operations vs input size n"
    x-axis [10, 100, 1000, 10000]
    y-axis "relative cost" 0 --> 100
    line "O(1)"       [1, 1, 1, 1]
    line "O(log n)"   [3, 7, 10, 13]
    line "O(n)"       [10, 100, 100, 100]
    line "O(n log n)" [33, 664, 9996, 100000]
    line "O(n^2)"     [100, 10000, 1000000, 100000000]
```

*Figure 1 — Constant, logarithmic, linear, linearithmic, and quadratic growth.*

### What is feasible for a given input size?

Rough guide for a **1-second** time limit in C++ (assume small constants):

| Max input `n` | Feasible complexity | Typical approach |
|---------------|---------------------|------------------|
| ≤ 10 | O(n!), O(2ⁿ) | permutations, brute force |
| ≤ 20 | O(2ⁿ) | subset / bitmask DP |
| ≤ 500 | O(n³) | interval DP, Floyd–Warshall |
| ≤ 5,000 | O(n²) | 2D DP, all-pairs comparisons |
| ≤ 2 × 10⁵ | O(n log n) | sorting, segment tree, heap |
| ≤ 10⁶ | O(n log n) with small constant | prefix sums, BFS/DFS |
| ≤ 10⁸ | O(n) with tiny constant | single linear pass |
| ≤ 10⁹ | O(log n) or O(√n) | binary search, sqrt decomposition |
| unbounded | O(1) | closed-form math |

```mermaid
flowchart TD
    A{"Input size n?"} --> B["n ≤ 20"]
    A --> C["20 < n ≤ 5000"]
    A --> D["n up to 2e5"]
    A --> E["n up to 1e6"]
    A --> F["n ≥ 1e9"]
    B --> B1["Brute force / subsets / bitmask DP"]
    C --> C1["O(n^2) or O(n^3) DP"]
    D --> D1["O(n log n): sort, heap, segment tree"]
    E --> E1["O(n): prefix sums, BFS/DFS"]
    F --> F1["O(log n): binary search / math"]
```

*Figure 2 — Pick the algorithm class from the input size.*

> [!TIP]
> The table is a **ceiling, not a target**. An O(n log n) solution for `n = 500`
> is fine — it just may not be the simplest. Use it to *rule out* classes that
> cannot finish in time.

---

## 3. Data Structure Complexity

**Format:** each cell is **average / worst**. A single value means both cases are
equal. `n` = number of elements, `m` = key length (tries), `α(n)` = inverse
Ackermann function (≤ 4 for any realistic `n`). "Access" means random access by
index; for keyed structures (BST, hash table) read it as *lookup by key*.

| Structure | Access | Search | Insert | Delete | Space | Notes |
|-----------|--------|--------|--------|--------|-------|-------|
| Array (static) | O(1) | O(n) | O(n) | O(n) | O(n) | fixed size; `a[i]` is O(1) |
| Dynamic array (`vector`) | O(1) | O(n) | O(1) / O(n) | O(n) | O(n) | `push_back` O(1) amortized |
| Singly linked list | O(n) | O(n) | O(1) | O(1) | O(n) | O(1) at a known node/head |
| Doubly linked list | O(n) | O(n) | O(1) | O(1) | O(n) | O(1) at a known node |
| Stack | O(1)¹ | O(n) | O(1) | O(1) | O(n) | LIFO; push/pop at top |
| Queue | O(1)¹ | O(n) | O(1) | O(1) | O(n) | FIFO; enqueue/dequeue |
| Deque | O(1) | O(n) | O(1) | O(1) | O(n) | O(1) at both ends |
| Hash table | O(1) / O(n) | O(1) / O(n) | O(1) / O(n) | O(1) / O(n) | O(n) | worst = all keys collide |
| BST (unbalanced) | O(log n) / O(n) | O(log n) / O(n) | O(log n) / O(n) | O(log n) / O(n) | O(n) | worst = sorted insert |
| AVL tree | O(log n) | O(log n) | O(log n) | O(log n) | O(n) | strictly balanced |
| Red–black tree | O(log n) | O(log n) | O(log n) | O(log n) | O(n) | looser balance, faster updates |
| Binary heap | O(1)² | O(n) | O(log n) | O(log n) | O(n) | O(1) peek min/max; build O(n) |
| Trie | O(m) | O(m) | O(m) | O(m) | O(N·m·σ) | prefix search in O(m); σ = alphabet |
| Union–Find (DSU) | — | O(α(n)) | O(α(n)) | — | O(n) | no delete; near-constant find |
| Segment tree | — | O(log n) | O(log n) | O(log n) | O(n) | range query/update; build O(n) |
| Fenwick tree (BIT) | O(log n) | O(log n) | O(log n) | — | O(n) | prefix sums + point update; build O(n) |

¹ Only the top (stack) or front (queue) is O(1); arbitrary access is O(n).
² O(1) only for the min/max at the root; arbitrary search is O(n).

> [!NOTE]
> Hashing gives **expected** O(1) with a good hash function and low load factor.
> Adversarial keys can degrade `std::unordered_map` to O(n) per operation.

---

## 4. Sorting Algorithms

`d` = number of digits (radix), `k` = range of key values, `n` = element count.

| Algorithm | Best | Average | Worst | Space | Stable | In-place |
|-----------|------|---------|-------|-------|--------|----------|
| Bubble sort | O(n) | O(n²) | O(n²) | O(1) | Yes | Yes |
| Insertion sort | O(n) | O(n²) | O(n²) | O(1) | Yes | Yes |
| Selection sort | O(n²) | O(n²) | O(n²) | O(1) | No | Yes |
| Merge sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes | No |
| Quicksort | O(n log n) | O(n log n) | O(n²) | O(log n) | No | Yes |
| Heapsort | O(n log n) | O(n log n) | O(n log n) | O(1) | No | Yes |
| Shell sort | O(n log n) | depends on gaps | O(n²) | O(1) | No | Yes |
| Counting sort | O(n + k) | O(n + k) | O(n + k) | O(n + k) | Yes | No |
| Radix sort (LSD) | O(d(n + k)) | O(d(n + k)) | O(d(n + k)) | O(n + k) | Yes | No |
| Bucket sort | O(n + k) | O(n + k) | O(n²) | O(n + k) | Yes | No |

- **Best = O(n) for bubble/insertion** only with an early-exit / already-sorted input.
- **Quicksort's O(log n) space** is the average recursion depth; worst depth is O(n).
- **Counting/radix/bucket** are *not* comparison sorts, so they beat the Ω(n log n)
  comparison lower bound by using integer keys.
- **Stable** = equal keys keep their relative input order (matters for multi-key sorts).

---

## 5. Searching Algorithms

| Algorithm | Best | Average | Worst | Space | Requires sorted | Works on |
|-----------|------|---------|-------|-------|-----------------|----------|
| Linear search | O(1) | O(n) | O(n) | O(1) | No | any sequence |
| Binary search | O(1) | O(log n) | O(log n) | O(1) | Yes (monotonic) | arrays, "search on answer" |
| Ternary search | O(1) | O(log n) | O(log n) | O(1) | Yes (unimodal) | convex/concave functions |
| Jump search | O(1) | O(√n) | O(√n) | O(1) | Yes | arrays |
| Interpolation search | O(1) | O(log log n) | O(n) | O(1) | Yes (uniform) | evenly distributed arrays |
| Exponential search | O(1) | O(log n) | O(log n) | O(1) | Yes | unbounded/infinite streams |
| Hash lookup | O(1) | O(1) | O(n) | O(n) | No | hashable keys |

> [!TIP]
> "Binary search on the answer" applies when a **predicate** is monotonic
> (`false, false, …, true, true`). Search the smallest `x` where `pred(x)` is true.

---

## 6. Graph Algorithms

`V` = vertices, `E` = edges. Nodes are 0-indexed by convention.

| Algorithm | Time | Space | Finds | Handles |
|-----------|------|-------|-------|---------|
| BFS | O(V + E) | O(V) | shortest path (unweighted), level order | unweighted graphs |
| DFS | O(V + E) | O(V) | traversal, cycle detection, components | any graph |
| Topological sort (Kahn / DFS) | O(V + E) | O(V) | linear order of a DAG | DAG only |
| Dijkstra (binary heap) | O((V + E) log V) | O(V + E) | single-source shortest paths | non-negative weights |
| Dijkstra (Fibonacci heap) | O(E + V log V) | O(V + E) | single-source shortest paths | non-negative weights |
| Bellman–Ford | O(V · E) | O(V) | single-source shortest paths, negative-cycle detection | negative edges |
| Floyd–Warshall | O(V³) | O(V²) | all-pairs shortest paths | negative edges (no neg. cycle) |
| Kruskal (sort + DSU) | O(E log E) = O(E log V) | O(V + E) | minimum spanning tree (MST) | undirected |
| Prim (binary heap) | O((V + E) log V) | O(V + E) | minimum spanning tree (MST) | undirected |
| Johnson's algorithm | O(V² log V + V·E) | O(V²) | all-pairs shortest paths | negative edges (no neg. cycle) |
| A* search | O(E log V) | O(V) | shortest path with heuristic | non-negative weights |

- **BFS** uses a **queue**; **DFS** uses a **stack** (explicit or recursion).
- **Dijkstra** fails with negative edges — use **Bellman–Ford** (one source) or
  **Floyd–Warshall** (all pairs) instead.
- **Kruskal** suits sparse graphs; **Prim** suits dense graphs (adjacency matrix).
- **Union–Find with path compression + union by rank** makes Kruskal nearly linear.

```mermaid
flowchart TD
    A{"Edge weights?"} -->|unweighted| B["BFS for shortest path"]
    A -->|non-negative| C["Dijkstra"]
    A -->|negative edges| D["Bellman-Ford / SPFA"]
    A -->|all pairs| E{"Negative edges?"}
    E -->|no, dense| F["Floyd-Warshall O(V^3)"]
    E -->|yes| G["Johnson's algorithm"]
    A -->|need MST| H["Kruskal (sparse) / Prim (dense)"]
```

*Figure 3 — Choosing a shortest-path / MST algorithm.*

---

## 7. Dynamic Programming Patterns

| # | Problem | State | Transition | Time |
|---|---------|-------|------------|------|
| 1 | 0/1 Knapsack | `dp[i][w]` = best value, first `i` items, capacity `w` | `max(dp[i-1][w], dp[i-1][w-wt[i]] + val[i])` | O(n·W) |
| 2 | Unbounded Knapsack | `dp[w]` = best value at capacity `w` | `max(dp[w], dp[w-wt[i]] + val[i])` | O(n·W) |
| 3 | Subset Sum | `dp[w]` = can we reach sum `w`? | `dp[w] |= dp[w - num]` | O(n·W) |
| 4 | Coin Change (min coins) | `dp[a]` = fewest coins for amount `a` | `min(dp[a], dp[a-c] + 1)` | O(n·A) |
| 5 | Coin Change (count ways) | `dp[a]` = number of ways for amount `a` | `dp[a] += dp[a - c]` | O(n·A) |
| 6 | LIS | `dp[i]` = longest increasing subsequence ending at `i` | `1 + max(dp[j])` for `j < i`, `a[j] < a[i]` | O(n²) (or O(n log n)) |
| 7 | LCS | `dp[i][j]` = LCS of prefixes `i`, `j` | equal → `dp[i-1][j-1]+1`, else `max(up, left)` | O(n·m) |
| 8 | Edit Distance | `dp[i][j]` = min ops to convert prefixes | `min(insert, delete, substitute) + cost` | O(n·m) |
| 9 | Longest Palindromic Subsequence | `dp[i][j]` over substring `[i, j]` | equal → `dp[i+1][j-1]+2`, else `max(...)` | O(n²) |
| 10 | Interval DP (matrix chain) | `dp[i][j]` = cost over interval | `min over k (dp[i][k] + dp[k+1][j] + cost)` | O(n³) |
| 11 | Grid Unique Paths | `dp[i][j]` = ways to reach cell | `dp[i-1][j] + dp[i][j-1]` | O(n·m) |
| 12 | Minimum Path Sum | `dp[i][j]` = min cost to reach cell | `grid[i][j] + min(up, left)` | O(n·m) |
| 13 | House Robber | `dp[i]` = max loot up to house `i` | `max(dp[i-1], dp[i-2] + nums[i])` | O(n) |
| 14 | Partition Equal Subset | reachability of sum `total/2` | subset-sum boolean knapsack | O(n·S) |
| 15 | Word Break | `dp[i]` = prefix `[0, i)` breakable | `any(dp[j] && dict(s[j..i)))` | O(n²) |
| 16 | Bitmask / TSP | `dp[mask][i]` = best cost visiting `mask`, ending at `i` | `min(dp[mask ^ (1<<i)][j] + dist[j][i])` | O(2ⁿ·n²) |
| 17 | Stock (≤ k transactions) | `dp[k][i]` = best profit | `max(hold, sell)` running max | O(n·k) |
| 18 | Rod Cutting | `dp[l]` = max revenue for length `l` | `max(price[i] + dp[l-i])` | O(n²) |

**Recipe:** (1) define the state, (2) write the recurrence, (3) set base cases,
(4) order the loops so dependencies are ready, (5) reuse/inline dimensions to cut
space (e.g. knapsack `O(n·W)` → `O(W)`).

---

## 8. Bit Manipulation

Bits are 0-indexed from the least-significant bit (LSB). `1 << i` = 2ⁱ.

| Task | Expression | Note |
|------|------------|------|
| Get bit `i` | `(x >> i) & 1` | 0 or 1 |
| Set bit `i` | `x \| (1 << i)` | force to 1 |
| Clear bit `i` | `x & ~(1 << i)` | force to 0 |
| Toggle bit `i` | `x ^ (1 << i)` | flip |
| Modify bit `i` to `b` | `(x & ~(1 << i)) \| (b << i)` | set/clear in one step |
| Lowest set bit (isolate) | `x & (-x)` | two's complement trick |
| Clear lowest set bit | `x & (x - 1)` | Brian Kernighan |
| Is power of two | `x > 0 && (x & (x - 1)) == 0` | single set bit |
| Count set bits | `__builtin_popcount(x)` | or `std::popcount` (C++20) |
| Count trailing zeros | `__builtin_ctz(x)` | index of lowest set bit |
| Count leading zeros | `__builtin_clz(x)` | |
| Parity of set bits | `__builtin_parity(x)` | 1 if odd |
| Multiply / divide by 2ᵏ | `x << k` / `x >> k` | unsigned right shift is logical |
| `x mod 2ᵏ` | `x & ((1 << k) - 1)` | mask low `k` bits |
| Test odd | `x & 1` | 1 = odd |
| Swap two values | `a ^= b; b ^= a; a ^= b;` | no temp variable |
| XOR of `1..n` | `n, 1, n+1, 0` for `n % 4 = 0,1,2,3` | O(1) closed form |
| Gray code of `i` | `i ^ (i >> 1)` | adjacent values differ by 1 bit |
| Enumerate subsets of `mask` | `for (s = mask; s; s = (s - 1) & mask)` | excludes empty set |
| Enumerate all `2ⁿ` masks | `for (mask = 0; mask < (1 << n); ++mask)` | subset DP |
| Lowercase → uppercase | `c ^ (1 << 5)` | ASCII `' '` = 0x20 |

> [!NOTE]
> Use `1LL << i` (not `1 << i`) when `i` can reach 31 or more to avoid signed
> integer overflow.

---

## 9. Math Formulas

| Concept | Formula | Note |
|---------|---------|------|
| Sum `1..n` | `n(n+1)/2` | arithmetic series |
| Sum of squares | `n(n+1)(2n+1)/6` | Σ i² |
| Sum of cubes | `(n(n+1)/2)²` | square of sum |
| Sum of first `n` odd numbers | `n²` | 1 + 3 + 5 + … |
| Geometric series | `a(1 - rⁿ)/(1 - r)`, `r ≠ 1` | Σ a·rᵏ |
| Combinations | `C(n, k) = n! / (k!(n-k)!)` | "n choose k" |
| Pascal's rule | `C(n, k) = C(n-1, k-1) + C(n-1, k)` | DP for binomials |
| Permutations | `P(n, k) = n! / (n-k)!` | ordered selections |
| Binomial theorem | `Σₖ C(n, k) = 2ⁿ` | all subsets |
| Catalan number | `C(2n, n) / (n+1)` | trees, parentheses, paths |
| GCD (Euclid) | `gcd(a, b) = gcd(b, a mod b)` | base `gcd(a, 0) = a` |
| LCM | `lcm(a, b) = a / gcd(a, b) * b` | divide first to avoid overflow |
| Modular exponentiation | `a^e mod m` | fast power, O(log e) |
| Fermat's little theorem | `a^{p-1} ≡ 1 (mod p)`, `p` prime, `p ∤ a` | |
| Modular inverse (prime `p`) | `a⁻¹ ≡ a^{p-2} (mod p)` | via Fermat |
| Euler's totient | `φ(n) = n · Π(1 - 1/p)` | count of coprimes ≤ n |
| Number of divisors | `(e₁+1)(e₂+1)…` from `n = Π pᵢ^{eᵢ}` | |
| Sieve of Eratosthenes | mark multiples of each prime | O(n log log n) |
| Fibonacci matrix | `[[1,1],[1,0]]ⁿ` | O(log n) fast doubling |
| Log rules | `log(ab)=log a+log b`, `log(a/b)=log a−log b` | `log₂ n` = bits |

---

## 10. String Algorithms

`n` = text length, `m` = pattern length, `Σ` = alphabet.

| Algorithm | Purpose | Time | Space | Note |
|-----------|---------|------|-------|------|
| KMP | single-pattern search | O(n + m) | O(m) | prefix-function (LPS) avoids backtracking |
| Rabin–Karp | single/multi-pattern search | O(n + m) avg, O(n·m) worst | O(1) | rolling hash; verify on hit |
| Z-algorithm | pattern search, prefix matches | O(n + m) | O(n) | `Z[i]` = LCP of `s` and `s[i:]` |
| Boyer–Moore | single-pattern search | O(n/m) best, O(n·m) worst | O(m + σ) | bad-character + good-suffix |
| Aho–Corasick | multi-pattern search | O(n + Σm + matches) | O(Σm·σ) | trie + failure links |
| Manacher | longest palindromic substring | O(n) | O(n) | linear time; no hashing |
| Suffix array | substring queries, sorting suffixes | O(n log n) | O(n) | doubling + radix sort |
| Polynomial hashing | equality/substring compare | O(1) per query | O(n) | double hash reduces collisions |
| Trie | prefix / autocomplete | O(m) per op | O(N·m) | see [§3](#3-data-structure-complexity) |

---

## 11. Complexity Analysis Quick Rules

| Pattern in code | Resulting complexity |
|-----------------|----------------------|
| Single loop over `n` | O(n) |
| Two sequential loops over `n` | O(n) (add, keep max) |
| Nested loops, both over `n` | O(n²) (multiply) |
| Nested loop with a **constant** inner bound | O(n) |
| Triangular loop (`j` from `i` to `n`) | O(n²) |
| Loop halving (`i *= 2`) or doubling | O(log n) |
| Outer `n`, inner `log n` | O(n log n) |
| `T(n) = 2T(n/2) + O(n)` | O(n log n) |
| `T(n) = T(n/2) + O(1)` | O(log n) |
| `T(n) = T(n-1) + O(1)` | O(n) |
| `T(n) = T(n-1) + T(n-2)` | O(2ⁿ) (Fibonacci) |
| Generate all subsets | O(2ⁿ) |
| Generate all permutations | O(n!) |
| Sorting by comparison | Ω(n log n) lower bound |

### Master theorem

For `T(n) = a·T(n/b) + f(n)`, let `c = log_b a`:

| Case | Condition | Result |
|------|-----------|--------|
| 1 | `f(n) = O(n^{c-ε})` for some `ε > 0` | `Θ(n^{c})` |
| 2 | `f(n) = Θ(n^{c})` | `Θ(n^{c} log n)` |
| 3 | `f(n) = Ω(n^{c+ε})` and regularity holds | `Θ(f(n))` |

**Space:** recursion depth = stack usage. Naive recursive Fibonacci is O(n) stack.
`push_back` is O(1) **amortized** because the capacity doubles geometrically.

---

## 12. C++ STL Quick Reference

All containers live in `<vector>`, `<map>`, `<set>`, `<unordered_map>`, `<stack>`,
`<queue>`, `<deque>`, `<string>`, `<bitset>`; algorithms in `<algorithm>` and
`<numeric>`. Complexity below assumes `n` = container size.

### Sequence containers

| Container | Key operations | Notable complexity |
|-----------|----------------|--------------------|
| `vector<T>` | `push_back`, `pop_back`, `size`, `[]`, `at`, `front`, `back`, `resize`, `reserve`, `insert`, `erase`, `clear`, `begin`/`end` | `[]` O(1); `push_back` O(1) amortized; `insert`/`erase` middle O(n) |
| `deque<T>` | `push_front/back`, `pop_front/back`, `[]`, `front`, `back` | ends O(1); middle `[]` O(1); insert/erase middle O(n) |
| `string` | `length`/`size`, `substr`, `find`, `+=`, `append`, `compare`, `==`, `c_str`, `getline`, `stoi`/`to_string` | `find` O(n·m); `substr` O(len); `+=` amortized O(1) |
| `bitset<N>` | `set`, `reset`, `flip`, `count`, `test`, `<<`, `>>`, `&`, `\|`, `^` | O(N/word) per op |

### Associative containers (ordered)

`map`/`set` are balanced red–black trees: everything is **O(log n)**.

| Container | Key operations | Complexity |
|-----------|----------------|------------|
| `map<K,V>` | `insert`, `erase`, `find`, `count`, `[]`, `at`, `lower_bound`, `upper_bound`, `begin`, `size` | O(log n) per op |
| `set<K>` | `insert`, `erase`, `find`, `count`, `lower_bound`, `upper_bound` | O(log n) per op |
| `multimap` / `multiset` | same as `map`/`set`, duplicates allowed | O(log n) per op |

### Unordered (hash) containers

| Container | Key operations | Complexity |
|-----------|----------------|------------|
| `unordered_map<K,V>` | `insert`, `erase`, `find`, `count`, `[]`, `at`, `size` | O(1) avg, O(n) worst |
| `unordered_set<K>` | `insert`, `erase`, `find`, `count` | O(1) avg, O(n) worst |

### Container adaptors

| Adaptor | Key operations | Complexity | Underlying |
|---------|----------------|------------|------------|
| `stack<T>` | `push`, `pop`, `top`, `empty`, `size` | O(1) | `deque` |
| `queue<T>` | `push`, `pop`, `front`, `back`, `empty`, `size` | O(1) | `deque` |
| `priority_queue<T>` | `push`, `pop`, `top`, `empty`, `size` | `push`/`pop` O(log n), `top` O(1) | `vector` + heap |

- **Max-heap (default):** `priority_queue<int>`.
- **Min-heap:** `priority_queue<int, vector<int>, greater<int>>`.

### `<algorithm>` and `<numeric>`

| Function | Purpose | Complexity |
|----------|---------|------------|
| `sort(v.begin(), v.end())` | introsort (quick + heap + insertion) | O(n log n) |
| `stable_sort(...)` | order-preserving sort | O(n log n) |
| `nth_element(...)` | partition around nth | O(n) average |
| `reverse(...)`, `rotate(...)` | reverse / rotate range | O(n) |
| `next_permutation(...)` | next lexicographic permutation | O(n) |
| `lower_bound` / `upper_bound` | first ≥ / first > value (sorted) | O(log n) |
| `binary_search(...)` | membership test (sorted) | O(log n) |
| `equal_range(...)` | `[lower, upper)` pair | O(log n) |
| `min_element` / `max_element` | iterator to min / max | O(n) |
| `count(...)`, `find(...)` | count / first occurrence | O(n) |
| `accumulate(...)` | sum/reduce with init | O(n) |
| `partial_sum(...)` | running prefix sums | O(n) |
| `iota(v.begin(), v.end(), 0)` | fill with 0, 1, 2, … | O(n) |
| `unique(...)` | remove consecutive duplicates | O(n) |
| `gcd(a, b)` / `lcm(a, b)` | number theory (C++17) | O(log n) |
| `fill(...)` | assign value to range | O(n) |

> [!TIP]
> `map`/`set` keep keys **sorted** (ideal for range queries). `unordered_map`/
> `unordered_set` are faster on average but unsorted and vulnerable to hash floods.

---

## 13. Master Cheatsheet

| I need to… | Use | Complexity |
|------------|-----|------------|
| Look up a key fast (unordered) | `unordered_map` / hash table | O(1) avg |
| Keep keys sorted with range queries | `map` / `set` / balanced BST | O(log n) |
| Insert/remove at a known node | linked list / deque | O(1) |
| Get min/max repeatedly | binary heap / `priority_queue` | O(log n) per op |
| Range sum with point updates | Fenwick tree (BIT) | O(log n) |
| Range query with range updates | segment tree | O(log n) |
| Dynamic connectivity / MST | union–find (DSU) | O(α(n)) |
| Prefix matching / autocomplete | trie | O(m) |
| Shortest path, unweighted | BFS | O(V + E) |
| Shortest path, non-negative | Dijkstra | O((V+E) log V) |
| Shortest path, negative edges | Bellman–Ford | O(V·E) |
| All-pairs shortest paths | Floyd–Warshall | O(V³) |
| Minimum spanning tree | Kruskal / Prim | O(E log V) |
| Sort a general array | `std::sort` | O(n log n) |
| Search a sorted array | binary search | O(log n) |
| Count/sort small integer range | counting sort | O(n + k) |
| Enumerate all subsets | bitmask `0..2ⁿ-1` | O(2ⁿ) |
| Enumerate all permutations | `next_permutation` | O(n!) |

---

> **Next:** [Practice — Cheatsheets & Reference](practice.md)
