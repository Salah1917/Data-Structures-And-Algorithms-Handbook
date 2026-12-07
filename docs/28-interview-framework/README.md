# The Interview Framework

> **Lesson 28 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — Interview problems are solved by a repeatable seven-step process:
> understand, hand-run examples, state the brute force, match the pattern from
> the constraints and keywords, optimize, code the template, test. Read the
> constraints first — they name the complexity you can afford — then let the
> keyword table and flowchart pick the pattern.

Interview problems look infinite, but they collapse into a small number of
reusable techniques. This lesson is the *process* that picks between them; the
patterns themselves are catalogued in
[Lesson 29 — The Pattern Playbook](../29-interview-pattern-playbook/README.md).

> [!TIP]
> Do not memorize 500 problems. Memorize ~20 patterns and the reasoning that
> picks between them. That is the entire game.

## Table of Contents

- [1. The Interview Problem-Solving Framework](#1-the-interview-problem-solving-framework)
- [2. Recognizing the Pattern from Constraints](#2-recognizing-the-pattern-from-constraints)
- [3. Pattern-Selection Flowchart](#3-pattern-selection-flowchart)
- [4. Communicating Complexity in an Interview](#4-communicating-complexity-in-an-interview)

---

## 1. The Interview Problem-Solving Framework

Patterns are useless without a repeatable process. Use the same seven steps every
time. The first four cost little and prevent the classic disaster: coding before
you understand the problem.

1. **Understand.** Restate the problem in your own words. Identify inputs,
   outputs, and the *real* question. Clarify ambiguity out loud: empty input?
   duplicates? negative numbers? sorted?
2. **Examples.** Work 2–3 small cases **by hand**. Include an edge case. Hand
   simulation is where hidden requirements surface.
3. **Brute force.** State the simplest correct approach and its complexity
   (`O(n²)` or `O(2ⁿ)`), even if too slow. It anchors correctness and becomes a
   reference to test against.
4. **Pattern match.** Compare the brute force and the constraints against the
   patterns in this chapter. "We need better than O(n²) and the array is sorted →
   two pointers / binary search."
5. **Optimize.** Replace the bottleneck with the pattern's data structure or
   traversal. Recompute complexity.
6. **Code.** Write the template, adapting only the problem-specific parts. Use
   clear names and keep the loop invariants visible.
7. **Test.** Trace edge cases (empty, single element, all-equal, max size),
   then reason about correctness and state final complexity.

```mermaid
flowchart TD
    A["Understand and restate"] --> B["Hand-run small examples"]
    B --> C["State brute force and its complexity"]
    C --> D{"Pattern match?"}
    D -->|Yes| E["Apply the pattern template"]
    D -->|No| F["Derive from structure / DP"]
    E --> G["Optimize to fit constraints"]
    F --> G
    G --> H["Code"]
    H --> I["Test edge, small, large"]
    I --> J{"Passes?"}
    J -->|No| B
    J -->|Yes| K["State final complexity"]
```

*Figure 1 — The seven-step framework: understand, examples, brute force, match,
optimize, code, test.*

> [!NOTE]
> In a real interview the framework is also a **communication script**. Narrating
> steps 1–4 tells the interviewer you're methodical; skipping straight to code
> signals the opposite.

## 2. Recognizing the Pattern from Constraints

Two signals give away the intended pattern almost every time: **keywords in the
statement** and the **size of `n`** in the constraints.

### 2.1 Keyword-to-pattern table

| Signal in the problem | Reach for |
|-----------------------|-----------|
| Sorted array/string, "pair that sums to target" | Two pointers |
| "Contiguous subarray / substring", "window of size k" | Sliding window |
| "Cycle", "middle of the list", "does it repeat" | Fast & slow pointers |
| "Intervals", "overlap", "meeting rooms", "merge" | Merge intervals |
| "Numbers in `1..n`", "missing/duplicate number" | Cyclic sort |
| "Reverse the list (in groups)" | In-place reversal |
| "Shortest path", "minimum steps", "level by level" | BFS |
| "All paths / permutations / combinations", "tree traversal" | DFS / backtracking |
| "Median of a stream", "balance two halves" | Two heaps |
| "k largest / smallest / most frequent" | Heap / top-K |
| "Merge k sorted lists/arrays" | K-way merge |
| "Capacity", "choose or skip", "subset sum", "ways to make" | Knapsack DP |
| "Prerequisites", "build order", "dependency" | Topological sort |
| "Next greater / smaller element", "histogram area" | Monotonic stack |
| "Range sum", "subarray sum equals k", "2D region sum" | Prefix sums |
| "Autocomplete", "prefix", "word search dictionary" | Trie |
| "Connected components", "friend circles", "Kruskal/MST" | Union-Find |
| "Spiral", "rotate image", "grid islands", "flood fill" | Matrix traversal |

### 2.2 Constraint-size cheat table

The maximum `n` in the constraints is a **budget**. A modern judge runs roughly
`10^8` simple operations per second; pick the slowest complexity that fits, then
aim to beat it.

| `n` up to | Complexity you can afford | Typical pattern |
|-----------|---------------------------|-----------------|
| `10` | `O(n!)`, `O(2ⁿ · n)` | permutations, brute force |
| `20` | `O(2ⁿ)`, `O(n · 2ⁿ)` | subsets, bitmask DP, meet-in-the-middle |
| `100` | `O(n³)` | Floyd–Warshall, interval DP |
| `1,000` | `O(n²)` | 2-D DP, nested loops |
| `10^5` | `O(n log n)` | sorting, heap, binary search, two pointers |
| `10^6` | `O(n)` or `O(n log n)` | single pass, hash map, sliding window |
| `10^9` | `O(log n)` or `O(1)` | binary search on the answer, math |

> [!TIP]
> Constraints are the biggest hint in the room. If `n ≤ 1000`, an `O(n²)` DP is
> *expected* — don't waste time chasing `O(n log n)`. If `n ≤ 10^5`, anything
> quadratic will time out before you finish typing it.

## 3. Pattern-Selection Flowchart

When two patterns could apply, walk this decision tree from the top. It encodes
the questions an experienced solver asks in order.

```mermaid
flowchart TD
    S["Read input shape and constraints"] --> A{"Sorted array or string?"}
    A -->|Yes| TP["Two pointers or binary search"]
    A -->|No| B{"Contiguous subarray or substring?"}
    B -->|Yes| SW["Sliding window or prefix sums"]
    B -->|No| C{"Tree or graph?"}
    C -->|Yes| D{"Shortest / fewest steps, level order?"}
    D -->|Yes| BFS["BFS"]
    D -->|No| DFS["DFS or backtracking"]
    C -->|No| E{"Top / smallest K, running median?"}
    E -->|Yes| HEAP["Heap, top-K, two heaps, k-way merge"]
    E -->|No| F{"Ordering or dependency constraints?"}
    F -->|Yes| TOPO["Topological sort"]
    F -->|No| G{"Next greater / smaller element?"}
    G -->|Yes| MONO["Monotonic stack"]
    G -->|No| H{"Connectivity or merging sets?"}
    H -->|Yes| UF["Union-Find"]
    H -->|No| I{"Optimal choice with overlapping subproblems?"}
    I -->|Yes| DP["Dynamic programming"]
    I -->|No| J["Bit tricks, math, or custom search"]
```

*Figure 2 — Pattern-selection decision flowchart. Follow it top-down; the first
question that matches usually names the intended pattern.*

The templates that each terminal node refers to live in
[Lesson 29 — The Pattern Playbook](../29-interview-pattern-playbook/README.md).

## 4. Communicating Complexity in an Interview

Stating complexity well is a scored skill, not an afterthought. A complete answer
has four parts:

1. **Define your variables.** "Let `n` be the number of elements and `k` the
   window size." Never use a symbol you haven't defined.
2. **Name the dominant term and *why*.** "Sorting is `O(n log n)` and the single
   pass is `O(n)`, so the total is `O(n log n)`." This shows reasoning, not recall.
3. **State the case.** Say whether it's average or worst. "`O(n)` average,
   `O(n²)` worst if every key collides."
4. **State space explicitly.** "`O(k)` extra space for the heap; recursion adds
   `O(n)` stack depth."

A model sentence:

> "This runs in **`O(n log n)`** time: `O(n log n)` to sort, then one `O(n)`
> linear pass that dominates nothing larger. Space is **`O(k)`** for the heap,
> where `k` is the requested count — independent of `n`."

Then close the loop: **name the trade-off or the better bound.** "We could reach
`O(n)` average with quickselect, but that degrades to `O(n²)` worst case, so the
heap keeps a guaranteed `O(n log n)`." This is what separates a strong candidate
from a correct one.

> [!TIP]
> If you can't derive the exact complexity under pressure, bound it honestly:
> "This is at least `O(n)`, at most `O(n²)`, and I believe the tighter bound is
> `O(n log n)` because …". Recruiters reward sound reasoning over confident
> guesses.

---

> **Next:** [Practice — The Interview Framework](practice.md)
