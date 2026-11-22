# Backtracking

> **Lesson 21 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — Backtracking is a systematic depth-first search over a tree of
> decisions. At each node you **choose** a candidate, **explore** the subtree it
> leads to, then **un-choose** (undo) it to try the next candidate. Pruning
> invalid or hopeless branches early is what makes it practical.

## Table of Contents

- [1. Intuition](#1-intuition)
- [2. Visual Model](#2-visual-model)
- [3. Formal Definition](#3-formal-definition)
- [4. The Generic Template](#4-the-generic-template)
- [5. Classic Problems (C++)](#5-classic-problems-c)
- [6. Complexity Analysis](#6-complexity-analysis)
- [7. Pruning and Optimization](#7-pruning-and-optimization)

---

## 1. Intuition

Picture walking through a maze. At every junction you pick a corridor and follow
it. If it dead-ends, you **walk back** to the last junction and take a different
corridor. You never restart from the entrance — you only undo the *last*
decision and try the next. That single habit — **advance, and undo on failure** —
is the whole of backtracking.

Formally, backtracking is a **depth-first search (DFS) over a decision tree**:

- Each **node** is a *partial solution* built from the choices so far.
- Each **edge** is one *choice* (include this element, place a queen here, put
  digit `7` in this cell, ...).
- **Leaves** are complete solutions or dead ends.

Because the tree grows exponentially, the magic is not exploring it faster — it
is **never entering** branches that cannot lead to a solution. That technique is
called **pruning**.

> [!NOTE]
> If you are comfortable with recursion from
> [Lesson 03 — Recursion](../03-recursion/README.md),
> you already have every tool backtracking needs. This chapter is mostly about
> *how to structure* that recursion.

## 2. Visual Model

Generating all subsets of `[1, 2, 3]`: each element poses one binary decision —
**include or exclude**. The tree has `2³ = 8` leaves, one per subset.

```mermaid
flowchart TD
    R["start: {}"]
    R -->|"include 1"| A["{1}"]
    R -->|"exclude 1"| B["{}"]
    A -->|"include 2"| A1["{1,2}"]
    A -->|"exclude 2"| A2["{1}"]
    B -->|"include 2"| B1["{2}"]
    B -->|"exclude 2"| B2["{}"]
    A1 -->|"include 3"| A1a["{1,2,3}"]
    A1 -->|"exclude 3"| A1b["{1,2}"]
    A2 -->|"include 3"| A2a["{1,3}"]
    A2 -->|"exclude 3"| A2b["{1}"]
    B1 -->|"include 3"| B1a["{2,3}"]
    B1 -->|"exclude 3"| B1b["{2}"]
    B2 -->|"include 3"| B2a["{3}"]
    B2 -->|"exclude 3"| B2b["{}"]
```

*Figure 1 — The decision tree for the subsets of [1, 2, 3]; each root-to-leaf path is one subset.*

Every backtracking algorithm is a walk over such a tree: the recursive call
**descends** one edge; returning **ascends** and undoes it. The call stack *is*
the path from root to current node, so a single choice gets pushed, explored,
and popped:

```mermaid
sequenceDiagram
    participant S as "call stack"
    S->>S: "apply(choice)  // push"
    Note over S: "descend: recurse into children"
    S->>S: "undo(choice)   // pop"
    Note over S: "try the next sibling choice"
```

*Figure 2 — The three-phase heartbeat of every backtracking step: choose, explore, un-choose.*

Backtracking is the right choice when you must **enumerate or search** a space
with *no* guarantee that a local decision is safe:

```mermaid
flowchart TD
    Q1{"Overlapping subproblems<br/>that repeat?"}
    Q1 -->|"Yes"| DP["Dynamic Programming<br/>reuse answers (ch 14)"]
    Q1 -->|"No"| Q2{"Is a greedy choice<br/>provably optimal?"}
    Q2 -->|"Yes"| G["Greedy<br/>commit once (ch 15)"]
    Q2 -->|"No"| BT["Backtracking<br/>try, undo, retry"]
```

*Figure 3 — Choosing between backtracking, dynamic programming, and greedy search.*

## 3. Formal Definition

A backtracking algorithm is defined by four ingredients:

| Ingredient | Meaning | Example (N-Queens) |
|------------|---------|--------------------|
| **State** | The partial solution built so far | Rows `0..r-1` already filled |
| **Choices** | The candidate extensions from the state | Columns `0..n-1` for row `r` |
| **Constraint** | A predicate that rejects illegal choices | No two queens share column/diagonal |
| **Goal** | The test for a complete solution | All `n` rows filled |

The algorithm is:

1. If the state satisfies the **goal**, record it (and return, or keep searching).
2. Otherwise, for each **choice**: if it violates a **constraint**, skip it
   (**prune**); else **apply** it, recurse, then **undo** it.

**Termination** is guaranteed whenever the decision tree is finite: each
recursive call strictly extends a partial solution, and partial solutions are
bounded by the problem size.

> [!NOTE]
> A **dead end** is a partial solution that is neither a goal nor extendable.
> Backtracking simply returns; the parent tries its next choice — exactly the
> "walk back to the last junction" from the maze analogy.

## 4. The Generic Template

Nearly every backtracking solution specializes this skeleton.

```cpp
// Generic backtracking template.
void backtrack(State& state, int depth) {
    if (isGoal(state)) {              // 1. GOAL: a complete solution
        record(state);
        return;                       //    (omit `return` to keep enumerating)
    }
    for (const Choice& c : candidates(state, depth)) {
        if (!isValid(state, c))       // 2. CONSTRAINT: prune infeasible branches
            continue;
        apply(state, c);              // 3. CHOOSE
        backtrack(state, depth + 1);  // 4. EXPLORE
        undo(state, c);               // 5. UN-CHOOSE (restore state)
    }
}
```

The five labelled lines are the entire pattern. Problems differ only in
`candidates`, `isValid`, `apply`, `undo`, and `isGoal`.

> [!TIP]
> Keep `apply` and `undo` **exact mirror images**. If `apply` sets three fields
> and pushes to a vector, `undo` must reset those fields and pop the vector. Any
> asymmetry is a subtle correctness bug.

## 5. Classic Problems (C++)

Each snippet compiles under C++17 using only the standard library.

### 5.1 Subsets (power set)

Every element is included or excluded; we record the subset at *every* node.

```cpp
#include <vector>
std::vector<std::vector<int>> subsets(const std::vector<int>& nums) {
    std::vector<std::vector<int>> out;
    std::vector<int> current;
    auto explore = [&](auto&& self, int start) -> void {
        out.push_back(current);                 // record the partial solution
        for (int i = start; i < (int)nums.size(); ++i) {
            current.push_back(nums[i]);         // choose
            self(self, i + 1);                  // explore
            current.pop_back();                 // un-choose
        }
    };
    explore(explore, 0);
    return out;
}
```

### 5.2 Permutations (distinct elements)

A `used` array marks elements already placed; at each depth we pick any unused one.

```cpp
#include <vector>
std::vector<std::vector<int>> permute(const std::vector<int>& nums) {
    std::vector<std::vector<int>> out;
    std::vector<int> current;
    std::vector<bool> used(nums.size(), false);
    auto explore = [&](auto&& self) -> void {
        if (current.size() == nums.size()) {    // goal: full arrangement
            out.push_back(current);
            return;
        }
        for (int i = 0; i < (int)nums.size(); ++i) {
            if (used[i]) continue;              // constraint: no repeats
            used[i] = true;                     // choose
            current.push_back(nums[i]);
            self(self);                         // explore
            current.pop_back();                 // un-choose
            used[i] = false;
        }
    };
    explore(explore);
    return out;
}
```

### 5.3 Permutations with duplicates (sort + skip)

Sorting first lets us skip a value tried twice **at the same level**.

```cpp
#include <algorithm>
#include <vector>
std::vector<std::vector<int>> permuteUnique(std::vector<int> nums) {
    std::sort(nums.begin(), nums.end());        // group equal values together
    std::vector<std::vector<int>> out;
    std::vector<int> current;
    std::vector<bool> used(nums.size(), false);
    auto explore = [&](auto&& self) -> void {
        if (current.size() == nums.size()) { out.push_back(current); return; }
        for (int i = 0; i < (int)nums.size(); ++i) {
            if (used[i]) continue;
            // Skip a duplicate whose twin is still unused at this level; the
            // twin generates the identical subtree.
            if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) continue;
            used[i] = true;
            current.push_back(nums[i]);
            self(self);
            current.pop_back();
            used[i] = false;
        }
    };
    explore(explore);
    return out;
}
```

> [!WARNING]
> The skip rule needs the array **sorted**, and the check is
> `nums[i] == nums[i-1] && !used[i-1]` — *not* just equality. Without the
> `!used[i-1]` guard you would also prune legitimate permutations.

### 5.4 Combinations and combination sum

```cpp
#include <algorithm>
#include <vector>
// All k-element combinations from 1..n.
std::vector<std::vector<int>> combine(int n, int k) {
    std::vector<std::vector<int>> out;
    std::vector<int> current;
    auto explore = [&](auto&& self, int start) -> void {
        if ((int)current.size() == k) { out.push_back(current); return; }
        // Prune: not enough numbers left to reach size k.
        for (int i = start; i <= n - (k - (int)current.size()) + 1; ++i) {
            current.push_back(i);               // choose
            self(self, i + 1);                  // explore
            current.pop_back();                 // un-choose
        }
    };
    explore(explore, 1);
    return out;
}
// Distinct combinations (candidates reusable) summing to `target`.
std::vector<std::vector<int>> combinationSum(const std::vector<int>& candidates,
                                             int target) {
    std::vector<std::vector<int>> out;
    std::vector<int> current;
    auto explore = [&](auto&& self, int start, int remaining) -> void {
        if (remaining == 0) { out.push_back(current); return; }
        for (int i = start; i < (int)candidates.size(); ++i) {
            if (candidates[i] > remaining) break;      // prune: values only grow
            current.push_back(candidates[i]);          // choose
            self(self, i, remaining - candidates[i]);  // i (not i+1): reuse
            current.pop_back();                        // un-choose
        }
    };
    explore(explore, 0, target);
    return out;
}
```

### 5.5 N-Queens

We fill one row per recursive level and reject any occupied column or diagonal.

```cpp
#include <string>
#include <vector>
class NQueens {
public:
    std::vector<std::vector<std::string>> solve(int n) {
        std::vector<std::vector<std::string>> sols;
        std::vector<std::string> board(n, std::string(n, '.'));
        std::vector<bool> col(n, false), diag(2 * n - 1, false),
                          anti(2 * n - 1, false);
        place(0, n, board, col, diag, anti, sols);
        return sols;
    }
private:
    void place(int row, int n, std::vector<std::string>& board,
               std::vector<bool>& col, std::vector<bool>& diag,
               std::vector<bool>& anti,
               std::vector<std::vector<std::string>>& sols) {
        if (row == n) { sols.push_back(board); return; }   // goal
        for (int c = 0; c < n; ++c) {
            int d1 = row + c, d2 = row - c + n - 1;        // diagonals
            if (col[c] || diag[d1] || anti[d2]) continue;  // attacked -> prune
            board[row][c] = 'Q';                           // choose
            col[c] = diag[d1] = anti[d2] = true;
            place(row + 1, n, board, col, diag, anti, sols); // explore
            board[row][c] = '.';                           // un-choose
            col[c] = diag[d1] = anti[d2] = false;
        }
    }
};
```

```mermaid
flowchart TB
    subgraph R0["row 0"]
        direction LR
        A0["."] --- A1["Q"] --- A2["X"] --- A3["X"]
    end
    subgraph R1["row 1"]
        direction LR
        B0["X"] --- B1["X"] --- B2["X"] --- B3["."]
    end
    subgraph R2["row 2"]
        direction LR
        C0["."] --- C1["X"] --- C2["."] --- C3["X"]
    end
    subgraph R3["row 3"]
        direction LR
        D0["."] --- D1["X"] --- D2["."] --- D3["."]
    end
    R0 --> R1 --> R2 --> R3
```

*Figure 4 — A queen at row 0, col 1 attacks every `X` square (its row, column, both diagonals); only the `.` squares remain candidates.*

### 5.6 Sudoku solver

Scan cells in order; each empty cell tries digits allowed by its row, column,
and 3×3 box.

```cpp
#include <string>
#include <vector>
class SudokuSolver {
public:
    bool solve(std::vector<std::string>& board) { return backtrack(board, 0); }
private:
    bool allowed(const std::vector<std::string>& b, int r, int c, char d) {
        for (int i = 0; i < 9; ++i) {
            if (b[r][i] == d) return false;                    // row
            if (b[i][c] == d) return false;                    // column
            if (b[3 * (r / 3) + i / 3][3 * (c / 3) + i % 3] == d)
                return false;                                  // 3x3 box
        }
        return true;
    }
    bool backtrack(std::vector<std::string>& b, int pos) {
        if (pos == 81) return true;                            // goal: solved
        int r = pos / 9, c = pos % 9;
        if (b[r][c] != '.') return backtrack(b, pos + 1);      // fixed cell
        for (char d = '1'; d <= '9'; ++d) {
            if (!allowed(b, r, c, d)) continue;                // prune
            b[r][c] = d;                                       // choose
            if (backtrack(b, pos + 1)) return true;            // explore
            b[r][c] = '.';                                     // un-choose
        }
        return false;                                          // dead end
    }
};
```

```mermaid
flowchart TD
    Cell["empty cell (r,c)"] --> Row["row r used digits"]
    Cell --> Col["column c used digits"]
    Cell --> Box["3x3 box used digits"]
    Row --> Cand["candidates = 1..9 minus used"]
    Col --> Cand
    Box --> Cand
    Cand --> Try["try each candidate digit"]
    Try -->|"no candidate works"| Back["backtrack to previous cell"]
```

*Figure 5 — Constraint propagation: a cell's candidates are exactly the digits left by its row, column, and box; if none work, we backtrack.*

### 5.7 Word search (grid DFS)

Move to adjacent cells without reusing a cell on the current path.

```cpp
#include <string>
#include <vector>
class WordSearch {
public:
    bool exist(std::vector<std::vector<char>>& board, const std::string& word) {
        for (int r = 0; r < (int)board.size(); ++r)
            for (int c = 0; c < (int)board[0].size(); ++c)
                if (dfs(board, word, r, c, 0)) return true;
        return false;
    }
private:
    bool dfs(std::vector<std::vector<char>>& b, const std::string& w,
             int r, int c, int k) {
        if (k == (int)w.size()) return true;                   // goal: matched
        if (r < 0 || r >= (int)b.size() || c < 0 || c >= (int)b[0].size())
            return false;                                      // off the grid
        if (b[r][c] != w[k]) return false;                     // mismatch -> prune
        char saved = b[r][c];
        b[r][c] = '#';                                         // choose: mark used
        bool found = dfs(b, w, r + 1, c, k + 1) ||
                     dfs(b, w, r - 1, c, k + 1) ||
                     dfs(b, w, r, c + 1, k + 1) ||
                     dfs(b, w, r, c - 1, k + 1);               // explore
        b[r][c] = saved;                                       // un-choose
        return found;
    }
};
```

### 5.8 Palindrome partitioning

Try every prefix; non-palindromic prefixes are pruned before recursing.

```cpp
#include <string>
#include <vector>
class PalindromePartition {
public:
    std::vector<std::vector<std::string>> partition(const std::string& s) {
        std::vector<std::vector<std::string>> out;
        std::vector<std::string> current;
        explore(s, 0, current, out);
        return out;
    }
private:
    bool isPalindrome(const std::string& s, int i, int j) {
        while (i < j)
            if (s[i++] != s[j--]) return false;
        return true;
    }
    void explore(const std::string& s, int start,
                 std::vector<std::string>& current,
                 std::vector<std::vector<std::string>>& out) {
        if (start == (int)s.size()) { out.push_back(current); return; } // goal
        for (int end = start; end < (int)s.size(); ++end) {
            if (!isPalindrome(s, start, end)) continue;        // prune
            current.push_back(s.substr(start, end - start + 1)); // choose
            explore(s, end + 1, current, out);                 // explore
            current.pop_back();                                // un-choose
        }
    }
};
```

### 5.9 Rat in a maze

A rat at `(0,0)` reaches `(n-1,n-1)` through cells marked `1`, restoring visited
cells afterwards.

```cpp
#include <string>
#include <vector>
class RatInMaze {
public:
    std::vector<std::string> solve(std::vector<std::vector<int>>& maze) {
        std::vector<std::string> paths;
        int n = (int)maze.size();
        if (n == 0 || maze[0][0] == 0) return paths;   // no route possible
        std::string path;
        dfs(maze, 0, 0, path, paths);
        return paths;
    }
private:
    void dfs(std::vector<std::vector<int>>& m, int r, int c,
             std::string& path, std::vector<std::string>& out) {
        int n = (int)m.size();
        if (r == n - 1 && c == n - 1) { out.push_back(path); return; } // goal
        const int dr[] = {1, 0, 0, -1}, dc[] = {0, -1, 1, 0};
        const char step[] = {'D', 'L', 'R', 'U'};
        for (int k = 0; k < 4; ++k) {
            int nr = r + dr[k], nc = c + dc[k];
            if (nr < 0 || nr >= n || nc < 0 || nc >= n) continue;
            if (m[nr][nc] != 1) continue;              // blocked or visited
            m[nr][nc] = 0;                             // choose: mark visited
            path.push_back(step[k]);
            dfs(m, nr, nc, path, out);                 // explore
            path.pop_back();                           // un-choose
            m[nr][nc] = 1;
        }
    }
};
```

### 5.10 Generate valid parentheses

Two counters enforce validity: open while `open < n`, close while `close < open`.

```cpp
#include <string>
#include <vector>
class GenerateParentheses {
public:
    std::vector<std::string> generate(int n) {
        std::vector<std::string> out;
        std::string current;
        explore(n, 0, 0, current, out);
        return out;
    }
private:
    void explore(int n, int open, int close,
                 std::string& current, std::vector<std::string>& out) {
        if ((int)current.size() == 2 * n) { out.push_back(current); return; }
        if (open < n) {                            // can still open one
            current.push_back('(');                // choose
            explore(n, open + 1, close, current, out);
            current.pop_back();                    // un-choose
        }
        if (close < open) {                        // may close only if balanced
            current.push_back(')');                // choose
            explore(n, open, close + 1, current, out);
            current.pop_back();                    // un-choose
        }
    }
};
```

### 5.11 A C# illustration

The same shape in C# — `List<T>` has amortized O(1) end-add/remove, mirroring
`std::vector`:

```csharp
// C# alternative: power set via backtracking.
List<List<int>> Subsets(int[] nums)
{
    var result = new List<List<int>>();
    var current = new List<int>();
    void Explore(int start)
    {
        result.Add(new List<int>(current));      // snapshot
        for (int i = start; i < nums.Length; i++)
        {
            current.Add(nums[i]);                // choose
            Explore(i + 1);                      // explore
            current.RemoveAt(current.Count - 1); // un-choose
        }
    }
    Explore(0);
    return result;
}
```

## 6. Complexity Analysis

Backtracking cost is **output-sensitive**: it depends on how many tree nodes are
visited. Two quantities govern it: the **branching factor** `b` (choices per
node) and the **depth** `d` (choices in a solution).

- **Worst case** (effective pruning ignored): about `b^d` leaves → `O(b^d)`.
  Permutations (`b = n`, `d = n`) → `O(n!)`; subsets (`b = 2`, `d = n`) → `O(2ⁿ)`.
- **With pruning** the bound tightens to the number of *valid* states. For
  N-Queens the explored-node count is far below `n^n`, making search feasible up
  to about `n ≈ 25`.
- **Auxiliary space** is `O(d)` for the recursion stack plus the state it carries
  (e.g. `O(k)` for a length-`k` partial permutation).

| Problem | Time | Space | Notes |
|---------|------|-------|-------|
| Subsets | O(n · 2ⁿ) | O(n) | `2ⁿ` subsets; each copied in O(n) |
| Permutations (distinct) | O(n · n!) | O(n) | `n!` leaves; O(n) copy each |
| Permutations (duplicates) | O(n · n!) | O(n) | same worst case after sort |
| Combinations C(n, k) | O(k · C(n,k)) | O(k) | pruned by remaining-size bound |
| Combination sum | output-sensitive | O(target) | reuse allowed; prune when `cand > remaining` |
| N-Queens | O(n!) worst | O(n) | pruning cuts the vast majority |
| Sudoku | O(9^m) worst (`m` blanks) | O(m) | constraint check prunes most |
| Word search | O(m · n · 4^L) | O(L) | grid `m × n`, word length `L` |
| Palindrome partitioning | O(n · 2ⁿ) worst | O(n) | 2ⁿ partitions, O(n) to test/copy |
| Rat in a maze | O(4^(n²)) worst | O(n²) | 4 moves per cell |
| Valid parentheses | O(Cₙ · n) | O(n) | Cₙ Catalan number of results |

> [!NOTE]
> The `n ·` factors for subsets and permutations come from **copying** each
> solution into the output. Counting solutions instead of storing them removes
> those factors, leaving cost proportional to visited nodes.

## 7. Pruning and Optimization

Pruning is the difference between a toy and a real algorithm; four techniques
cover the common cases.

### 7.1 Feasibility checks

Reject a choice the moment it violates a constraint, before recursing. N-Queens
checks column and diagonals in O(1) via offset arrays; Sudoku checks row/col/box.

```mermaid
flowchart TD
    Root["root state"] --> V1["try choice A"]
    Root --> V2["try choice B"]
    Root --> V3["try choice C"]
    V3 -. "constraint violated" .-> Pruned["PRUNED<br/>whole subtree skipped"]
    V1 --> V1a["feasible"]
    V2 --> V2a["feasible"]
    Pruned -.-> X["never explored"]
```

*Figure 6 — A feasibility check prunes choice C's entire subtree before a single node inside it is visited.*

### 7.2 Ordering heuristics

Trying the most-constrained choice first finds solutions (or fails) sooner.
Sudoku's **MRV** heuristic (Minimum Remaining Values) picks the cell with fewest
candidates and prunes hardest.

### 7.3 Bound pruning

For optimization, keep a running best and abandon any branch whose optimistic
bound cannot beat it (**branch and bound**). Combination sum's
`candidates[i] > remaining` test discards a whole suffix at once because sorted
values only grow.

### 7.4 Duplicate elimination (memo on states)

Identical values produce identical subtrees. **Sort and skip** with
`nums[i] == nums[i-1] && !used[i-1]` removes them without a hash set. When
*different* paths reach the **same state**, memoize on that state — the
memoization half of [Lesson 22 — Dynamic Programming Foundations](../22-dynamic-programming-foundations/README.md).
Only memoize when states genuinely repeat; otherwise it is pure overhead.

### 7.5 Bitmask subsets (teaser)

For subset problems, an integer mask enumerates all `2ⁿ` subsets directly — see
[Lesson 25 — Bit Manipulation](../25-bit-manipulation/README.md):

```cpp
for (int mask = 0; mask < (1 << n); ++mask)
    for (int i = 0; i < n; ++i)
        if (mask & (1 << i)) { /* element i is in this subset */ }
```

> [!TIP]
> To check whether pruning helps, compare how often `record()` runs against how
> many nodes you touched. If they are close, pruning works; if node count dwarfs
> solution count, look for a stronger constraint.

---

> **Next:** [Practice — Backtracking](practice.md)
