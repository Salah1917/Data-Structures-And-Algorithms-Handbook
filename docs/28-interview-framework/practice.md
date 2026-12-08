# The Interview Framework — Practice

> **Lesson 28 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [1. Warm-up Questions](#1-warm-up-questions)
- [2. Guided Exercises](#2-guided-exercises)
- [3. Practice Problems](#3-practice-problems)
- [4. Complexity Review](#4-complexity-review)
- [5. Common Mistakes](#5-common-mistakes)
- [6. Key Takeaways](#6-key-takeaways)

---

## 1. Warm-up Questions

Answer from memory, then check against the explanation.

- **Q.** What are the seven steps of the framework, in order?
  **A.** Understand, examples (hand-run), brute force, pattern match, optimize,
  code, test.
- **Q.** Why state the brute force before optimizing?
  **A.** It anchors correctness, gives you a reference to test against, and its
  complexity plus the constraints is exactly what step 4 (pattern match) compares.
- **Q.** `n ≤ 20` in the constraints — what complexity classes are affordable?
  **A.** `O(2ⁿ)` and `O(n · 2ⁿ)` — subsets, bitmask DP, meet-in-the-middle.
- **Q.** Which pattern does each signal point to: "contiguous subarray",
  "next greater element", "prerequisites", "k largest"?
  **A.** Sliding window, monotonic stack, topological sort, heap / top-K.
- **Q.** What are the four parts of a complete complexity statement?
  **A.** Define your variables; name the dominant term and why; state the case
  (average vs. worst); state space explicitly.

## 2. Guided Exercises

### Exercise 1 — Constraint budget drill

For each budget, name the slowest complexity that still fits, then one pattern
that delivers it (use the [constraint-size table](README.md#22-constraint-size-cheat-table)):

1. `n ≤ 10` → `O(n!)` / `O(2ⁿ · n)` — permutations, brute force.
2. `n ≤ 100` → `O(n³)` — Floyd–Warshall, interval DP.
3. `n ≤ 1,000` → `O(n²)` — 2-D DP, nested loops.
4. `n ≤ 10^5` → `O(n log n)` — sorting, heap, binary search, two pointers.
5. `n ≤ 10^9` → `O(log n)` or `O(1)` — binary search on the answer, math.

### Exercise 2 — Keyword-to-pattern flashcards

Cover the right-hand column of the [keyword table](README.md#21-keyword-to-pattern-table)
and self-test. Then verify:

1. "Meeting rooms, overlapping intervals" → merge intervals.
2. "Minimum number of steps in a grid" → BFS.
3. "Median of a stream" → two heaps.
4. "Can all courses be finished? prerequisites" → topological sort.
5. "Count subarrays whose sum equals k" → prefix sums (+ hash map).
6. "Connected components / friend circles" → Union-Find.

### Exercise 3 — Run the seven steps on Merge Intervals

1. **Understand.** Input: `[start, end]` intervals; output: the merged list with
   no overlaps left.
2. **Examples.** Hand-run `[[1,3],[2,6],[8,10]]` → `[[1,6],[8,10]]`; also try
   touching intervals `[[1,4],[4,5]]`.
3. **Brute force.** Compare every pair of intervals and merge when they overlap;
   `O(n²)`.
4. **Pattern match.** The keyword table maps "intervals / overlap / merge" to
   the **merge intervals** pattern; with `n` up to `10^5` the budget is
   `O(n log n)`, which the pattern's sort step fits.
5. **Optimize.** Sort by start, then one linear pass that either extends the
   last interval or starts a new one.
6. **Code.** Adapt the merge-intervals template from
   [Lesson 29](../29-interview-pattern-playbook/README.md#4-merge-intervals).
7. **Test.** Empty input, one interval, fully contained intervals, touching
   intervals (`back[1] < cur[0]` is the no-overlap test). State the complexity:
   `O(n log n)` time (sort dominates), `O(n)` space for the output.

## 3. Practice Problems

This lesson drills the *process*, not a specific pattern list. Do all three:

1. **Flashcard drill.** Self-test the keyword-to-pattern table until every
   signal maps instantly; the full 40-problem list to try them on lives in
   [Lesson 29 — Practice](../29-interview-pattern-playbook/practice.md).
2. **Constraint drill.** For each row of the constraint-size table, invent (or
   recall) one problem whose `n` sits at that budget, and say the target
   complexity before designing anything.
3. **Communication drill.** Take any solution you have already written and
   state its complexity using the four-part structure from
   [§4](README.md#4-communicating-complexity-in-an-interview) — variables,
   dominant term, case, space — then name one trade-off or better bound.

## 4. Complexity Review

Fill in the blanks (answers in parentheses):

| `n` up to | Affordable complexity | Typical pattern |
|-----------|----------------------|-----------------|
| `10` | `O(n!)`, `O(2ⁿ · n)` | (permutations, brute force) |
| `20` | (O(2ⁿ), O(n · 2ⁿ)) | subsets, bitmask DP |
| `100` | (O(n³)) | Floyd–Warshall, interval DP |
| `1,000` | `O(n²)` | (2-D DP, nested loops) |
| `10^5` | (O(n log n)) | sorting, heap, binary search |
| `10^6` | `O(n)` or `O(n log n)` | (single pass, hash map, sliding window) |
| `10^9` | `O(log n)` or `O(1)` | (binary search on the answer, math) |

A modern judge runs roughly `10^8` simple operations per second — keep that
constant in mind when you pick the row.

## 5. Common Mistakes

> [!WARNING]
> **Forcing the wrong pattern.** The most expensive mistake is recognizing a
> *keyword* and applying a pattern the problem doesn't support. Sliding window
> requires a **monotone** condition; two pointers on a sorted array requires
> sortedness. If the invariant doesn't hold, the pattern silently returns wrong
> answers. Verify the precondition before committing.

> [!WARNING]
> **Ignoring the constraints.** Choosing `O(n²)` when `n = 10^5`, or an
> exponential search when `n = 40`, guarantees a timeout. Read the constraint
> table in [§2.2 of the explanation](README.md#22-constraint-size-cheat-table)
> *before* you design the algorithm — it eliminates entire categories of wrong
> approaches.

> [!WARNING]
> **Over-engineering.** Jumping straight to a clever `O(n log n)` solution when
> the constraints permit `O(n²)` wastes interview time and invites bugs. State a
> simple correct solution first, then optimize only if the constraints demand it.

## 6. Key Takeaways

- Never code first: restate, hand-run examples, state the brute force, *then*
  pattern-match — the first four steps are cheap insurance.
- Constraints are the biggest hint in the room: the maximum `n` sets your
  complexity budget before you design anything.
- Keywords map one-to-one onto patterns: "contiguous" → sliding window,
  "next greater" → monotonic stack, "prerequisites" → topological sort,
  "k largest" → heap.
- Walk the selection flowchart top-down; the first question that matches usually
  names the intended pattern.
- The framework doubles as a communication script — narrating steps 1–4 tells
  the interviewer you are methodical.
- State complexity with defined variables, the dominant term and its reason,
  the case (average/worst), and space; then name the trade-off.
- Verify preconditions (sorted? monotone? DAG?) before committing to a pattern.
- Patterns, templates, and worked examples are next in
  [Lesson 29 — The Pattern Playbook](../29-interview-pattern-playbook/README.md).

---

> **Next:** [Lesson 29 — The Pattern Playbook](../29-interview-pattern-playbook/README.md)
