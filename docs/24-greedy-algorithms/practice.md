# Greedy Algorithms — Practice

> **Lesson 24 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [9. Warm-Up Questions](#9-warm-up-questions)
- [10. Guided Exercises](#10-guided-exercises)
- [11. Practice Problems](#11-practice-problems)
- [12. Complexity Review](#12-complexity-review)
- [13. Common Mistakes](#13-common-mistakes)
- [14. Key Takeaways](#14-key-takeaways)
- [15. Further Reading](#15-further-reading)

---

## 9. Warm-Up Questions

Answer these from memory before checking the explanation.

- **Q.** How do you decide between greedy and DP? **A.** If a locally optimal
  choice can be committed to without ever being wrong, greedy applies; if choices
  interact through shared capacity, DP usually wins.
- **Q.** Why is sorting by finish time correct for activity selection? **A.** The
  earliest-finishing activity leaves the most remaining time, so it can be
  exchanged into any optimal solution (exchange argument).
- **Q.** What breaks fractional vs 0/1 knapsack? **A.** Fractions make the ratio
  order safe; whole items let the best ratio block a better combination.
- **Q.** Why does the gas-station greedy restart on a negative tank? **A.** If the
  tank dips below zero at station `i`, no start in the current run can succeed, so
  the next candidate must be `i + 1`.
- **Q.** What data structure powers Huffman coding? **A.** A min-heap
  (`std::priority_queue`), giving O(n log n) total.
- **Q.** Can minimum coins always be solved greedily? **A.** No — only for
  canonical coin systems; otherwise use DP.

## 10. Guided Exercises

### Example 1 — Activity selection

1. **Problem:** Given `n` intervals `[start, finish]`, select the maximum number
   of mutually non-overlapping intervals.
2. **Intuition:** Picking the activity that ends earliest leaves the most room for
   future activities, so it is never worse than picking a later-ending one.
3. **Approach:**
   - Sort intervals by finish time ascending.
   - Sweep, keeping `lastFinish`; accept an interval if its start `≥ lastFinish`.
   - This is the **greedy-stays-ahead** proof in action.
4. **Solution:**
   ```cpp
   int maxActivities(std::vector<std::pair<int,int>> iv) {
       std::sort(iv.begin(), iv.end(),
                 [](const auto& a, const auto& b){ return a.second < b.second; });
       int count = 0, lastFinish = INT_MIN;
       for (const auto& [s, f] : iv)
           if (s >= lastFinish) { ++count; lastFinish = f; }
       return count;
   }
   ```
5. **Complexity:** O(n log n) time (sort), O(1) extra space.
6. **Edge cases:** empty input → 0; intervals sharing an endpoint (`finish ==
   start`) count as compatible; duplicate intervals still individually valid.

### Example 2 — Huffman coding

1. **Problem:** Given character frequencies, build a binary prefix code
   minimizing the total encoded length.
2. **Intuition:** Rare characters should get long codes; frequent ones short
   codes. Merging the two least frequent symbols puts them deepest in the tree,
   where codes are longest.
3. **Approach:**
   - Push all leaves into a min-heap keyed by frequency.
   - Repeatedly pop the two smallest, merge them into a parent, push the parent.
   - The last remaining node is the root; left edges are `0`, right edges `1`.
4. **Solution:**
   ```cpp
   #include <bits/stdc++.h>
   using namespace std;

   struct Node {
       char ch;
       int freq;
       Node *left, *right;
       Node(char c, int f, Node* l = nullptr, Node* r = nullptr)
           : ch(c), freq(f), left(l), right(r) {}
   };
   struct Cmp {
       bool operator()(Node* a, Node* b) const { return a->freq > b->freq; }
   };

   Node* buildHuffman(const unordered_map<char,int>& freq) {
       priority_queue<Node*, vector<Node*>, Cmp> pq;
       for (const auto& [c, f] : freq) pq.push(new Node(c, f));
       while (pq.size() > 1) {
           Node* a = pq.top(); pq.pop();
           Node* b = pq.top(); pq.pop();
           pq.push(new Node('\0', a->freq + b->freq, a, b)); // internal node
       }
       return pq.top();
   }

   void buildCodes(Node* root, string code, unordered_map<char,string>& out) {
       if (!root) return;
       if (!root->left && !root->right) { out[root->ch] = code; return; }
       buildCodes(root->left,  code + "0", out);
       buildCodes(root->right, code + "1", out);
   }
   ```
5. **Complexity:** O(n log n) time, O(n) space for the tree and heap.
6. **Edge cases:** a single distinct symbol gets code `"0"` (or `"1"`); equal
   frequencies may yield tie-broken but equally optimal trees.

### Example 3 — Jump Game II

1. **Problem:** `nums[i]` is the max jump length from index `i`. Starting at index
   `0`, return the minimum number of jumps to reach `n − 1`.
2. **Intuition:** Jumping is a layered BFS: from all indices reachable in `k`
   jumps, the union of their ranges is exactly what `k + 1` jumps can reach.
3. **Approach:**
   - Track `curEnd` (the end of the current jump's window) and `farthest`.
   - Scan; update `farthest = max(farthest, i + nums[i])`.
   - When `i == curEnd`, you must jump: `jumps++`, `curEnd = farthest`.
   - Stop the scan at `n − 2` so you never count a jump past the goal.
4. **Solution:**
   ```cpp
   int jump(std::vector<int>& nums) {
       int n = nums.size(), jumps = 0, curEnd = 0, farthest = 0;
       for (int i = 0; i < n - 1; ++i) {
           farthest = std::max(farthest, i + nums[i]);
           if (i == curEnd) { ++jumps; curEnd = farthest; }
       }
       return jumps;
   }
   ```
5. **Complexity:** O(n) time, O(1) space — the scan is single-pass.
6. **Edge cases:** `n == 1` → 0 jumps; a `0` at the last position is fine; if the
   array is unreachable the loop still terminates (the problem guarantees
   reachability).

## 11. Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Maximum number of non-overlapping intervals | Easy | Activity selection |
| 2 | Merge all overlapping intervals | Medium | Interval merging |
| 3 | Minimum arrows to burst balloons | Medium | Point coverage |
| 4 | Fractional knapsack | Easy | Ratio greedy |
| 5 | Huffman coding | Medium | Heap + tree |
| 6 | Jump Game I | Medium | Farthest reach |
| 7 | Jump Game II | Medium | Implicit BFS |
| 8 | Gas station | Medium | Greedy restart |
| 9 | Minimum number of platforms | Medium | Sweep line |
| 10 | Assign cookies | Easy | Two-pointer greedy |
| 11 | Two-city scheduling | Medium | Sort by difference |
| 12 | Coin change with arbitrary denominations | Hard | Prove greedy fails |
| 13 | Task scheduler with cooldown | Hard | Frequency + heap |

## 12. Complexity Review

| Algorithm | Time | Space | Greedy key |
|-----------|------|-------|------------|
| Activity selection | O(n log n) | O(1) | earliest finish |
| Interval merging | O(n log n) | O(n) | earliest start |
| Interval point coverage | O(n log n) | O(1) | earliest finish |
| Fractional knapsack | O(n log n) | O(1) | highest ratio |
| Huffman coding | O(n log n) | O(n) | two smallest freqs |
| Coin change (canonical) | O(n log n) | O(1) | largest coin |
| Jump Game I | O(n) | O(1) | farthest reach |
| Jump Game II | O(n) | O(1) | farthest reach |
| Gas station | O(n) | O(1) | reset on negative tank |
| Minimum platforms | O(n log n) | O(1) | arrival/departure sweep |
| Assign cookies | O(n log n) | O(1) | smallest satisfying cookie |
| Two-city scheduling | O(n log n) | O(1) | smallest cost difference |

## 13. Common Mistakes

> [!WARNING]
> **Assuming greedy works when it doesn't.** Coin change with `{1, 3, 4}` and
> target `6` gives `4+1+1` (3 coins) instead of `3+3` (2 coins). Always test a
> counterexample or prove correctness.

> [!WARNING]
> **Wrong sorting key.** Activity selection must sort by **finish time**, not
> start time or duration. Sorting by start can pick a long early interval and
> block many short ones. Ratio (not raw value) is the key for fractional
> knapsack.

> [!WARNING]
> **Local optimum trap.** Greedily taking the best immediate move can strand you
> in a local optimum. If the problem has a capacity or budget that couples
> decisions (e.g. 0/1 knapsack), reach for DP instead.

> [!WARNING]
> **Forgetting to prove the greedy-choice property.** "It passes the samples" is
> not a proof. Write the exchange argument or the greedy-stays-ahead invariant.

## 14. Key Takeaways

- Greedy = commit to the best local choice and never revisit; it is a property of
  the problem, not the programmer.
- Correctness needs the **greedy-choice property** + **optimal substructure**,
  proven by an **exchange argument** or **greedy-stays-ahead**.
- The **sorting key is the whole algorithm** — pick it wrong and greedy fails.
- Greedy is typically **O(n log n)** (mostly the sort) with **O(1)** auxiliary
  space, versus DP's larger tables.
- Counterexample first, proof second: `{1,3,4}` coin change and 0/1 knapsack show
  greedy is not universal.
- Huffman coding is the flagship greedy-with-a-heap algorithm.

## 15. Further Reading

- [cp-algorithms.com — Greedy algorithms and scheduling](https://cp-algorithms.com/)
- [Wikipedia — Greedy algorithm](https://en.wikipedia.org/wiki/Greedy_algorithm)
- [Wikipedia — Huffman coding](https://en.wikipedia.org/wiki/Huffman_coding)
- CLRS, *Introduction to Algorithms*, Chapter 16 (Greedy Algorithms).
- Kleinberg & Tardos, *Algorithm Design*, Chapter 4 (Greedy Algorithms).

---

> **Next:** [Lesson 25 — Bit Manipulation](../25-bit-manipulation/README.md)
