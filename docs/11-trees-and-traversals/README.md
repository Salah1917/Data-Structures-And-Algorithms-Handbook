# Trees and Traversals

> **Lesson 11 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — A **tree** is a hierarchical structure of nodes connected by edges,
> with one root and no cycles. This lesson builds the precise vocabulary (root,
> leaf, depth, height, the standard tree shapes) and the **four traversals** —
> pre-order, in-order, post-order, and level-order — each of which visits every
> node exactly once in **O(n)** time.

## Table of Contents

- [1. Intuition](#1-intuition)
- [2. Visual Model](#2-visual-model)
- [3. Tree Terminology](#3-tree-terminology)
- [4. Binary Trees and Their Shapes](#4-binary-trees-and-their-shapes)
- [5. Tree Traversals](#5-tree-traversals)
- [6. Complexity Analysis](#6-complexity-analysis)
- [7. Common Patterns](#7-common-patterns)
- [8. Worked Example — Diameter of a Binary Tree](#8-worked-example--diameter-of-a-binary-tree)

---

## 1. Intuition

Think of your computer's **file system**. A folder contains files and other
folders, each of which can contain more files and folders, and so on. There is
exactly one top-level folder (the root), and no folder can contain itself. That
nesting — one thing branching into many, recursively — is a **tree**.

A **binary tree** restricts every node to at most **two** children, which makes
"left" and "right" meaningful. A **binary search tree** goes one step further and
assigns meaning to those directions: smaller values live on the left, larger on
the right. Because of that ordering, you can find a value the same way you find a
word in a dictionary — by repeatedly halving the space you have to look at.

> [!NOTE]
> Trees show up everywhere: HTML/Markup DOM, JSON, decision trees, heaps, syntax
> trees in compilers, family trees, and the call graph of any recursive function.
> The BST builds on this lesson's traversals, and it is the conceptual foundation
> for the [balanced trees](../13-balanced-trees/README.md) and
> [heaps](../14-heaps-and-priority-queues/README.md) you will meet later.

## 2. Visual Model

```mermaid
flowchart TD
    R["A — root, depth 0, level 0"]
    R --> B["B — child of A"]
    R --> C["C — child of A"]
    B --> D["D — leaf"]
    B --> E["E — leaf"]
    C --> F["F"]
    C --> G["G"]
    F --> H["H — leaf"]
```

*Figure 1 — Anatomy of a tree: a root at the top, branching downward to leaves.*

> [!TIP]
> Trees are usually drawn **root at the top, leaves at the bottom** — the opposite
> of a real botanical tree. Depth grows *downward*: the root has depth `0`, its
> children have depth `1`, and so on.

## 3. Tree Terminology

Precise vocabulary pays off the moment you read a problem statement. These are the
terms used throughout this handbook.

| Term | Meaning |
|------|---------|
| **Node** | An element holding a value and references to its children. |
| **Root** | The single topmost node; it has no parent. |
| **Parent / Child** | If node `A` points to node `B`, then `A` is the *parent* and `B` is a *child*. |
| **Sibling** | Two nodes that share the same parent. |
| **Leaf** | A node with **no children**. |
| **Internal node** | Any node that is not a leaf. |
| **Subtree** | A node together with all of its descendants; a tree in its own right. |
| **Edge** | A connection between a parent and a child. A tree with `n` nodes has exactly `n − 1` edges. |
| **Depth** | Number of edges from the **root down to** the node. Root has depth `0`. |
| **Height** | Number of edges on the **longest path from the node down to a leaf**. A leaf has height `0`; an empty tree has height `−1` (or `0` by some conventions). |
| **Level** | All nodes at the same depth. Root is level `0`. |
| **Degree** | Number of children a node has. In a binary tree, degree ≤ 2. |
| **Forest** | A collection of disjoint trees. |

> [!WARNING]
> **Depth and height are measured in opposite directions.** Depth counts edges
> from the **root downward** to the node; height counts edges from the node
> **downward to the deepest leaf**. They are equal only for the root of a tree
> whose deepest leaf is on the root's path.

## 4. Binary Trees and Their Shapes

A **binary tree** is a tree in which every node has at most two children, called
`left` and `right`. A node is usually represented as:

```cpp
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
};
```

Different *shapes* have different performance characteristics:

| Shape | Definition |
|-------|-----------|
| **Full** (proper) | Every node has either `0` or `2` children — never exactly one. |
| **Complete** | Every level is completely filled *except possibly the last*, which is filled left to right. (Heaps use this shape.) |
| **Perfect** | A full tree in which **all leaves are on the same deepest level**. A perfect tree of height `h` has exactly `2^(h+1) − 1` nodes. |
| **Balanced** | Height is `O(log n)` — every node's two subtrees differ in height by at most a constant. |
| **Degenerate** (skewed) | Each node has only one child; it behaves like a linked list of height `n − 1`. |

> [!NOTE]
> A perfect binary tree with `n` nodes has height `h = log₂(n + 1) − 1`, so its
> height is `O(log n)`. Staying balanced is exactly what keeps a search tree fast —
> the job of the [balanced trees lesson](../13-balanced-trees/README.md).

## 5. Tree Traversals

A **traversal** visits every node exactly once. There are two families:

- **Depth-first (DFS):** dive as deep as possible before backing up. Three orders
  differ only in *when* the current node is visited relative to its subtrees.
- **Breadth-first (BFS):** visit nodes level by level using a **queue**.

```mermaid
flowchart TD
    subgraph PRE["Pre-order = root, left, right"]
        direction LR
        P1["A"] --> P2["B"] --> P3["D"] --> P4["E"] --> P5["C"]
    end
    subgraph IN["In-order = left, root, right"]
        direction LR
        I1["D"] --> I2["B"] --> I3["E"] --> I4["A"] --> I5["C"]
    end
    subgraph POST["Post-order = left, right, root"]
        direction LR
        S1["D"] --> S2["E"] --> S3["B"] --> S4["C"] --> S5["A"]
    end
    subgraph LEVEL["Level-order = top to bottom, left to right"]
        direction LR
        L1["A"] --> L2["B"] --> L3["C"] --> L4["D"] --> L5["E"]
    end
```

*Figure 2 — The same tree (root A; children B, C; B's children D, E) visited four different ways.*

| Traversal | Order | Common use |
|-----------|-------|------------|
| **Pre-order** | Root → Left → Right | Copy/serialize a tree, prefix expressions |
| **In-order** | Left → Root → Right | **Sorted order of a BST**, validate BST |
| **Post-order** | Left → Right → Root | Delete/free a tree, suffix expressions, height |
| **Level-order** | Level by level (BFS) | Shortest path in unweighted tree, level grouping, zigzag |

**Why in-order on a BST is sorted.** The BST invariant says every key in the left
subtree is smaller than the root, and every key in the right subtree is larger. The
in-order rule "visit the whole left subtree, then the root, then the whole right
subtree" therefore emits all smaller keys, then the root, then all larger keys —
recursively. That is precisely a sorted (ascending) sequence.

### Recursive traversals

The recursive versions are three-line expressions of the orders above. The
recursion flips on **where the `visit` call sits**.

```cpp
void preOrder(const TreeNode* root) {
    if (!root) return;              // base case: empty subtree
    visit(root);                    // root first
    preOrder(root->left);
    preOrder(root->right);
}

void inOrder(const TreeNode* root) {
    if (!root) return;
    inOrder(root->left);
    visit(root);                    // root in the middle
    inOrder(root->right);
}

void postOrder(const TreeNode* root) {
    if (!root) return;
    postOrder(root->left);
    postOrder(root->right);
    visit(root);                    // root last
}
```

### Iterative traversals with an explicit stack

Recursion uses the call stack. We can make the stack **explicit** to avoid deep
recursion limits. Below is the **in-order** version, which must walk down the left
spine before visiting; the complete program in the
[next lesson](../12-binary-search-trees/README.md) also shows the iterative
pre-order and post-order variants.

```cpp
// In-order: walk left as far as possible, then backtrack and go right.
std::vector<int> inOrderIt(const TreeNode* root) {
    std::vector<int> out;
    std::stack<const TreeNode*> st;
    const TreeNode* cur = root;
    while (cur || !st.empty()) {
        while (cur) { st.push(cur); cur = cur->left; }
        cur = st.top(); st.pop();
        out.push_back(cur->val);
        cur = cur->right;
    }
    return out;
}
```

### Level-order traversal (BFS)

A **queue** visits nodes in the order they are discovered, which naturally
produces level-by-level output. Recording `q.size()` at the start of each round
snapshots exactly one level.

```cpp
std::vector<std::vector<int>> levelOrder(const TreeNode* root) {
    std::vector<std::vector<int>> levels;
    if (!root) return levels;
    std::queue<const TreeNode*> q;
    q.push(root);
    while (!q.empty()) {
        int sz = static_cast<int>(q.size());   // number of nodes on this level
        std::vector<int> level;
        for (int i = 0; i < sz; ++i) {
            const TreeNode* node = q.front(); q.pop();
            level.push_back(node->val);
            if (node->left)  q.push(node->left);
            if (node->right) q.push(node->right);
        }
        levels.push_back(std::move(level));
    }
    return levels;
}
```

## 6. Complexity Analysis

Let `h` be the **height** of the tree and `n` the number of nodes.

**Traversals.** Every traversal visits each node exactly once, so all are **O(n)**
time. The space depends on the mechanism:

| Traversal | Time | Space (auxiliary) | Notes |
|-----------|------|-------------------|-------|
| Pre-order (recursive) | O(n) | O(h) | Call stack depth = height |
| In-order (recursive) | O(n) | O(h) | Emits sorted order on a BST |
| Post-order (recursive) | O(n) | O(h) | Needed before freeing a tree |
| Pre/In/Post (iterative) | O(n) | O(h) | Replaces the call stack with an explicit `std::stack` |
| Level-order (BFS) | O(n) | O(w) | `w` = max nodes on any level (up to `n/2`) |

## 7. Common Patterns

These recur constantly across tree problems.

1. **DFS that returns a value up the stack.** Each recursive call returns a small
   result (a height, a count, a boolean) that its parent combines. Compute height,
   count nodes, diameter, and balance checks this way.
2. **DFS that returns a *tuple*.** When a node must report more than one quantity,
   return a small struct/`pair`/`tuple`. Diameter needs "height" *and* "best
   diameter so far"; validation needs "is valid" *and* "max value seen".
3. **Passing bounds (range) down instead of returning values up.** To validate a
   BST, carry an allowed `(low, high)` interval into each subtree.
4. **Level-order with a size snapshot for level problems.** Zigzag, right-side
   view, and "minimum depth" all reuse the `q.size()` trick.
5. **BFS vs DFS choice.**
   - Use **BFS** when the answer depends on *distance from the root* or *level*
     (minimum depth, level averages, zigzag). BFS finds the shallowest target first.
   - Use **DFS** for *structural* questions (height, path sums, subtree
     aggregates, LCA). DFS uses `O(h)` memory; BFS can use `O(n)` for wide trees.
6. **Serialize/deserialize with a marker for nulls.** A pre-order stream with a
   sentinel (e.g. `#` for `null`) lets you rebuild the exact tree, because the
   first value is always the root of the current subtree.

The diagram below traces a **post-order DFS** computing each node's height: the
calls recurse downward to the null base case, then each node returns its height
back up to its parent.

```mermaid
flowchart TD
    A["height(A) = 2"] --> B["height(B) = 1"]
    A --> C["height(C) = 0"]
    B --> D["height(D) = 0"]
    B --> E["height(E) = 0"]
    D --> D0["null -> -1"]
    D --> D1["null -> -1"]
    E --> E0["null -> -1"]
    E --> E1["null -> -1"]
```

*Figure 3 — Tree DFS recursion: descend to the null base cases, then return values bottom-up.*

## 8. Worked Example — Diameter of a Binary Tree

1. **Problem:** The diameter is the number of edges on the longest path between
   any two nodes in the tree. The path need not pass through the root. Find it.
2. **Intuition:** Any path either goes through a node (up one subtree, down the
   other) or lies entirely within one subtree. The best path through a node has
   length `leftHeight + rightHeight + 2` (counting the two edges down to each
   child). We must track the global best while computing heights.
3. **Approach:** A post-order DFS returns the **height** of each subtree, and as a
   side effect updates a running maximum using the two child heights. Returning
   the height lets the parent compute its own candidate.
4. **Solution:**
   ```cpp
   int diameterDFS(const TreeNode* node, int& best) {
       if (!node) return -1;                       // empty subtree height = -1
       int left  = diameterDFS(node->left,  best);
       int right = diameterDFS(node->right, best);
       // Path through this node uses one edge down each side.
       best = std::max(best, left + right + 2);
       return 1 + std::max(left, right);           // height of this subtree
   }
   int diameter(const TreeNode* root) {
       int best = 0;
       diameterDFS(root, best);
       return best;
   }
   ```
5. **Complexity:** O(n) time (each node once), O(h) space for the recursion.
6. **Edge cases:** empty tree (diameter `0`); single node (`0`); a chain
   (diameter equals its length, computed as a path that turns at some node).

---

> **Next:** [Practice — Trees and Traversals](practice.md)
