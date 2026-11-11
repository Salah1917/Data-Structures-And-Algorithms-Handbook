# Tries — Practice

> **Lesson 15 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [Warm-Up Questions](#warm-up-questions)
- [Guided Exercises](#guided-exercises)
- [Practice Problems](#practice-problems)
- [Complexity Review](#complexity-review)
- [Common Mistakes](#common-mistakes)
- [Interview Questions](#interview-questions)
- [Key Takeaways](#key-takeaways)

---

## Warm-Up Questions

1. **What does `search("ca")` return on a trie containing only `{cat, car, dog}`,
   and why?** It returns `false`: the path `c → a` exists, but the node it reaches
   has `isEnd = false`, so no stored word ends there.
2. **What is the difference between `search` and `startsWith`?**
   `search` requires the walk to end on a node with `isEnd = true`; `startsWith`
   only requires the path to exist and ignores `isEnd`.
3. **If a trie stores `n` words of total length `N`, how many nodes does it
   contain?** At most `N + 1` (the root plus one node per character), fewer when
   prefixes are shared.
4. **Why can a hash set of strings not replace a trie for autocomplete?** Hashing
   scatters strings; it cannot cheaply enumerate all keys sharing a prefix. A trie
   keeps shared prefixes on a shared path, so a prefix is a subtree.
5. **In a fixed `children[26]` node, how much pointer memory is allocated even for
   a leaf?** 26 pointers (~208 bytes on 64-bit), regardless of how many children
   are actually used.

## Guided Exercises

### Exercise 1 — Trace an insert

Insert `{cat, car, dog}` one word at a time into an empty trie. Then insert `cars`
and describe exactly which nodes are created.

**Solution.** `cat` creates `c → a → t` and flags `t`. `car` reuses `c → a` and
creates `r`, flagging `r`. `dog` creates `d → o → g`, flagging `g`. Inserting
`cars` reuses `c → a → r` and creates the single node `s`, flagging it. Only one
new node is created.

### Exercise 2 — Count prefix matches

Given the trie above, list every stored word that has the prefix `ca`.

**Solution.** Walk `c → a`; the reaching node is a prefix of `cat`, `car`, and
`cars`. The words are `cat`, `car`, `cars`.

### Exercise 3 — Compact nodes with a map

Rewrite the `Node` struct so children live in a `std::unordered_map<char, Node*>`
instead of a fixed array. What changes about lookup cost and memory?

**Solution.** Child lookup becomes expected O(1) with hashing (O(log Σ) with an
ordered `std::map`), and each node stores memory proportional to its **actual**
branching factor instead of a fixed 26. This is the right trade for sparse or
Unicode alphabets.

## Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Implement Trie (Prefix Tree) | Medium | Trie insert/search/startsWith |
| 2 | Word Search II | Hard | Trie + grid DFS pruning |
| 3 | Longest Common Prefix (many strings) | Easy | Trie descent |
| 4 | Design Add and Search Words (wildcards) | Medium | Trie DFS with `.` |

**Hints.** For #3, insert all strings and walk down while every node has exactly
one child and no `isEnd`. For #4, at a `.` recursively try **all** children of the
current node instead of a single indexed child.

## Complexity Review

| Operation | Time | Space |
|-----------|------|-------|
| `insert(word)` | O(m) | O(m) new nodes worst case |
| `search(word)` | O(m) | O(1) |
| `startsWith(prefix)` | O(m) | O(1) |
| Build all `n` words of total length `N` | O(N) | O(N·Σ) with arrays, O(N) with maps |

`m` is the query length and `N` is the total number of characters stored. Every
operation is linear in the length of the query, independent of how many words the
trie holds.

## Common Mistakes

> [!WARNING]
> **Forgetting `isEnd`.** `search("ca")` must be `false` even if `ca` is a prefix
> of `cat`. Returning `true` from a successful walk conflates `search` with
> `startsWith`. Always check the terminal flag.

## Interview Questions

- **Q.** When would you use a trie instead of a hash set of strings?
  **A.** Whenever the operation is prefix-based (autocomplete, `startsWith`,
  longest common prefix) — hashing cannot exploit shared prefixes.
- **Q.** What's the memory cost of a trie, and how do you reduce it?
  **A.** Up to O(N · Σ) with fixed arrays; switch to maps for sparse alphabets or
  use a compressed/radix trie to collapse single-child chains.

## Key Takeaways

- A **trie** stores shared prefixes once; `insert`/`search`/`startsWith` are all
  O(m), and it is the go-to for prefix problems.
- Node design is a real tradeoff: fixed arrays are fast but memory-hungry; maps
  and **radix/compressed tries** save space.

---

> **Next:** [Lesson 16 — Segment Trees & Union-Find](../16-segment-trees-and-union-find/README.md)
