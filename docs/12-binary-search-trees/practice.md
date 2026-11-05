# Binary Search Trees — Practice

> **Lesson 12 of 30** — [Explanation ←](README.md) · **Practice**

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

- State the BST invariant precisely. Why is it **global** rather than local?
- Why does in-order traversal of a BST produce sorted output?
- Why does each BST operation cost **O(h)** rather than `O(log n)`?
- What happens to the height of a BST when you insert already-sorted keys?
- In the two-child delete case, what role does the in-order successor play?
- Given a node's value in a valid BST, how do you find its successor and
  predecessor?

## 2. Guided Exercises

1. **Trace the operations.** Insert `{8, 3, 10, 1, 6, 14, 4, 7, 13}` into an
   empty BST in order. Draw the resulting tree, verify its in-order traversal is
   sorted, and report its height.
2. **Delete by case.** From the tree above, delete a leaf, then a node with one
   child, then the root `8` (two children). For each, name the case and the
   pointer surgery involved.
3. **Successor by hand.** In the built tree, find `successor(6)` and
   `predecessor(6)`. Then implement both with the iterative descent shown in the
   explanation and compare.
4. **Balance check.** Insert `1, 2, 3, 4, 5` in order. Report the height and the
   cost of searching for `5`. Contrast with the height of a balanced tree holding
   the same keys.
5. **Range validation.** Feed the shape `[5, 1, 4, null, null, 3, 6]` to the
   range-based validator. Which node breaks the invariant, and what range does it
   violate?

## 3. Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Validate a binary search tree | Medium | Range vs in-order |
| 2 | Lowest common ancestor of a BST | Medium | BST-guided descent |
| 3 | k-th smallest element in a BST | Medium | In-order traversal |
| 4 | Construct BST from pre-order traversal | Medium | Bounds-driven recursion |
| 5 | Recover a BST with two swapped nodes | Hard | In-order anomaly detection |

## 4. Complexity Review

Let `h` be the tree height and `n` the number of nodes. The average column assumes
a **balanced** tree; the worst column is the degenerate (sorted-insert) case.

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| BST search | O(h) → O(log n) avg | O(1) | Iterative |
| BST insert | O(h) → O(log n) avg | O(1) iterative | Attach at leaf |
| BST delete | O(h) → O(log n) avg | O(1) iterative | 0/1/2-child cases |
| BST min / max | O(h) → O(log n) avg | O(1) | Follow left / right spine |
| BST successor / predecessor | O(h) → O(log n) avg | O(1) | Smallest greater / largest smaller |
| Validate BST (range) | O(n) | O(h) | Pass `(low, high)` down |

## 5. Common Mistakes

> [!WARNING]
> **Mistake 1 — Validating a BST against only the parent.** Checking
> `left->val < node->val < right->val` at each node is **wrong**: a node deep in
> the left subtree can still be larger than an ancestor. Pass an allowed
> `(low, high)` range down, or verify the in-order sequence is strictly increasing.

> [!WARNING]
> **Mistake 2 — Assuming a plain BST is balanced.** Inserting sorted input makes
> height `O(n)` and operations `O(n)`. If you need the `O(log n)` guarantee,
> balance the tree or use a self-balancing structure.

> [!WARNING]
> **Mistake 3 — Losing child links when deleting.** In the two-child case, don't
> forget to *recurse to delete the successor* after copying its value, and in the
> one-child case return the surviving child (not `nullptr`).

## 6. Interview Questions

- **Q.** What is the time complexity of BST search? **A.** `O(h)`: `O(log n)` if
  balanced, `O(n)` in the worst (degenerate) case.
- **Q.** Why does the height matter more than `n`? **A.** All BST operations walk
  one root-to-leaf path, so their cost is the path length = the height.
- **Q.** How do you delete a node with two children? **A.** Replace its value with
  its in-order successor (or predecessor), then delete that successor from the
  subtree, which has at most one child.
- **Q.** How do you validate a BST in one pass? **A.** Carry a `(low, high)` range
  down the recursion, or check the in-order traversal is strictly increasing.
- **Q.** How do you find the k-th smallest element in a BST? **A.** In-order
  traversal (stop at the k-th visit), or augment nodes with subtree sizes for
  `O(h)` selection.

## 7. Key Takeaways

- The **BST invariant** is global: left subtree `<` node `<` right subtree, for
  *every* node.
- BST operations cost **O(h)**: `O(log n)` balanced, `O(n)` degenerate — hence
  balancing, in the [balanced trees lesson](../13-balanced-trees/README.md).
- A plain BST is **not** automatically balanced; sorted input degenerates it into a
  chain.
- The two-child delete replaces the node with its in-order successor (or
  predecessor) and then deletes that successor.
- The same root-to-leaf walk underlies search, insert, delete, and successor
  queries: compare, then descend left or right.

## 8. Further Reading

- CLRS, *Introduction to Algorithms*, Chapter 12 (Binary Search Trees).
- Sedgewick & Wayne, *Algorithms* (4th ed.), Chapter 3.2 (Binary Search Trees).
- [Binary search tree — Wikipedia](https://en.wikipedia.org/wiki/Binary_search_tree).

---

> **Next:** [Lesson 13 — Balanced Trees](../13-balanced-trees/README.md)
