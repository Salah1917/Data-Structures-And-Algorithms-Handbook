# Complexity Analysis — Practice

> **Lesson 02 of 30** — [Explanation ←](README.md) · **Practice**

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

- Why is complexity about **growth**, not raw speed?
- Why is binary search O(log n)? What does each comparison eliminate?
- What is the difference between **O(f(n))**, **Ω(f(n))**, and **Θ(f(n))**?
- Which term dominates in `O(n² + n + 10)`, and why?
- Why is `std::vector::push_back` described as O(1) when it sometimes copies the
  whole buffer?

## Guided Exercises

1. Re-derive the complexity of each snippet in section 5 of the explanation:
   `dominant`, `logLoop`, and `triangular`. For each, name the innermost statement
   and count how many times it runs as a function of `n`.
2. Draw the recursion tree for `T(n) = 2·T(n/2) + O(n)` and sum the work level by
   level to confirm the total is O(n log n).
3. Apply the three rules of simplification to reduce `O(3n² + 5n + 42)` to its
   dominant class.
4. Trace the two worked examples in section 8 and explain, in one sentence each,
   why the constant inner bound gives O(n) rather than O(n²).

## Complexity Review

| Pattern | Complexity |
|---------|-----------|
| Single loop over `n` | O(n) |
| Loop with `i *= 2` | O(log n) |
| Loop with constant bound inside `n` loop | O(n) |
| Nested loops both over `n` | O(n²) |
| Triangular nested loop (`j` starts at `i`) | O(n²) |
| Loop over `n` with inner `log n` | O(n log n) |
| Two sequential loops over `n` | O(n) |
| Recursion `T(n)=2T(n/2)+O(n)` | O(n log n) |
| Recursion `T(n)=T(n/2)+O(1)` | O(log n) |
| Generating all subsets | O(2ⁿ) |
| Generating all permutations | O(n!) |

## Common Mistakes

> [!WARNING]
> **Mistake 1 — Nested loops are not always O(n²).** The inner bound matters.
> A constant inner bound gives O(n).

> [!WARNING]
> **Mistake 2 — Confusing best, average, and worst case.** Quicksort is O(n log n)
> average but O(n²) worst. State which you mean.

> [!WARNING]
> **Mistake 3 — Forgetting hidden costs.** `std::string` concatenation in a loop
> looks O(n) but is O(n²) because each `+` copies.

> [!WARNING]
> **Mistake 4 — Ignoring space.** Recursion depth is real memory.

## Interview Questions

- **Q.** What's the complexity of looking up a key in `std::unordered_map`?
  **A.** O(1) average, O(n) worst (all keys collide).
- **Q.** Why is binary search O(log n)? **A.** Each comparison halves the search
  space, so it takes `log₂ n` steps.
- **Q.** Is `O(2n)` different from `O(n)`? **A.** No — constants are dropped.
- **Q.** When is an O(n²) algorithm acceptable? **A.** When `n` is small and the
  constant factor is tiny; e.g. insertion sort on nearly-sorted small arrays.

## Key Takeaways

- Big-O describes **growth**, not speed; constants and lower terms are dropped.
- Count **how the work scales**, not exact operation counts.
- Nested loops **multiply**; sequential blocks **add** (then keep the max).
- Halving/doubling patterns produce **O(log n)**.
- Recursion depth = stack = **space**.
- Always state **which case** (best/average/worst) you mean.

## Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Determine the complexity of a given function | Easy | Loop counting |
| 2 | Compare two algorithms by growth class | Easy | Big-O ordering |
| 3 | Analyze a nested loop with unequal bounds | Medium | Multiplication rule |
| 4 | Solve `T(n) = 2T(n/2) + O(n)` | Medium | Recurrence tree |
| 5 | Prove `push_back` is O(1) amortized | Hard | Amortized analysis |
| 6 | Derive the Master Theorem cases | Hard | Recurrences |

## Further Reading

- [Big-O Cheat Sheet](https://www.bigocheatsheet.com/)
- CLRS, *Introduction to Algorithms*, Chapter 3 (Growth of Functions).
- Sedgewick & Wayne, *Algorithms*, Chapter 1.4 (Analysis of Algorithms).

---

> **Next:** [Lesson 03 — Recursion](../03-recursion/README.md)
