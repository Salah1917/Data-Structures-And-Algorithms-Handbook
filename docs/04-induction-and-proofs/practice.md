# Induction & Proofs — Practice

> **Lesson 04 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [Warm-up Questions](#warm-up-questions)
- [Guided Exercises](#guided-exercises)
- [Complexity Review](#complexity-review)
- [Common Mistakes](#common-mistakes)
- [Key Takeaways](#key-takeaways)
- [Practice Problems](#practice-problems)
- [Further Reading](#further-reading)

---

## Warm-up Questions

- What are the two steps of a proof by induction, and how does each mirror a part of
  a recursive function?
- What does **strong induction** assume that ordinary induction does not?
- Which recursion is the running analogue of strong induction, and why?
- Why is the **inductive hypothesis** the same idea as the **recursive leap of faith**?

## Guided Exercises

1. Reproduce the worked proof that `1 + 2 + … + n = n(n+1)/2`, stating the base case
   and the inductive step explicitly.
2. Use the substitution method to show that `T(n) = T(n-1) + O(1)` is `O(n)`.
3. Draw the recursion tree for `T(n) = 2T(n/2) + O(n)` and sum the work per level to
   confirm the total is `O(n log n)`.
4. Classify each of the three Master Theorem cases by comparing `a` with `bᵈ`, and
   give the resulting class for `T(n) = 2T(n/2) + O(n)`.

## Complexity Review

A recurrence expresses the cost `T(n)` in terms of smaller costs; solving it yields
the Big-O class. The three standard tools are substitution (guess and verify), the
recursion-tree method (sum the work level by level), and the Master Theorem.

For `T(n) = a·T(n/b) + O(nᵈ)`, compare `a` with `bᵈ`:

| Case | Condition | Result |
|------|-----------|--------|
| 1 | `a < bᵈ` | `Θ(nᵈ)` |
| 2 | `a = bᵈ` | `Θ(nᵈ log n)` |
| 3 | `a > bᵈ` | `Θ(n^(log_b a))` |

## Common Mistakes

> [!WARNING]
> **Applying the Master Theorem to unbalanced divisions.** It only applies to
> *balanced* divisions into equal subproblems. When sizes differ (e.g.
> `T(n) = T(n-1) + T(n-2)`), fall back to the recursion tree.

## Key Takeaways

- **Induction** proves recursion: base case + inductive step.
- **Strong induction** assumes `P` for *all* smaller values, matching recursions that
  rely on more than one smaller case.
- Solve cost with a **recurrence**: substitution, recursion tree, or the Master Theorem.
- The **inductive hypothesis** is the **recursive leap of faith** in proof form.

## Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 7 | Solve `T(n) = 2T(n/2) + O(n)` three ways | Hard | Substitution, tree, Master |
| 8 | Prove `T(n)=2T(n-1)+1` gives `2ⁿ−1` by induction | Hard | Induction on cost |

## Further Reading

- [Wikipedia: Mathematical induction](https://en.wikipedia.org/wiki/Mathematical_induction).
- [Wikipedia: Master theorem (analysis of algorithms)](https://en.wikipedia.org/wiki/Master_theorem_(analysis_of_algorithms)).
- [Chapter 1 — Complexity Analysis](../02-complexity-analysis/README.md)

---

> **Next:** [Lesson 05 — Arrays](../05-arrays/README.md)
