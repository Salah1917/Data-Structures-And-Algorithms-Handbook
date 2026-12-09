# The Pattern Playbook

> **Lesson 29 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — Most interview problems are not novel; they are familiar *patterns*
> wearing a costume. Learn the ~20 recurring patterns (two pointers, sliding
> window, BFS, monotonic stack, knapsack DP, …), memorize their trigger signals,
> and the first move on any problem becomes obvious: **read the constraints,
> name the pattern, reuse the template.**

Interview problems look infinite, but they collapse into a small number of
reusable techniques. [Lesson 28 — The Interview Framework](../28-interview-framework/README.md)
gave you the seven-step process and the selection flowchart; this lesson is the
map that process feeds into. Each pattern gets its **trigger signals** (when to
reach for it), a **C++ template** you can adapt in minutes, its **complexity**,
and one **representative problem**. Everything here cross-links to the deeper
lessons where the pattern is explained from scratch.

## Table of Contents

- [1. The Pattern Playbook](#1-the-pattern-playbook)
  - [1. Two Pointers](#1-two-pointers)
  - [2. Sliding Window](#2-sliding-window)
  - [3. Fast and Slow Pointers](#3-fast-and-slow-pointers)
  - [4. Merge Intervals](#4-merge-intervals)
  - [5. Cyclic Sort](#5-cyclic-sort)
  - [6. In-Place Reversal of a Linked List](#6-in-place-reversal-of-a-linked-list)
  - [7. Breadth-First Search](#7-breadth-first-search)
  - [8. Depth-First Search and Backtracking](#8-depth-first-search-and-backtracking)
  - [9. Two Heaps](#9-two-heaps)
  - [10. Subsets and Combinations](#10-subsets-and-combinations)
  - [11. Modified Binary Search](#11-modified-binary-search)
  - [12. Bitwise XOR](#12-bitwise-xor)
  - [13. Top-K Elements](#13-top-k-elements)
  - [14. K-Way Merge](#14-k-way-merge)
  - [15. 0/1 Knapsack](#15-01-knapsack)
  - [16. Unbounded Knapsack](#16-unbounded-knapsack)
  - [17. Topological Sort](#17-topological-sort)
  - [18. Monotonic Stack](#18-monotonic-stack)
  - [19. Prefix Sums](#19-prefix-sums)
  - [20. Trie](#20-trie)
  - [21. Union-Find](#21-union-find)
  - [22. Matrix Traversal](#22-matrix-traversal)
- [2. Pattern Index](#2-pattern-index)

---

## 1. The Pattern Playbook

Each pattern below follows the same shape: **trigger → template → complexity →
representative problem**. The templates are minimal skeletons — adapt the marked
parts to the specific problem.

### 1. Two Pointers

**Trigger signals.** A **sorted** array/string; finding a **pair/triple** with a
property; removing duplicates **in place**; comparing from both ends
(palindrome); partitioning. Two variants: **opposite ends** (move inward) and
**same direction** (slow writer, fast reader).

**Template — opposite ends (sorted, find a pair):**

```cpp
// Returns indices of two numbers summing to target, or {-1, -1}.
std::pair<int, int> twoSum(const std::vector<int>& a, int target) {
    int l = 0, r = static_cast<int>(a.size()) - 1;
    while (l < r) {
        int sum = a[l] + a[r];
        if (sum == target) return {l, r};
        if (sum < target) ++l;   // too small -> need a bigger left value
        else --r;                // too large -> need a smaller right value
    }
    return {-1, -1};
}
```

**Template — same direction (in-place compaction):**

```cpp
// Keep elements satisfying pred, compacted to the front.
int compact(std::vector<int>& a, bool (*keep)(int)) {
    int write = 0;
    for (int read = 0; read < static_cast<int>(a.size()); ++read)
        if (keep(a[read])) a[write++] = a[read];
    return write;   // new logical length
}
```

```mermaid
flowchart LR
    subgraph Opposite["Opposite ends (sorted array)"]
        direction LR
        N1["L = 0"] --> N2["move inward"] --> N3["R = n - 1"]
    end
    subgraph SameDir["Same direction (read / write)"]
        direction LR
        M1["slow (write)"] --> M2["fast (read)"] --> M3["end"]
    end
```

*Figure 1 — Two-pointer variants: indices converge from both ends, or a fast
reader races ahead of a slow writer.*

**Complexity.** `O(n)` time, `O(1)` extra space — each element is visited at
most once by each pointer. See [Strings & Two Pointers](../06-strings-and-patterns/README.md).

**Representative problem.** *Container With Most Water*: maximize `min(h[l],
h[r]) · (r - l)` by always moving the shorter wall.

### 2. Sliding Window

**Trigger signals.** The words **contiguous subarray / substring**, and you want
a max/min/longest/shortest property. A fixed variant ("window of size k") or a
dynamic variant ("longest window such that condition holds").

**Template — dynamic window:**

```cpp
// Longest window (as [l, r] inclusive) satisfying a monotone condition.
int longestWindow(const std::string& s) {
    std::unordered_map<char, int> count;
    int l = 0, best = 0;
    for (int r = 0; r < static_cast<int>(s.size()); ++r) {
        ++count[s[r]];                      // 1. expand: add s[r]
        while (/* window now invalid */ false) {
            --count[s[l]];                  // 2. shrink: remove s[l]
            ++l;
        }
        best = std::max(best, r - l + 1);   // 3. record after shrink
    }
    return best;
}
```

**Template — fixed window of size k:**

```cpp
// Maximum sum of any contiguous window of exactly k elements.
long long maxSumFixed(const std::vector<int>& a, int k) {
    long long sum = 0, best = LLONG_MIN;
    for (int r = 0; r < static_cast<int>(a.size()); ++r) {
        sum += a[r];                        // add entering element
        if (r >= k) sum -= a[r - k];        // drop leaving element
        if (r >= k - 1) best = std::max(best, sum);
    }
    return best;
}
```

```mermaid
flowchart TD
    A["Expand r to include new element"] --> B{"Window valid?"}
    B -->|No| C["Move l forward to shrink"]
    C --> B
    B -->|Yes| D["Record best answer"]
    D --> A
```

*Figure 2 — Dynamic sliding window: expand the right edge, then contract the
left edge until the window is valid again.*

**Complexity.** `O(n)` time — even with the inner `while`, `l` only advances
`n` times total, so the work is amortized. `O(k)` space for the window state.

**Representative problem.** *Longest Substring Without Repeating Characters*.

### 3. Fast and Slow Pointers

**Trigger signals.** Linked list problems about **cycles**, the **middle node**,
or the **k-th from the end**; array problems reducible to a functional graph
(value → index). Floyd's tortoise-and-hare.

**Template:**

```cpp
// Returns true if the list has a cycle.
bool hasCycle(ListNode* head) {
    ListNode* slow = head;
    ListNode* fast = head;
    while (fast && fast->next) {
        slow = slow->next;          // 1 step
        fast = fast->next->next;    // 2 steps
        if (slow == fast) return true;
    }
    return false;
}
```

**Complexity.** `O(n)` time, `O(1)` space (no hash set needed). See
[Linked Lists](../07-linked-lists/README.md).

**Representative problem.** *Linked List Cycle II* (find the cycle's entry
node by resetting one pointer to the head after they meet).

### 4. Merge Intervals

**Trigger signals.** A collection of `[start, end]` **intervals**; merging
overlaps, inserting an interval, or counting concurrent meetings.

**Template:**

```cpp
// Merge overlapping intervals. Input: vector of {start, end}.
std::vector<std::vector<int>> merge(std::vector<std::vector<int>> iv) {
    std::sort(iv.begin(), iv.end());          // sort by start
    std::vector<std::vector<int>> out;
    for (const auto& cur : iv) {
        if (out.empty() || out.back()[1] < cur[0])
            out.push_back(cur);               // no overlap -> new interval
        else
            out.back()[1] = std::max(out.back()[1], cur[1]);  // extend
    }
    return out;
}
```

**Complexity.** `O(n log n)` time (sort dominates), `O(n)` space for output.
See [Greedy Algorithms](../24-greedy-algorithms/README.md).

**Representative problem.** *Insert Interval* (splice a new interval and merge).

### 5. Cyclic Sort

**Trigger signals.** An array of numbers in a known range `1..n` or `0..n` and
you must find **missing**, **duplicate**, or **corrupted** values, ideally in
`O(n)` time and `O(1)` space.

**Template:**

```cpp
// Sort an array where values lie in [1, n]. Missing value is at the wrong spot.
void cyclicSort(std::vector<int>& a) {
    int i = 0, n = static_cast<int>(a.size());
    while (i < n) {
        int correct = a[i] - 1;               // 1-based value -> 0-based index
        if (a[i] >= 1 && a[i] <= n && a[i] != a[correct])
            std::swap(a[i], a[correct]);      // put value into its home slot
        else
            ++i;
    }
}
```

**Complexity.** `O(n)` time (each swap fixes one element permanently), `O(1)`
space. See [Sorting Algorithms](../19-sorting-algorithms/README.md).

**Representative problem.** *Find All Numbers Disappeared in an Array*.

### 6. In-Place Reversal of a Linked List

**Trigger signals.** Reverse a whole list, a **sub-list**, or in **groups of
k**, **without allocating** extra nodes.

**Template — full reversal:**

```cpp
ListNode* reverseList(ListNode* head) {
    ListNode* prev = nullptr;
    while (head) {
        ListNode* next = head->next;   // save the rest
        head->next = prev;             // flip the pointer
        prev = head;                   // advance prev
        head = next;                   // advance head
    }
    return prev;                       // new head
}
```

**Complexity.** `O(n)` time, `O(1)` space. For groups of `k`: reverse each block
and stitch boundaries (`O(n)` total). See [Linked Lists](../07-linked-lists/README.md).

**Representative problem.** *Reverse Nodes in k-Group*.

### 7. Breadth-First Search

**Trigger signals.** **Shortest** path in an unweighted graph/grid, **minimum
number of steps**, **level-order** tree traversal, or expanding in **layers**
(rotting oranges, word ladder).

**Template — level-by-level (tree or graph):**

```cpp
// Process nodes level by level. 'neighbors' returns adjacent nodes.
void bfs(Node* root) {
    if (!root) return;
    std::queue<Node*> q;
    q.push(root);
    int level = 0;
    while (!q.empty()) {
        int size = q.size();                 // snapshot the current level
        for (int i = 0; i < size; ++i) {
            Node* cur = q.front(); q.pop();
            // process(cur, level)
            for (Node* nb : neighbors(cur))
                if (/* not visited */ true) q.push(nb);
        }
        ++level;                             // move to the next layer
    }
}
```

**Template — grid BFS (multi-source):**

```cpp
// Multi-source BFS: push all starts, expand one ring per round.
// int dist[R][C]; queue<pair<int,int>> q;
// while (!q.empty()) { auto [r, c] = q.front(); q.pop();
//     for each 4-neighbor (nr, nc) if in-bounds && dist == -1:
//         dist[nr][nc] = dist[r][c] + 1; q.push({nr, nc}); }
```

```mermaid
flowchart TD
    R["root (level 0)"] --> A["node (level 1)"]
    R --> B["node (level 1)"]
    A --> C["node (level 2)"]
    A --> D["node (level 2)"]
    B --> E["node (level 2)"]
```

*Figure 3 — BFS visits nodes in layers: every node at distance `d` is dequeued
before any node at distance `d + 1`.*

**Complexity.** `O(V + E)` for graphs, `O(V)` for trees, `O(rows · cols)` for
grids. Space `O(V)` for the queue. See
[Graph Representation & Traversal](../17-graph-representation-and-traversal/README.md).

**Representative problem.** *Word Ladder* (BFS over an implicit graph of words).

### 8. Depth-First Search and Backtracking

**Trigger signals.** Enumerate **all** paths/permutations/combinations; explore
**every** possibility with pruning; tree structure traversal; connected
components. The tell is "generate all" or "does any valid assignment exist."

**Template — generic backtracking:**

```cpp
// Explore all valid sequences; 'isComplete' and 'isValid' are problem-specific.
void dfs(std::vector<int>& path, std::vector<std::vector<int>>& result) {
    if (isComplete(path)) {                 // base case: record a solution
        result.push_back(path);
        return;
    }
    for (int choice : candidates(path)) {
        if (!isValid(choice, path)) continue;  // prune early
        path.push_back(choice);                // choose
        dfs(path, result);                     // explore
        path.pop_back();                       // un-choose (backtrack)
    }
}
```

**Complexity.** Depends on the search tree; often `O(2ⁿ)` (subsets) or `O(n!)`
(permutations). Space `O(depth)` for recursion. See
[Backtracking](../21-backtracking/README.md).

**Representative problem.** *N-Queens* (place `n` queens with pruning).

### 9. Two Heaps

**Trigger signals.** Need the **median** of a growing stream, or to **balance
two halves** of a dataset dynamically.

**Template:**

```cpp
class MedianFinder {
    std::priority_queue<int> lo;                              // max-heap: lower half
    std::priority_queue<int, std::vector<int>, std::greater<int>> hi;  // min-heap: upper
public:
    void addNum(int x) {
        lo.push(x);
        hi.push(lo.top()); lo.pop();          // keep every lo value <= every hi value
        if (hi.size() > lo.size()) { lo.push(hi.top()); hi.pop(); }  // rebalance
    }
    double findMedian() const {
        if (lo.size() > hi.size()) return lo.top();
        return (lo.top() + hi.top()) / 2.0;
    }
};
```

```mermaid
flowchart TB
    LO["max-heap: lower half<br/>top = largest of the small"]
    HI["min-heap: upper half<br/>top = smallest of the large"]
    LO --> MED["median comes from the top(s)"]
    HI --> MED
```

*Figure 4 — Two heaps keep the lower and upper halves balanced; the median is
always at the top of one (or both) heaps.*

**Complexity.** `O(log n)` per insert, `O(1)` per median query. See
[Heaps & Priority Queues](../14-heaps-and-priority-queues/README.md).

**Representative problem.** *Find Median from Data Stream*.

### 10. Subsets and Combinations

**Trigger signals.** Output is a **power set**, all **k-combinations**, or all
**permutations**. Usually paired with deduplication (skip equal siblings).

**Template — subsets (include / exclude recursion):**

```cpp
void subsets(int i, std::vector<int>& cur,
             const std::vector<int>& a,
             std::vector<std::vector<int>>& out) {
    if (i == static_cast<int>(a.size())) { out.push_back(cur); return; }
    subsets(i + 1, cur, a, out);            // exclude a[i]
    cur.push_back(a[i]);
    subsets(i + 1, cur, a, out);            // include a[i]
    cur.pop_back();
}
```

**Complexity.** `O(2ⁿ · n)` time (each of `2ⁿ` subsets copied, cost `O(n)`),
`O(n)` recursion space. See [Bit Manipulation](../25-bit-manipulation/README.md)
for the bitmask alternative.

**Representative problem.** *Subsets II* (deduplicate by sorting and skipping).

### 11. Modified Binary Search

**Trigger signals.** A **sorted** array with a twist (rotated, find
boundary), or a **monotone predicate** `P(x)` where you want the first `true`
("search on the answer": minimum capacity, minimum days, ship within D days).

**Template — first index where predicate is true:**

```cpp
// Half-open search [lo, hi). Returns the first x in [lo, hi) with pred(x) true,
// or hi if none. 'pred' must be monotone: false...false, true...true.
int firstTrue(int lo, int hi, bool (*pred)(int)) {
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;       // overflow-safe midpoint
        if (pred(mid)) hi = mid;            // answer is at mid or to the left
        else lo = mid + 1;                  // answer is strictly to the right
    }
    return lo;
}
```

**Complexity.** `O(log(range) · cost(pred))`. See
[Searching Algorithms](../20-searching-algorithms/README.md).

**Representative problem.** *Koko Eating Bananas* (binary search the eating
speed).

### 12. Bitwise XOR

**Trigger signals.** Find a **unique** element among duplicates, **swap** two
values, or use XOR's self-inverse property (`x ^ x = 0`, `x ^ 0 = x`).

**Template:**

```cpp
// Every element appears twice except one; find the single one.
int singleNumber(const std::vector<int>& a) {
    int x = 0;
    for (int v : a) x ^= v;   // duplicates cancel; the loner survives
    return x;
}
```

**Complexity.** `O(n)` time, `O(1)` space. See
[Bit Manipulation](../25-bit-manipulation/README.md).

**Representative problem.** *Single Number III* (find two singles by grouping on
a set bit).

### 13. Top-K Elements

**Trigger signals.** "**K largest / smallest / most frequent**", "k-th element".
Use a **size-k heap**: a min-heap for the k largest, a max-heap for the k
smallest. (For a single k-th element without streaming, quickselect gives `O(n)`
average.)

**Template:**

```cpp
// Return the k largest elements using a min-heap of size k.
std::vector<int> topK(const std::vector<int>& a, int k) {
    std::priority_queue<int, std::vector<int>, std::greater<int>> pq;  // min-heap
    for (int v : a) {
        pq.push(v);
        if (static_cast<int>(pq.size()) > k) pq.pop();  // evict the smallest
    }
    std::vector<int> out;
    while (!pq.empty()) { out.push_back(pq.top()); pq.pop(); }
    return out;
}
```

A C# equivalent using the .NET `PriorityQueue` (a min-heap by default):

```csharp
// Top-K largest. PriorityQueue<TElement, TPriority> is a min-heap on priority.
var pq = new PriorityQueue<int, int>();
foreach (var v in a) {
    pq.Enqueue(v, v);
    if (pq.Count > k) pq.Dequeue();
}
```

**Complexity.** `O(n log k)` time, `O(k)` space. See
[Heaps & Priority Queues](../14-heaps-and-priority-queues/README.md).

**Representative problem.** *Kth Largest Element in an Array*.

### 14. K-Way Merge

**Trigger signals.** Merge **k sorted** lists/arrays, or repeatedly take the
smallest among several sorted streams. A **min-heap** of "current head" items,
one per list.

**Template:**

```cpp
struct Item { int value, list, index; };
struct Cmp { bool operator()(const Item& a, const Item& b) const {
    return a.value > b.value;               // min-heap on value
} };

std::vector<int> mergeK(const std::vector<std::vector<int>>& lists) {
    std::priority_queue<Item, std::vector<Item>, Cmp> pq;
    for (int i = 0; i < static_cast<int>(lists.size()); ++i)
        if (!lists[i].empty()) pq.push({lists[i][0], i, 0});
    std::vector<int> out;
    while (!pq.empty()) {
        Item it = pq.top(); pq.pop();
        out.push_back(it.value);
        int next = it.index + 1;
        if (next < static_cast<int>(lists[it.list].size()))
            pq.push({lists[it.list][next], it.list, next});
    }
    return out;
}
```

**Complexity.** `O(N log k)` time for `N` total elements and `k` lists; `O(k)`
space for the heap. See [Sorting Algorithms](../19-sorting-algorithms/README.md).

**Representative problem.** *Merge k Sorted Lists*.

### 15. 0/1 Knapsack

**Trigger signals.** Each item is used **at most once**; choose a subset to
**maximize value** or **count ways** under a **capacity/budget**. "Take it or
leave it."

**Template — 1-D optimized (reverse capacity loop):**

```cpp
// dp[c] = best value using a subset of processed items within capacity c.
int knapsack(const std::vector<int>& w, const std::vector<int>& v, int cap) {
    std::vector<int> dp(cap + 1, 0);
    for (int i = 0; i < static_cast<int>(w.size()); ++i)
        for (int c = cap; c >= w[i]; --c)   // REVERSE: keeps each item used once
            dp[c] = std::max(dp[c], dp[c - w[i]] + v[i]);
    return dp[cap];
}
```

```mermaid
flowchart TD
    START["state: first i items, capacity c"] --> INC["include item i<br/>value plus best of remaining capacity"]
    START --> EXC["exclude item i<br/>carry capacity forward"]
    INC --> ANS["dp equals the better of the two options"]
    EXC --> ANS
```

*Figure 5 — The 0/1 knapsack recurrence: at each state, take the better of
including or excluding the current item.*

**Complexity.** `O(n · cap)` time, `O(cap)` space (after the 1-D optimization).
See [Classic Dynamic Programming](../23-classic-dynamic-programming/README.md).

**Representative problem.** *Partition Equal Subset Sum*.

### 16. Unbounded Knapsack

**Trigger signals.** Items may be used **any number of times**; "coin change",
"minimum coins", "number of ways to make amount", "rod cutting". The only
difference from 0/1 is the **direction of the capacity loop**.

**Template:**

```cpp
// Minimum coins to make 'amount' (unbounded use), or -1 if impossible.
int coinChange(const std::vector<int>& coins, int amount) {
    const int INF = 1e9;
    std::vector<int> dp(amount + 1, INF);
    dp[0] = 0;
    for (int c = 1; c <= amount; ++c)
        for (int coin : coins)
            if (coin <= c) dp[c] = std::min(dp[c], dp[c - coin] + 1);  // FORWARD
    return dp[amount] >= INF ? -1 : dp[amount];
}
```

**Complexity.** `O(n · amount)` time, `O(amount)` space. Note: for
**combinations** iterate items outside the amount loop; for **permutations**
iterate amount outside (order matters). See
[Classic Dynamic Programming](../23-classic-dynamic-programming/README.md).

**Representative problem.** *Coin Change*.

### 17. Topological Sort

**Trigger signals.** A **DAG** with **ordering/prerequisites**; "build order",
"course schedule", "can all tasks finish". Kahn's algorithm (BFS on in-degree)
also detects **cycles**.

**Template — Kahn's algorithm:**

```cpp
// Returns a topological order; if size < n there is a cycle.
std::vector<int> topoSort(int n, const std::vector<std::vector<int>>& adj) {
    std::vector<int> indegree(n, 0);
    for (int u = 0; u < n; ++u)
        for (int v : adj[u]) ++indegree[v];
    std::queue<int> q;
    for (int i = 0; i < n; ++i) if (indegree[i] == 0) q.push(i);
    std::vector<int> order;
    while (!q.empty()) {
        int u = q.front(); q.pop();
        order.push_back(u);
        for (int v : adj[u])
            if (--indegree[v] == 0) q.push(v);
    }
    return order;   // order.size() < n => cycle
}
```

**Complexity.** `O(V + E)` time and space. See
[Graph Algorithms](../18-graph-algorithms/README.md).

**Representative problem.** *Course Schedule II*.

### 18. Monotonic Stack

**Trigger signals.** "**Next greater / next smaller** element", "span",
"largest rectangle in histogram", "stock span". A stack kept **monotone**
(increasing or decreasing) so each element is pushed and popped once.

**Template — next greater to the right (days until warmer):**

```cpp
std::vector<int> nextGreaterDistance(const std::vector<int>& a) {
    int n = static_cast<int>(a.size());
    std::vector<int> res(n, 0);
    std::stack<int> st;                     // indices, values decreasing
    for (int i = 0; i < n; ++i) {
        while (!st.empty() && a[st.top()] < a[i]) {
            res[st.top()] = i - st.top();   // found the next greater
            st.pop();
        }
        st.push(i);
    }
    return res;                             // 0 means none to the right
}
```

**Complexity.** `O(n)` time (each index pushed/popped once), `O(n)` space. See
[Stacks & Queues](../08-stacks-and-queues/README.md).

**Representative problem.** *Largest Rectangle in Histogram*.

### 19. Prefix Sums

**Trigger signals.** Many **range-sum** queries on a static array, or "subarray
**sum equals k**". Precompute cumulative sums so each range query is `O(1)`. For
"sum equals k" store prefix counts in a hash map. Extends to **2-D** (integral
images) and **difference arrays** for range updates.

**Template — 1-D prefix + hash map:**

```cpp
// Count subarrays whose sum equals k (handles negatives).
long long subarraySumEqualsK(const std::vector<int>& a, int k) {
    std::unordered_map<long long, int> seen;
    seen[0] = 1;                            // empty prefix
    long long sum = 0, count = 0;
    for (int x : a) {
        sum += x;
        count += seen[sum - k];             // prefixes that leave exactly k
        ++seen[sum];
    }
    return count;
}
```

**Complexity.** `O(n)` time, `O(n)` space (`O(1)` prefix array for pure range
queries). See [Arrays](../05-arrays/README.md).

**Representative problem.** *Subarray Sum Equals K*.

### 20. Trie

**Trigger signals.** A **dictionary of words**, **autocomplete**, **prefix**
search, word search on a board, or XOR maximization (bitwise trie). Trades
memory for `O(length)` operations independent of word count.

**Template:**

```cpp
class Trie {
    struct Node {
        Node* child[26] = {};
        bool isEnd = false;
    };
    Node* root = new Node();
public:
    void insert(const std::string& w) {
        Node* cur = root;
        for (char c : w) {
            int i = c - 'a';
            if (!cur->child[i]) cur->child[i] = new Node();
            cur = cur->child[i];
        }
        cur->isEnd = true;
    }
    bool startsWith(const std::string& p) const {
        Node* cur = root;
        for (char c : p) {
            int i = c - 'a';
            if (!cur->child[i]) return false;
            cur = cur->child[i];
        }
        return true;                        // add cur->isEnd for exact match
    }
};
```

**Complexity.** `O(L)` per insert/search for word length `L`; space `O(total
characters)`. See [Tries](../15-tries/README.md).

**Representative problem.** *Implement Trie (Prefix Tree)*.

### 21. Union-Find

**Trigger signals.** **Connectivity** queries, **dynamic** merging of groups,
**Kruskal's MST**, counting components, cycle detection in an undirected graph.
Near-constant time per operation with path compression and union by rank.

**Template:**

```cpp
class DSU {
    std::vector<int> parent, rank_;
public:
    explicit DSU(int n) : parent(n), rank_(n, 0) {
        std::iota(parent.begin(), parent.end(), 0);
    }
    int find(int x) {                       // path compression
        return parent[x] == x ? x : parent[x] = find(parent[x]);
    }
    bool unite(int a, int b) {              // union by rank
        a = find(a); b = find(b);
        if (a == b) return false;
        if (rank_[a] < rank_[b]) std::swap(a, b);
        parent[b] = a;
        if (rank_[a] == rank_[b]) ++rank_[a];
        return true;
    }
};
```

**Complexity.** `O(α(n))` amortized per operation (`α` is the inverse Ackermann
function, effectively constant), `O(n)` space. See
[Segment Trees & Union-Find](../16-segment-trees-and-union-find/README.md).

**Representative problem.** *Number of Provinces*.

### 22. Matrix Traversal

**Trigger signals.** **Spiral** order, **rotation**, **transpose**,
**flood fill**, or **island counting** on a 2-D grid. For grids with
connectivity, combine traversal with BFS/DFS; for rotation, do it **in place**.

**Template — spiral order:**

```cpp
std::vector<int> spiralOrder(const std::vector<std::vector<int>>& m) {
    if (m.empty()) return {};
    int top = 0, bottom = static_cast<int>(m.size()) - 1;
    int left = 0, right = static_cast<int>(m[0].size()) - 1;
    std::vector<int> out;
    while (top <= bottom && left <= right) {
        for (int c = left; c <= right; ++c) out.push_back(m[top][c]);
        ++top;
        for (int r = top; r <= bottom; ++r) out.push_back(m[r][right]);
        --right;
        if (top <= bottom) {
            for (int c = right; c >= left; --c) out.push_back(m[bottom][c]);
            --bottom;
        }
        if (left <= right) {
            for (int r = bottom; r >= top; --r) out.push_back(m[r][left]);
            ++left;
        }
    }
    return out;
}
```

**Template — rotate 90° clockwise in place (n × n):**

```cpp
void rotate90(std::vector<std::vector<int>>& m) {
    int n = static_cast<int>(m.size());
    for (int i = 0; i < n; ++i)
        for (int j = i + 1; j < n; ++j)
            std::swap(m[i][j], m[j][i]);        // transpose across the diagonal
    for (int i = 0; i < n; ++i)
        std::reverse(m[i].begin(), m[i].end()); // reverse each row
}
```

**Complexity.** `O(rows · cols)` time; spiral uses `O(1)` extra space, rotation
`O(1)` extra space. See
[Graph Representation & Traversal](../17-graph-representation-and-traversal/README.md).

**Representative problem.** *Spiral Matrix*.

## 2. Pattern Index

| # | Pattern | One-line trigger | Typical complexity | Deep dive |
|---|---------|------------------|--------------------|-----------|
| 1 | Two pointers | sorted + pair/triple/palindrome | `O(n)` | [Lesson 06](../06-strings-and-patterns/README.md) |
| 2 | Sliding window | contiguous subarray/substring | `O(n)` | [Lesson 06](../06-strings-and-patterns/README.md) |
| 3 | Fast & slow pointers | cycle / middle of list | `O(n)` | [Lesson 07](../07-linked-lists/README.md) |
| 4 | Merge intervals | overlapping `[start, end]` | `O(n log n)` | [Lesson 24](../24-greedy-algorithms/README.md) |
| 5 | Cyclic sort | values in `1..n`, find missing | `O(n)` | [Lesson 19](../19-sorting-algorithms/README.md) |
| 6 | In-place reversal | reverse list / sub-list / k-group | `O(n)` | [Lesson 07](../07-linked-lists/README.md) |
| 7 | BFS | shortest path, level order | `O(V + E)` | [Lesson 17](../17-graph-representation-and-traversal/README.md) |
| 8 | DFS & backtracking | all paths, permutations, N-Queens | `O(2ⁿ)`–`O(n!)` | [Lesson 21](../21-backtracking/README.md) |
| 9 | Two heaps | running median | `O(log n)` insert | [Lesson 14](../14-heaps-and-priority-queues/README.md) |
| 10 | Subsets & combinations | power set, k-combinations | `O(2ⁿ · n)` | [Lesson 21](../21-backtracking/README.md) |
| 11 | Modified binary search | sorted + twist, search on answer | `O(log n)` | [Lesson 20](../20-searching-algorithms/README.md) |
| 12 | Bitwise XOR | unique element among duplicates | `O(n)` | [Lesson 25](../25-bit-manipulation/README.md) |
| 13 | Top-K elements | k largest/smallest/frequent | `O(n log k)` | [Lesson 14](../14-heaps-and-priority-queues/README.md) |
| 14 | K-way merge | merge k sorted lists | `O(N log k)` | [Lesson 19](../19-sorting-algorithms/README.md) |
| 15 | 0/1 knapsack | take-or-skip under a budget | `O(n · cap)` | [Lesson 23](../23-classic-dynamic-programming/README.md) |
| 16 | Unbounded knapsack | unlimited items, coin change | `O(n · cap)` | [Lesson 23](../23-classic-dynamic-programming/README.md) |
| 17 | Topological sort | prerequisites, build order | `O(V + E)` | [Lesson 18](../18-graph-algorithms/README.md) |
| 18 | Monotonic stack | next greater / smaller element | `O(n)` | [Lesson 08](../08-stacks-and-queues/README.md) |
| 19 | Prefix sums | range-sum queries, sum = k | `O(n)` build | [Lesson 05](../05-arrays/README.md) |
| 20 | Trie | prefix / autocomplete / dictionary | `O(L)` per op | [Lesson 15](../15-tries/README.md) |
| 21 | Union-Find | connectivity, Kruskal MST | `O(α(n))` | [Lesson 16](../16-segment-trees-and-union-find/README.md) |
| 22 | Matrix traversal | spiral, rotate, islands, flood fill | `O(rows · cols)` | [Lesson 17](../17-graph-representation-and-traversal/README.md) |

---

> **Next:** [Practice — The Pattern Playbook](practice.md)
