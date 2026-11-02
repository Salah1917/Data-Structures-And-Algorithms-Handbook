# Trees and Traversals — Practice

> **Lesson 11 of 30** — [Explanation ←](README.md) · **Practice**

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

- How many edges does a tree with `n` nodes have, and why?
- What is the difference between a node's **depth** and its **height**?
- Name the four traversals covered in this lesson and the order in which each
  visits `root`, `left`, and `right`.
- Which traversal is naturally implemented with a **queue**, and which with an
  explicit **stack**?
- Which traversal of a BST emits its keys in sorted order?
- Why is a **complete** binary tree special enough to store in an array?

## 2. Guided Exercises

1. **Trace the orders.** Build this tree by hand: root `A`; children `B` and `C`;
   `B` has children `D` and `E`. Write the pre-order, in-order, post-order, and
   level-order sequences. Compare your answer with Figure 2 in the explanation.
2. **Recursive to iterative.** Take the three-line recursive in-order traversal and
   reproduce the explicit-stack version step by step, explaining why you must walk
   down the left spine *before* visiting.
3. **Level snapshots.** Given `levelOrder(root)`, explain why recording
   `q.size()` at the start of each round isolates exactly one level. Then adapt it
   to return the **right-side view** (the rightmost node of every level).
4. **Height recursion.** Write a post-order function that returns the height of a
   subtree, using the convention that a leaf has height `0` and an empty subtree
   has height `−1`. Confirm the base case matches the convention.
5. **BFS vs DFS.** For each task, pick the better traversal and justify it:
   (a) find the minimum depth of a tree; (b) compute the height; (c) print nodes
   level by level.

## 3. Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Maximum depth of a binary tree | Easy | DFS / BFS height |
| 2 | Same tree / symmetric tree (mirror) | Easy | Recursive comparison |
| 3 | Invert (mirror) a binary tree | Easy | Swap children |
| 4 | Level-order traversal (return levels) | Easy | BFS with size snapshot |
| 5 | Path sum (root-to-leaf target) | Medium | DFS with running sum |
| 6 | Binary tree zigzag level order | Medium | BFS with direction toggle |
| 7 | Diameter of a binary tree | Medium | Post-order height + best |
| 8 | Serialize and deserialize a binary tree | Hard | Pre-order with null markers |
| 9 | Lowest common ancestor of a binary tree | Hard | Post-order recursion |
| 10 | Binary tree maximum path sum | Hard | Post-order + clip negatives |

## 4. Complexity Review

Let `h` be the tree height and `w` the widest level.

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Pre-order / In-order / Post-order | O(n) | O(h) | Recursive or explicit stack |
| Level-order (BFS) | O(n) | O(w) | `w` = widest level |
| Height of tree | O(n) | O(h) | Post-order recursion |
| Count nodes | O(n) | O(h) | Any traversal |
| Diameter | O(n) | O(h) | Height + global best |
| Serialize / deserialize | O(n) | O(n) | Pre-order with null markers |

## 5. Common Mistakes

> [!WARNING]
> **Mistake 1 — Confusing depth and height.** Depth is measured *down from the
> root*; height is measured *down to the deepest leaf*. Mixing them flips your
> recursion's base case and off-by-one math. Decide your convention (leaf height
> `0`, empty height `−1`) and keep it consistently.

> [!WARNING]
> **Mistake 2 — Recursion without a base case (or a wrong one).** Every tree
> recursion needs `if (!node) return ...`. Forgetting it dereferences a null
> pointer; returning the wrong "empty" value (e.g. height `0` instead of `−1`)
> silently produces off-by-one results everywhere.

## 6. Interview Questions

- **Q.** Why is in-order traversal of a BST sorted? **A.** The invariant guarantees
  left < root < right, and in-order visits left subtree, root, then right subtree —
  recursively yielding ascending order.
- **Q.** What makes a complete tree special? **A.** It fills every level except
  the last (left to right), which lets it be stored compactly in an array — the
  basis for binary heaps.
- **Q.** DFS or BFS for "minimum depth of a binary tree"? **A.** BFS — it visits
  shallower levels first, so the first leaf reached gives the minimum depth.

## 7. Key Takeaways

- A **tree** is a connected, acyclic hierarchy: one root, `n − 1` edges, no cycles.
- **Depth** counts *down from the root*; **height** counts *down to the deepest leaf*.
- Binary tree **shapes** (full, complete, perfect, balanced, degenerate) drive
  performance; **complete** trees map to arrays (heaps).
- The three DFS orders differ only in when the root is visited; **in-order on a BST
  is sorted**.
- Recursion is *the* natural tool for trees; an **explicit stack** replaces it, and
  a **queue** (BFS) gives level order.
- Many tree problems are "**return a value (or tuple) up the recursion**" or
  "**pass a bound down**".

## 8. Further Reading

- Robert Sedgewick, *Algorithms in C++*, Part 5 (Graph and Tree Algorithms).
- [Binary tree — Wikipedia](https://en.wikipedia.org/wiki/Binary_tree).
- [Tree traversal — Wikipedia](https://en.wikipedia.org/wiki/Tree_traversal).

---

> **Next:** [Lesson 12 — Binary Search Trees](../12-binary-search-trees/README.md)
