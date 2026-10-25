# Linked Lists — Practice

> **Lesson 07 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [1. Warm-Up Questions](#1-warm-up-questions)
- [2. Common Patterns](#2-common-patterns)
- [3. Worked Examples](#3-worked-examples)
- [4. Complexity Review](#4-complexity-review)
- [5. Common Mistakes](#5-common-mistakes)
- [6. Interview Questions](#6-interview-questions)
- [7. Key Takeaways](#7-key-takeaways)
- [8. Practice Problems](#8-practice-problems)
- [9. Further Reading](#9-further-reading)

---

## 1. Warm-Up Questions

Answer these from memory before you touch the keyboard — they set up every
pattern below.

1. What two pieces of information does a node hold, and why is the **head** so
   important in a singly linked list?
2. Why is insertion at the head **O(1)** but insertion at the tail **O(n)** for a
   singly linked list with no tail pointer?
3. What problem do **dummy/sentinel nodes** solve when deleting the head?
4. In Floyd's algorithm, why must you **save `next` before rewiring** a node's
   pointer?

## 2. Common Patterns

These are the reusable moves that show up again and again in linked-list
problems.

### 2.1 Reversal (iterative)

Walk once, flipping each `next` to point backward. Three pointers (`prev`,
`cur`, `next`) do the dance:

```mermaid
flowchart LR
    subgraph S0["1. Save next, flip cur"]
        direction LR
        P0["prev=null"] --> C0["cur=1"] --> N0["next=2"] --> R0["3"] --> Z0["null"]
    end
    subgraph S1["2. Advance all"]
        direction LR
        C1["1"] --> P1["prev=1"] --> C1b["cur=2"] --> N1["next=3"] --> Z1["null"]
    end
    subgraph S2["3. Repeat until cur=null; prev is the new head"]
        direction LR
        H2["head=3"] --> T2["2"] --> O2["1"] --> Z2["null"]
    end
```

*Figure 5 — Iterative reversal: save `next`, point `cur` backward, advance.*

```cpp
Node* reverseIterative(Node* head) {
    Node* prev = nullptr;
    for (Node* cur = head; cur != nullptr; ) {
        Node* next = cur->next;   // save the remainder FIRST
        cur->next = prev;         // rewire backward
        prev = cur;
        cur = next;
    }
    return prev;
}
```

The **recursive** version is short but uses O(n) stack:

```cpp
Node* reverseRecursive(Node* head) {
    if (head == nullptr || head->next == nullptr) return head; // base case
    Node* newHead = reverseRecursive(head->next);  // reverse the rest
    head->next->next = head;                       // the next node points back
    head->next = nullptr;                          // old head becomes the tail
    return newHead;
}
```

### 2.2 Fast & slow pointers (Floyd's algorithm)

Two pointers move at different speeds. If a cycle exists, the fast one laps the
slow one and they meet; if not, the fast one hits `null`.

```mermaid
flowchart LR
    A["1"] --> B["2"] --> C["3"] --> D["4"] --> E["5"] --> C
    D -. "fast" .-> E
    B -. "slow" .-> C
```

*Figure 6 — In a cycle the fast pointer (2 steps) eventually meets the slow one (1 step).*

Common uses:

1. **Cycle detection** — they meet iff the list has a cycle.
2. **Cycle start** — after meeting, reset one pointer to the head; advance both
   one step at a time; they meet at the cycle's entry node.
3. **Middle node** — when fast reaches the end, slow is at the middle. With a
   fast pointer starting one node ahead you get the second middle for even sizes.
4. **kth from end** — move a lead pointer `k` ahead, then advance both until the
   lead hits `null`; the trailing pointer is now kth from the end.

```cpp
Node* middle(Node* head) {              // fast ends => slow sits at the middle
    Node* slow = head;
    Node* fast = head;
    while (fast != nullptr && fast->next != nullptr) {
        slow = slow->next;
        fast = fast->next->next;
    }
    return slow;                        // second middle for even lengths
}

Node* kthFromEnd(Node* head, int k) {   // keep a gap of k nodes
    Node* lead = head;
    Node* trail = head;
    while (k-- > 0) {
        if (lead == nullptr) return nullptr;   // k longer than the list
        lead = lead->next;
    }
    while (lead != nullptr) { lead = lead->next; trail = trail->next; }
    return trail;
}
```

### 2.3 Merging two sorted lists

Repeatedly take the smaller head, using a dummy node as the tail of the result.
This is the merge step of merge sort applied to lists.

### 2.4 LRU cache (capstone pattern)

A **doubly linked list + hash map** gives O(1) get and put. The list tracks
recency (front = most recent, back = least recent); the map maps a key to its
node so lookups and moves are O(1).

```mermaid
flowchart LR
    H["head sentinel"] <--> A["key A"] <--> B["key B"] <--> T["tail sentinel"]
    Map["hash map: key -> node"] -.-> A
    Map -.-> B
```

*Figure 7 — The map jumps straight to a node; the list orders nodes by recency.*

## 3. Worked Examples

### Example 1 — Reverse a linked list

1. **Problem:** Given `head` of a singly linked list, reverse it in place and
   return the new head.
2. **Intuition:** Each node must point to the node *before* it. Walk once,
   remembering where you came from.
3. **Approach:** Keep `prev`, `cur`, `next`. Save `next` **before** overwriting
   `cur->next`, then flip and advance. See [Figure 5](#21-reversal-iterative).
4. **Solution:**
   ```cpp
   Node* reverse(Node* head) {
       Node* prev = nullptr;
       while (head != nullptr) {
           Node* next = head->next;  // save remainder before clobbering
           head->next = prev;        // flip
           prev = head;              // advance
           head = next;
       }
       return prev;                  // prev is the new head
   }
   ```
5. **Complexity:** O(n) time, O(1) space. (Recursive version: O(n) stack.)
6. **Edge cases:** empty list (`nullptr` → `nullptr`); single node (unchanged);
   two nodes (must both flip).

### Example 2 — Detect and remove a cycle

1. **Problem:** Given a list that may contain a cycle, return the node where the
   cycle begins, or `nullptr` if none. Then break the cycle.
2. **Intuition:** Floyd's tortoise-and-hare detects the cycle. The distance from
   the head to the cycle start equals the distance from the meeting point to the
   cycle start.
3. **Approach:**
   - Slow +1, fast +2 until they meet (`nullptr` ⇒ no cycle).
   - Reset `slow` to head; move both +1. Their meeting node is the cycle start.
   - To remove it, walk to the node *before* the start and set `next = nullptr`.
4. **Solution:**
   ```cpp
   Node* detectCycle(Node* head) {
       Node* slow = head;
       Node* fast = head;
       while (fast != nullptr && fast->next != nullptr) {
           slow = slow->next;
           fast = fast->next->next;
           if (slow == fast) {                 // found a meeting point
               slow = head;                     // reset one pointer
               while (slow != fast) {
                   slow = slow->next;
                   fast = fast->next;
               }
               return slow;                     // cycle entry node
           }
       }
       return nullptr;                          // no cycle
   }

   void removeCycle(Node* head) {
       Node* start = detectCycle(head);
       if (start == nullptr) return;
       Node* cur = start;
       while (cur->next != start) cur = cur->next;  // find node before entry
       cur->next = nullptr;                          // break the loop
   }
   ```
5. **Complexity:** O(n) time, O(1) space — no hash set required.
6. **Edge cases:** no cycle; whole list is a cycle (entry is head); single
   self-looping node.

### Example 3 — Merge two sorted lists

1. **Problem:** Merge two sorted singly linked lists into one sorted list and
   return its head.
2. **Intuition:** This is the merge step of merge sort. Repeatedly attach the
   smaller head to the result.
3. **Approach:** Use a dummy node as the tail of the result. While both lists
   are non-empty, attach the smaller head; then attach the non-empty remainder.
4. **Solution:**
   ```cpp
   Node* mergeSorted(Node* a, Node* b) {
       Node dummy(0);                  // sentinel tail of the result
       Node* tail = &dummy;
       while (a != nullptr && b != nullptr) {
           if (a->data <= b->data) { tail->next = a; a = a->next; }
           else                    { tail->next = b; b = b->next; }
           tail = tail->next;
       }
       tail->next = (a != nullptr) ? a : b;  // attach the rest in O(1)
       return dummy.next;
   }
   ```
5. **Complexity:** O(n + m) time, O(1) space (nodes are relinked, not copied).
6. **Edge cases:** one list empty (return the other); duplicates (use `<=` to
   keep it stable); different lengths.

### Example 4 — LRU cache (capstone)

1. **Problem:** Design a cache of capacity `cap` supporting `get(key)` and
   `put(key, value)` in **O(1)**. On overflow, evict the least-recently-used key.
2. **Intuition:** A hash map finds a node in O(1); a doubly linked list orders
   nodes by recency and lets us unlink/move any node in O(1).
3. **Approach:** Keep two sentinels (`head`, `tail`). Most-recent goes right
   after `head`; the LRU sits right before `tail`. `get`/`put` move a node to
   the front; overflow deletes `tail->prev`.
4. **Solution:**
   ```cpp
   #include <unordered_map>

   struct DNode {
       int key, value;
       DNode* prev;
       DNode* next;
       DNode(int k, int v) : key(k), value(v), prev(nullptr), next(nullptr) {}
   };

   class LRUCache {
       int cap_;
       std::unordered_map<int, DNode*> map_;
       DNode* head_;   // sentinel: most recent is head_->next
       DNode* tail_;   // sentinel: least recent is tail_->prev

       void unlink(DNode* n) {
           n->prev->next = n->next;
           n->next->prev = n->prev;
       }
       void pushFront(DNode* n) {
           n->next = head_->next;
           n->prev = head_;
           head_->next->prev = n;
           head_->next = n;
       }
   public:
       explicit LRUCache(int capacity) : cap_(capacity) {
           head_ = new DNode(0, 0);
           tail_ = new DNode(0, 0);
           head_->next = tail_;
           tail_->prev = head_;
       }
       ~LRUCache() {
           for (DNode* cur = head_; cur != nullptr; ) {
               DNode* next = cur->next;
               delete cur;
               cur = next;
           }
       }

       int get(int key) {                  // O(1) average
           auto it = map_.find(key);
           if (it == map_.end()) return -1;
           DNode* n = it->second;
           unlink(n);
           pushFront(n);                   // mark as most recently used
           return n->value;
       }

       void put(int key, int value) {      // O(1) average
           auto it = map_.find(key);
           if (it != map_.end()) {
               DNode* n = it->second;
               n->value = value;
               unlink(n);
               pushFront(n);
               return;
           }
           if (static_cast<int>(map_.size()) == cap_) {
               DNode* lru = tail_->prev;   // evict least recently used
               unlink(lru);
               map_.erase(lru->key);
               delete lru;
           }
           DNode* n = new DNode(key, value);
           pushFront(n);
           map_[key] = n;
       }
   };
   ```
5. **Complexity:** O(1) average time for `get` and `put`; O(cap) space.
6. **Edge cases:** `cap = 1`; updating an existing key (must refresh recency);
   `get` on a missing key (returns `-1`); the destructor must free every node
   and the two sentinels.

## 4. Complexity Review

Use this as your quick reference before an interview or a coding session: memorise
the door where O(1) becomes O(n) and vice versa.

### Complexity Cheatsheet

| Operation | Singly (head only) | Singly (+ tail) | Doubly (+ sentinels) |
|-----------|--------------------|-----------------|----------------------|
| Access position k | O(k) | O(k) | O(k) |
| Insert head | O(1) | O(1) | O(1) |
| Insert tail | O(n) | O(1) | O(1) |
| Insert at position k | O(k) | O(k) | O(k) |
| Delete head | O(1) | O(1) | O(1) |
| Delete tail | O(n) | O(n) | O(1) |
| Delete given node | O(n) | O(n) | O(1) |
| Search value | O(n) | O(n) | O(n) |
| Reverse (iterative) | O(n) time / O(1) | O(n) / O(1) | O(n) / O(1) |
| Cycle detection | O(n) / O(1) | O(n) / O(1) | O(n) / O(1) |
| Merge two sorted lists | O(n+m) / O(1) | O(n+m) / O(1) | O(n+m) / O(1) |
| LRU get / put | — | — | O(1) average |

| Circular list variant | Representative operation | Time |
|-----------------------|--------------------------|------|
| Singly circular | Insert / delete next to a given node | O(1) |
| Singly circular | Search / position access | O(n) |
| Circular doubly | Delete given node; rewire tail to head | O(1) |

## 5. Common Mistakes

> [!WARNING]
> **Losing the rest of the list.** Writing `head->next = ...` before saving
> `head->next` orphans every following node. Always snapshot `next` first:
> `Node* next = cur->next;`

> [!WARNING]
> **Null-pointer dereference.** `fast->next->next` crashes when `fast->next` is
> `null`. Guard with `while (fast && fast->next)`.

> [!WARNING]
> **Forgetting to update `prev` in a doubly linked list.** After
> `a->next = b`, you must also set `b->prev = a`. Miss one back-link and the
> list silently corrupts.

> [!WARNING]
> **Not refreshing the head after deletion.** If you delete the head via a dummy
> node, set `head = dummy.next` at the end, or you will point at freed memory.

> [!WARNING]
> **Leaking nodes in C++.** Every `new` needs a matching `delete`. A list with no
> destructor leaks its entire chain. Prefer `std::unique_ptr` /
> `std::make_unique` for single-owner nodes.

## 6. Interview Questions

- **Q.** Why is insertion at the head O(1) but at the tail O(n) for a singly
  linked list? **A.** The head is directly reachable; the tail requires walking
  all `n` nodes unless you keep a tail pointer.
- **Q.** When is a linked list better than an array? **A.** When you insert and
  delete frequently at known positions and rarely index, or when the size is
  highly dynamic and copying is costly.
- **Q.** Why does Floyd's algorithm find the cycle start by resetting to the
  head? **A.** The head-to-start distance equals the meeting-point-to-start
  distance, so both pointers reach the entry node together.
- **Q.** How do you delete a node given only a pointer to it (not the head)?
  **A.** Copy-then-delete: overwrite the node's data with its successor's, then
  delete the successor. (Impossible to do for the tail without a `prev`.)
- **Q.** Why combine a hash map with a doubly linked list for an LRU cache?
  **A.** The map gives O(1) key lookup; the list gives O(1) recency updates and
  eviction.
- **Q.** C++ vs C# for linked lists? **A.** C++ requires manual ownership and
  `delete`; C# uses `LinkedList<T>` and lets the GC reclaim unreferenced nodes.

## 7. Key Takeaways

- A node is **data + pointer(s)**; the head is the only entry point in a singly
  linked list.
- Head operations are O(1); tail and middle operations are O(n) without extra
  pointers, because you must walk to the position.
- **Dummy/sentinel nodes** eliminate head/empty special cases.
- A doubly linked list trades memory for **O(1) deletion given a node** and
  backward traversal.
- **Save `next` before rewiring** — that one habit prevents most bugs.
- **Fast/slow pointers** solve cycle detection, cycle start, middle, and
  kth-from-end in O(n) time and O(1) space.
- The **LRU cache** is the canonical "map + doubly linked list" combination.
- Manage memory explicitly in C++; rely on the GC in C#.

## 8. Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Reverse a linked list (iterative and recursive) | Easy | Pointer rewiring |
| 2 | Find the middle node | Easy | Fast & slow pointers |
| 3 | Merge two sorted lists | Easy | Dummy nodes |
| 4 | Remove the kth node from the end | Medium | Two-pointer gap |
| 5 | Detect and find the start of a cycle | Medium | Floyd's algorithm |
| 6 | Remove duplicates from a sorted list | Easy | Traversal |
| 7 | Add two numbers stored as lists | Medium | Carry propagation |
| 8 | Check if a list is a palindrome | Medium | Reverse half / stack |
| 9 | Reorder list (L0→Ln→L1→Ln-1…) | Medium | Split, reverse, merge |
| 10 | LRU cache design | Hard | Map + doubly linked list |
| 11 | Copy a list with random pointers | Medium | Hash map / interleave |
| 12 | Flatten a multilevel doubly linked list | Medium | Pointer surgery |

## 9. Further Reading

- [cppreference — `std::list`](https://en.cppreference.com/w/cpp/container/list)
  and [`std::forward_list`](https://en.cppreference.com/w/cpp/container/forward_list).
- [cppreference — `std::unique_ptr`](https://en.cppreference.com/w/cpp/memory/unique_ptr).
- [Microsoft Learn — `LinkedList<T>`](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.linkedlist-1).
- Wikipedia, [Linked list](https://en.wikipedia.org/wiki/Linked_list).
- CLRS, *Introduction to Algorithms*, Chapter 10 (Elementary Data Structures).
- Sedgewick & Wayne, *Algorithms*, Chapter 1.3 (Bags, Queues, and Stacks).
- Continue to [Stacks & Queues](../08-stacks-and-queues/README.md) and revisit
  [Arrays](../05-arrays/README.md) for the tradeoff.

---

> **Next:** [Lesson 08 — Stacks & Queues](../08-stacks-and-queues/README.md)
