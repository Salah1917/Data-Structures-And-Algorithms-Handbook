# Balanced Trees

> **Lesson 13 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — A plain binary search tree degrades to O(n) when it becomes a chain;
> **balanced trees** (AVL, red-black, B-trees) keep height at O(log n) so
> search/insert/delete stay O(log n) worst case. AVL trees use **rotations** to
> enforce a strict balance factor; red-black trees relax the shape for cheaper
> updates; B-trees go wide and shallow to minimize disk I/O.

## Table of Contents

- [1. Why Balance Matters](#1-why-balance-matters)
- [2. Visual Model](#2-visual-model)
- [3. Formal Definitions](#3-formal-definitions)
- [4. AVL Trees and Rotations](#4-avl-trees-and-rotations)
- [5. AVL Insert and Delete](#5-avl-insert-and-delete)
- [6. Red-Black Trees](#6-red-black-trees)
- [7. B-Trees and Databases](#7-b-trees-and-databases)
- [8. Complexity Analysis](#8-complexity-analysis)

---

## 1. Why Balance Matters

In [Binary Search Trees](../12-binary-search-trees/README.md) you learned that a
binary search tree (BST) gives O(log n) search **if it is balanced**. But a BST
only enforces one rule: *left subtree keys < node key < right subtree keys*. It
says nothing about **shape**.

Insert `1, 2, 3, 4, 5` in order into an empty BST and every new key goes to the
right. You get a linked list wearing a tree costume:

```text
1
 \
  2
   \
    3
     \
      4
       \
        5
```

Searching for `5` now costs 5 comparisons instead of ~3. For `n` keys inserted in
sorted order, search costs **O(n)** — no better than a linked list. The fix is to
keep the tree **balanced**: force the heights of every node's two subtrees to stay
close, so the height stays proportional to `log n`.

Think of a mobile hanging from the ceiling. If you pile every weight on one side,
it tilts and the chain of dependencies grows long. A balanced mobile keeps every
branch roughly the same depth, so any ornament is only a few steps from the top.

> [!NOTE]
> **Height vs. size.** *Size* is the number of nodes. *Height* is the number of
> edges on the longest root-to-leaf path. A balanced tree has height
> `≈ log₂(size)`; a degenerate one has height `size − 1`. Every tree operation is
> bounded by the *height*, not the size — which is exactly why height is the thing
> we control.

## 2. Visual Model

The two trees below hold the same seven keys. The left is balanced (height 2);
the right is degenerate (height 6).

```mermaid
flowchart TD
    subgraph Balanced["Balanced — height stays O(log n)"]
        direction TB
        B4["4"] --> B2["2"]
        B4 --> B6["6"]
        B2 --> B1["1"]
        B2 --> B3["3"]
        B6 --> B5["5"]
        B6 --> B7["7"]
    end
    subgraph Degenerate["Degenerate — height becomes O(n)"]
        direction TB
        D1["1"] --> D2["2"]
        D2 --> D3["3"]
        D3 --> D4["4"]
        D4 --> D5["5"]
        D5 --> D6["6"]
        D6 --> D7["7"]
    end
```

*Figure 1 — Same keys, wildly different heights: O(log n) versus O(n) search cost.*

A balanced tree of `n` nodes has a height that grows like a logarithm, so adding
one more *level* roughly doubles the number of nodes it can hold. That is the
entire magic of balance.

```mermaid
flowchart LR
    N1["height 1 → up to 1 node"] --> N2["height 2 → up to 3 nodes"]
    N2 --> N3["height 3 → up to 7 nodes"]
    N3 --> N4["height h → up to 2^h - 1 nodes"]
```

*Figure 2 — A complete tree of height `h` holds up to `2^h − 1` nodes, so `h = Θ(log n)`.*

## 3. Formal Definitions

| Term | Definition |
|------|-----------|
| **Height of a node** | Number of edges on the longest path from that node down to a leaf. A leaf has height 0; an empty subtree has height −1 (we use 0 for a null *node*). |
| **Balance factor (BF)** | For a node, `BF = height(left) − height(right)`. |
| **AVL tree** | A BST where every node has `BF ∈ {−1, 0, +1}`. Invented by Adelson-Velsky and Landis (1962) — the first self-balancing BST. |
| **Red-black tree** | A BST with a color bit per node satisfying five invariants that force height ≤ 2·log₂(n+1). |
| **B-tree of order m** | A balanced multi-way search tree where every node holds many keys and has many children, tuned so the tree is *shallow* and each node matches a disk block. |

Key invariants to remember:

- **BST invariant:** for every node, all keys in the left subtree are smaller and
  all keys in the right subtree are larger.
- **AVL invariant:** `|BF| ≤ 1` at every node.

## 4. AVL Trees and Rotations

An AVL tree repairs itself after every insert or delete using **rotations** —
local pointer surgery that changes the tree's shape *without* breaking the BST
ordering. There are four imbalanced cases, named by the path from the offending
node to the too-tall grandchild:

- **LL** (left-left) → one **right** rotation.
- **RR** (right-right) → one **left** rotation.
- **LR** (left-right) → **left** then **right** rotation (a double rotation).
- **RL** (right-left) → **right** then **left** rotation.

### 4.1 Single rotations: LL and RR

```mermaid
flowchart TD
    subgraph LL["Case LL — before: right-rotate at z"]
        direction TB
        Z1["z (BF +2)"] --> Y1["y (BF +1)"]
        Z1 --> T4a["T4"]
        Y1 --> X1["x"]
        Y1 --> T3a["T3"]
        X1 --> T1a["T1"]
        X1 --> T2a["T2"]
    end
    subgraph LLafter["Case LL — after"]
        direction TB
        Y1b["y"] --> X1b["x"]
        Y1b --> Z1b["z"]
        X1b --> T1b["T1"]
        X1b --> T2b["T2"]
        Z1b --> T3b["T3"]
        Z1b --> T4b["T4"]
    end
    LL --> LLafter
    subgraph RR["Case RR — before: left-rotate at z"]
        direction TB
        Z2["z (BF -2)"] --> T1c["T1"]
        Z2 --> Y2["y (BF -1)"]
        Y2 --> T2c["T2"]
        Y2 --> X2["x"]
        X2 --> T3c["T3"]
        X2 --> T4c["T4"]
    end
    subgraph RRafter["Case RR — after"]
        direction TB
        Y2b["y"] --> Z2b["z"]
        Y2b --> X2b["x"]
        Z2b --> T1d["T1"]
        Z2b --> T2d["T2"]
        X2b --> T3d["T3"]
        X2b --> T4d["T4"]
    end
    RR --> RRafter
```

*Figure 3 — The single rotations. LL fixes a left-heavy node with a right rotation; RR fixes a right-heavy node with a left rotation.*

### 4.2 Double rotations: LR and RL

A double rotation is just two single rotations in sequence. If the imbalance
"zig-zags" (a left child whose right subtree is taller), one rotation alone is not
enough.

```mermaid
flowchart TD
    subgraph LR["Case LR — zig-zag left child"]
        direction TB
        Z3["z (BF +2)"] --> Y3["y (BF -1)"]
        Z3 --> T4e["T4"]
        Y3 --> T1e["T1"]
        Y3 --> X3["x"]
        X3 --> T2e["T2"]
        X3 --> T3e["T3"]
    end
    LR --> FIX1["left-rotate at y, then right-rotate at z"]
    FIX1 --> LRa["after: x becomes the root, z and y are its children"]
    subgraph RL["Case RL — zig-zag right child"]
        direction TB
        Z4["z (BF -2)"] --> T1f["T1"]
        Z4 --> Y4["y (BF +1)"]
        Y4 --> X4["x"]
        Y4 --> T4f["T4"]
        X4 --> T2f["T2"]
        X4 --> T3f["T3"]
    end
    RL --> FIX2["right-rotate at y, then left-rotate at z"]
    FIX2 --> RLa["after: x becomes the root, z and y are its children"]
```

*Figure 4 — The double rotations. LR = rotate left on `y` then right on `z`; RL is its mirror.*

> [!TIP]
> To remember which case you are in, walk from the unbalanced node toward the
> taller side: **same direction twice** (LL, RR) → single rotation;
> **direction then the opposite** (LR, RL) → double rotation. A double rotation is
> literally the single rotation of the *child* first, which converts the zig-zag
> into a straight line.

## 5. AVL Insert and Delete

**Insert** is an ordinary BST insert followed by a walk back up, re-checking the
balance factor and rotating where needed (at most one rotation, single or double,
restores balance after an insert).

**Delete** is the tricky one. After removing a node, the height of a subtree can
drop, and rebalancing along the path back to the root may require **multiple**
rotations — unlike insert. The code below handles both.

```cpp
#include <algorithm>
#include <stdexcept>

struct Node {
    int key, height;
    Node *left, *right;
    explicit Node(int k) : key(k), height(1), left(nullptr), right(nullptr) {}
};

int height(Node* n) { return n ? n->height : 0; }
int balanceFactor(Node* n) { return n ? height(n->left) - height(n->right) : 0; }
void update(Node* n) { n->height = 1 + std::max(height(n->left), height(n->right)); }

// Case LL: y is left child, z is unbalanced. Raise y over z.
Node* rotateRight(Node* z) {
    Node* y = z->left;
    Node* T3 = y->right;
    y->right = z;
    z->left = T3;
    update(z);
    update(y);
    return y;
}

// Case RR: y is right child, z is unbalanced. Raise y over z.
Node* rotateLeft(Node* z) {
    Node* y = z->right;
    Node* T2 = y->left;
    y->left = z;
    z->right = T2;
    update(z);
    update(y);
    return y;
}

// Restore the AVL invariant at n after its subtrees changed.
Node* rebalance(Node* n) {
    update(n);
    int bf = balanceFactor(n);
    if (bf > 1) {                          // left-heavy
        if (balanceFactor(n->left) < 0)    // LR: fix the zig-zag first
            n->left = rotateLeft(n->left);
        return rotateRight(n);             // LL (or after LR's first step)
    }
    if (bf < -1) {                         // right-heavy
        if (balanceFactor(n->right) > 0)   // RL: fix the zig-zag first
            n->right = rotateRight(n->right);
        return rotateLeft(n);              // RR (or after RL's first step)
    }
    return n;
}

Node* insert(Node* n, int key) {
    if (!n) return new Node(key);
    if (key < n->key)      n->left  = insert(n->left, key);
    else if (key > n->key) n->right = insert(n->right, key);
    else return n;                          // duplicate keys ignored
    return rebalance(n);
}

Node* minNode(Node* n) {
    while (n->left) n = n->left;
    return n;
}

Node* erase(Node* n, int key) {
    if (!n) return nullptr;
    if (key < n->key)      n->left  = erase(n->left, key);
    else if (key > n->key) n->right = erase(n->right, key);
    else {
        if (!n->left || !n->right) {        // 0 or 1 child: splice it out
            Node* child = n->left ? n->left : n->right;
            delete n;
            return child;
        }
        Node* succ = minNode(n->right);     // 2 children: copy successor, delete it
        n->key = succ->key;
        n->right = erase(n->right, succ->key);
    }
    return rebalance(n);                    // may rotate on the way back up
}
```

> [!WARNING]
> On **delete**, rebalancing is not "done" after the first rotation the way it is
> on insert. The recursion above calls `rebalance` at every ancestor, which is
> what keeps the whole path correct. Skipping ancestors can leave a distant node
> with `|BF| = 2`.

## 6. Red-Black Trees

An AVL tree is strict: `|BF| ≤ 1`. Red-black trees (RBTs) relax the shape rule in
exchange for a cheaper rebalance. Each node carries one bit of color, and five
invariants hold:

1. Every node is **red** or **black**.
2. The **root** is black.
3. Every **leaf (null)** counts as black.
4. A **red** node has only black children (no two reds in a row).
5. Every root-to-leaf path contains the **same number of black nodes**
   (equal *black-height*).

```mermaid
flowchart TD
    R["10 · black"] --> L["5 · red"]
    R --> RR["15 · red"]
    L --> LL["null · black"]
    L --> LR["7 · black"]
    RR --> RL["13 · black"]
    RR --> RRR["17 · black"]
```

*Figure 5 — A valid red-black tree. No red node has a red child, and every path from the root passes through the same number of black nodes.*

The five invariants force the tree to be roughly balanced: the longest path (reds
and blacks) is at most twice the shortest (all blacks), so height ≤ 2·log₂(n+1).
That is slightly *worse* than AVL's ~1.44·log₂ n, but RBTs need fewer rotations on
average, which pays off when insertions and deletions dominate.

| Property | AVL | Red-Black |
|----------|-----|-----------|
| Balance strictness | balance factor within ±1 | height ≤ 2·log₂(n+1) |
| Height | ~1.44·log₂ n | ~2·log₂ n |
| Search | Faster (shorter) | Slightly slower (taller) |
| Insert/delete | More rotations | Fewer rotations (O(1) amortized rotations) |
| Used by | Databases, memory indexes | `std::map`/`std::set`, Java `TreeMap`, Linux CFS scheduler |

> [!NOTE]
> C++'s `std::map`, `std::set`, `std::multimap`, and `std::multiset` are typically
> implemented as red-black trees, guaranteeing O(log n) worst-case operations
> (unlike the hash containers, which are O(1) average but O(n) worst case).

## 7. B-Trees and Databases

A B-tree of order `m` generalizes the BST: each node holds up to `m − 1` sorted
keys and up to `m` children. This makes the tree **wide and shallow**, which is
exactly what you want when data lives on disk.

The reason is the **memory hierarchy**. Reading a node from RAM costs ~100 ns;
reading a disk page costs ~100,000 ns (SSD) or milliseconds (HDD). A binary tree
with a billion keys has height ~30 — up to 30 disk seeks per lookup. A B-tree
packs hundreds of keys per node so each node is one disk page, cutting the height
to 3–4. The win is not asymptotics (both are O(log n)) but the **constant factor
hidden in the number of I/O operations**.

```mermaid
flowchart TD
    ROOT["root: 30 | 60"]
    ROOT --> C1["node: 10 | 20"]
    ROOT --> C2["node: 40 | 50"]
    ROOT --> C3["node: 70 | 80"]
    C1 --> K1["keys 1..9"]
    C1 --> K2["keys 11..19"]
    C1 --> K3["keys 21..29"]
    C2 --> K4["keys 31..39"]
    C2 --> K5["keys 41..49"]
    C3 --> K6["keys 61..69"]
    C3 --> K7["keys 71..79"]
```

*Figure 6 — A B-tree of order 3: one node = one disk page, so the tree stays only a few levels deep.*

B+ trees (a B-tree variant storing all keys in the leaves and linking them) back
essentially every relational database index and most filesystems (NTFS, ext4,
Btrfs). We revisit them briefly in
[Tries and advanced trees](../15-tries/README.md).

## 8. Complexity Analysis

| Operation | BST (average) | BST (worst) | AVL (worst) | Red-Black (worst) |
|-----------|---------------|-------------|-------------|-------------------|
| Search | O(log n) | O(n) | O(log n) | O(log n) |
| Insert | O(log n) | O(n) | O(log n) | O(log n) |
| Delete | O(log n) | O(n) | O(log n) | O(log n) |
| Min / Max | O(log n) | O(n) | O(log n) | O(log n) |
| Height bound | Θ(log n) | `n − 1` | ≤ ~1.44·log₂ n | ≤ 2·log₂(n+1) |
| In-order traversal | O(n) | O(n) | O(n) | O(n) |

The BST average column assumes **random** insert order. The worst column is the
sorted-insert pathology from Section 1. Balanced trees remove that worst case by
paying a few O(1) pointer rotations per update.

---

> **Next:** [Practice — Balanced Trees](practice.md)
