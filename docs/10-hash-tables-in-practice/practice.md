# Hash Tables in Practice — Practice

> **Lesson 10 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [1. Warm-Up Questions](#1-warm-up-questions)
- [2. Complexity Review](#2-complexity-review)
- [3. Common Mistakes](#3-common-mistakes)
- [4. Interview Questions](#4-interview-questions)
- [5. Key Takeaways](#5-key-takeaways)
- [6. Practice Problems](#6-practice-problems)
- [7. Further Reading](#7-further-reading)

---

## 1. Warm-Up Questions

1. When should you pick `std::unordered_map` over `std::map`, and vice versa?
2. What two things must a custom type provide to be usable as a C++ key?
3. Which of the five common patterns does *group anagrams* use?
4. What does `operator[]` do when you read a key that is not in the map?
5. In C#, what contract must `Equals` and `GetHashCode` satisfy?

## 2. Complexity Review

| Operation | Average | Worst | Space |
|-----------|---------|-------|-------|
| Insert | O(1) | O(n) | O(1) amortized |
| Lookup / Contains | O(1) | O(n) | O(1) |
| Delete | O(1) | O(n) | O(1) |
| Iterate all entries | O(n + m) | O(n + m) | O(1) extra |
| Resize / rehash | O(n) | O(n) | O(n) |
| Chaining, chain length | `α = n/m` | O(n) | O(n + m) |
| Open addressing, probes | `1/(1-α)` | O(n) | O(m) |
| Java 8+ treeified bucket | O(1) | O(log n) | O(n) |

*Assumptions: a uniform hash function and `α` kept bounded by geometric resizing.*

## 3. Common Mistakes

> [!WARNING]
> **Mutable keys.** If a key's hash-relevant fields change while it is in the
> table, it becomes unfindable. Store an immutable *copy* of the key, or key by a
> stable ID.

> [!WARNING]
> **Hashing changing state.** Never call `hash` on an object whose fields may
> mutate between insert and lookup; the hash you compute later won't match the
> bucket you stored it in.

> [!WARNING]
> **Assuming O(1) worst case.** Hash tables are **O(1) average**, **O(n) worst**.
> Adversarial or clustered keys destroy the speedup. Say "average" when you mean it.

> [!WARNING]
> **A bad hash function.** A constant hash (everything → bucket 0) or a hash that
> only uses low-order bits turns the table into a linked list. Combine bits with
> mixing (e.g. multiply by the golden-ratio constant).

> [!WARNING]
> **Comparing with `==` but forgetting `hash`.** A custom type needs *both*
> `operator==` and a hash specialization, and they must agree. C# has the same
> rule for `Equals`/`GetHashCode`.

> [!WARNING]
> **Iterating a map while erasing.** Erasing invalidates iterators in
> `unordered_map`. Use `map.erase(it++)` or collect keys first.

## 4. Interview Questions

- **Q.** Why is a hash table O(1) average but O(n) worst? **A.** With uniform
  hashing, expected chain length is `α = n/m` (constant if bounded). Under total
  collision, one bucket holds all `n` entries.
- **Q.** Why are collisions inevitable? **A.** Pigeonhole: infinitely (or hugely)
  many keys map into finitely many buckets, so at least one bucket holds two keys.
- **Q.** Chaining vs. open addressing — when to prefer each? **A.** Chaining
  tolerates `α > 1` and handles deletion simply; open addressing is more
  cache-friendly and uses less memory but needs tombstones for deletes.
- **Q.** What is a tombstone and why is it needed? **A.** A delete marker in open
  addressing; emptying the slot would break the probe chain for later keys.
- **Q.** Why does resizing double the table? **A.** Geometric growth makes `n`
  inserts cost O(n) total → O(1) amortized each; constant growth would be O(n) each.
- **Q.** What is hash flooding, and how do libraries defend against it? **A.**
  An attacker sends keys that all collide, degrading to O(n). Defenses: randomize
  the hash seed per process, or switch a bucket to a balanced tree (Java 8+).
- **Q.** What contract must a key satisfy in C#? **A.** `Equals(a, b)` implies
  `a.GetHashCode() == b.GetHashCode()`; the reverse need not hold.

## 5. Key Takeaways

- A hash function turns an arbitrary key into a bucket index; lookups are
  **O(1) average** by jumping straight to the bucket.
- The tradeoff is **no ordering** — use a tree map when you need sorted keys.
- Collisions are **inevitable** (pigeonhole); resolve them with **chaining** or
  **open addressing** (linear, quadratic, double hashing).
- Keep the **load factor `α = n/m`** low; resize **geometrically** for O(1)
  amortized inserts.
- Open addressing deletes need **tombstones**.
- A key must be **immutable** while stored, and its `hash` must agree with its
  equality test.
- Always quote "**O(1) average, O(n) worst**" — and guard against hash flooding
  with per-process randomization.
- Master the patterns: **frequency counting, two-sum, grouping, deduplication,
  memoization, prefix-sum maps**.

## 6. Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Two Sum | Easy | Complement lookup |
| 2 | Contains Duplicate | Easy | Deduplication set |
| 3 | Valid Anagram | Easy | Frequency counting |
| 4 | Group Anagrams | Medium | Canonical-key grouping |
| 5 | Subarray Sum Equals K | Medium | Prefix-sum map |
| 6 | Longest Consecutive Sequence | Medium | Set + expansion |
| 7 | LRU Cache | Medium | Hash map + linked list |
| 8 | Insert Delete GetRandom O(1) | Medium | Map + vector |
| 9 | LFU Cache | Hard | Frequency buckets |
| 10 | Design a HashMap from scratch | Hard | Internals + rehash |

## 7. Further Reading

- [cppreference: `std::unordered_map`](https://en.cppreference.com/w/cpp/container/unordered_map)
- [cppreference: `std::hash`](https://en.cppreference.com/w/cpp/utility/hash)
- [Wikipedia: Hash table](https://en.wikipedia.org/wiki/Hash_table)
- [Wikipedia: Open addressing](https://en.wikipedia.org/wiki/Open_addressing)
- [Microsoft Learn: `Dictionary<TKey,TValue>`](https://learn.microsoft.com/dotnet/api/system.collections.generic.dictionary-2)
- [Microsoft Learn: `Object.GetHashCode`](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)
- CLRS, *Introduction to Algorithms*, Chapter 11 (Hash Tables).
- Sedgewick & Wayne, *Algorithms*, Chapter 3.4 (Hash Tables).
- Goodrich, Tamassia & Goldwasser, *Data Structures and Algorithms in C++*, Chapter 10.

---

> **Next:** [Lesson 11 — Trees & Traversals](../11-trees-and-traversals/README.md)
