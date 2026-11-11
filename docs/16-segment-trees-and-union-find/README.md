# Segment Trees & Union-Find

> **Lesson 16 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — These structures all beat O(n) by precomputing a tree-shaped
> summary of the data: a **segment tree** and a **Fenwick tree (BIT)** answer
> range queries after updates in O(log n); a **sparse table** answers *static*
> range queries in O(1); a **disjoint set union (DSU)** tracks connected
> components in near-constant time; and a **B-tree** keeps huge sorted data
> disk-friendly.

## Table of Contents

- [Intuition](#intuition)
- [Formal Definition](#formal-definition)
- [Segment Trees](#segment-trees)
- [Fenwick Tree (Binary Indexed Tree)](#fenwick-tree-binary-indexed-tree)
- [Sparse Tables](#sparse-tables)
- [Disjoint Set Union (Union-Find)](#disjoint-set-union-union-find)
- [B-Trees Overview](#b-trees-overview)
- [Worked Examples](#worked-examples)
- [Complexity](#complexity)
- [Further Reading](#further-reading)

---

## Intuition

The four structures in this lesson share one theme: **doing better than O(n) by
precomputing a tree-shaped summary of the data.**

- Need `sum(l..r)` and point updates? A **segment tree** or **Fenwick tree** gives
  O(log n) for both. The Fenwick tree is smaller and faster; the segment tree is
  more flexible (min/max, lazy range updates).
- If the array never changes, a **sparse table** answers range min/max in O(1).
- Need to know whether two elements are in the same connected group as edges
  arrive? A **DSU** answers "are these connected?" in effectively O(1).
- Need sorted data that lives on **disk** with millions of keys? A **B-tree**
  packs many keys per node to minimize slow disk reads.

> [!NOTE]
> These are *advanced* trees because they are **purpose-built**: each one trades
> generality for speed on a specific operation. Choosing the right one is the skill.

## Formal Definition

| Term | Meaning |
|------|---------|
| **Segment tree** | A binary tree over an array where each node stores an **associative aggregate** (sum, min, max) of a contiguous range; children split the range in half. |
| **Fenwick tree (BIT)** | An array `bit[1..n]` where `bit[i]` stores the sum of the block of length `lowbit(i) = i & (-i)` ending at `i`. |
| **Sparse table** | A table `st[k][i]` = aggregate of the length-`2ᵏ` window starting at `i`, enabling O(1) *idempotent* range queries. |
| **Disjoint Set Union (DSU)** | A forest of trees representing a partition of elements into disjoint sets, supporting `find` (representative) and `unite` (merge). |
| **B-tree** | A balanced search tree of **high order** where each node holds many sorted keys and children, keeping the tree shallow to minimize disk I/O. |

**Invariants.** In a segment tree, a node's value equals `merge(left, right)` of
its children. In a BIT, `prefixSum(i) = sum(bit[j])` over `j = i, i-lowbit(i), …`.
In a DSU, `find(x)` returns the same representative for all elements in a set.

## Segment Trees

**Problem class.** You have a fixed array and a stream of interleaved
operations: `update(i, v)` and `query(l, r)` (sum, min, or max). A prefix-sum
array answers queries in O(1) but updates in O(n); the segment tree balances both
at **O(log n)**.

**Layout.** For array `[1, 3, 5, 7]`, node `1` covers the whole range and each
child covers half:

```mermaid
flowchart TD
    N1["node 1 — sum 16, range 0..3"]
    N2["node 2 — sum 4, range 0..1"]
    N3["node 3 — sum 12, range 2..3"]
    N4["node 4 — sum 1, idx 0"]
    N5["node 5 — sum 3, idx 1"]
    N6["node 6 — sum 5, idx 2"]
    N7["node 7 — sum 7, idx 3"]
    N1 --> N2
    N1 --> N3
    N2 --> N4
    N2 --> N5
    N3 --> N6
    N3 --> N7
```

*Figure 1 — A segment tree for `[1, 3, 5, 7]`; each parent stores `merge` of its children.*

A range query decomposes `[l, r]` into O(log n) **canonical** nodes — the
largest nodes that fit entirely inside the range — and merges their values.
Node `5` (`idx 1`) and node `6` (`idx 2`) answer `sum(1..2)` with `3 + 5 = 8`.

```cpp
#include <algorithm>
#include <iostream>
#include <limits>
#include <vector>

class SegTree {
public:
    explicit SegTree(const std::vector<int>& a)
        : n_(static_cast<int>(a.size())), tree_(4 * a.size(), 0) {
        if (n_ > 0) build(a, 1, 0, n_ - 1);
    }

    void update(int pos, int value) { update(1, 0, n_ - 1, pos, value); }

    int query(int l, int r) const {
        return query(1, 0, n_ - 1, l, r);          // inclusive [l, r]
    }

private:
    int n_;
    std::vector<int> tree_;

    void build(const std::vector<int>& a, int node, int lo, int hi) {
        if (lo == hi) { tree_[node] = a[lo]; return; }
        int mid = lo + (hi - lo) / 2;
        build(a, node * 2, lo, mid);
        build(a, node * 2 + 1, mid + 1, hi);
        tree_[node] = tree_[node * 2] + tree_[node * 2 + 1];
    }

    void update(int node, int lo, int hi, int pos, int value) {
        if (lo == hi) { tree_[node] = value; return; }
        int mid = lo + (hi - lo) / 2;
        if (pos <= mid) update(node * 2, lo, mid, pos, value);
        else            update(node * 2 + 1, mid + 1, hi, pos, value);
        tree_[node] = tree_[node * 2] + tree_[node * 2 + 1];
    }

    int query(int node, int lo, int hi, int l, int r) const {
        if (r < lo || hi < l) return 0;            // disjoint -> sum identity
        if (l <= lo && hi <= r) return tree_[node]; // fully covered
        int mid = lo + (hi - lo) / 2;
        return query(node * 2, lo, mid, l, r)
             + query(node * 2 + 1, mid + 1, hi, l, r);
    }
};

int main() {
    SegTree st({1, 3, 5, 7});
    std::cout << st.query(0, 3) << "\n";  // 16
    std::cout << st.query(1, 2) << "\n";  // 8
    st.update(1, 10);                     // array -> [1, 10, 5, 7]
    std::cout << st.query(0, 2) << "\n";  // 16
    return 0;
}
```

> [!TIP]
> For **range updates** (add `v` to every element in `[l, r]`) with **range
> queries**, attach a **lazy** value to each node: defer applying the update to
> children until you actually descend into them. Each node then stores
> `value` (its aggregate) plus `lazy` (pending add for its whole range); you
> `pushDown` before recursing. Lazy propagation keeps both range-update and
> range-query at O(log n). It is the single most common reason to prefer a
> segment tree over a Fenwick tree.

## Fenwick Tree (Binary Indexed Tree)

A **Fenwick tree** (BIT) computes prefix sums with point updates in O(log n)
using only an `n + 1` array — no tree objects, tiny constant factor. The core is
`lowbit(i) = i & (-i)`, the value of the lowest set bit of `i`, which marks the
length of the block `bit[i]` governs.

- **`add(i, Δ)`**: move `i += i & (-i)` until you exceed `n`, adding `Δ` to each
  visited cell — this is **propagation upward**.
- **`prefixSum(i)`**: move `i -= i & (-i)` until `i == 0`, summing visited cells —
  this walks **downward** to cover all previous blocks.

```mermaid
flowchart LR
    A["update index i"] --> B["i = i + lowbit(i)"]
    B --> C["visit bit[i], add delta"]
    C --> D{"i + lowbit(i) <= n ?"}
    D -->|"yes"| B
    D -->|"no"| E["stop"]
```

*Figure 2 — A BIT update climbs `i → i + lowbit(i)`, touching O(log n) cells.*

```cpp
#include <iostream>
#include <vector>

class Fenwick {
public:
    explicit Fenwick(int n) : n_(n), bit_(n + 1, 0) {}

    // 0-indexed public API; internal storage is 1-indexed.
    void add(int index, int delta) {
        for (int i = index + 1; i <= n_; i += i & (-i)) bit_[i] += delta;
    }

    long long prefixSum(int index) const {   // sum of a[0..index]
        long long s = 0;
        for (int i = index + 1; i > 0; i -= i & (-i)) s += bit_[i];
        return s;
    }

    long long rangeSum(int l, int r) const { // inclusive [l, r]
        return prefixSum(r) - (l > 0 ? prefixSum(l - 1) : 0);
    }

private:
    int n_;
    std::vector<long long> bit_;             // bit_[1]..bit_[n_]
};

int main() {
    Fenwick fw(4);
    for (int i = 0; i < 4; ++i) fw.add(i, std::vector<int>{1, 3, 5, 7}[i]);
    std::cout << fw.prefixSum(2) << "\n";  // 9  (1+3+5)
    std::cout << fw.rangeSum(1, 3) << "\n"; // 15 (3+5+7)
    fw.add(1, 7);                           // a[1] 3 -> 10
    std::cout << fw.rangeSum(0, 1) << "\n"; // 11 (1+10)
    return 0;
}
```

> [!WARNING]
> The number-one BIT bug is mixing **1-indexed internals with 0-indexed input**.
> The public index is 0-based here, so we translate with `i = index + 1` and loop
> `i <= n_`. Keep the two worlds separate and the off-by-one disappears.

**When to prefer a BIT over a segment tree:**

| Situation | Prefer |
|-----------|--------|
| Point updates + prefix/range **sum** (or invertible, associative op) | **Fenwick** — smaller, faster, simpler |
| Range **min/max** (non-invertible), or arbitrary associative ops | **Segment tree** |
| **Range updates** (+ range queries) | **Segment tree with lazy** |
| Need to descend the tree (e.g. find k-th prefix) | Both can, but BIT "find k-th" is elegant |
| Memory is tight | **Fenwick** — O(n) vs O(4n), but both linear |

## Sparse Tables

A **sparse table** answers **static** range-min (or max, or gcd) queries in
**O(1)** after O(n log n) preprocessing. It works only for **idempotent**,
order-independent operations: `min(x, x) = x`, so two *overlapping* windows of
length `2ᵏ` can cover `[l, r]` without double-counting mattering.

Let `st[k][i]` = min of `a[i .. i + 2ᵏ − 1]`. For a query `[l, r]`, let
`k = ⌊log₂(r − l + 1)⌋`; then
`answer = min(st[k][l], st[k][r − 2ᵏ + 1])` — two overlapping windows of length
`2ᵏ` that together cover the range.

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

class SparseTable {
public:
    explicit SparseTable(const std::vector<int>& a)
        : logs_(a.size() + 1, 0) {
        int n = static_cast<int>(a.size());
        for (int i = 2; i <= n; ++i) logs_[i] = logs_[i / 2] + 1;
        int levels = logs_[n] + 1;
        st_.assign(levels, std::vector<int>(n, 0));
        st_[0] = a;
        for (int k = 1; k < levels; ++k)
            for (int i = 0; i + (1 << k) <= n; ++i)
                st_[k][i] = std::min(st_[k - 1][i], st_[k - 1][i + (1 << (k - 1))]);
    }

    int query(int l, int r) const {           // inclusive [l, r], static data
        int k = logs_[r - l + 1];
        return std::min(st_[k][l], st_[k][r - (1 << k) + 1]);
    }

private:
    std::vector<int> logs_;
    std::vector<std::vector<int>> st_;
};
```

> [!WARNING]
> Sparse tables are **immutable**. There is no `update`. If your data changes, use
> a segment tree or BIT. Also, `min`/`max`/`gcd` are fine; `sum` is **not**,
> because overlapping windows would double-count.

## Disjoint Set Union (Union-Find)

A **DSU** maintains a partition of `n` elements into disjoint sets. Each set is a
tree whose root is the **representative**; `parent[x]` points one step toward it.

- **`find(x)`** — follow parents to the root.
- **`unite(a, b)`** — merge the two sets by pointing one root at the other.

Two optimizations make this nearly O(1):

1. **Union by size/rank** — always attach the smaller tree under the larger, so
   tree height stays O(log n).
2. **Path compression** — during `find`, point every visited node directly at the
   root, flattening future lookups.

```mermaid
flowchart TD
    A(("1"))
    B(("2"))
    C(("3"))
    D(("4"))
    A --> B --> C --> D
    D -.->|"find(4) rewires"| A
```

*Figure 3 — Path compression: nodes on the `find` path (`2`, `3`, `4`) get re-parented straight to root `1`.*

```cpp
#include <iostream>
#include <numeric>
#include <vector>

class DSU {
public:
    explicit DSU(int n) : parent_(n), size_(n, 1) {
        std::iota(parent_.begin(), parent_.end(), 0);  // each element is its own root
    }

    int find(int x) {
        while (parent_[x] != x) {
            parent_[x] = parent_[parent_[x]];  // path halving: compresses in place
            x = parent_[x];
        }
        return x;
    }

    bool unite(int a, int b) {                 // returns false if already joined
        int ra = find(a), rb = find(b);
        if (ra == rb) return false;
        if (size_[ra] < size_[rb]) std::swap(ra, rb);
        parent_[rb] = ra;                      // attach smaller tree under larger
        size_[ra] += size_[rb];
        return true;
    }

    bool connected(int a, int b) { return find(a) == find(b); }

private:
    std::vector<int> parent_;
    std::vector<int> size_;
};

int main() {
    DSU dsu(6);
    dsu.unite(0, 1);
    dsu.unite(1, 2);
    dsu.unite(3, 4);

    std::cout << std::boolalpha;
    std::cout << dsu.connected(0, 2) << "\n";  // true  -> {0,1,2}
    std::cout << dsu.connected(0, 4) << "\n";  // false -> different groups
    std::cout << dsu.unite(2, 4) << "\n";       // true  -> merges the two groups
    std::cout << dsu.connected(0, 4) << "\n";  // true
    return 0;
}
```

**Amortized analysis.** With union by size (or rank) **and** path compression,
the amortized cost of an operation is **O(α(n))**, where α is the **inverse
Ackermann function**. α(n) is at most 4 for any `n` that could ever fit in the
universe, so it is *effectively constant* — but not literally O(1). Space is O(n).

**Applications:** **Kruskal's** minimum spanning tree (sort edges, unite
endpoints, skip cycles — see [Graph Algorithms](../18-graph-algorithms/README.md)),
connectivity queries, cycle detection in undirected graphs, and image segmentation.

## B-Trees Overview

Everything so far lived in RAM. A **B-tree** is designed for storage where random
access is expensive (*disk / SSD*). The trick is the **order** `m`: every node
holds up to `m − 1` sorted keys and up to `m` children, so one node fits a disk
**page**. With a high order (hundreds), the tree is extremely shallow — a tree of
millions of keys might be only 3–4 levels deep, meaning 3–4 disk reads.

```mermaid
flowchart LR
    ROOT["internal node — keys 20, 40"]
    C0["child: keys < 20"]
    C1["child: keys 20..40"]
    C2["child: keys > 40"]
    ROOT --> C0
    ROOT --> C1
    ROOT --> C2
```

*Figure 4 — A B-tree node packs many sorted keys and one more child than keys; each child covers an inter-key range.*

**Properties of a B-tree of order `m`:**

- Every node has at most `m` children and `m − 1` keys.
- Every non-root node has at least `⌈m/2⌉` children, so the tree stays **balanced**.
- All leaves are at the **same depth**.
- A node with `k` keys has `k + 1` children whose key ranges interleave with the keys.

**Why it minimizes disk I/O.** A BST does O(log n) *comparisons* but also O(log n)
*random node visits*, each potentially a disk seek. A B-tree replaces many small
node visits with a few large page reads; within a page, comparisons are cheap
RAM work. This is why B-trees (and their cousin the **B+-tree**, which stores all
data in linked leaves) are the default index structure in databases and file
systems. For in-memory indexing, engines often use the same idea tuned to CPU
cache lines (B+ trees, ART, **radix trees**).

## Worked Examples

### Worked Example — Range Sum with a Segment Tree / BIT

1. **Problem:** Support `update(i, v)` and `sum(l, r)` on an array with up to
   `10⁵` of each. (LeetCode 307 pattern.)
2. **Intuition:** Prefix sums give O(1) queries but O(n) updates; a naive scan
   is O(n) for both. A Fenwick/segment tree gives O(log n) for both.
3. **Approach:** Use the `Fenwick` class above; `rangeSum(l, r)` is
   `prefixSum(r) − prefixSum(l−1)`.
4. **Solution:**
   ```cpp
   #include <iostream>
   #include <vector>

   int main() {
       std::vector<int> a = {1, 3, 5, 7};
       Fenwick fw((int)a.size());
       for (int i = 0; i < (int)a.size(); ++i) fw.add(i, a[i]);
       std::cout << fw.rangeSum(1, 2) << "\n";  // 8
       fw.add(0, 4);                            // a[0] 1 -> 5
       std::cout << fw.rangeSum(0, 2) << "\n";  // 13
       return 0;
   }
   ```
5. **Complexity:** O(log n) per update and per query; O(n) space. With `q`
   operations: O((n + q) log n).
6. **Edge cases:** empty array (guard `n == 0`); updating index `n−1` (the loop
   `i <= n_` must still terminate); using 64-bit sums to avoid overflow when
   values are large; a single-element range `l == r`.

### Worked Example — Number of Connected Components (DSU)

1. **Problem:** Given `n` nodes and a list of undirected edges, count connected
   components. (Also the core of LeetCode 323 / Redundant Connection.)
2. **Intuition:** Start with `n` singleton sets; each edge that joins two
   *different* roots reduces the count by one. DSU does exactly this.
3. **Approach:** Initialize a DSU of size `n`; iterate edges; if `unite(u, v)`
   returns `true`, the component count decreases.
4. **Solution:**
   ```cpp
   #include <iostream>
   #include <vector>

   int countComponents(int n, const std::vector<std::pair<int,int>>& edges) {
       DSU dsu(n);
       int components = n;
       for (auto [u, v] : edges)
           if (dsu.unite(u, v)) --components;   // only merges reduce the count
       return components;
   }

   int main() {
       std::vector<std::pair<int,int>> edges = {{0,1},{1,2},{3,4}};
       std::cout << countComponents(6, edges) << "\n";  // 3
       return 0;
   }
   ```
5. **Complexity:** O((n + E) · α(n)) ≈ O(n + E); O(n) space.
6. **Edge cases:** self-loops `(u, u)` never merge (already same root); duplicate
   edges are no-ops (still same root); isolated nodes stay their own component;
   zero nodes yields 0.

## Complexity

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

## Further Reading

- [cp-algorithms.com — Segment Tree](https://cp-algorithms.com/data_structures/segment_tree.html)
- [cp-algorithms.com — Fenwick / BIT](https://cp-algorithms.com/data_structures/fenwick.html)
  and [Disjoint Set Union](https://cp-algorithms.com/data_structures/disjoint_set_union.html).
- [cp-algorithms.com — Sparse Table](https://cp-algorithms.com/data_structures/sparse-table.html).
- [Wikipedia — Segment tree](https://en.wikipedia.org/wiki/Segment_tree),
  [Fenwick tree](https://en.wikipedia.org/wiki/Fenwick_tree),
  [Disjoint-set data structure](https://en.wikipedia.org/wiki/Disjoint-set_data_structure),
  and [B-tree](https://en.wikipedia.org/wiki/B-tree).
- CLRS, *Introduction to Algorithms*, Chapter 18 (B-Trees) and Chapter 21 (Data
  Structures for Disjoint Sets).
- Sedgewick & Wayne, *Algorithms*, Chapter 3.3 (Balanced Search Trees) for the
  B-tree family.
- Continue with [Graph Representation & Traversal](../17-graph-representation-and-traversal/README.md)
  and [Graph Algorithms](../18-graph-algorithms/README.md) for connectivity,
  cycle detection, and Kruskal in full context.

---

> **Next:** [Practice — Segment Trees & Union-Find](practice.md)
