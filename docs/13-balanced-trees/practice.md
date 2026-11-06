# Balanced Trees — Practice

> **Lesson 13 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [1. Warm-Up Questions](#1-warm-up-questions)
- [2. Guided Exercises](#2-guided-exercises)
- [3. Practice Problems](#3-practice-problems)
- [4. Complexity Review](#4-complexity-review)
- [5. Common Mistakes](#5-common-mistakes)
- [6. Interview Questions](#6-interview-questions)
- [7. Key Takeaways](#7-key-takeaways)
- [8. Further Reading](#8-further-reading)

---

## 1. Warm-Up Questions

- Define a node's **balance factor**. What range does every node in an AVL tree
  keep it within?
- Name the four imbalanced cases and the rotation(s) that fix each.
- Which case needs a **double** rotation, and why does a single rotation fail?
- State the five red-black invariants in your own words.
- Why are B-trees preferred over binary trees for on-disk data?
- Why can AVL **delete** need several rotations while insert needs at most one?

## 2. Guided Exercises

1. **Compute balance factors.** For each node in the tree `4 → (2 → (1, 3), 6 →
   (5, 7))`, compute the balance factor. Confirm it is a valid AVL tree.
2. **Classify imbalances.** For each insertion below, name the case (LL, RR, LR,
   RL) and draw the tree before and after rebalancing:
   (a) `10, 5, 1`; (b) `10, 5, 7`; (c) `1, 5, 10`; (d) `10, 15, 12`.
3. **Insert into an AVL tree.** Insert `{30, 20, 40, 10, 25, 50, 5}` one at a time,
   printing the first node whose `|BF|` would exceed 1 and the rotation applied.
4. **Check red-black invariants.** Given a colored BST, verify all five RBT
   invariants. Then argue why height ≤ 2·log₂(n+1) follows from them.
5. **B-tree fan-out.** For a B-tree of order `m` with depth 3, how many keys can it
   hold at most? Compare against a binary tree of height 30 covering a billion keys.

## 3. Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Validate that every node keeps its balance factor within ±1 | Easy | AVL invariant |
| 2 | Insert keys into an AVL tree and print each rotation case hit | Medium | Rotations LL/RR/LR/RL |
| 3 | Prove AVL height ≤ 1.44·log₂ n via Fibonacci | Hard | Invariant proof |

## 4. Complexity Review

| Structure / Operation | Time | Space |
|-----------------------|------|-------|
| AVL search / insert / delete | O(log n) worst | O(n) |
| Red-black search / insert / delete | O(log n) worst | O(n) |
| B-tree search / insert / delete | O(log_t n) worst | O(n) |

The AVL guarantee comes from the strict `|BF| ≤ 1` rule; red-black trees trade a
slightly taller tree (`≤ 2·log₂(n+1)`) for fewer rotations on update; B-trees win
on disk by minimizing the *number of I/O operations*, not the asymptotic class.

## 5. Common Mistakes

> [!WARNING]
> **Rebalancing on every node / wrong rotation case.** For AVL insert you rebalance
> along the path back to the root, and you must check the *grandchild's* balance
> factor to pick single vs. double rotation. Treating every imbalance as LL (always
> a single rotation) leaves LR/RL cases unbalanced. Inspecting only the top node
> and skipping ancestors is the mirror-image bug.

## 6. Interview Questions

- **Q.** Why do AVL trees keep height ≤ ~1.44·log₂ n? **A.** The `|BF| ≤ 1` rule
  forces a minimum node count that grows like φʰ, the Fibonacci recurrence, whose
  root is the golden ratio φ ≈ 1.618.
- **Q.** A red-black tree is taller than an AVL tree — why use it? **A.** Fewer
  rotations on insert/delete, so it wins when updates dominate; `std::map` and
  Java's `TreeMap` use it.
- **Q.** Why are B-trees used in databases? **A.** They keep the tree shallow so
  each level is one disk page, minimizing slow I/O; height ~3–4 covers billions of
  keys.

## 7. Key Takeaways

- A BST's speed depends on its **height**; balancing keeps height at O(log n).
- **AVL** enforces `|BF| ≤ 1` with rotations; **LL/RR** need one rotation,
  **LR/RL** need two.
- AVL deletes can require rotations at **multiple** ancestors; inserts need at
  most one.
- **Red-black trees** trade a taller tree for fewer rotations; C++'s `std::map`
  and `std::set` use them.
- **B-trees** go wide and shallow to minimize **disk I/O**, not comparisons;
  databases and filesystems depend on them.

## 8. Further Reading

- CLRS, *Introduction to Algorithms* — Chapter 13 (Red-Black Trees), Chapter 18
  (B-Trees).
- Sedgewick & Wayne, *Algorithms* (4th ed.) — Section 3.3 (Balanced Search Trees).
- Adelson-Velsky & Landis, "An algorithm for the organization of information"
  (1962) — the original AVL paper.
- Knuth, *The Art of Computer Programming*, Vol. 3 — sorting, searching, and
  optimal tree structures.

---

> **Next:** [Lesson 14 — Heaps and Priority Queues](../14-heaps-and-priority-queues/README.md)
