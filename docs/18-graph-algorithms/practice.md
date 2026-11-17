# Graph Algorithms — Practice

> **Lesson 18 of 30** — [Explanation ←](README.md) · **Practice**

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

1. **When does a topological order exist?** Only when the directed graph is a
   **DAG** — a single directed cycle destroys every valid ordering.
2. **Why can Dijkstra not handle negative edges?** It finalizes the closest vertex
   forever, assuming distances only grow; a later negative edge can undercut an
   already-finalized vertex, which Dijkstra never revisits.
3. **Which shortest-path algorithm finds all-pairs distances?** Floyd-Warshall, in
   O(V³) time and O(V²) space.
4. **What is the cut property?** For any partition of the vertices into two
   non-empty groups, the minimum-weight edge crossing the cut belongs to some MST.
   It is why Kruskal and Prim are correct.
5. **Kruskal or Prim?** Kruskal sorts an edge list and uses union-find (best for
   sparse graphs); Prim grows one tree with a heap (best for dense graphs).

## Guided Exercises

### Exercise 1 — Kahn's algorithm by hand

Run Kahn's algorithm on `A → B`, `A → C`, `B → D`, `C → D`, `D → E`.

**Solution.** In-degrees: `A=0`, `B=1`, `C=1`, `D=2`, `E=1`. Emit `A` (frees `B`
and `C`), then `B` and `C` (each frees nothing until both done), then `D`, then
`E`. One valid order is `A, B, C, D, E`.

### Exercise 2 — Relaxation arithmetic

In Figure 2, why does `A` drop from 4 to 3?

**Solution.** The direct edge `S → A` costs 4, but the path `S → B → A` costs
`1 + 2 = 3 < 4`, so relaxation updates `dist[A] = 3`.

### Exercise 3 — Trace Kruskal

On the edges `{0,1,1}, {1,2,2}, {0,2,2}, {0,3,4}, {2,3,3}` for `n = 4`, which
edges does Kruskal take and what is the total?

**Solution.** Sorted: `(0,1,1)`, then `(1,2,2)` and `(0,2,2)` — take `(1,2,2)`
(reject `(0,2,2)`, it would close a cycle). Now `used = 2`; take `(2,3,3)` to
reach `n − 1 = 3` edges. Total = `1 + 2 + 3 = 6`.

### Exercise 4 — Bellman-Ford negative cycle

How does Bellman-Ford prove a negative cycle exists?

**Solution.** After `V − 1` relaxation passes every shortest simple path is
settled. A further pass that still improves some distance means a reachable cycle
of negative total weight.

## Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Course Schedule | Medium | Topological sort / cycle |
| 2 | Course Schedule II | Medium | Recover the topological order |
| 3 | Network Delay Time | Medium | Dijkstra |
| 4 | Cheapest Flights Within K Stops | Medium | Bellman-Ford / Dijkstra variant |
| 5 | Min Cost to Connect All Points | Medium | MST (Kruskal or Prim) |
| 6 | Connecting Cities With Minimum Cost | Medium | MST / Kruskal |
| 7 | Critical Connections (Bridges) | Hard | DFS low-link values |
| 8 | Alien Dictionary | Hard | Topological sort over a DAG |
| 9 | Find the City With the Smallest Number of Neighbors | Medium | Floyd-Warshall |

**Hints.** For #2, return the order Kahn's algorithm emits. For #4, Bellman-Ford
naturally handles the "within K stops" cap by limiting the number of passes. For
#9, run Floyd-Warshall and count reachable cities per source.

## Complexity Review

| Algorithm | Time | Space | Notes |
|-----------|------|-------|-------|
| Topological sort (Kahn / DFS) | O(V + E) | O(V) | DAG only |
| 0-1 BFS | O(V + E) | O(V) | deque, weights 0/1 |
| Dijkstra (binary heap) | O((V + E) log V) | O(V) | non-negative weights |
| Dijkstra (array / dense) | O(V²) | O(V) | good when E ≈ V² |
| Bellman-Ford | O(V · E) | O(V) | negative edges + cycle check |
| Floyd-Warshall | O(V³) | O(V²) | all-pairs |
| Kruskal MST | O(E log E) | O(V + E) | sort + union-find |
| Prim MST (binary heap) | O((V + E) log V) | O(V + E) | adjacency list |
| Prim MST (matrix) | O(V²) | O(V) | dense graphs |

## Common Mistakes

> [!WARNING]
> **Dijkstra with negative edges.** Dijkstra finalizes the closest vertex and
> never revisits it. A negative edge discovered later can invalidate that choice,
> producing wrong distances silently. Use **Bellman-Ford** for negative weights.

> [!WARNING]
> **O(V²) where O(E log V) belongs.** Running Dijkstra with a linear scan over all
> vertices is fine on dense graphs (`E ≈ V²`) but quadratically slow on sparse
> ones. Use a binary heap: O((V + E) log V). Conversely, a heap on a dense graph
> is slower than the simple O(V²) version — pick by density.

## Interview Questions

- **Q.** Can Dijkstra handle negative edges? **A.** No; use Bellman-Ford
  (O(VE)), which also detects negative cycles.
- **Q.** Dijkstra vs Bellman-Ford vs Floyd-Warshall? **A.** Dijkstra: one source,
  non-negative, fastest. Bellman-Ford: one source, negative edges allowed.
  Floyd-Warshall: all pairs, O(V³), simple triple loop.
- **Q.** Kruskal vs Prim? **A.** Kruskal sorts edges and uses union-find (best for
  sparse graphs / edge lists); Prim grows one tree with a heap (best for dense
  graphs / adjacency lists). Both rely on the cut property.

## Key Takeaways

- **Topological sort** exists iff the digraph is a **DAG**; Kahn's algorithm and
  DFS post-order both run in O(V + E).
- **Dijkstra** (non-negative) beats **Bellman-Ford** (any weights, detects
  negative cycles) beats **Floyd-Warshall** (all-pairs, O(V³)) — choose by scope
  and sign.
- **Kruskal** and **Prim** both build MSTs via the **cut property**; pick by
  graph density and input format.

---

> **Next:** [Lesson 19 — Sorting Algorithms](../19-sorting-algorithms/README.md)
