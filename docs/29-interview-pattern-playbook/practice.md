# The Pattern Playbook — Practice

> **Lesson 29 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [1. Warm-up Questions](#1-warm-up-questions)
- [2. Guided Exercises](#2-guided-exercises)
- [3. Practice Problems](#3-practice-problems)
- [4. Complexity Review](#4-complexity-review)
- [5. Common Mistakes](#5-common-mistakes)
- [6. Key Takeaways](#6-key-takeaways)
- [Further Reading](#further-reading)

---

## 1. Warm-up Questions

- **Q.** List three trigger signals for sliding window.
  **A.** "Contiguous subarray / substring", a max/min/longest/shortest property
  to optimize, and a monotone validity condition that lets the left edge shrink
  as the right edge grows.
- **Q.** 0/1 knapsack or unbounded knapsack — how does the code tell them apart?
  **A.** Loop direction: **reverse** capacity loop for 0/1 (each item used once),
  **forward** for unbounded (items reusable).
- **Q.** Which pattern is the first move when the input is a sorted array and you
  must find a pair summing to a target?
  **A.** Two pointers from opposite ends (or binary search if `n` is tiny).
- **Q.** What three signals point to topological sort?
  **A.** Prerequisites / dependencies, build order, and "can everything be
  finished" (cycle detection on a DAG).
- **Q.** Why does BFS give shortest paths in an unweighted graph?
  **A.** It dequeues every node at distance `d` before any node at distance
  `d + 1`, so the first time a node is reached it is via a shortest path —
  provided you mark it visited *when you enqueue it*.
- **Q.** "Median of a stream", "k largest elements", "merge k sorted lists" —
  name the pattern for each.
  **A.** Two heaps; top-K elements (size-k heap); K-way merge.

## 2. Guided Exercises

### Exercise 1 — Trace the dynamic sliding window

For `s = "abcabcbb"`, hand-run the [window template](README.md#2-sliding-window) with the
"jump past the duplicate" optimization from Example 1 below. Fill in:

| `r` | `s[r]` | `l` before | best |
|-----|--------|-----------|------|
| 0 | a | 0 | 1 |
| 1 | b | 0 | 2 |
| 2 | c | 0 | 3 |
| 3 | a | 1 | 3 |
| 4 | b | 2 | 3 |
| 5 | c | 3 | 3 |
| 6 | b | 5 | 3 |
| 7 | b | 7 | 3 |

Answer: `3` (`"abc"`).

### Exercise 2 — Choose loop directions

For each scenario, say forward or reverse, then why:

1. 0/1 knapsack, capacity loop → **reverse**: never revisits an item already
   counted at the same capacity.
2. Unbounded coin change, capacity loop → **forward**: `dp[c - coin]` may
   already include `coin`, allowing reuse.
3. Combinations count (order irrelevant) → items in the **outer** loop.
4. Permutations count (order matters) → amount/target in the **outer** loop.

### Exercise 3 — Work Example 2 yourself

Take *Course Schedule* from the worked examples below. Before reading its
solution: (a) name the graph, (b) name the pattern, (c) state the failure mode
the pattern detects. Then compare with the full run-through in
[§5.2](#example-2--course-schedule-topological-sort--bfs).

## 3. Practice Problems

Four problems, four different patterns, each in the full
**Problem → Intuition → Pattern → Approach → C++ → Complexity → Edge cases**
format.

### Example 1 — Longest Substring Without Repeating Characters (Sliding Window)

1. **Problem.** Given a string `s`, return the length of the longest substring
   that contains no repeated characters.
2. **Intuition.** As we extend the right end, a duplicate is the *only* reason
   the window becomes invalid — so shrink from the left just past the duplicate.
3. **Pattern.** Dynamic **sliding window** with a "last seen index" map.
4. **Approach.**
   - Keep `l`, the window's left edge, and `last[c]`, the last index of `c`.
   - At each `r`, if `last[s[r]] >= l`, jump `l` to `last[s[r]] + 1`.
   - Update `last[s[r]]` and the best window length.
   The jump replaces an explicit `while` shrink and is still amortized `O(n)`.
5. **C++ solution.**

   ```cpp
   #include <string>
   #include <vector>
   #include <algorithm>

   int lengthOfLongestSubstring(const std::string& s) {
       std::vector<int> last(128, -1);   // last index of each ASCII char
       int best = 0, l = 0;
       for (int r = 0; r < static_cast<int>(s.size()); ++r) {
           if (last[static_cast<unsigned char>(s[r])] >= l)
               l = last[static_cast<unsigned char>(s[r])] + 1;  // skip duplicate
           last[static_cast<unsigned char>(s[r])] = r;
           best = std::max(best, r - l + 1);
       }
       return best;
   }
   ```
6. **Complexity.** `O(n)` time, `O(1)` space (the alphabet size is fixed at 128).
7. **Edge cases.** Empty string → `0`; all identical characters → `1`; the whole
   string unique → `n`.

### Example 2 — Course Schedule (Topological Sort / BFS)

1. **Problem.** Given `n` courses and prerequisite pairs `[a, b]` meaning "take
   `b` before `a`", decide whether all courses can be finished.
2. **Intuition.** Finishing is possible exactly when the prerequisite graph is a
   **DAG** (has no cycle).
3. **Pattern.** **Topological sort** via Kahn's algorithm; leftover nodes mean a
   cycle.
4. **Approach.** Build the adjacency list and in-degrees. Enqueue every course
   with in-degree `0`, pop them, and decrement neighbors' in-degrees. If every
   node is emitted, the graph is acyclic.
5. **C++ solution.**

   ```cpp
   #include <vector>
   #include <queue>

   bool canFinish(int n, const std::vector<std::vector<int>>& prereq) {
       std::vector<std::vector<int>> adj(n);
       std::vector<int> indegree(n, 0);
       for (const auto& p : prereq) {   // p = {course, prerequisite}
           adj[p[1]].push_back(p[0]);
           ++indegree[p[0]];
       }
       std::queue<int> q;
       for (int i = 0; i < n; ++i) if (indegree[i] == 0) q.push(i);
       int done = 0;
       while (!q.empty()) {
           int u = q.front(); q.pop(); ++done;
           for (int v : adj[u])
               if (--indegree[v] == 0) q.push(v);
       }
       return done == n;               // all emitted => no cycle
   }
   ```
6. **Complexity.** `O(V + E)` time, `O(V + E)` space.
7. **Edge cases.** No prerequisites → `true`; a self-loop or a 2-cycle → `false`;
   disconnected components are handled by enqueuing all zero in-degree nodes.

### Example 3 — Partition Equal Subset Sum (0/1 Knapsack)

1. **Problem.** Given positive integers `nums`, decide whether they can be split
   into two subsets with equal sums.
2. **Intuition.** Equal partitioning exists iff some subset sums to exactly
   `total / 2` — a subset-sum problem.
3. **Pattern.** **0/1 knapsack** (each number used at most once) as a boolean
   reachability DP.
4. **Approach.**
   - If `total` is odd, return `false`.
   - `dp[c]` = "can we reach sum `c`?" Initialize `dp[0] = true`.
   - Iterate items and update capacity **downward** so each item is used once.
5. **C++ solution.**

   ```cpp
   #include <vector>
   #include <numeric>

   bool canPartition(const std::vector<int>& nums) {
       int total = std::accumulate(nums.begin(), nums.end(), 0);
       if (total % 2 != 0) return false;
       int target = total / 2;
       std::vector<bool> dp(target + 1, false);
       dp[0] = true;
       for (int x : nums)
           for (int c = target; c >= x; --c)   // reverse => use x once
               dp[c] = dp[c] || dp[c - x];
       return dp[target];
   }
   ```
6. **Complexity.** `O(n · target)` time, `O(target)` space, where
   `target = total / 2`.
7. **Edge cases.** Odd total → `false`; a single huge element larger than
   `target` is simply never included; `[1, 1]` → `true`.

### Example 4 — Daily Temperatures (Monotonic Stack)

1. **Problem.** Given daily temperatures, return for each day how many days until
   a warmer temperature (or `0` if none).
2. **Intuition.** A day's answer is found the moment a warmer day appears — the
   perfect job for a stack of still-waiting days.
3. **Pattern.** **Monotonic stack** (decreasing temperatures).
4. **Approach.** Iterate days; while the current temperature beats the stack top,
   that top day has found its answer (the gap `i - top`). Push the current day.
5. **C++ solution.**

   ```cpp
   #include <vector>
   #include <stack>

   std::vector<int> dailyTemperatures(const std::vector<int>& t) {
       int n = static_cast<int>(t.size());
       std::vector<int> res(n, 0);
       std::stack<int> st;              // indices with decreasing temperatures
       for (int i = 0; i < n; ++i) {
           while (!st.empty() && t[st.top()] < t[i]) {
               res[st.top()] = i - st.top();
               st.pop();
           }
           st.push(i);
       }
       return res;
   }
   ```
6. **Complexity.** `O(n)` time (each index pushed and popped at most once),
   `O(n)` space.
7. **Edge cases.** Strictly decreasing temps → all zeros; strictly increasing →
   all ones; equal temperatures do **not** count as warmer.

### Problem set

| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| 1 | Two Sum II (sorted input) | Easy | Two pointers |
| 2 | Valid Palindrome | Easy | Two pointers |
| 3 | Maximum Average Subarray I | Easy | Sliding window (fixed) |
| 4 | Longest Substring Without Repeating Characters | Medium | Sliding window |
| 5 | Minimum Size Subarray Sum | Medium | Sliding window |
| 6 | Linked List Cycle II | Medium | Fast & slow pointers |
| 7 | Middle of the Linked List | Easy | Fast & slow pointers |
| 8 | Merge Intervals | Medium | Merge intervals |
| 9 | Insert Interval | Medium | Merge intervals |
| 10 | Find the Duplicate Number | Medium | Cyclic sort |
| 11 | Find All Numbers Disappeared in an Array | Easy | Cyclic sort |
| 12 | Reverse Nodes in k-Group | Hard | In-place reversal |
| 13 | Binary Tree Level Order Traversal | Medium | BFS |
| 14 | Rotting Oranges | Medium | BFS (grid, multi-source) |
| 15 | Word Ladder | Hard | BFS |
| 16 | Number of Islands | Medium | DFS / matrix traversal |
| 17 | N-Queens | Hard | Backtracking |
| 18 | Combination Sum | Medium | Backtracking / subsets |
| 19 | Find Median from Data Stream | Hard | Two heaps |
| 20 | Sliding Window Median | Hard | Two heaps |
| 21 | Search in Rotated Sorted Array | Medium | Modified binary search |
| 22 | Koko Eating Bananas | Medium | Binary search on answer |
| 23 | Single Number | Easy | Bitwise XOR |
| 24 | Kth Largest Element in an Array | Medium | Top-K / heap |
| 25 | Top K Frequent Elements | Medium | Top-K / heap |
| 26 | Merge k Sorted Lists | Hard | K-way merge |
| 27 | Partition Equal Subset Sum | Medium | 0/1 knapsack |
| 28 | Coin Change | Medium | Unbounded knapsack |
| 29 | Course Schedule II | Medium | Topological sort |
| 30 | Largest Rectangle in Histogram | Hard | Monotonic stack |
| 31 | Daily Temperatures | Medium | Monotonic stack |
| 32 | Subarray Sum Equals K | Medium | Prefix sums |
| 33 | Range Sum Query 2D (Immutable) | Medium | Prefix sums (2-D) |
| 34 | Implement Trie (Prefix Tree) | Medium | Trie |
| 35 | Word Search II | Hard | Trie + backtracking |
| 36 | Number of Provinces | Medium | Union-Find |
| 37 | Redundant Connection | Medium | Union-Find |
| 38 | Spiral Matrix | Medium | Matrix traversal |
| 39 | Rotate Image | Medium | Matrix traversal |
| 40 | Game of Life | Medium | Matrix traversal / in place |

## 4. Complexity Review

| Input size `n` | Target complexity | Patterns to consider |
|----------------|-------------------|----------------------|
| `≤ 10` | `O(n!)`, `O(2ⁿ)` | permutations, backtracking |
| `≤ 20` | `O(2ⁿ)`, `O(n · 2ⁿ)` | subsets, bitmask DP, meet-in-the-middle |
| `≤ 100` | `O(n³)` | Floyd–Warshall, interval DP |
| `≤ 1,000` | `O(n²)` | 2-D DP, knapsack, nested loops |
| `≤ 10^5` | `O(n log n)` | sort, heap, binary search, two pointers |
| `≤ 10^6` | `O(n)` / `O(n log n)` | sliding window, prefix sums, hash map |
| `≤ 10^9` / `≤ 10^18` | `O(log n)` / `O(1)` | binary search on answer, math |

| Pattern | Time | Space |
|---------|------|-------|
| Two pointers | `O(n)` | `O(1)` |
| Sliding window | `O(n)` | `O(k)` |
| Fast & slow pointers | `O(n)` | `O(1)` |
| Merge intervals | `O(n log n)` | `O(n)` |
| Cyclic sort | `O(n)` | `O(1)` |
| In-place reversal | `O(n)` | `O(1)` |
| BFS | `O(V + E)` | `O(V)` |
| DFS / backtracking | `O(2ⁿ)`–`O(n!)` | `O(depth)` |
| Two heaps | `O(log n)` per insert | `O(n)` |
| Subsets | `O(2ⁿ · n)` | `O(n)` |
| Modified binary search | `O(log n)` | `O(1)` |
| Bitwise XOR | `O(n)` | `O(1)` |
| Top-K (heap) | `O(n log k)` | `O(k)` |
| K-way merge | `O(N log k)` | `O(k)` |
| 0/1 knapsack | `O(n · cap)` | `O(cap)` |
| Unbounded knapsack | `O(n · cap)` | `O(cap)` |
| Topological sort | `O(V + E)` | `O(V + E)` |
| Monotonic stack | `O(n)` | `O(n)` |
| Prefix sums | `O(n)` build, `O(1)` query | `O(n)` |
| Trie | `O(L)` per op | `O(total chars)` |
| Union-Find | `O(α(n))` per op | `O(n)` |
| Matrix traversal | `O(rows · cols)` | `O(1)`–`O(rows · cols)` |

## 5. Common Mistakes

> [!WARNING]
> **Off-by-one at window and interval boundaries.** Sliding-window widths are
> `r - l + 1` (inclusive) or `r - l` (half-open); interval overlaps are
> `back[1] < cur[0]` (strict, touching intervals merge). Pick one convention and
> keep it consistent.

> [!WARNING]
> **Mixing up 0/1 and unbounded knapsack.** The capacity loop direction encodes
> the difference: **reverse** for 0/1 (each item once), **forward** for unbounded
> (items reusable). Getting it backwards produces subtly wrong answers, not
> crashes.

> [!WARNING]
> **Forgetting to mark visited in BFS/DFS.** On graphs and grids, omitting the
> visited set causes infinite loops or exponential re-visits. Mark a node
> **when you enqueue it**, not when you dequeue it.

(The first three warnings — forcing the wrong pattern, ignoring the constraints,
and over-engineering — are in
[Lesson 28 — Practice](../28-interview-framework/practice.md#5-common-mistakes).)

## 6. Key Takeaways

- Most interview problems reduce to one of ~20 **patterns**; recognize the
  pattern and the solution follows.
- **Constraints are hints.** The maximum `n` tells you which complexity class to
  target before you design anything.
- **Keywords are hints.** "contiguous", "next greater", "k largest",
  "prerequisites", "range sum" each map to a specific pattern.
- Every pattern is a **template plus a trigger**; memorize both, not solutions.
- **0/1 vs. unbounded knapsack** differ by one loop direction; **BFS vs. DFS**
  differ by queue vs. stack; small choices with big consequences.
- Always **state complexity with reasoning**, definitions, and space.
- **Verify preconditions** (sorted? monotone? DAG?) before applying a pattern.
- Practice **pattern recognition** under a timer — that is the actual interview
  skill, and it is trainable.

## Further Reading

- [cp-algorithms.com](https://cp-algorithms.com/) — reference implementations for
  graphs, DP, strings, and data structures.
- [Wikipedia: Topological sorting](https://en.wikipedia.org/wiki/Topological_sorting) —
  Kahn's algorithm and DFS-based ordering.
- [Wikipedia: Knapsack problem](https://en.wikipedia.org/wiki/Knapsack_problem) —
  0/1 and unbounded variants with proofs.
- [Wikipedia: Disjoint-set data structure](https://en.wikipedia.org/wiki/Disjoint-set_data_structure) —
  union by rank and path compression.
- [Wikipedia: Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) —
  weighted shortest paths (a BFS cousin).
- CLRS, *Introduction to Algorithms* (4th ed.) — dynamic programming, greedy
  algorithms, and graph chapters.
- Sedgewick & Wayne, *Algorithms* (4th ed.) — sorting, searching, and graphs.
- Aziz, Lee & Prakash, *Elements of Programming Interviews in C++* — pattern
  drills with C++ solutions.

See also the condensed [Cheatsheets](../30-cheatsheets/README.md) lesson and the
full playbook above.

---

> **Next:** [Lesson 30 — Cheatsheets & Reference](../30-cheatsheets/README.md)
