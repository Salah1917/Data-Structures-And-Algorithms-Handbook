# Recursion — Practice

> **Lesson 03 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [Warm-up Questions](#warm-up-questions)
- [Guided Exercises](#guided-exercises)
- [Complexity Review](#complexity-review)
- [Common Mistakes](#common-mistakes)
- [Interview Questions](#interview-questions)
- [Key Takeaways](#key-takeaways)
- [Practice Problems](#practice-problems)
- [Further Reading](#further-reading)

---

## Warm-up Questions

- What are the two mandatory parts of a recursive function?
- What is the **recursive leap of faith**, and why should you avoid tracing every
  call in your head?
- Why does a recursion that returns a single number still cost O(n) stack space?
- Why is naive Fibonacci O(2ⁿ), and what turns it into O(n)?
- What is the difference between **tail recursion** and **mutual recursion**?

## Guided Exercises

1. Trace `factorial(4)` using the call-stack sequence diagram: list the frames that
   pile up on the way down and the values returned on the way up.
2. Draw the recursion tree for `fib(4)` and mark every repeated node. Count the
   nodes to see why the naive cost is exponential.
3. Rewrite the non-tail-recursive `factorial` in tail-recursive form using an
   accumulator, and explain why the frame can be reused.
4. Run the `hanoi(3, 'A', 'C', 'B')` example and count the moves. Confirm the count
   matches `2³ − 1 = 7`.

## Complexity Review

| Recurrence / Pattern | Time | Stack Space |
|----------------------|------|-------------|
| `T(n) = T(n-1) + O(1)` (tail-able) | O(n) | O(n) → O(1) tail-optimized |
| `T(n) = T(n-1) + O(n)` | O(n²) | O(n) |
| `T(n) = T(n/2) + O(1)` (binary search) | O(log n) | O(log n) |
| `T(n) = 2T(n/2) + O(n)` (merge sort) | O(n log n) | O(log n) |
| `T(n) = 2T(n-1) + O(1)` (Hanoi, subsets) | O(2ⁿ) | O(n) |
| `fib(n)` naive | O(2ⁿ) | O(n) |
| `fib(n)` memoized | O(n) | O(n) |
| Permutations | O(n! · n) | O(n) |

## Common Mistakes

> [!WARNING]
> **Mistake 1 — Missing or unreachable base case.** Infinite recursion → stack
> overflow. Verify every recursive call moves strictly toward a base case.

> [!WARNING]
> **Mistake 2 — Forgetting to undo state.** In permutations and power sets you must
> reverse the swap/`push_back` after the recursive call, or results corrupt.

> [!WARNING]
> **Mistake 3 — Ignoring the stack in space analysis.** Naive `fib(n)` is O(2ⁿ) time
> *and* O(n) space; the stack is not free.

> [!WARNING]
> **Mistake 4 — Assuming C++ optimizes tail calls.** TCO is not guaranteed. If you
> need O(1) stack, convert the recursion to a loop.

> [!WARNING]
> **Mistake 5 — Recomputing overlapping subproblems.** Naive `fib` recomputes the
> same values exponentially many times; memoize.

## Interview Questions

- **Q.** What are the two mandatory parts of a recursive function?
  **A.** A base case and a recursive case that reduces the input toward it.
- **Q.** How much stack does a recursion `n` levels deep use?
  **A.** O(n) — one frame per level.
- **Q.** Why is naive Fibonacci O(2ⁿ)? **A.** Its recursion tree branches twice per
  level and repeats subtrees; memoization collapses it to O(n).
- **Q.** Is recursion always slower than iteration? **A.** No. A tail-recursive
  function optimized to a loop matches iteration; and for naturally recursive
  structures (trees) recursion is often clearer and equally fast.
- **Q.** Relation between induction and recursion? **A.** Induction is the proof
  method that justifies recursion: base case ↔ base case, inductive step ↔
  recursive case.
- **Q.** When should you prefer iteration? **A.** When depth can be large (risk of
  overflow), when the compiler can't optimize tails, or when a loop is simpler.

## Key Takeaways

- Every recursion needs a **base case** and a **shrinking recursive case**.
- Use the **recursive leap of faith**: trust smaller calls, don't trace them.
- The **call stack** stores one frame per active call → depth = **space**.
- Missing base cases cause **stack overflow**.
- **Recursion trees** reveal both correctness and cost.
- **Tail recursion** can become a loop under TCO — but C++ doesn't guarantee it.
- **Divide and conquer** splits into independent subproblems and merges.
- Prefer **iteration** when depth is large or no optimization is available.

## Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Write recursive factorial and sum of an array | Easy | Base + recursive case |
| 2 | Compute Fibonacci with memoization | Easy | Overlapping subproblems |
| 3 | Tower of Hanoi with move count | Medium | Recurrence `2T(n-1)+1` |
| 4 | Reverse a string / linked list recursively | Medium | Pointer/in-place recursion |
| 5 | Generate all permutations of a string | Medium | Backtracking |
| 6 | Generate all subsets (power set) | Medium | Binary-choice recursion |

## Further Reading

- CLRS, *Introduction to Algorithms*, Chapter 4 (Divide-and-Conquer, Master Theorem).
- [cp-algorithms.com](https://cp-algorithms.com/) — recursion, backtracking, and divide-and-conquer recipes.
- [Wikipedia: Recursion (computer science)](https://en.wikipedia.org/wiki/Recursion_(computer_science)).

---

> **Next:** [Lesson 04 — Induction & Proofs](../04-induction-and-proofs/README.md)
