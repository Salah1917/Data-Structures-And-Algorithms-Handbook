# Backtracking — Practice

> **Lesson 21 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [8. Guided Exercises](#8-guided-exercises)
- [9. Warm-Up Questions](#9-warm-up-questions)
- [10. Common Mistakes](#10-common-mistakes)
- [11. Complexity Review](#11-complexity-review)
- [12. Key Takeaways](#12-key-takeaways)
- [13. Practice Problems](#13-practice-problems)
- [14. Further Reading](#14-further-reading)

---

## 8. Guided Exercises

### Example 1 — Subsets and permutations

1. **Problem:** Given distinct integers `nums`, return (a) all subsets and
   (b) all permutations.
2. **Intuition:** Both are walks over a decision tree. Subsets decide "*is this
   element in?*"; permutations decide "*which unused element is next?*".
3. **Approach:** Subsets recurse with a `start` index and record at every node;
   permutations use a `used` mask and record only at full depth.
4. **Solution:**
   ```cpp
   #include <vector>
   std::vector<std::vector<int>> subsets(const std::vector<int>& nums) {
       std::vector<std::vector<int>> out; std::vector<int> cur;
       auto go = [&](auto&& self, int start) -> void {
           out.push_back(cur);
           for (int i = start; i < (int)nums.size(); ++i) {
               cur.push_back(nums[i]); self(self, i + 1); cur.pop_back();
           }
       };
       go(go, 0); return out;
   }
   std::vector<std::vector<int>> permute(const std::vector<int>& nums) {
       std::vector<std::vector<int>> out; std::vector<int> cur;
       std::vector<bool> used(nums.size(), false);
       auto go = [&](auto&& self) -> void {
           if (cur.size() == nums.size()) { out.push_back(cur); return; }
           for (int i = 0; i < (int)nums.size(); ++i) {
               if (used[i]) continue;
               used[i] = true; cur.push_back(nums[i]); self(self);
               cur.pop_back(); used[i] = false;
           }
       };
       go(go); return out;
   }
   ```
5. **Complexity:** Subsets `O(n · 2ⁿ)` time, `O(n)` stack; permutations
   `O(n · n!)` time, `O(n)` stack.
6. **Edge cases:** Empty input → subsets `[[]]`, permutations `[]` (no leaf
   reaches full depth). Single element → `[{}, {x}]` and `[[x]]`.

### Example 2 — N-Queens

1. **Problem:** Return every placement of `n` non-attacking queens on an
   `n × n` board.
2. **Intuition:** Place queens one row at a time; once a row is fixed, only the
   next row remains — recursion mirrors the board.
3. **Approach:** Track columns and both diagonals with boolean arrays; recurse on
   the next row only for unattacked columns and undo marks on return.
4. **Solution:** see `NQueens` in [Section 5.5](#55-n-queens); the key lines are
   the diagonal offsets `d1 = row + c` and `d2 = row - c + n - 1`.
5. **Complexity:** Worst case `O(n!)`; pruning makes the visited-node count far
   smaller. Space `O(n)` for recursion plus the board per solution.
6. **Edge cases:** `n = 1` → one solution; `n = 2`, `n = 3` → none (no safe
   column is ever found). The code assumes `n ≥ 1`.

### Example 3 — Combination sum

1. **Problem:** Given distinct candidates and a `target`, return all combinations
   (candidates reusable) summing to `target`.
2. **Intuition:** Pick a candidate and subtract it from the target. Reaching zero
   yields a valid combination; going negative is a dead branch.
3. **Approach:** Sort candidates, recurse with the *same* index `i` to allow
   reuse, and `break` once `candidates[i] > remaining` (a sorted suffix all
   overshoots).
4. **Solution:**
   ```cpp
   #include <algorithm>
   #include <vector>
   std::vector<std::vector<int>> combinationSum(std::vector<int> candidates,
                                                int target) {
       std::sort(candidates.begin(), candidates.end());
       std::vector<std::vector<int>> out; std::vector<int> cur;
       auto go = [&](auto&& self, int start, int remaining) -> void {
           if (remaining == 0) { out.push_back(cur); return; }
           for (int i = start; i < (int)candidates.size(); ++i) {
               if (candidates[i] > remaining) break;   // prune the suffix
               cur.push_back(candidates[i]);
               self(self, i, remaining - candidates[i]);
               cur.pop_back();
           }
       };
       go(go, 0, target); return out;
   }
   ```
5. **Complexity:** Output-sensitive; depth bounded by
   `O(target / min_candidate)`. Auxiliary space `O(target / min)`.
6. **Edge cases:** No candidates or `target < 0` → empty; `target = 0` → one
   empty combination; a candidate equal to `target` yields a singleton.

## 9. Warm-Up Questions

Answer these from memory before checking the explanation.

- **Q.** What is backtracking, in one sentence? **A.** A depth-first search over
  a decision tree that chooses a candidate, recurses, then undoes the choice;
  pruning skips branches that cannot lead to a solution.
- **Q.** When is backtracking preferable to dynamic programming? **A.** When
  subproblems do **not** overlap (a tree, not a DAG) and you must enumerate or
  search all possibilities; see
  [Lesson 22](../22-dynamic-programming-foundations/README.md).
- **Q.** How do you remove duplicates from permutations? **A.** Sort the input,
  then at each level skip a value equal to its predecessor when the predecessor
  is still unused.
- **Q.** What is the complexity of generating all subsets? **A.** `O(2ⁿ)` nodes;
  `O(n · 2ⁿ)` if you copy each subset into the output.
- **Q.** Why does N-Queens not run in `O(n^n)` in practice? **A.** Column and
  diagonal checks prune invalid partial boards immediately, so few nodes survive.
- **Q.** When does memoization help a backtracking search? **A.** Only when the
  *same state* recurs via different paths; key the memo on the state. Without
  overlap it adds cost and no benefit.

## 10. Common Mistakes

> [!WARNING]
> **Mistake 1 — Forgetting to un-choose (undo) state.** A missing `pop_back` /
> `false` / `'.'` leaks state into sibling branches and quietly corrupts the
> whole search. Write `apply` and `undo` as mirror images.

> [!WARNING]
> **Mistake 2 — Duplicates without sorting and skipping.** Feeding repeated
> values into the plain permutation/subsets template emits duplicates. Sort
> first, then break ties with `nums[i] == nums[i-1] && !used[i-1]`.

> [!WARNING]
> **Mistake 3 — Exponential blowup without pruning.** No constraint checks means
> plain brute force. Add feasibility checks, bound checks, and ordering
> heuristics — otherwise the tree explodes as `b^d`.

> [!WARNING]
> **Mistake 4 — Not restoring visited markers.** In grid DFS (word search, rat
> in a maze) reset the cell after the recursive call, or later paths see a
> permanently blocked cell.

> [!WARNING]
> **Mistake 5 — Confusing "record at leaves" with "record at every node".**
> Subsets record at *every* node; permutations only at the goal.

## 11. Complexity Review

| Problem | Time | Space | Pruning lever |
|---------|------|-------|---------------|
| Subsets | O(2ⁿ) nodes, O(n·2ⁿ) with copies | O(n) | none needed |
| Permutations (distinct) | O(n!) | O(n) | `used` array |
| Permutations (duplicates) | O(n!) | O(n) | sort + skip twins |
| Combinations C(n,k) | O(k·C(n,k)) | O(k) | remaining-size bound |
| Combination sum | output-sensitive | O(target) | sorted `break` |
| N-Queens | O(n!) worst | O(n) | column + diagonal sets |
| Sudoku | O(9^m) worst | O(m) | row/col/box + MRV |
| Word search | O(m·n·4^L) | O(L) | prefix mismatch |
| Palindrome partitioning | O(n·2ⁿ) worst | O(n) | palindrome test |
| Rat in a maze | O(4^(n²)) worst | O(n²) | wall/visited |
| Valid parentheses | O(Cₙ·n) | O(n) | `open`/`close` counters |

## 12. Key Takeaways

- Backtracking is **DFS over a decision tree**: choose → explore → un-choose.
- Every solution specifies four things: **state**, **choices**, **constraints**,
  **goal**.
- The call stack holds the path; matched `apply`/`undo` pairs restore state.
- **Pruning** — feasibility checks, ordering heuristics, and bounds — makes
  exponential search tractable.
- **Sort and skip** removes duplicates without a hash set.
- Complexity is **output-sensitive**: roughly `branching^depth`, tightened by
  pruning.
- Use backtracking when subproblems do **not** overlap; DP when they do; greedy
  when a local choice is provably safe.

## 13. Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Generate all subsets (power set) | Easy | include/exclude tree |
| 2 | Generate all permutations | Easy | `used` array |
| 3 | Letter combinations of a phone number | Medium | cartesian product DFS |
| 4 | Combination sum I / II | Medium | reuse vs skip duplicates |
| 5 | Palindrome partitioning | Medium | prefix pruning |
| 6 | Word search | Medium | grid DFS + mark/restore |
| 7 | Generate valid parentheses | Medium | counter-based pruning |
| 8 | N-Queens | Hard | constraint sets + pruning |
| 9 | Sudoku solver | Hard | constraint propagation |
| 10 | Rat in a maze (all paths) | Hard | visited + ordered moves |
| 11 | Restore IP addresses | Hard | segment validity pruning |
| 12 | Word break II | Hard | memo on suffix states |

## 14. Further Reading

- [cp-algorithms.com](https://cp-algorithms.com/) — generating subsets and
  combinations.
- [Wikipedia — Backtracking](https://en.wikipedia.org/wiki/Backtracking)
- [Wikipedia — Eight queens puzzle](https://en.wikipedia.org/wiki/Eight_queens_puzzle)
- CLRS, *Introduction to Algorithms*, Section 34.5 (vertex cover) and the
  exhaustive-search exercises.
- Sedgewick & Wayne, *Algorithms*, Section 2.4 (backtracking exploration).
- [Lesson 03 — Recursion](../03-recursion/README.md)
- [Lesson 22 — Dynamic Programming Foundations](../22-dynamic-programming-foundations/README.md)
- [Lesson 25 — Bit Manipulation](../25-bit-manipulation/README.md)

---

> **Next:** [Lesson 22 — Dynamic Programming Foundations](../22-dynamic-programming-foundations/README.md)
