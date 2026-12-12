# Cheatsheets & Reference — Practice

> **Lesson 30 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [1. Warm-up Questions](#1-warm-up-questions)
- [2. Guided Exercises](#2-guided-exercises)
- [3. Practice Problems](#3-practice-problems)
- [4. Complexity Review](#4-complexity-review)
- [5. Common Pitfalls Checklist](#5-common-pitfalls-checklist)
- [6. Key Takeaways](#6-key-takeaways)
- [Further Reading](#further-reading)

---

## 1. Warm-up Questions

Answer from the tables in the [explanation](README.md), then check.

- **Q.** Recite the growth ordering from `O(1)` to `O(n!)`.
  **A.** `O(1) < O(log n) < O(√n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!)`.
- **Q.** `n ≤ 5,000` — what complexity class is feasible, and what typical approach?
  **A.** `O(n²)` — 2-D DP, all-pairs comparisons.
- **Q.** Hash table vs. AVL tree: average and worst case?
  **A.** Hash table `O(1)` average / `O(n)` worst (collisions); AVL `O(log n)`
  guaranteed in both.
- **Q.** Which sorting algorithms are stable and in place at the same time?
  **A.** Bubble sort and insertion sort (per the [sorting table](README.md#4-sorting-algorithms)).
- **Q.** Dijkstra fails on which kind of edge? What do you use instead?
  **A.** Negative edges — use Bellman–Ford (one source) or Floyd–Warshall (all pairs).
- **Q.** What does `x & (x - 1)` do? `x & (-x)`?
  **A.** Clears the lowest set bit; isolates the lowest set bit.
- **Q.** Name the three parts of the DP recipe.
  **A.** State, transition, base cases (then loop order, then space reduction).

## 2. Guided Exercises

### Exercise 1 — Structure picker

For each requirement, choose the structure from the
[master cheatsheet](README.md#13-master-cheatsheet) and justify in one line:

1. Running median of a stream → **two heaps** (`O(log n)` insert).
2. Frequent lookups, keys never need sorting → **hash table** (`O(1)` avg).
3. Range sums with point updates → **Fenwick tree (BIT)** (`O(log n)`).
4. Dynamic connectivity for Kruskal → **union–find (DSU)** (`O(α(n))`).
5. Autocomplete over a dictionary → **trie** (`O(m)` per op).

### Exercise 2 — Complexity derivation drill

Using the [quick rules table](README.md#11-complexity-analysis-quick-rules),
derive each without running code:

1. Two nested loops over `n` → `O(n²)`.
2. Loop with `i *= 2` → `O(log n)`.
3. `T(n) = 2T(n/2) + O(n)` → `O(n log n)` (master theorem, case 2).
4. Generate all permutations → `O(n!)`.
5. Naive recursive Fibonacci → `O(2ⁿ)` time, `O(n)` stack space.

### Exercise 3 — STL matching

Match each need to one STL call from [§12](README.md#12-c-stl-quick-reference):

1. Kth largest in `O(n)` average → `nth_element`.
2. First index ≥ x in a sorted array → `lower_bound`.
3. Sorted key–value lookups with range queries → `map`.
4. Top of a min-heap → `priority_queue<int, vector<int>, greater<int>>`.
5. Fill `0, 1, 2, …` → `iota`.

## 3. Practice Problems

Use the [explanation](README.md) as the reference while solving these; each maps
to a table there.

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Pick the right structure for a stream of `n` keys, then for sorted queries | Easy | Hash vs. tree |
| 2 | Given `n = 10⁵`, decide between O(n²) and O(n log n) | Easy | Input-size guide |
| 3 | Derive the complexity of a nested loop and recursion | Medium | Analysis rules |
| 4 | Choose an algorithm for shortest paths with negative edges | Medium | Graph table |
| 5 | Convert an O(n²) LIS into O(n log n) | Medium | DP + search |
| 6 | Reduce 0/1 knapsack space from O(n·W) to O(W) | Hard | DP patterns |
| 7 | Identify the bug: `1 << 40` on a 32-bit `int` | Hard | Bit manipulation |
| 8 | Implement KMP and compare with naive search | Hard | String table |

## 4. Complexity Review

Fill in the blanks (answers in parentheses; tables in [§2](README.md#2-big-o-and-input-size-guide)
and [§11](README.md#11-complexity-analysis-quick-rules)):

| Max input `n` | Feasible complexity | Typical approach |
|---------------|---------------------|------------------|
| ≤ 10 | O(n!), O(2ⁿ) | (permutations, brute force) |
| ≤ 20 | (O(2ⁿ)) | subset / bitmask DP |
| ≤ 500 | O(n³) | (interval DP, Floyd–Warshall) |
| ≤ 5,000 | (O(n²)) | 2D DP, all-pairs comparisons |
| ≤ 2 × 10⁵ | O(n log n) | (sorting, segment tree, heap) |
| ≤ 10⁹ | (O(log n) or O(√n)) | binary search, sqrt decomposition |
| unbounded | O(1) | (closed-form math) |

| Pattern in code | Resulting complexity |
|-----------------|----------------------|
| Loop halving (`i *= 2`) | (O(log n)) |
| Outer `n`, inner `log n` | O(n log n) |
| `T(n) = T(n-1) + T(n-2)` | (O(2ⁿ)) |
| Sorting by comparison | (Ω(n log n) lower bound) |

Master theorem: `T(n) = a·T(n/b) + f(n)`, `c = log_b a` — case 1 gives
`(Θ(n^{c}))`, case 2 gives `(Θ(n^{c} log n))`, case 3 gives `(Θ(f(n)))`.

## 5. Common Pitfalls Checklist

- [ ] **Off-by-one** in loop bounds: `i <= n` vs. `i < n`, and binary-search `hi`.
- [ ] **Integer overflow** — use `long long` for sums/products; `1LL << i`.
- [ ] **`mid = (lo + hi) / 2`** can overflow → use `lo + (hi - lo) / 2`.
- [ ] **Unsigned underflow** when comparing `size()` (unsigned) with a signed index.
- [ ] **Binary search precondition** — the array/space must actually be sorted/monotonic.
- [ ] **Hash collisions** degrade `unordered_map` to O(n); don't rely on O(1) worst.
- [ ] **Modifying a container while iterating** → invalidated iterators. Collect then erase.
- [ ] **`vector` reallocation** invalidates pointers/references/iterators.
- [ ] **Recursion depth** — deep recursion can stack-overflow; convert to iterative.
- [ ] **Quicksort worst case** O(n²) on sorted input with a bad pivot — randomize.
- [ ] **Negative edges break Dijkstra** — use Bellman–Ford or Floyd–Warshall.
- [ ] **Uninitialized DP tables** — set base cases and fill in dependency order.
- [ ] **`sort` comparator** must be a strict weak ordering (`a < b`, not `<=`).
- [ ] **Floating-point comparison** — use an epsilon; avoid exact `==`.
- [ ] **Empty-input edge cases** (`n = 0`, `n = 1`) and single-element ranges.
- [ ] **String `+=` in a loop** can be O(n²) if reallocation isn't amortized properly.
- [ ] **Missing `reserve`** — pre-size `vector`/`string` when the final size is known.
- [ ] **Grid bounds** — check neighbors against `0` and `rows-1`/`cols-1` before visiting.
- [ ] **Graph cycles** — always track `visited` or you risk infinite loops.
- [ ] **Reading input** faster with `ios::sync_with_stdio(false); cin.tie(nullptr);` for large `n`.

## 6. Key Takeaways

- Big-O describes **growth**, not speed; drop constants and lower-order terms.
- Pick the algorithm class from the **input size** table before coding.
- Hashing is **O(1) average, O(n) worst**; balanced trees are **O(log n) guaranteed**.
- Comparison sorts cannot beat **Ω(n log n)**; counting/radix sort integer keys faster.
- BFS/DFS are **O(V + E)**; Dijkstra needs **non-negative** weights.
- Every DP boils down to **state → transition → base case → order**.
- `x & (x - 1)` clears the lowest set bit; `x & (-x)` isolates it.
- Recursion depth is **space**; amortized O(1) ≠ every-call O(1).
- Prefer the **right structure** (hash vs. tree, heap vs. sort) over micro-tuning.
- Always test **empty, single, sorted, and duplicate** inputs.

## Further Reading

- [Complexity Analysis](../02-complexity-analysis/README.md) — the full Big-O lesson.
- [Strings & Two Pointers](../06-strings-and-patterns/README.md) — two pointers and
  sliding window; [Arrays](../05-arrays/README.md) — prefix sums.
- [Hashing & Collisions](../09-hashing-and-collisions/README.md) — collisions, load
  factor, open addressing.
- [Binary Search Trees](../12-binary-search-trees/README.md) — BST operations.
- [Balanced Trees](../13-balanced-trees/README.md) — AVL, red–black;
  [Heaps & Priority Queues](../14-heaps-and-priority-queues/README.md) — binary heap.
- [Tries](../15-tries/README.md) — trie;
  [Segment Trees & Union-Find](../16-segment-trees-and-union-find/README.md) —
  segment tree, Fenwick, DSU.
- [Graph Representation & Traversal](../17-graph-representation-and-traversal/README.md) —
  BFS, DFS; [Graph Algorithms](../18-graph-algorithms/README.md) — shortest paths,
  MST, topological sort.
- [Sorting Algorithms](../19-sorting-algorithms/README.md) — stability, in-place,
  adaptivity.
- [Searching Algorithms](../20-searching-algorithms/README.md) — binary, ternary,
  interpolation.
- [Dynamic Programming Foundations](../22-dynamic-programming-foundations/README.md) —
  states, transitions, tabulation;
  [Classic Dynamic Programming](../23-classic-dynamic-programming/README.md) —
  the pattern catalogue.
- [Bit Manipulation](../25-bit-manipulation/README.md) — masks and tricks in depth.
- [Number Theory](../26-number-theory/README.md) and
  [Combinatorics & Modular Arithmetic](../27-combinatorics-and-modular-arithmetic/README.md) —
  number theory and combinatorics.
- [The Pattern Playbook](../29-interview-pattern-playbook/README.md) — the 20+
  recurring patterns.
- Big-O Cheat Sheet — <https://www.bigocheatsheet.com/>
- CLRS, *Introduction to Algorithms* — definitive complexity and algorithm reference.

---

> **Next:** You've completed the handbook! Head back to the
> [Lesson 30 explanation](README.md), or restart at
> [Lesson 01 — Getting Started](../01-getting-started/README.md).
