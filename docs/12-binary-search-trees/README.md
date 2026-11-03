# Binary Search Trees

> **Lesson 12 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — A **binary search tree (BST)** is a binary tree with one extra
> invariant — everything in a node's left subtree is smaller and everything in the
> right is larger. That single rule turns search, insert, and delete into a *path*
> from root to leaf, costing **O(h)** where `h` is the tree height: `O(log n)` when
> balanced, `O(n)` when degenerate.

## Table of Contents

- [1. The BST Invariant](#1-the-bst-invariant)
- [2. Visual Model](#2-visual-model)
- [3. Core Operations](#3-core-operations)
- [4. Implementation (C++)](#4-implementation-c)
- [5. Complexity Analysis](#5-complexity-analysis)
- [6. Worked Examples](#6-worked-examples)

---

## 1. The BST Invariant

A **binary search tree** is a binary tree satisfying the **BST invariant**, which
holds for **every** node `x`:

> Every key in the left subtree of `x` is `< x`, and every key in the right
> subtree of `x` is `> x`.

The invariant is **global**, not local: it constrains the *entire* subtree, not
just the immediate children. This is what lets binary-search logic work. The
ordering is what makes the in-order traversal from
[Lesson 11](../11-trees-and-traversals/README.md) emit keys in sorted order.

## 2. Visual Model

```mermaid
flowchart TD
    R["root = 8"]
    R -->|"left subtree: all < 8"| L["3"]
    R -->|"right subtree: all > 8"| M["10"]
    L -->|"all < 3"| L1["1"]
    L -->|"3 < x < 8"| L2["6"]
    M -->|"8 < x < 10"| M1["9"]
    M -->|"all > 10"| M2["14"]
```

*Figure 1 — The BST property: smaller keys go left, larger keys go right, at every node.*

## 3. Core Operations

### Search

Start at the root. Compare, then descend one level: go left if the target is
smaller, right if larger. Stop when you find the key or fall off the tree.

### Insert

Search for the key, and attach a new leaf where the search would have ended.

### Delete — three cases

Deletion is the interesting operation because removing a node may break the tree.

```mermaid
flowchart TD
    subgraph Case0["Case 0 — 0 children (leaf)"]
        direction TB
        L0["8"] --> L1["3"]
        L0 --> L2["10"]
        L1 --> L3["1 — delete: just unlink"]
    end
    subgraph Case1["Case 1 — 1 child"]
        direction TB
        O0["8"] --> O1["3"]
        O0 --> O2["10 — delete"]
        O2 --> O3["14 — only child takes its place"]
    end
    subgraph Case2["Case 2 — 2 children"]
        direction TB
        T0["8 — delete"] --> T1["3"]
        T0 --> T2["10"]
        T2 --> T3["9 — in-order successor"]
        T2 --> T4["14"]
        T3 -. "copy value up, then delete 9" .-> T0
    end
```

*Figure 2 — Deleting a node: unlink a leaf, splice past a single child, or replace with the in-order successor.*

- **Case 0 — no children:** just remove the node (set the parent's pointer to null).
- **Case 1 — one child:** replace the node with its only child ("splice" it out).
- **Case 2 — two children:** replace the node's value with its **in-order
  successor** (the smallest key in the right subtree), then recursively delete
  that successor — which now has at most one child. Using the **in-order
  predecessor** instead is equally valid.

> [!TIP]
> The **in-order successor** of a node with a right subtree is the **leftmost**
> node in that right subtree. The **in-order predecessor** is the **rightmost**
> node in the left subtree.

### Min, max, successor, predecessor

- **Minimum:** follow `left` pointers from the root as far as possible.
- **Maximum:** follow `right` pointers.
- **Successor of `k`:** the smallest key strictly greater than `k`.
- **Predecessor of `k`:** the largest key strictly less than `k`.

## 4. Implementation (C++)

The following program is complete and compiles with `g++ -std=c++17`. It defines a
`TreeNode`, all four traversals (recursive + iterative), and a `BST` class with the
core operations.

```cpp
#include <algorithm>
#include <climits>
#include <iostream>
#include <queue>
#include <stack>
#include <stack>
#include <string>
#include <utility>
#include <vector>

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    explicit TreeNode(int v) : val(v), left(nullptr), right(nullptr) {}
};

// ---------- Recursive DFS traversals ----------
void preOrder(const TreeNode* root, std::vector<int>& out) {
    if (!root) return;
    out.push_back(root->val);
    preOrder(root->left, out);
    preOrder(root->right, out);
}
void inOrder(const TreeNode* root, std::vector<int>& out) {
    if (!root) return;
    inOrder(root->left, out);
    out.push_back(root->val);
    inOrder(root->right, out);
}
void postOrder(const TreeNode* root, std::vector<int>& out) {
    if (!root) return;
    postOrder(root->left, out);
    postOrder(root->right, out);
    out.push_back(root->val);
}

// ---------- Iterative DFS traversals ----------
std::vector<int> preOrderIt(const TreeNode* root) {
    std::vector<int> out;
    if (!root) return out;
    std::stack<const TreeNode*> st;
    st.push(root);
    while (!st.empty()) {
        const TreeNode* node = st.top(); st.pop();
        out.push_back(node->val);
        if (node->right) st.push(node->right);
        if (node->left)  st.push(node->left);
    }
    return out;
}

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

std::vector<int> postOrderIt(const TreeNode* root) {
    std::vector<int> out;
    if (!root) return out;
    std::stack<const TreeNode*> st;
    st.push(root);
    while (!st.empty()) {
        const TreeNode* node = st.top(); st.pop();
        out.push_back(node->val);
        if (node->left)  st.push(node->left);
        if (node->right) st.push(node->right);
    }
    std::reverse(out.begin(), out.end());
    return out;
}

// ---------- Level-order (BFS) ----------
std::vector<std::vector<int>> levelOrder(const TreeNode* root) {
    std::vector<std::vector<int>> levels;
    if (!root) return levels;
    std::queue<const TreeNode*> q;
    q.push(root);
    while (!q.empty()) {
        int sz = static_cast<int>(q.size());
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

// ---------- Binary Search Tree ----------
class BST {
public:
    BST() : root_(nullptr) {}
    ~BST() { destroy(root_); }
    BST(const BST&) = delete;             // no shallow copies of raw pointers
    BST& operator=(const BST&) = delete;

    void insert(int key) { root_ = insert(root_, key); }
    void remove(int key) { root_ = remove(root_, key); }

    bool search(int key) const {
        const TreeNode* cur = root_;
        while (cur) {
            if (key == cur->val) return true;
            cur = (key < cur->val) ? cur->left : cur->right;
        }
        return false;
    }

    const TreeNode* minNode() const { return minNode(root_); }
    const TreeNode* maxNode() const { return maxNode(root_); }
    const TreeNode* root() const { return root_; }

    // Smallest key strictly greater than `key` (works even if `key` is absent).
    const TreeNode* successor(int key) const {
        const TreeNode* succ = nullptr;
        const TreeNode* cur = root_;
        while (cur) {
            if (key < cur->val) { succ = cur; cur = cur->left; }
            else cur = cur->right;
        }
        return succ;
    }

    // Largest key strictly less than `key`.
    const TreeNode* predecessor(int key) const {
        const TreeNode* pred = nullptr;
        const TreeNode* cur = root_;
        while (cur) {
            if (key > cur->val) { pred = cur; cur = cur->right; }
            else cur = cur->left;
        }
        return pred;
    }

private:
    TreeNode* root_;

    static void destroy(TreeNode* node) {
        if (!node) return;
        destroy(node->left);
        destroy(node->right);
        delete node;
    }

    static TreeNode* insert(TreeNode* node, int key) {
        if (!node) return new TreeNode(key);
        if (key < node->val)       node->left  = insert(node->left, key);
        else if (key > node->val)  node->right = insert(node->right, key);
        return node;                          // duplicates are ignored
    }

    static const TreeNode* minNode(const TreeNode* node) {
        while (node && node->left) node = node->left;
        return node;
    }
    static TreeNode* minNode(TreeNode* node) {   // non-const overload for remove()
        while (node && node->left) node = node->left;
        return node;
    }
    static const TreeNode* maxNode(const TreeNode* node) {
        while (node && node->right) node = node->right;
        return node;
    }

    static TreeNode* remove(TreeNode* node, int key) {
        if (!node) return nullptr;
        if (key < node->val) {
            node->left = remove(node->left, key);
        } else if (key > node->val) {
            node->right = remove(node->right, key);
        } else {
            // Found the node to delete.
            if (!node->left) {                 // Case 0 or Case 1 (no left child)
                TreeNode* right = node->right;
                delete node;
                return right;
            }
            if (!node->right) {                // Case 1 (no right child)
                TreeNode* left = node->left;
                delete node;
                return left;
            }
            // Case 2: two children — use the in-order successor.
            TreeNode* succ = minNode(node->right);   // leftmost of right subtree
            node->val = succ->val;
            node->right = remove(node->right, succ->val);
        }
        return node;
    }
};

// ---------- Demo ----------
static void print(const std::string& label, const std::vector<int>& v) {
    std::cout << label;
    for (std::size_t i = 0; i < v.size(); ++i)
        std::cout << (i ? " " : "") << v[i];
    std::cout << '\n';
}

int main() {
    BST tree;
    for (int key : {8, 3, 10, 1, 6, 14, 4, 7, 13}) tree.insert(key);

    std::vector<int> pre, in, post;
    preOrder(tree.root(), pre);
    inOrder(tree.root(), in);
    postOrder(tree.root(), post);

    print("pre-order  (rec):", pre);
    print("in-order   (rec):", in);      // sorted, proves the BST invariant
    print("post-order (rec):", post);
    print("pre-order  (it) :", preOrderIt(tree.root()));
    print("in-order   (it) :", inOrderIt(tree.root()));
    print("post-order (it) :", postOrderIt(tree.root()));

    std::cout << "search 6 -> " << (tree.search(6) ? "found" : "missing") << '\n';
    std::cout << "min = " << tree.minNode()->val
              << ", max = " << tree.maxNode()->val << '\n';

    // successor of 6 is 7; predecessor of 6 is 4
    std::cout << "successor(6) = " << tree.successor(6)->val << '\n';
    std::cout << "predecessor(6) = " << tree.predecessor(6)->val << '\n';

    // Delete a two-child node (8), then re-check in-order.
    tree.remove(8);
    inOrder(tree.root(), in);
    print("in-order after remove(8):", in);

    for (const auto& level : levelOrder(tree.root())) {
        std::cout << "level:";
        for (int v : level) std::cout << ' ' << v;
        std::cout << '\n';
    }
    return 0;
}
```

### C# note

.NET ships a ready-made balanced search tree, `SortedSet<T>` (and the key/value
`SortedDictionary<TKey, TValue>`). Both are **red-black trees** — so they stay
balanced and guarantee `O(log n)` operations, unlike a hand-rolled BST.

```csharp
using System;
using System.Collections.Generic;

var sorted = new SortedSet<int> { 8, 3, 10, 1, 6, 14, 4, 7, 13 };

Console.WriteLine(sorted.Contains(6));   // True, O(log n)
Console.WriteLine(sorted.Min);           // 1

foreach (var v in sorted)                // enumerates in sorted order
    Console.Write($"{v} ");               // 1 3 4 6 7 8 10 13 14

// Successor: GetViewBetween(a, max) yields values >= a in sorted order.
```

## 5. Complexity Analysis

Let `h` be the **height** of the tree and `n` the number of nodes.

**BST operations.** Search, insert, delete, min/max, and successor/predecessor
each walk from the root to a leaf, so they cost **O(h)**.

| Operation | Average (balanced, `h = log n`) | Worst (degenerate, `h = n`) | Space |
|-----------|-------------------------------|-----------------------------|-------|
| Search | O(log n) | O(n) | O(1) iterative, O(h) recursive |
| Insert | O(log n) | O(n) | O(1) iterative, O(h) recursive |
| Delete | O(log n) | O(n) | O(1) iterative, O(h) recursive |
| Min / Max | O(log n) | O(n) | O(1) |
| Successor / Predecessor | O(log n) | O(n) | O(1) |
| In-order traversal (sorted) | O(n) | O(n) | O(h) |

> [!WARNING]
> The guarantee is **O(h)**, *not* `O(log n)`. Inserting already-sorted data
> (`1, 2, 3, …`) into a plain BST produces a degenerate chain of height `n − 1`,
> degrading every operation to **O(n)**. Keeping `h = O(log n)` — by **balancing** —
> is the entire motivation for AVL and red-black trees in the
> [balanced trees lesson](../13-balanced-trees/README.md).

**Why height matters.** A balanced tree with `n` nodes has `h ≈ log₂ n`; each
comparison on the root-to-leaf path halves the remaining candidates, exactly like
binary search. A perfect tree of height `h` holds `2^(h+1) − 1` nodes, so
`h = log₂(n + 1) − 1`.

## 6. Worked Examples

### Example 1 — Validate a Binary Search Tree

1. **Problem:** Given the root of a binary tree, determine whether it is a valid
   BST.
2. **Intuition:** It is *not* enough to check each node against its two children.
   A distant descendant can violate the ordering. Every node must satisfy a
   **range** inherited from its ancestors.
3. **Approach:** DFS carrying `(low, high)`, the open interval the current node's
   value must lie within. Going left tightens `high` to the current value; going
   right tightens `low`. Empty nodes are valid.
4. **Solution:**
   ```cpp
   bool isValidBST(const TreeNode* node, long long low, long long high) {
       if (!node) return true;                       // empty subtree is valid
       if (node->val <= low || node->val >= high) return false;  // out of range
       return isValidBST(node->left, low, node->val) &&
              isValidBST(node->right, node->val, high);
   }
   bool isValidBST(const TreeNode* root) {
       return isValidBST(root, LLONG_MIN, LLONG_MAX);
   }
   ```
5. **Complexity:** O(n) time (each node visited once), O(h) space for the stack.
6. **Edge cases:** a single node (valid); duplicate keys (invalid — BST is strict);
   values at `INT_MIN`/`INT_MAX` (use `long long` bounds to avoid overflow).

> [!TIP]
> An alternative O(n) check: run an in-order traversal and confirm the output is
> strictly increasing. Keep the previous value in a pointer/long long rather than a
> whole vector to save memory.

### Example 2 — Lowest Common Ancestor (LCA) of a BST

1. **Problem:** Given a BST and two node values `p` and `q`, return their lowest
   common ancestor — the deepest node that has both `p` and `q` in its subtree.
2. **Intuition:** In a BST, the BST property tells you *where* to go. If both
   targets are smaller than the current node, the LCA is to the left; if both are
   larger, it is to the right; otherwise the current node *splits* them and must be
   the LCA.
3. **Approach:** Start at the root. While the current node is not between the
   targets, descend toward them. The first node whose value lies between `p` and
   `q` (inclusive) is the answer.
4. **Solution:**
   ```cpp
   TreeNode* lowestCommonAncestor(TreeNode* root, int p, int q) {
       TreeNode* cur = root;
       while (cur) {
           if (p < cur->val && q < cur->val)      cur = cur->left;   // both smaller
           else if (p > cur->val && q > cur->val) cur = cur->right;  // both larger
           else return cur;                       // split point (or one equals cur)
       }
       return nullptr;
   }
   ```
5. **Complexity:** O(h) time, O(1) space (iterative) — a single root-to-node walk.
6. **Edge cases:** one target is an ancestor of the other (that ancestor is the
   LCA); `p == q`; missing targets (assume both exist per problem contract).
   For a *general* binary tree, use recursion returning non-null only when a side
   contains a target; that runs O(n).

---

> **Next:** [Practice — Binary Search Trees](practice.md)
