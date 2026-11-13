# Segment Trees & Union-Find — Practice

> **Lesson 16 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [Warm-Up Questions](#warm-up-questions)
- [Guided Exercises](#guided-exercises)
- [Practice Problems](#practice-problems)
- [Complexity Review](#complexity-review)
- [Common Mistakes](#common-mistakes)
- [Interview Questions](#interview-questions)
- [Key Takeaways](#key-takeaways)

---

## Warm-Up Questions

1. **Why does a segment tree beat a prefix-sum array?** A prefix-sum array answers
   range queries in O(1) but costs O(n) per update; a segment tree balances both
   at O(log n).
2. **What is `lowbit(i)` and what does it mark?** `lowbit(i) = i & (-i)`, the value
   of the lowest set bit of `i`; it is the length of the block that `bit[i]`
   governs.
3. **Why can a sparse table not support `sum` queries?** Its O(1) query covers the
   range with two *overlapping* windows of length `2ᵏ`; `min`/`max`/`gcd` are
   idempotent so the overlap is harmless, but `sum` would double-count.
4. **Which two optimizations give DSU its O(α(n)) bound?** Union by size (or rank)
   and path compression.
5. **Why is a B-tree shallow?** Each node packs up to `m − 1` sorted keys and `m`
   children so one node fits a disk page; a high order means few levels and few
   disk reads.

## Guided Exercises

### Exercise 1 — Build a Fenwick tree by hand

For `a = [1, 3, 5, 7]`, compute `bit[1..4]` after inserting every element.

**Solution.** `bit[i]` is the sum of the block of length `lowbit(i)` ending at `i`:
`bit[1] = 1`, `bit[2] = a[1]+a[2] = 4`, `bit[3] = a[3] = 5`, `bit[4] = 1+3+5+7 = 16`.
Then `prefixSum(2) = bit[2] = 9` and `rangeSum(1,3) = prefixSum(3) − prefixSum(0) = 15`.

### Exercise 2 — Segment tree canonical nodes

For array `[1, 3, 5, 7]` (Figure 1), which canonical nodes answer `sum(1..2)`?

**Solution.** Node `5` (`sum 3`, index 1) and node `6` (`sum 5`, index 2), giving
`3 + 5 = 8`.

### Exercise 3 — Trace a DSU

Start with `n = 6` singleton sets. Apply `unite(0,1)`, `unite(1,2)`,
`unite(3,4)`, then `unite(2,4)`. How many components remain?

**Solution.** After the first three unions there are three components
`{0,1,2}`, `{3,4}`, `{5}`; the last union merges the first two, leaving
`{0,1,2,3,4}` and `{5}` — two components.

### Exercise 4 — Sparse table query

For a static array, why does the query use `min(st[k][l], st[k][r − 2ᵏ + 1])`?

**Solution.** `k = ⌊log₂(r − l + 1)⌋`, so each window has length `2ᵏ ≤ (r − l + 1) < 2ᵏ⁺¹`.
The window starting at `l` and the window ending at `r` together cover `[l, r]`;
`min` is idempotent, so their overlap does not matter.

## Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Range Sum Query — Mutable | Medium | Fenwick / segment tree |
| 2 | Range Sum Query — Immutable | Easy | Prefix sums vs sparse table idea |
| 3 | Number of Connected Components | Medium | DSU union-by-size |
| 4 | Redundant Connection | Medium | DSU cycle detection |
| 5 | Min Cost to Connect All Points (MST) | Medium | Kruskal + DSU |
| 6 | Range Minimum Query (static) | Medium | Sparse table O(1) |
| 7 | Count of Range Sum | Hard | Merge sort / BIT |
| 8 | Static RMQ with range updates | Hard | Segment tree + lazy |

**Hints.** For the immutable variant (#2), prefix sums already give O(1) queries —
no tree needed. For #7, combine a Fenwick tree with sorted prefix sums or a merge
sort. For #8, lazy propagation is required; a plain BIT will not do.

## Complexity Review

| Structure | Operation | Time | Space |
|-----------|-----------|------|-------|
| Segment tree | build | O(n) | O(4n) |
| Segment tree | point update | O(log n) | O(4n) |
| Segment tree | range query | O(log n) | O(4n) |
| Segment tree (lazy) | range update + query | O(log n) | O(4n) |
| Fenwick (BIT) | point update | O(log n) | O(n) |
| Fenwick (BIT) | prefix / range sum | O(log n) | O(n) |
| Fenwick (BIT) | build (linear) | O(n) | O(n) |
| Sparse table | build | O(n log n) | O(n log n) |
| Sparse table | static range min/max | O(1) | O(n log n) |
| DSU | `find` / `unite` (amortized) | O(α(n)) ≈ O(1) | O(n) |
| B-tree | search / insert / delete | O(log_m n) | O(n) |

## Common Mistakes

> [!WARNING]
> **BIT: mixing 1-indexed internals with 0-indexed input.** The array `bit[1..n]`
> is 1-indexed, but callers pass 0-based indices. Translate with `i = index + 1`
> and loop `i <= n`, never `i < n`. This is the most common Fenwick off-by-one.

> [!WARNING]
> **DSU: skipping path compression.** A correct-but-unoptimized `find` can degrade
> to O(n) per call on a chain of unions. Combine **path compression** with **union
> by size/rank** to get the O(α(n)) bound.

> [!WARNING]
> **Sparse table on changing data.** Sparse tables are static and idempotent-only.
> Using one for `sum`, or after an update, silently returns wrong answers.

> [!WARNING]
> **Segment tree array too small.** A recursive segment tree needs up to `4n`
> slots (not `2n`, which is only for the iterative *bottom-up* variant). Undersizing
> the vector causes out-of-bounds writes.

> [!WARNING]
> **Kruskal without cycle detection.** Adding every edge produces a spanning
> *subgraph*, not a *tree*. Use DSU `unite` to skip edges whose endpoints already
> share a root.

## Interview Questions

- **Q.** Fenwick or segment tree? **A.** Fenwick for point-update prefix-sum
  (smaller, faster); segment tree when you need range min/max, lazy range
  updates, or other non-invertible aggregates.
- **Q.** Why is DSU "almost O(1)" rather than O(1)? **A.** Path compression plus
  union by rank gives an amortized O(α(n)) bound; α(n) ≤ 4 for all practical `n`,
  but it is not a true constant.
- **Q.** How does a sparse table answer range min in O(1)? **A.** Two overlapping
  length-`2ᵏ` windows cover `[l, r]`; `min` is idempotent, so the overlap is harmless.
- **Q.** Why are B-trees used in databases instead of balanced BSTs?
  **A.** High order packs many keys per disk page, so a shallow tree does far
  fewer disk reads per operation.

## Key Takeaways

- **Segment trees** give O(log n) point update, range query, and (with lazy)
  range update — the general-purpose workhorse.
- **Fenwick trees** give O(log n) point update and prefix sum with minimal memory;
  prefer them when the operation is invertible (sum).
- A **sparse table** answers **static** range min/max/gcd queries in O(1) after
  O(n log n) preprocessing.
- **DSU** tracks connectivity in amortized O(α(n)) ≈ O(1); it is the engine
  behind Kruskal's MST and cycle detection.
- **B-trees** trade comparison count for page locality, minimizing disk I/O in
  databases and file systems.

---

> **Next:** [Lesson 17 — Graph Representation & Traversal](../17-graph-representation-and-traversal/README.md)
