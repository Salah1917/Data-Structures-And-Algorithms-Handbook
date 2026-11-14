# Graph Representation & Traversal — Practice

> **Lesson 17 of 30** — [Explanation ←](README.md) · **Practice**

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

1. **When is an adjacency matrix better than an adjacency list?** On **dense**
   graphs (`E ≈ V²`) or when you need O(1) `u–v` membership checks (e.g.
   Floyd-Warshall). The list wins on sparse graphs because it uses O(V + E) space.
2. **Why does BFS find shortest paths in an unweighted graph?** A FIFO queue
   processes vertices in nondecreasing distance, so the first time a vertex is
   reached it is via the fewest edges.
3. **What is the difference between an undirected back edge and a directed back
   edge?** Undirected: any visited neighbor other than the `parent` closes a
   cycle. Directed: only an edge to a **GRAY** (currently on-stack) vertex proves a
   cycle.
4. **How do you count connected components?** Traverse from every unvisited
   vertex; each fresh start is one component.
5. **What does the handshaking lemma state?** In any undirected graph,
   `Σ degree(v) = 2E` — every edge is counted once at each endpoint.

## Guided Exercises

### Exercise 1 — Represent one graph three ways

Take the graph `0-1, 0-2, 1-3, 2-3`. Write its adjacency list, adjacency matrix,
and edge list.

**Solution.** List: `0: 1,2`, `1: 0,3`, `2: 0,3`, `3: 1,2`. Matrix: a symmetric
`4 × 4` table with `matrix[0][1]=matrix[0][2]=matrix[1][0]=matrix[1][3]=…=1`.
Edge list: `(0,1), (0,2), (1,3), (2,3)`.

### Exercise 2 — BFS by levels

Run BFS from `0` on the graph above. List the levels.

**Solution.** Level 0: `{0}`; level 1: `{1, 2}`; level 2: `{3}`.

### Exercise 3 — Tell BFS from DFS on a grid

On a grid you move up/down/left/right. Which traversal finds the fewest steps to a
target cell, and which one you would use to flood-fill an island?

**Solution.** BFS finds the fewest steps (each move costs 1). A flood fill is a
reachability question, so either works; DFS with an explicit stack is common
because it needs no queue.

### Exercise 4 — Detect a directed cycle

On `A → B → C → A`, run the three-color DFS. Where is the back edge found?

**Solution.** Visiting `A` (GRAY) → `B` (GRAY) → `C` (GRAY); the edge `C → A`
points to a GRAY vertex, so a directed cycle is proven.

## Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Find if Path Exists in Graph | Easy | BFS/DFS basics |
| 2 | Number of Islands | Medium | Grid DFS/BFS flood fill |
| 3 | Clone Graph | Medium | Traversal + hash map |
| 4 | Number of Connected Components in an Undirected Graph | Medium | Components / DSU |
| 5 | Is Graph Bipartite? | Medium | 2-coloring BFS |
| 6 | Rotting Oranges | Medium | Multi-source BFS on a grid |
| 7 | 01 Matrix | Medium | Multi-source BFS |
| 8 | Shortest Path in Binary Matrix | Medium | Grid BFS (8 moves) |
| 9 | Redundant Connection | Medium | DSU cycle detection |
| 10 | Pacific Atlantic Water Flow | Medium | Reverse multi-source DFS |
| 11 | Word Ladder | Hard | BFS on a word graph |

**Hints.** For #3, keep a hash map from old node to cloned node and traverse once.
For #6/#7, seed **every** source at distance 0 and run ordinary BFS. For #11,
model each word as a vertex and connect words that differ by one letter.

## Complexity Review

| Algorithm | Time | Space | Notes |
|-----------|------|-------|-------|
| BFS / DFS (adjacency list) | O(V + E) | O(V) | standard traversals |
| BFS / DFS (adjacency matrix) | O(V²) | O(V) | matrix neighbor scan |
| Connected components | O(V + E) | O(V) | one traversal per component |
| Cycle detection (undirected, DFS) | O(V + E) | O(V) | parent check |
| Cycle detection (undirected, DSU) | O(E α(V)) | O(V) | near-linear |
| Cycle detection (directed, colors) | O(V + E) | O(V) | three-color DFS |
| Bipartite check (2-coloring) | O(V + E) | O(V) | BFS or DFS |
| BFS shortest path (unweighted) | O(V + E) | O(V) | first arrival optimal |

## Common Mistakes

> [!WARNING]
> **Forgetting the visited set.** In BFS/DFS, without marking vertices visited
> (at enqueue/push time, not at pop time), cycles cause infinite loops and the
> frontier explodes. For undirected graphs, remember the `parent` check too.

> [!WARNING]
> **Using the undirected cycle rule on a directed graph.** A visited neighbor is
> not enough; only a GRAY (on-stack) neighbor proves a directed cycle. Encode the
> three colors explicitly.

> [!WARNING]
> **Building a grid graph explicitly.** Allocating an adjacency list for a large
> grid wastes memory. Iterate the 4 (or 8) directions inline instead.

> [!WARNING]
> **Marking visited at pop instead of push.** Deferring the visited mark lets the
> same vertex enter the queue many times, blowing up time and memory. Mark the
> moment you enqueue.

## Interview Questions

- **Q.** When do you choose BFS over DFS? **A.** BFS for shortest paths in
  unweighted graphs, level-order processing, and multi-source distance; DFS for
  cycle detection, topological sort, and exploring all paths / components.
- **Q.** Why is BFS O(V + E)? **A.** Each vertex is enqueued once and each edge
  is scanned once (twice in an undirected graph's adjacency list) — linear work.
- **Q.** How do you detect a cycle in a directed graph? **A.** 3-color DFS — a
  back edge to a GRAY vertex; or Kahn's algorithm if fewer than `V` vertices emit.
- **Q.** What's the trick for "distance to nearest X" on a grid? **A.**
  Multi-source BFS: seed every X at distance 0, then run ordinary BFS.

## Key Takeaways

- A graph is **vertices + edges**; directed/undirected and weighted/unweighted
  are the two axes that change which algorithm applies.
- **Adjacency list** is the default (O(V + E) space); **matrix** is for dense
  graphs or O(1) edge checks; **edge list** is for Kruskal and Bellman-Ford.
- **BFS** uses a queue and finds **shortest paths in unweighted** graphs;
  **DFS** uses a stack/recursion and powers cycle detection and topological sort.
- Both traversals are **O(V + E)** with an adjacency list.
- **Connected components**, **bipartiteness** (2-coloring), and **undirected
  cycle detection** fall straight out of a traversal.
- **Grids are implicit graphs**: iterate neighbors, and seed all sources for
  nearest-distance problems.

---

> **Next:** [Lesson 18 — Graph Algorithms](../18-graph-algorithms/README.md)
