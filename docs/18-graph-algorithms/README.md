# Graph Algorithms

> **Lesson 18 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — Once a graph is stored, a handful of algorithms answer the big
> questions: **topological sort** schedules a DAG, **Dijkstra / Bellman-Ford /
> Floyd-Warshall** find shortest paths, and **Kruskal / Prim** build minimum
> spanning trees. Choose by scope (single-source vs all-pairs), edge sign, and
> graph density.

## Table of Contents

- [Introduction](#introduction)
- [Topological Sort](#topological-sort)
- [Shortest Paths](#shortest-paths)
- [Minimum Spanning Trees](#minimum-spanning-trees)
- [Worked Examples](#worked-examples)
- [Complexity](#complexity)
- [Further Reading](#further-reading)

---

## Introduction

The [previous lesson](../17-graph-representation-and-traversal/README.md) showed
how to store a graph and how to walk it with BFS and DFS. This lesson adds the
algorithms that ride on top of those traversals: scheduling with dependencies
(**topological sort**), shortest routes (**Dijkstra**, **Bellman-Ford**,
**Floyd-Warshall**), and cheapest connecting networks (**Kruskal**, **Prim**).

Two ideas recur. **Relaxation** — "if a path through `u` improves `v`, update
`v`" — drives every shortest-path algorithm. The **cut property** — "the cheapest
edge crossing any cut is safe" — drives both MST algorithms.

## Topological Sort

A **topological order** of a DAG lists every vertex before all of its
successors — the natural schedule for tasks with dependencies (build systems,
course prerequisites, spreadsheets). A DAG always has at least one; a graph with
a directed cycle has **none**.

```mermaid
flowchart LR
    A(("A")) --> B(("B"))
    A --> C(("C"))
    B --> D(("D"))
    C --> D
    D --> E(("E"))
```

*Figure 1 — A DAG; `A, C, B, D, E` and `A, B, C, D, E` are both valid topological orders.*

**Kahn's algorithm (BFS + in-degrees).** Repeatedly emit a vertex whose
in-degree is 0 and decrement its successors. This is the BFS-flavored approach.

```cpp
// Returns a topological order, or an empty vector if the graph has a cycle.
std::vector<int> kahnsTopologicalSort(int n, const Graph& adj) {
    std::vector<int> indegree(n, 0);
    for (int u = 0; u < n; ++u)
        for (int v : adj[u]) ++indegree[v];

    std::queue<int> q;
    for (int u = 0; u < n; ++u)
        if (indegree[u] == 0) q.push(u);

    std::vector<int> order;
    while (!q.empty()) {
        int u = q.front(); q.pop();
        order.push_back(u);
        for (int v : adj[u])
            if (--indegree[v] == 0) q.push(v);
    }
    if (static_cast<int>(order.size()) != n) return {};  // some vertex never freed
    return order;
}
```

**DFS post-order variant.** Run DFS; push each vertex onto a list **when it
finishes** (post-order), then reverse the list. If DFS ever finds a GRAY
neighbor, there is a cycle and no order exists.

> [!TIP]
> **Cycle ⇒ no valid order.** Kahn's algorithm exposes this beautifully: if the
> emitted count is less than `V`, the leftover vertices form one or more cycles.
> Return "impossible" instead of a partial order.

**Complexity.** Both variants are **O(V + E)** time and **O(V)** space.

## Shortest Paths

Shortest-path algorithms split by two axes: **single-source vs all-pairs**, and
**whether negative edges are allowed**.

| Algorithm | Finds | Weights | Time | Extra space | Detect negative cycle |
|-----------|-------|---------|------|-------------|-----------------------|
| **BFS** | single-source | unweighted (= 1) | O(V + E) | O(V) | no |
| **0-1 BFS** | single-source | 0 or 1 | O(V + E) | O(V) | no |
| **Dijkstra** | single-source | ≥ 0 | O((V + E) log V) | O(V) | no |
| **Bellman-Ford** | single-source | any | O(V · E) | O(V) | yes |
| **Floyd-Warshall** | all-pairs | any (no reachable neg. cycle) | O(V³) | O(V²) | yes |

**Dijkstra** grows a set of finalized vertices, always finalizing the closest
unsettled one from a min-heap. The core operation is **relaxation**: if a path
through `u` improves `v`'s tentative distance, update it and re-push.

```mermaid
flowchart TD
    subgraph Before["Before relaxing B -> A"]
        S1(("S: 0")) -->|"4"| A1(("A: 4"))
        S1 -->|"1"| B1(("B: 1"))
        B1 -->|"2"| A1
    end
    subgraph After["After relaxing B -> A"]
        S2(("S: 0")) -->|"4"| A2(("A: 3"))
        S2 -->|"1"| B2(("B: 1"))
        B2 -->|"2"| A2
    end
    Before --> After
```

*Figure 2 — Relaxation: the path `S → B → A` costs `1 + 2 = 3 < 4`, so `A` drops from 4 to 3.*

```cpp
// 0-1 BFS: edges have weight 0 or 1. Uses a deque, not a heap.
std::vector<int> zeroOneBfs(const WeightedGraph& adj, int src) {
    const int INF = std::numeric_limits<int>::max();
    std::vector<int> dist(adj.size(), INF);
    std::deque<int> dq;
    dist[src] = 0;
    dq.push_front(src);
    while (!dq.empty()) {
        int u = dq.front(); dq.pop_front();
        for (auto [v, w] : adj[u]) {
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                if (w == 0) dq.push_front(v);   // free edge: stay at same layer
                else        dq.push_back(v);     // cost-1 edge: next layer
            }
        }
    }
    return dist;
}
```

**Bellman-Ford** relaxes **every edge `V − 1` times** (the longest simple path
has at most `V − 1` edges). One extra pass that still improves a distance proves
a reachable **negative cycle**.

```cpp
// Returns false if a negative cycle is reachable from src.
bool bellmanFord(int n, const std::vector<Edge>& edges, int src,
                 std::vector<long long>& dist) {
    const long long INF = std::numeric_limits<long long>::max() / 4;
    dist.assign(n, INF);
    dist[src] = 0;
    for (int i = 0; i < n - 1; ++i)
        for (const Edge& e : edges)
            if (dist[e.u] != INF && dist[e.u] + e.w < dist[e.v])
                dist[e.v] = dist[e.u] + e.w;
    for (const Edge& e : edges)                 // the (V)-th pass
        if (dist[e.u] != INF && dist[e.u] + e.w < dist[e.v])
            return false;                       // still improving => negative cycle
    return true;
}
```

**Floyd-Warshall** computes **all-pairs** distances by dynamic programming:
`d[i][j]` = shortest path from `i` to `j` whose intermediate vertices come only
from the first `k` vertices. The triple loop makes it O(V³) but remarkably short.

```cpp
std::vector<std::vector<long long>> floydWarshall(
        int n, const std::vector<std::vector<long long>>& w) {
    const long long INF = std::numeric_limits<long long>::max() / 4;
    std::vector<std::vector<long long>> d = w;   // d[i][j] = direct edge or INF
    for (int i = 0; i < n; ++i) d[i][i] = 0;
    for (int k = 0; k < n; ++k)                  // allow vertex k as intermediate
        for (int i = 0; i < n; ++i)
            for (int j = 0; j < n; ++j)
                if (d[i][k] != INF && d[k][j] != INF)
                    d[i][j] = std::min(d[i][j], d[i][k] + d[k][j]);
    return d;
}
```

> [!WARNING]
> **Dijkstra is wrong with negative edges.** Its greedy "finalize the closest
> vertex forever" step assumes distances can only grow. A later negative edge can
> undercut a vertex already finalized, and Dijkstra has no way to revisit it. Use
> **Bellman-Ford** when negative weights are possible.

## Minimum Spanning Trees

A **minimum spanning tree (MST)** of a connected, weighted, undirected graph is a
subset of `V − 1` edges that connects all vertices at minimum total weight. Two
greedy algorithms find it.

**The cut property (why greed works).** Split the vertices into any two
non-empty groups (a *cut*). The minimum-weight edge crossing that cut belongs to
**some** MST. Both algorithms repeatedly apply this: they add the cheapest safe
edge.

- **Kruskal** sorts **all edges** by weight and greedily adds the next edge that
  does **not** create a cycle — checked with union-find. This is the edge list /
  sorting approach. It is O(E log E).
- **Prim** grows a single tree from a start vertex, always attaching the cheapest
  edge that leaves the tree — tracked with a min-heap. It is the adjacency-list /
  Dijkstra-shaped approach, O((V + E) log V).

```cpp
// Prim's MST from vertex 0. Returns the total weight.
long long prim(int n, const WeightedGraph& adj) {
    const long long INF = std::numeric_limits<long long>::max() / 4;
    std::vector<long long> best(n, INF);        // cheapest edge into the tree
    std::vector<bool> inMst(n, false);
    using State = std::pair<long long, int>;    // (edge weight, vertex)
    std::priority_queue<State, std::vector<State>, std::greater<State>> pq;
    best[0] = 0;
    pq.push({0, 0});
    long long total = 0;
    while (!pq.empty()) {
        auto [w, u] = pq.top(); pq.pop();
        if (inMst[u]) continue;                 // stale entry
        inMst[u] = true;
        total += w;
        for (auto [v, weight] : adj[u])
            if (!inMst[v] && weight < best[v]) {
                best[v] = weight;
                pq.push({weight, v});
            }
    }
    return total;
}
```

| Algorithm | Best for | Time | Space |
|-----------|----------|------|-------|
| **Kruskal** | sparse graphs, edge list input | O(E log E) | O(V + E) |
| **Prim** (binary heap) | dense graphs, adjacency list | O((V + E) log V) | O(V + E) |
| **Prim** (adjacency matrix) | dense graphs, simple code | O(V²) | O(V) |

> [!NOTE]
> Both produce a valid MST; ties in edge weights can yield different trees of the
> **same** total weight. If the graph is disconnected, neither yields a spanning
> tree — run Kruskal over a **minimum spanning forest** (just process every edge).

## Worked Examples

### Worked Example — Course Schedule (Topological Sort)

1. **Problem:** Given `numCourses` and prerequisite pairs `{a, b}` meaning "take
   `b` before `a`", decide whether all courses can be finished. (LeetCode 207.)
2. **Intuition:** Course `b → a` is a directed edge. All courses are finishable
   iff this digraph is a **DAG**. Kahn's algorithm detects a cycle directly: if it
   cannot emit every vertex, a cycle remains.
3. **Approach:** Build the adjacency list and in-degrees, seed the queue with
   in-degree-0 courses, then count how many are emitted.
4. **Solution:**
   ```cpp
   #include <iostream>
   #include <queue>
   #include <vector>

   bool canFinish(int numCourses,
                  const std::vector<std::vector<int>>& prerequisites) {
       std::vector<std::vector<int>> adj(numCourses);
       std::vector<int> indegree(numCourses, 0);
       for (const auto& p : prerequisites) {     // p = {course, prerequisite}
           adj[p[1]].push_back(p[0]);            // prerequisite -> course
           ++indegree[p[0]];
       }
       std::queue<int> q;
       for (int c = 0; c < numCourses; ++c)
           if (indegree[c] == 0) q.push(c);
       int taken = 0;
       while (!q.empty()) {
           int c = q.front(); q.pop();
           ++taken;
           for (int next : adj[c])
               if (--indegree[next] == 0) q.push(next);
       }
       return taken == numCourses;               // short => a cycle exists
   }

   int main() {
       std::cout << std::boolalpha;
       std::cout << canFinish(2, {{1, 0}}) << "\n";          // true
       std::cout << canFinish(2, {{1, 0}, {0, 1}}) << "\n";  // false (deadlock)
       return 0;
   }
   ```
5. **Complexity:** O(V + E) time and O(V + E) space.
6. **Edge cases:** duplicate prerequisite edges (harmless); no courses (empty →
   true); a self-dependency `{a, a}` (immediate cycle); disconnected components
   (all in-degree-0 starts are seeded).

### Worked Example — Cheapest MST (Kruskal)

1. **Problem:** Connect `n` cities with roads of given costs so that all are
   reachable at minimum total cost; return that cost. (MST — cf. LeetCode 1135.)
2. **Intuition:** By the cut property, the globally cheapest edge that does not
   form a cycle is always safe to take. Sort edges and add greedily.
3. **Approach:** Sort edges by weight; union-find endpoint sets; add an edge only
   when its endpoints are in different sets; stop after `n − 1` edges.
4. **Solution:**
   ```cpp
   #include <algorithm>
   #include <iostream>
   #include <vector>

   struct DSU {
       std::vector<int> parent, size;
       explicit DSU(int n) : parent(n), size(n, 1) {
           for (int i = 0; i < n; ++i) parent[i] = i;
       }
       int find(int x) {
           while (parent[x] != x) { parent[x] = parent[parent[x]]; x = parent[x]; }
           return x;
       }
       bool unite(int a, int b) {
           int ra = find(a), rb = find(b);
           if (ra == rb) return false;
           if (size[ra] < size[rb]) std::swap(ra, rb);
           parent[rb] = ra;
           size[ra] += size[rb];
           return true;
       }
   };

   struct Edge { int u, v, w; };

   long long minCostToConnect(int n, std::vector<Edge> edges) {
       std::sort(edges.begin(), edges.end(),
                 [](const Edge& a, const Edge& b) { return a.w < b.w; });
       DSU dsu(n);
       long long total = 0;
       int used = 0;
       for (const Edge& e : edges) {
           if (dsu.unite(e.u, e.v)) {
               total += e.w;
               if (++used == n - 1) break;
           }
       }
       return used == n - 1 ? total : -1;     // -1 if the graph is disconnected
   }

   int main() {
       std::vector<Edge> edges = {
           {0, 1, 1}, {1, 2, 2}, {0, 2, 2}, {0, 3, 4}, {2, 3, 3}};
       std::cout << minCostToConnect(4, edges) << "\n";   // 6
       return 0;
   }
   ```
5. **Complexity:** O(E log E) time (dominated by the sort) and O(V + E) space.
6. **Edge cases:** a disconnected graph (return -1); duplicate or self edges
   (union-find ignores both); already-connected input (`n − 1` edges taken early);
   single vertex (`n = 1` → cost 0).

## Complexity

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

## Further Reading

- [cp-algorithms.com — Dijkstra](https://cp-algorithms.com/graph/dijkstra.html),
  [Bellman-Ford](https://cp-algorithms.com/graph/bellman_ford.html), and
  [Floyd-Warshall](https://cp-algorithms.com/graph/all-pair-shortest-path-floyd-warshall.html).
- [cp-algorithms.com — Minimum Spanning Tree (Kruskal & Prim)](https://cp-algorithms.com/graph/mst_kruskal.html)
  and [Topological sort](https://cp-algorithms.com/graph/topological-sort.html).
- [Wikipedia — Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm)
  and [Minimum spanning tree](https://en.wikipedia.org/wiki/Minimum_spanning_tree).
- CLRS, *Introduction to Algorithms*, Chapters 20–25 (Elementary Graph
  Algorithms through All-Pairs Shortest Paths).
- Sedgewick & Wayne, *Algorithms*, Chapter 4 (Graphs), including 4.3 (MST) and
  4.4 (Shortest Paths).
- Revisit [Segment Trees & Union-Find](../16-segment-trees-and-union-find/README.md)
  for the union-find used by Kruskal and the shortest-path algorithms that feed
  [Dynamic Programming](../22-dynamic-programming-foundations/README.md).

---

> **Next:** [Practice — Graph Algorithms](practice.md)
