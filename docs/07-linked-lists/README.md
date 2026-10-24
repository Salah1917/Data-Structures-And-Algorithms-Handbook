# Linked Lists

> **Lesson 07 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — A linked list stores each element in a **node** that holds the data
> plus a **pointer** to the next node. It trades the array's fast random access
> for **O(1) insertion and deletion** once you already hold the position, and it
> grows dynamically without reallocating a contiguous block.

## Table of Contents

- [1. Intuition](#1-intuition)
- [2. Visual Model](#2-visual-model)
- [3. Formal Definition](#3-formal-definition)
- [4. Core Operations](#4-core-operations)
- [5. Implementation (C++)](#5-implementation-c)
- [6. Complexity Analysis](#6-complexity-analysis)

---

## 1. Intuition

An **array** is a row of lockers glued to the floor: the 5th locker is always
five steps from the start, so you can jump straight to it. But if you want to
insert a locker in the middle, you must slide everything to the right.

A **linked list** is a treasure hunt. Each clue card tells you the treasure value
and *where the next clue is hidden*. To find the last treasure you must follow the
clues one by one — but adding a new clue in the middle costs nothing more than
**rewriting one card's address**. No sliding required.

That single trade defines everything:

| You want… | Array wins | Linked list wins |
|-----------|-----------|------------------|
| Access by index | O(1) | O(n) |
| Insert/delete at a known node | O(n) | O(1) |
| Memory locality (CPU cache) | Excellent | Poor |
| Dynamic size (no resize) | Costs copies | Free |

> [!NOTE]
> The list itself is a **chain of pointers**. The moment you lose the pointer to
> the rest of the chain, the whole suffix of the list becomes unreachable — the
> single most common linked-list bug.

## 2. Visual Model

A node is just **data + a pointer**. That's the whole idea.

```mermaid
flowchart LR
    subgraph N["A single node"]
        direction LR
        D["data: 10"] --- P["next pointer"]
    end
    P -->|"stores address of"| M["next node"]
```

*Figure 1 — A node bundles a value with a pointer to the following node.*

Chaining nodes gives a **singly linked list**, where every node points only
forward (ending at `null`). A **doubly linked list** also stores a `prev`
pointer so you can walk backward.

```mermaid
flowchart LR
    subgraph S["Singly linked list"]
        direction LR
        S1["10"] --> S2["20"] --> S3["30"] --> SN["null"]
    end
    subgraph D2["Doubly linked list"]
        direction LR
        D1["10"] <--> D2n["20"] <--> D3["30"] --> DN["null"]
    end
```

*Figure 2 — Singly linked nodes point forward; doubly linked nodes point both ways.*

A **circular** list wires the last node's `next` back to the head, so traversal
never hits `null`.

```mermaid
flowchart LR
    A["10"] --> B["20"] --> C["30"] --> A
```

*Figure 3 — In a circular list the tail points back to the head.*

> [!TIP]
> Real-world analogy: a **music playlist on shuffle-free "repeat all"** is a
> circular list. A **browser back/forward history** is a doubly linked list.

## 3. Formal Definition

A **linked list** is a linear collection of **nodes**. Each node contains:

- `data` — the stored value, and
- one or more **pointers** that reference other nodes.

Definitions you will use throughout this handbook:

- **Head** — the first node. It is the only entry point into a singly linked
  list (losing it loses the list).
- **Tail** — the last node, whose `next` is `null` (or the head, if circular).
- **Length / size `n`** — the number of nodes.
- **Empty list** — `head == null`.

Invariants to preserve after every operation:

1. `head` references exactly one chain; there are no unintended cycles.
2. Following `next` from the head visits every node exactly once and ends at
   `null` (or returns to the head if circular).
3. For a doubly linked list, `node->next->prev == node` and
   `node->prev->next == node` for every interior node.

> [!NOTE]
> A linked list is a **dynamic** structure: nodes are allocated and freed
> individually, so insertion never needs to shift or copy existing elements.

## 4. Core Operations

### 4.1 Traversal, length, and search

All three walk the chain once, from head to tail — **O(n)**. There is no
shortcut: a linked list has no index arithmetic.

```cpp
Node* cur = head;
while (cur != nullptr) {
    // ... do something with cur->data ...
    cur = cur->next;      // advance the pointer
}
```

### 4.2 Insert at head — O(1)

Two lines, no traversal. This is why a stack maps perfectly onto a linked list.

```mermaid
flowchart LR
    X["new node 5"] -->|"1. new->next = head"| H["old head 10"]
    H --> B["20"] --> C["30"] --> Nul["null"]
```

*Figure 4 — Head insertion rewires one pointer: `new->next = head; head = new`.*

### 4.3 Insert at tail or middle — O(n)

To append, you must first **find the tail** by walking all `n` nodes, then set
`tail->next = new`. Inserting "at position k" is the same: walk `k` steps, then
splice. The splice itself is O(1), but reaching the spot is O(n).

> [!TIP]
> Keep a **tail pointer** to make appends O(1). That is exactly what a queue
> does (see [Stacks & Queues](../08-stacks-and-queues/README.md)).

### 4.4 Delete a node — O(1) if you hold the predecessor

Removing a node `x` means making its predecessor skip it:
`prev->next = x->next`. You need the **predecessor**, which is why deletion in a
singly linked list is O(n) unless you already have (or can find in O(1)) `prev`.
In a **doubly linked list** the node knows its own `prev`, so deletion given the
node is genuinely O(1).

### 4.5 Dummy / sentinel nodes

A **dummy** (sentinel) node is a throwaway node placed before the head (and after
the tail in a doubly linked list). It removes the special cases for "the list is
empty", "we are inserting at the head", and "we are deleting the head", because
there is always a predecessor to point at.

```cpp
Node dummy(0);      // lives on the stack, never deleted
dummy.next = head;
Node* prev = &dummy;
// ... mutate through prev; then:
head = dummy.next;  // read the new head back out
```

| Operation | Description | Singly | Doubly |
|-----------|-------------|--------|--------|
| Insert at head | prepend | O(1) | O(1) |
| Insert at tail (with tail ptr) | append | O(1) | O(1) |
| Insert at tail (head only) | append | O(n) | O(n) |
| Insert at position k | splice | O(k) | O(k) |
| Delete at head | remove first | O(1) | O(1) |
| Delete given node (have `prev`) | unlink | O(1) | O(1) |
| Delete given node (only node ptr) | unlink | O(n) | O(1) |
| Delete value v | search + unlink | O(n) | O(n) |
| Search / access by position k | walk | O(n) | O(k) |

*Justification: the splice itself is O(1); the O(n) entries come from the walk
needed to reach the position.*

## 5. Implementation (C++)

A complete, compilable **singly linked list** with a `main()` demo. Only the
standard library is used.

```cpp
#include <iostream>
#include <string>

// A node owns a value and a pointer to the next node.
struct Node {
    int data;
    Node* next;
    explicit Node(int value) : data(value), next(nullptr) {}
};

class SinglyLinkedList {
public:
    Node* head = nullptr;

    ~SinglyLinkedList() { clear(); }

    // Free every node. Without this, each node leaks.
    void clear() {
        while (head != nullptr) {
            Node* doomed = head;
            head = head->next;
            delete doomed;
        }
    }

    void pushFront(int value) {          // O(1)
        Node* node = new Node(value);
        node->next = head;
        head = node;
    }

    Node* tail() const {                 // O(n)
        Node* cur = head;
        while (cur != nullptr && cur->next != nullptr) cur = cur->next;
        return cur;
    }

    void pushBack(int value) {           // O(n) without a tail pointer
        Node* node = new Node(value);
        if (head == nullptr) { head = node; return; }
        tail()->next = node;
    }

    int length() const {                 // O(n)
        int count = 0;
        for (Node* cur = head; cur != nullptr; cur = cur->next) ++count;
        return count;
    }

    bool search(int value) const {       // O(n)
        for (Node* cur = head; cur != nullptr; cur = cur->next)
            if (cur->data == value) return true;
        return false;
    }

    // Delete the first node holding value. Dummy node removes head special-cases.
    void deleteValue(int value) {        // O(n)
        Node dummy(0);                   // stack sentinel, never heap-allocated
        dummy.next = head;
        Node* prev = &dummy;
        while (prev->next != nullptr && prev->next->data != value)
            prev = prev->next;
        if (prev->next != nullptr) {
            Node* doomed = prev->next;
            prev->next = doomed->next;
            delete doomed;
        }
        head = dummy.next;               // if we removed the head, refresh it
    }

    // In-place iterative reversal. Returns the new head.
    Node* reverse() {                    // O(n) time, O(1) space
        Node* prev = nullptr;
        Node* cur = head;
        while (cur != nullptr) {
            Node* next = cur->next;      // save the rest before overwriting
            cur->next = prev;            // flip the pointer
            prev = cur;                  // advance prev
            cur = next;                  // advance cur
        }
        head = prev;
        return head;
    }

    void print(const std::string& label) const {
        std::cout << label << ": ";
        for (Node* cur = head; cur != nullptr; cur = cur->next)
            std::cout << cur->data << (cur->next ? " -> " : "");
        std::cout << "\n";
    }
};

int main() {
    SinglyLinkedList list;
    for (int i = 1; i <= 5; ++i) list.pushBack(i);   // 1 -> 2 -> 3 -> 4 -> 5
    list.print("built");

    list.pushFront(0);                                // O(1)
    list.print("pushFront 0");

    list.deleteValue(3);
    list.print("delete 3");

    std::cout << "length = " << list.length() << "\n";
    std::cout << "search 4 = " << std::boolalpha << list.search(4) << "\n";

    list.reverse();
    list.print("reversed");
    return 0;                                         // destructor frees all nodes
}
```

A **doubly linked list** adds `prev` and a tail sentinel, enabling O(1) deletion
given a node and backward traversal.

```cpp
#include <iostream>

struct DNode {
    int data;
    DNode* prev;
    DNode* next;
    explicit DNode(int v) : data(v), prev(nullptr), next(nullptr) {}
};

class DoublyLinkedList {
    DNode* head = nullptr;   // sentinel
    DNode* tail = nullptr;   // sentinel
public:
    DoublyLinkedList() {
        head = new DNode(0);
        tail = new DNode(0);
        head->next = tail;
        tail->prev = head;
    }
    ~DoublyLinkedList() {            // free real nodes and both sentinels
        while (head->next != tail) {
            DNode* doomed = head->next;
            head->next = doomed->next;
            delete doomed;
        }
        delete head;
        delete tail;
    }

    void pushBack(int value) {              // O(1) thanks to the tail sentinel
        DNode* node = new DNode(value);
        node->prev = tail->prev;
        node->next = tail;
        tail->prev->next = node;
        tail->prev = node;
    }

    void erase(DNode* node) {               // O(1): the node knows its neighbors
        node->prev->next = node->next;
        node->next->prev = node->prev;
        delete node;
    }

    void print() const {
        for (DNode* cur = head->next; cur != tail; cur = cur->next)
            std::cout << cur->data << " ";
        std::cout << "\n";
    }
};
```

### A brief C# note

C# has no raw pointers in normal code; lists are built from **references** and
freed by the **garbage collector**. The framework provides a ready-made doubly
linked list.

```csharp
using System.Collections.Generic;

var list = new LinkedList<int>();
list.AddLast(1);
list.AddLast(2);
var node = list.Find(2);   // O(n); node references make removal O(1)
list.Remove(node);         // O(1) given the node
// No manual free: the GC reclaims nodes once nothing references them.
```

### Memory management in C++

Every `new` you write must be matched by a `delete`, or nodes leak. Raw-pointer
chains (like those above) add a destructor that walks and frees each node. For
single-owner chains, smart pointers automate the cleanup:

```cpp
#include <memory>

struct Node {
    int data;
    std::unique_ptr<Node> next;  // deleting the head destroys the tail chain
    explicit Node(int v) : data(v), next(nullptr) {}
};
```

> [!WARNING]
> Smart pointers do **not** fit doubly linked lists or cycles — ownership is
> shared rather than unique. Raw pointers with careful `delete` stay the norm
> there; C# sidesteps the whole problem via garbage collection.

## 6. Complexity Analysis

The cost of every linked-list operation is driven by one question: **how many
pointers must I follow to reach the position?** Splicing is always O(1); walking
is O(n).

- **Access is O(n)** because there is no base address and index arithmetic — you
  must chase `next` one node at a time. This is the price of dynamic size.
- **Head operations are O(1)** because the head is the entry point; nothing must
  be traversed.
- **Tail operations are O(n) without a tail pointer, O(1) with one** — this is
  why real implementations keep both ends.
- **Space is O(n)** for storage plus **O(1)** extra for iterative algorithms.
  Recursive algorithms add **O(n)** call-stack space.

> [!WARNING]
> "O(1) insertion" always means *O(1) once you already stand at the insertion
> point*. If you must search for the point first, the whole operation is O(n).

---

> **Next:** [Practice — Linked Lists](practice.md)
