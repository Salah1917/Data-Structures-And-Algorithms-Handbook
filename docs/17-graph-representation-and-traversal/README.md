# Graph Representation & Traversal

> **Lesson 17 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — A graph is a set of **vertices** joined by **edges**. Almost every
> "network" question — routes, dependencies, friendships, grids — is a graph
> problem in disguise. This lesson covers how to store a graph and how to walk it:
> **BFS**, **DFS**, connected components, and cycle detection.

## Table of Contents

- [Intuition](#intuition)
- [Visual Model](#visual-model)
- [Terminology](#terminology)
- [Graph Representations](#graph-representations)
- [Complete Implementation (C++)](#complete-implementation-c)
- [Breadth-First Search (BFS)](#breadth-first-search-bfs)
- [Depth-First Search (DFS)](#depth-first-search-dfs)
- [Applications](#applications)
- [Grid & Multi-Source Patterns](#grid--multi-source-patterns)
- [A Short C# Note](#a-short-c-note)
- [Worked Example: Shortest Path in a Grid (BFS)](#worked-example-shortest-path-in-a-grid-bfs)
- [Complexity](#complexity)
- [Further Reading](#further-reading)

---

## Intuition

Think of a graph as a **map of a city**.

- Intersections are **vertices** (also called *nodes*).
- Roads between them are **edges**.
- A one-way street is a **directed edge**; an ordinary street is **undirected**.
- A road's length, toll, or travel time is its **weight**.

Now every natural question about the map becomes a graph question:

- "Which roads connect these two neighborhoods?" → **connected components**.
- "What's the shortest route across town?" → **shortest path** (Dijkstra).
- "What's the cheapest set of roads that keeps everything connected?" →
  **minimum spanning tree** (Kruskal / Prim).
- "Is there a one-way loop I can never escape?" → **cycle detection**.

The same abstraction models friendships (Facebook), web pages (links),
prerequisites (courses), and even a 2-D grid where each cell is a vertex
connected to its four neighbors.

The two workhorse traversals have complementary "personalities":

- **BFS** is like dropping a stone in a pond — ripples spread outward in rings,
  reaching every point at the smallest number of hops.
- **DFS** is like exploring a maze by always taking the next unexplored
  corridor, going as deep as possible before backtracking.

> [!NOTE]
> A **tree** is just a special graph: connected, acyclic, with `V − 1` edges.
> Everything you learned about tree traversals still applies — graphs simply add
> cycles and multiple starting points.

## Visual Model

The three most common flavors of graph differ only in how edges are drawn.

```mermaid
flowchart LR
    subgraph U["Undirected — edges are two-way"]
        A(("A")) --- B(("B"))
        B --- C(("C"))
        A --- C
    end
    subgraph D["Directed — edges have an arrow"]
        P(("P")) --> Q(("Q"))
        Q --> R(("R"))
        R --> P
    end
    subgraph W["Weighted — edges carry a cost"]
        X(("A")) -->|"4"| Y(("B"))
        X -->|"1"| Z(("C"))
        Y -->|"2"| Z
    end
```

*Figure 1 — Undirected, directed, and weighted graphs; the same vertices, three different edge semantics.*

Alongside the graph we must choose a **representation**. For the same four-vertex
graph, an adjacency **list** stores only the edges that exist, while an adjacency
**matrix** stores a square table of every possible pair.

```mermaid
flowchart TB
    G["Graph: 0-1, 0-2, 1-3, 2-3"]
    subgraph L["Adjacency LIST — O(V + E) space"]
        L0["0: 1, 2"]
        L1["1: 0, 3"]
        L2["2: 0, 3"]
        L3["3: 1, 2"]
    end
    subgraph M["Adjacency MATRIX — O(V^2) space"]
        M0["0: 0 1 1 0"]
        M1["1: 1 0 0 1"]
        M2["2: 1 0 0 1"]
        M3["3: 0 1 1 0"]
    end
    G --> L
    G --> M
```

*Figure 2 — The same graph stored two ways; the list is sparse, the matrix is dense.*

## Terminology

| Term | Meaning |
|------|---------|
| **Vertex (node)** | A point in the graph; size `V`. |
| **Edge** | A connection between two vertices; size `E`. |
| **Degree** | Number of edges incident to a vertex. In a directed graph, **in-degree** counts incoming and **out-degree** outgoing edges. |
| **Path** | A sequence of vertices where consecutive ones are joined by an edge. |
| **Simple path** | A path with no repeated vertices. |
| **Cycle** | A path that starts and ends at the same vertex without repeating edges. |
| **Connected** | An undirected graph where a path exists between every pair of vertices. |
| **DAG** | A **directed acyclic graph** — directed, with no directed cycles. |
| **Weighted graph** | Each edge has a numeric **weight** (cost, distance, time). |
| **Bipartite** | A graph whose vertices can be split into two sets such that every edge crosses between the sets. |
| **Sparse / dense** | Sparse means `E ≈ V`; dense means `E ≈ V²`. |
| **Self-loop / multigraph** | An edge from a vertex to itself / allowing parallel edges between the same pair. |

Three facts worth memorizing:

- **Handshaking lemma:** in any undirected graph, `Σ degree(v) = 2E`. Each edge
  is counted once at each endpoint.
- **Connected ⇒ at least `V − 1` edges.** A connected graph needs at least
  `V − 1` edges; a connected acyclic graph (a tree) has exactly `V − 1`.
- **Tree ⟺ connected and `E = V − 1`** (for a simple graph on `V ≥ 1` vertices).

## Graph Representations

There are three standard ways to store a graph in memory.

| Representation | Space | Check edge `u–v` | List `u`'s neighbors | Add edge |
|----------------|-------|------------------|----------------------|----------|
| **Adjacency list** | O(V + E) | O(degree(u)) | O(degree(u)) | O(1) |
| **Adjacency matrix** | O(V²) | O(1) | O(V) | O(1) |
| **Edge list** | O(E) | O(E) | O(E) | O(1) append |

- **Adjacency list** — `adj[u]` is a vector of `u`'s neighbors. Best default:
  space proportional to the edges, neighbor iteration is fast, and it powers BFS,
  DFS, Dijkstra, and Prim.
- **Adjacency matrix** — a `V × V` table where `matrix[u][v]` is `1`/weight if an
  edge exists. Great for **dense** graphs or when you repeatedly need O(1)
  `u–v` membership (e.g. Floyd-Warshall).
- **Edge list** — a flat list of `(u, v, w)`. Ideal when you process the whole
  edge set at once: **Kruskal**, **Bellman-Ford**, and reading input.

> [!TIP]
> **Choose by shape.** Sparse graph (`E ≪ V²`)? Adjacency list. Dense graph or
> needing O(1) edge lookups? Matrix. Processing all edges together? Edge list.
> On a grid, don't build a structure at all — treat each cell as a vertex and its
> four neighbors as edges on the fly (see [Grid Patterns](#grid--multi-source-patterns)).

## Complete Implementation (C++)

The program below builds a graph and exercises **BFS**, **DFS**, **Dijkstra**,
and **Kruskal**. It compiles with C++17 and uses only the standard library.

```cpp
#include <algorithm>
#include <iostream>
#include <limits>
#include <queue>
#include <utility>
#include <vector>

// Unweighted adjacency list: adj[u] = neighbors of u.
using Graph = std::vector<std::vector<int>>;

// Weighted adjacency list: wadj[u] = {neighbor, weight} pairs.
using WeightedGraph = std::vector<std::vector<std::pair<int, int>>>;

// ---------- BFS: shortest distances in an UNWEIGHTED graph ----------
std::vector<int> bfs(const Graph& adj, int src) {
    std::vector<int> dist(adj.size(), -1);   // -1 means "unvisited"
    std::queue<int> q;
    dist[src] = 0;
    q.push(src);
    while (!q.empty()) {
        int u = q.front();
        q.pop();
        for (int v : adj[u]) {
            if (dist[v] == -1) {             // first time we reach v: shortest
                dist[v] = dist[u] + 1;
                q.push(v);
            }
        }
    }
    return dist;
}

// ---------- DFS (recursive) ----------
void dfsVisit(const Graph& adj, int u, std::vector<bool>& visited,
              std::vector<int>& order) {
    visited[u] = true;
    order.push_back(u);
    for (int v : adj[u])
        if (!visited[v]) dfsVisit(adj, v, visited, order);
}

std::vector<int> dfs(const Graph& adj, int src) {
    std::vector<bool> visited(adj.size(), false);
    std::vector<int> order;
    dfsVisit(adj, src, visited, order);
    return order;
}

// ---------- Dijkstra: shortest paths with NON-NEGATIVE weights ----------
std::vector<long long> dijkstra(const WeightedGraph& adj, int src) {
    const long long INF = std::numeric_limits<long long>::max() / 4;
    std::vector<long long> dist(adj.size(), INF);
    using State = std::pair<long long, int>;                 // (distance, node)
    std::priority_queue<State, std::vector<State>, std::greater<State>> pq;
    dist[src] = 0;
    pq.push({0, src});
    while (!pq.empty()) {
        auto [d, u] = pq.top();
        pq.pop();
        if (d > dist[u]) continue;           // stale entry: a shorter path won
        for (auto [v, w] : adj[u]) {
            if (d + w < dist[v]) {           // relaxation
                dist[v] = d + w;
                pq.push({dist[v], v});
            }
        }
    }
    return dist;
}

// ---------- Disjoint Set Union (needed by Kruskal) ----------
struct DSU {
    std::vector<int> parent, size;
    explicit DSU(int n) : parent(n), size(n, 1) {
        for (int i = 0; i < n; ++i) parent[i] = i;
    }
    int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];   // path halving
            x = parent[x];
        }
        return x;
    }
    bool unite(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return false;          // already connected
        if (size[ra] < size[rb]) std::swap(ra, rb);
        parent[rb] = ra;
        size[ra] += size[rb];
        return true;
    }
};

struct Edge { int u, v, w; };

// ---------- Kruskal: minimum spanning tree ----------
long long kruskal(int n, std::vector<Edge> edges) {
    std::sort(edges.begin(), edges.end(),
              [](const Edge& a, const Edge& b) { return a.w < b.w; });
    DSU dsu(n);
    long long total = 0;
    int used = 0;
    for (const Edge& e : edges) {
        if (dsu.unite(e.u, e.v)) {           // safe: does not close a cycle
            total += e.w;
            if (++used == n - 1) break;      // a spanning tree is complete
        }
    }
    return total;
}

int main() {
    // 1) Undirected, unweighted graph on 6 vertices.
    Graph adj(6);
    auto addEdge = [&](int u, int v) {
        adj[u].push_back(v);
        adj[v].push_back(u);
    };
    addEdge(0, 1); addEdge(0, 2); addEdge(1, 3);
    addEdge(2, 3); addEdge(3, 4); addEdge(4, 5);

    std::cout << "BFS distances from 0: ";
    for (int d : bfs(adj, 0)) std::cout << d << ' ';
    std::cout << "\n";                        // 0 1 1 2 3 4

    std::cout << "DFS preorder from 0:  ";
    for (int u : dfs(adj, 0)) std::cout << u << ' ';
    std::cout << "\n";                        // 0 1 3 2 4 5

    // 2) Weighted graph for Dijkstra and Kruskal.
    WeightedGraph wadj(5);
    std::vector<Edge> edges;
    auto addWeighted = [&](int u, int v, int w) {
        wadj[u].push_back({v, w});
        wadj[v].push_back({u, w});
        edges.push_back({u, v, w});
    };
    addWeighted(0, 1, 4); addWeighted(0, 2, 1); addWeighted(2, 1, 2);
    addWeighted(1, 3, 5); addWeighted(2, 3, 8); addWeighted(3, 4, 3);

    std::cout << "Dijkstra from 0:      ";
    for (long long d : dijkstra(wadj, 0)) std::cout << d << ' ';
    std::cout << "\n";                        // 0 3 1 8 11

    std::cout << "Kruskal MST weight:   " << kruskal(5, edges) << "\n"; // 11
    return 0;
}
```

The Dijkstra and Kruskal routines are unpacked in the [next lesson](../18-graph-algorithms/README.md);
here the focus is the graph itself and the two traversals.

## Breadth-First Search (BFS)

**BFS explores in rings.** Start at a source, visit all vertices at distance 1,
then all at distance 2, and so on. A **FIFO queue** guarantees this order: a
vertex is enqueued only when it is first discovered, so it is processed after
every vertex closer to the source.

```mermaid
flowchart TD
    subgraph L0["Level 0"]
        S(("0"))
    end
    subgraph L1["Level 1"]
        A(("1"))
        B(("2"))
    end
    subgraph L2["Level 2"]
        C(("3"))
    end
    subgraph L3["Level 3"]
        D(("4"))
    end
    subgraph L4["Level 4"]
        E(("5"))
    end
    S --> A
    S --> B
    A --> C
    B --> C
    C --> D
    D --> E
```

*Figure 3 — BFS visits vertices in nondecreasing distance: `0`, then `1,2`, then `3`, then `4`, then `5`.*

Key properties:

- **Shortest path in an unweighted graph.** Because the first time BFS reaches a
  vertex it does so via the fewest edges, `dist[v]` is the true shortest hop
  count. Weighted graphs need Dijkstra instead.
- **Level-by-level processing.** To act on each layer as a whole (e.g. "minutes
  until oranges rot"), capture the queue size before the inner loop and process
  exactly that many nodes — see the [grid example](#worked-example-shortest-path-in-a-grid-bfs).
- **Multi-source.** Seed the queue with several starting vertices at distance 0;
  BFS then computes the distance to the **nearest** source for every cell.

```cpp
// Iterative BFS that returns the vertices grouped by level.
std::vector<std::vector<int>> bfsLevels(const Graph& adj, int src) {
    std::vector<std::vector<int>> levels;
    std::vector<bool> visited(adj.size(), false);
    std::queue<int> q;
    visited[src] = true;
    q.push(src);
    while (!q.empty()) {
        int count = static_cast<int>(q.size());   // size of current level
        std::vector<int> level;
        for (int i = 0; i < count; ++i) {
            int u = q.front(); q.pop();
            level.push_back(u);
            for (int v : adj[u])
                if (!visited[v]) { visited[v] = true; q.push(v); }
        }
        levels.push_back(std::move(level));
    }
    return levels;
}
```

**Complexity.** With an adjacency list, every vertex and every edge is examined
once: **O(V + E)** time, **O(V)** space. With an adjacency matrix, scanning a
vertex's neighbors costs O(V): **O(V²)** time.

## Depth-First Search (DFS)

**DFS dives first, backtracks later.** From a vertex it immediately recurses into
an unvisited neighbor, only returning when there is nowhere deeper to go. A
**stack** (the call stack, or an explicit `std::stack`) encodes the "go deeper"
order and the backtracking.

```mermaid
flowchart TD
    D0["dfs(0) enter"]
    D0 --> D1["dfs(1) enter"]
    D1 --> D3["dfs(3) enter"]
    D3 --> D2["dfs(2) enter (via 3-2)"]
    D2 --> R1["return to 3"]
    R1 --> R2["return to 1"]
    R2 --> R3["return to 0"]
    R3 --> R4["return from 0"]
```

*Figure 4 — The DFS call tree for `0-1, 1-3, 3-2, 0-2` starting at `0`; the highlighted chain is the recursion depth.*

**Timestamps.** Instrumenting DFS with a global clock gives each vertex a
**discovery time** `d[u]` (when first seen) and a **finish time** `f[u]` (when
all descendants are done). These timestamps unlock:

- **Ancestor test:** `u` is an ancestor of `v` in the DFS forest iff
  `d[u] < d[v] < f[v] < f[u]` (intervals are properly nested).
- **Cycle detection** and **topological order** (see the [next lesson](../18-graph-algorithms/README.md))
  both fall out of `f[u]`.

```cpp
// DFS with discovery/finish timestamps.
void timedDfs(const Graph& adj, int u, int& timer,
              std::vector<int>& d, std::vector<int>& f) {
    d[u] = timer++;                          // discovered now
    for (int v : adj[u])
        if (d[v] == -1) timedDfs(adj, v, timer, d, f);
    f[u] = timer++;                          // finished after all descendants
}

// Iterative DFS: push neighbors; mark visited when popped.
std::vector<int> dfsIterative(const Graph& adj, int src) {
    std::vector<int> order;
    std::vector<bool> visited(adj.size(), false);
    std::stack<int> st;
    st.push(src);
    while (!st.empty()) {
        int u = st.top(); st.pop();
        if (visited[u]) continue;
        visited[u] = true;
        order.push_back(u);
        for (int v : adj[u])
            if (!visited[v]) st.push(v);
    }
    return order;
}
```

> [!WARNING]
> **Recursive vs iterative tradeoff.** Recursive DFS is shorter but uses O(V)
> **call-stack** space and can overflow on a path of a million vertices. The
> iterative version moves that memory to the heap, but its visit order differs
> (neighbors are explored in reverse push order unless you push them reversed).

**Complexity.** Same as BFS: **O(V + E)** time and **O(V)** space with an
adjacency list. Both traversals are linear in the size of the graph.

## Applications

### Connected Components

Run BFS or DFS from an unvisited vertex, mark everything it reaches, and count
how many times you had to start fresh. Each start is one component.

```cpp
int countComponents(const Graph& adj) {
    std::vector<bool> visited(adj.size(), false);
    int components = 0;
    for (int s = 0; s < static_cast<int>(adj.size()); ++s) {
        if (visited[s]) continue;
        ++components;
        // Iterative DFS flood fill.
        std::stack<int> st;
        st.push(s);
        visited[s] = true;
        while (!st.empty()) {
            int u = st.top(); st.pop();
            for (int v : adj[u])
                if (!visited[v]) { visited[v] = true; st.push(v); }
        }
    }
    return components;
}
```

### Cycle Detection

**Undirected graph via DFS.** A back edge is any edge to an already-visited
neighbor that is **not** the vertex we arrived from (`parent`). Each such edge
closes a cycle. (Assumes a simple graph — no self-loops or duplicate edges.)

```cpp
bool hasCycleUndirected(const Graph& adj, int u, int parent,
                        std::vector<bool>& visited) {
    visited[u] = true;
    for (int v : adj[u]) {
        if (!visited[v]) {
            if (hasCycleUndirected(adj, v, u, visited)) return true;
        } else if (v != parent) {
            return true;                     // back edge => cycle
        }
    }
    return false;
}
```

**Undirected graph via union-find.** Process edges one at a time; if both
endpoints already share a root, that edge closes a cycle. This is exactly the
skip rule Kruskal uses.

**Directed graph via 3 colors.** Use `WHITE` (unvisited), `GRAY` (on the current
DFS path), and `BLACK` (finished). An edge to a `GRAY` vertex is a **back edge**
and proves a directed cycle; an edge to `BLACK` is harmless.

```cpp
enum Color { WHITE, GRAY, BLACK };

bool hasDirectedCycle(const Graph& adj, int u, std::vector<Color>& color) {
    color[u] = GRAY;                         // u is on the recursion stack now
    for (int v : adj[u]) {
        if (color[v] == GRAY) return true;   // back edge => cycle
        if (color[v] == WHITE && hasDirectedCycle(adj, v, color)) return true;
    }
    color[u] = BLACK;                        // done; no cycle through u
    return false;
}
```

> [!WARNING]
> The undirected `v != parent` test is **not** valid for directed graphs: a
> "back edge" must go to a **currently-active** (GRAY) vertex, not merely an
> already-visited one. Reusing the undirected rule on a DAG produces false
> positives. Use the 3-color method.

### Bipartite Check (2-Coloring)

A graph is **bipartite** iff it can be 2-colored so that every edge joins
different colors. Equivalently, it contains **no odd-length cycle**. Run BFS and
give every neighbor the opposite color of the current vertex; a conflict means
the graph is not bipartite.

```mermaid
flowchart LR
    A(("A<br/>color 0")) --- B(("B<br/>color 1"))
    A --- C(("C<br/>color 1"))
    B --- D(("D<br/>color 0"))
    C --- D
```

*Figure 5 — Every edge joins color 0 to color 1, so this graph is bipartite; adding edge `B–C` would create an odd cycle and break it.*

```cpp
bool isBipartite(const Graph& adj) {
    std::vector<int> color(adj.size(), -1);  // -1 = uncolored
    for (int s = 0; s < static_cast<int>(adj.size()); ++s) {
        if (color[s] != -1) continue;
        std::queue<int> q;
        color[s] = 0;
        q.push(s);
        while (!q.empty()) {
            int u = q.front(); q.pop();
            for (int v : adj[u]) {
                if (color[v] == -1) {
                    color[v] = 1 - color[u]; // the opposite color
                    q.push(v);
                } else if (color[v] == color[u]) {
                    return false;            // same-color edge: not bipartite
                }
            }
        }
    }
    return true;
}
```

## Grid & Multi-Source Patterns

A 2-D grid is an **implicit graph**: each cell is a vertex, and edges connect it
to its up/down/left/right (and sometimes diagonal) neighbors. You rarely build an
adjacency list — you generate neighbors on the fly.

```mermaid
flowchart TD
    C(("cell (r,c)"))
    C --> U(("r-1, c"))
    C --> Dn(("r+1, c"))
    C --> Lf(("r, c-1"))
    C --> Rt(("r, c+1"))
```

*Figure 6 — A grid cell and its four orthogonal neighbors; BFS/DFS flow along these implicit edges.*

```cpp
// The standard 4-directional move helper.
const int dr[4] = {-1, 1, 0, 0};
const int dc[4] = {0, 0, -1, 1};

// Bounds + walkability check for a grid.
bool inBounds(int r, int c, int rows, int cols) {
    return r >= 0 && r < rows && c >= 0 && c < cols;
}
```

**Multi-source BFS.** Enqueue **all** sources at distance 0 before the loop
starts. BFS then answers "distance to the nearest source" for every reachable
cell — the key trick behind rotting oranges and "walls and gates."

```cpp
// distance from each cell to the nearest source (multi-source BFS).
std::vector<std::vector<int>> multiSourceBfs(
        const std::vector<std::vector<int>>& grid,
        const std::vector<std::pair<int, int>>& sources) {
    int rows = grid.size(), cols = grid[0].size();
    std::vector<std::vector<int>> dist(rows, std::vector<int>(cols, -1));
    std::queue<std::pair<int, int>> q;
    for (auto [r, c] : sources) {            // seed EVERY source at distance 0
        dist[r][c] = 0;
        q.push({r, c});
    }
    const int dr[4] = {-1, 1, 0, 0}, dc[4] = {0, 0, -1, 1};
    while (!q.empty()) {
        auto [r, c] = q.front(); q.pop();
        for (int d = 0; d < 4; ++d) {
            int nr = r + dr[d], nc = c + dc[d];
            if (inBounds(nr, nc, rows, cols) && grid[nr][nc] == 0
                && dist[nr][nc] == -1) {
                dist[nr][nc] = dist[r][c] + 1;
                q.push({nr, nc});
            }
        }
    }
    return dist;
}
```

**0-1 BFS** (covered with the shortest-path algorithms in the
[next lesson](../18-graph-algorithms/README.md)) is the grid-graph cousin of
Dijkstra: when steps cost 0 or 1, a deque keeps the frontier sorted without a
heap, giving O(V + E) instead of O((V + E) log V).

## A Short C# Note

.NET ships excellent graph-building blocks. `List<List<int>>` mirrors the C++
adjacency list, `Queue<T>`/`Stack<T>` drive BFS/DFS, and — since .NET 6 —
`PriorityQueue<TElement, TPriority>` is a ready-made min-heap for Dijkstra and
Prim (there is no `DSU` class, so union-find is hand-written as in C++).

```csharp
using System;
using System.Collections.Generic;

class Program {
    static int[] Bfs(List<List<int>> adj, int src) {
        var dist = new int[adj.Count];
        Array.Fill(dist, -1);
        var queue = new Queue<int>();
        dist[src] = 0;
        queue.Enqueue(src);
        while (queue.Count > 0) {
            int u = queue.Dequeue();
            foreach (int v in adj[u])
                if (dist[v] == -1) { dist[v] = dist[u] + 1; queue.Enqueue(v); }
        }
        return dist;
    }

    static void Main() {
        var adj = new List<List<int>>();
        for (int i = 0; i < 5; i++) adj.Add(new List<int>());
        void Add(int u, int v) { adj[u].Add(v); adj[v].Add(u); }
        Add(0, 1); Add(0, 2); Add(1, 3); Add(3, 4);

        Console.WriteLine(string.Join(",", Bfs(adj, 0)));   // 0,1,1,2,3
    }
}
```

> [!TIP]
> For Dijkstra in C#, push `(node, dist)` pairs and always pop the smallest
> priority: `var pq = new PriorityQueue<int, long>(); pq.Enqueue(v, d);`. The
> lower the priority value, the earlier it dequeues — exactly a min-heap.

## Worked Example: Shortest Path in a Grid (BFS)

1. **Problem:** Given an `n × n` grid where `0` is open and `1` is blocked, find
   the length of the shortest clear path from top-left `(0,0)` to bottom-right
   `(n−1,n−1)`, moving in 8 directions. Return `-1` if none exists.
   (LeetCode 1091.)
2. **Intuition:** Every move costs exactly one, so BFS's first arrival is optimal.
   Track the distance by BFS **levels**.
3. **Approach:**
   - Reject an open start or goal that is blocked.
   - Mark cells visited by overwriting `grid` in place (no separate array).
   - Process one BFS layer at a time; the layer index is the path length.
4. **Solution:**
   ```cpp
   #include <iostream>
   #include <queue>
   #include <utility>
   #include <vector>

   int shortestPathBinaryMatrix(std::vector<std::vector<int>> grid) {
       int n = grid.size();
       if (grid[0][0] == 1 || grid[n - 1][n - 1] == 1) return -1;
       std::queue<std::pair<int, int>> q;
       q.push({0, 0});
       grid[0][0] = 1;                       // mark visited in place
       int dist = 1;
       const int dr[8] = {-1, -1, -1, 0, 0, 1, 1, 1};
       const int dc[8] = {-1, 0, 1, -1, 1, -1, 0, 1};
       while (!q.empty()) {
           int layer = static_cast<int>(q.size());
           for (int i = 0; i < layer; ++i) {
               auto [r, c] = q.front(); q.pop();
               if (r == n - 1 && c == n - 1) return dist;
               for (int d = 0; d < 8; ++d) {
                   int nr = r + dr[d], nc = c + dc[d];
                   if (nr >= 0 && nr < n && nc >= 0 && nc < n
                       && grid[nr][nc] == 0) {
                       grid[nr][nc] = 1;
                       q.push({nr, nc});
                   }
               }
           }
           ++dist;                            // finished a layer
       }
       return -1;
   }

   int main() {
       std::vector<std::vector<int>> grid = {{0, 1}, {1, 0}};
       std::cout << shortestPathBinaryMatrix(grid) << "\n";  // 2
       return 0;
   }
   ```
5. **Complexity:** O(n²) time (each cell enqueued once) and O(n²) space for the
   queue.
6. **Edge cases:** `n = 1` (already at the goal → 1); blocked start or goal → -1;
   an unreachable goal → -1; a fully open grid where the diagonal path is optimal.

## Complexity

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

## Further Reading

- [cp-algorithms.com — Graph traversal (BFS & DFS)](https://cp-algorithms.com/graph/breadth-first-search.html)
  and [Depth First Search](https://cp-algorithms.com/graph/depth-first-search.html).
- [Wikipedia — Graph (discrete mathematics)](https://en.wikipedia.org/wiki/Graph_(discrete_mathematics))
  and [Breadth-first search](https://en.wikipedia.org/wiki/Breadth-first_search).
- CLRS, *Introduction to Algorithms*, Chapters 20–22 (Elementary Graph
  Algorithms).
- Sedgewick & Wayne, *Algorithms*, Chapter 4 (Graphs).

---

> **Next:** [Practice — Graph Representation & Traversal](practice.md)
