# Induction & Proofs

> **Lesson 04 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — **Proof by induction** shows that a solution is correct: handle the
> base case, and show that *if* the smaller case works, the bigger one does too.
> Induction is the proof counterpart of recursion — base case ↔ base case, inductive
> step ↔ recursive case — and it is the tool we use to solve the recurrences that
> describe a recursion's cost.

## Table of Contents

- [1. Intuition](#1-intuition)
- [2. Proof by Induction](#2-proof-by-induction)
- [3. Strong Induction](#3-strong-induction)
- [4. The Recursion and Induction Link](#4-the-recursion-and-induction-link)
- [5. Worked Proof: The Sum Formula](#5-worked-proof-the-sum-formula)
- [6. Recurrence Relations](#6-recurrence-relations)
- [7. Substitution (Guess and Verify)](#7-substitution-guess-and-verify)
- [8. Recursion-Tree Method](#8-recursion-tree-method)
- [9. Master Theorem (Teaser)](#9-master-theorem-teaser)

---

## 1. Intuition

Think of a row of dominoes standing on end. Knock over the first tile and, if each
tile is close enough to topple the next, every tile falls — no matter how long the
row is. **Proof by induction** works the same way: establish the first case, then
show that any case carries the next.

```mermaid
flowchart LR
    D0["P(0) true (base)"] --> D1["P(1)"]
    D1 --> D2["P(2)"]
    D2 --> D3["P(3)"]
    D3 --> DOTS["..."]
    DOTS --> DN["P(n) for every n"]
```

*Figure 1 — The domino analogy: knock the first tile and each tile knocks the next.*

## 2. Proof by Induction

Induction is the *proof* counterpart of recursion. To prove a statement `P(n)` for
all `n ≥ n₀`:

1. **Base case:** prove `P(n₀)` directly (like the recursion's base case).
2. **Inductive step:** assume `P(k)` holds for some `k` (**inductive hypothesis**),
   and prove `P(k+1)` follows (like the recursive case).

## 3. Strong Induction

**Strong induction** assumes `P` for *all* smaller values `P(n₀), …, P(k)` (not just
`P(k)`) to prove `P(k+1)`. Recursion that calls `fib(n-1)` *and* `fib(n-2)` is the
running analogue — it relies on more than one smaller case.

## 4. The Recursion and Induction Link

Induction is the proof counterpart of recursion: the **base case** of a proof
matches the **base case** of a recursive function, and the **inductive step** matches
the **recursive case**. The **inductive hypothesis** is exactly the **recursive leap
of faith** — "assume the smaller case is correct, then build the bigger one."

## 5. Worked Proof: The Sum Formula

**Worked proof — the sum `1 + 2 + … + n = n(n+1)/2`.**

- *Base:* `n = 1`: left side `= 1`, right side `= 1·2/2 = 1`. ✓
- *Step:* assume it holds for `n`. Then
  `(1 + … + n) + (n+1) = n(n+1)/2 + (n+1) = (n+1)(n+2)/2`, which is the formula
  for `n+1`. ✓

## 6. Recurrence Relations

A **recurrence** expresses the cost `T(n)` in terms of smaller costs. Solving it
gives the Big-O class (the tool from [Chapter 1](../02-complexity-analysis/README.md)).

## 7. Substitution (Guess and Verify)

Guess `T(n) = O(n)` for `T(n) = T(n-1) + O(1)`, then prove it by the definition of
Big-O — this is induction applied to cost.

## 8. Recursion-Tree Method

Sum the work level by level. For `T(n) = 2T(n/2) + O(n)`:

| Level | Subproblems | Work per subproblem | Total |
|-------|-------------|---------------------|-------|
| 0 | 1 | n | n |
| 1 | 2 | n/2 | n |
| 2 | 4 | n/4 | n |
| … | … | … | n |
| log n | n | 1 | n |

There are `log n + 1` levels, each contributing `n` → **O(n log n)**.

## 9. Master Theorem (Teaser)

For `T(n) = a·T(n/b) + O(nᵈ)`, compare `a` with `bᵈ`:

| Case | Condition | Result | Example |
|------|-----------|--------|---------|
| 1 | `a < bᵈ` | `Θ(nᵈ)` | `T(n)=T(n/2)+n` → O(n) |
| 2 | `a = bᵈ` | `Θ(nᵈ log n)` | `T(n)=2T(n/2)+n` → O(n log n) |
| 3 | `a > bᵈ` | `Θ(n^(log_b a))` | `T(n)=2T(n/2)+1` → O(n) |

> [!TIP]
> Master Theorem only applies to *balanced* divisions into equal subproblems. When
> sizes differ (e.g. `T(n) = T(n-1) + T(n-2)`), fall back to the recursion tree.

---

> **Next:** [Practice — Induction & Proofs](practice.md)
