# Hashing & Collisions

> **Lesson 09 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — A hash table maps a *key* to a *value* using a **hash function** that
> turns the key into a bucket index, giving **O(1) average** lookup, insertion,
> and deletion. The price is **unordered** storage, and the worst case degrades to
> **O(n)** when many keys collide.

## Table of Contents

- [1. Intuition](#1-intuition)
- [2. Visual Model](#2-visual-model)
- [3. Formal Definition](#3-formal-definition)
- [4. Hash Functions](#4-hash-functions)
- [5. Core Operations](#5-core-operations)
- [6. Collision Resolution](#6-collision-resolution)
- [7. Resizing & Rehashing](#7-resizing--rehashing)

---

## 1. Intuition

Think of a coat check at a busy venue. You hand over your coat (a **value**) and
receive a numbered ticket (a **key**). Later you present the ticket and the
attendant walks straight to the right hook — no scanning every coat in the room.

That "walk straight to the right hook" is the whole idea of a hash table. A
**hash function** converts your key into a shelf number, so the computer can jump
directly to where the value should live instead of searching.

Compare this to an array indexed by a *contiguous* integer range. An array is
blazing fast only if keys are small integers `0, 1, 2, …`. A hash table
**compresses an arbitrary key space** — strings, IDs, objects — into a small
range of array indices. The magic is that this compression is *deterministic*:
the same key always lands on the same shelf.

> [!NOTE]
> The tradeoff is **order**. Because keys are scattered by a hash, there is no
> "first" or "next" element in any meaningful sense. If you need sorted keys or
> ordered traversal, a tree-based map is the right tool.

## 2. Visual Model

A hash table is an array of **buckets**. We hash the key to choose a bucket, then
store the value there. Here `hash(key) % m` maps every key into the range
`0 … m-1` for a table of size `m = 8`.

```mermaid
flowchart LR
    subgraph Table["Bucket array (m = 8)"]
        direction TB
        B0["0: empty"]
        B1["1: dog -> 7"]
        B2["2: cat -> 3"]
        B3["3: empty"]
        B4["4: empty"]
        B5["5: empty"]
        B6["6: empty"]
        B7["7: empty"]
    end
    K1["key = 'cat'"] --> H1["hash('cat') = 1234"]
    H1 --> M1["1234 % 8 = 2"]
    M1 --> B2
    K2["key = 'dog'"] --> H2["hash('dog') = 9921"]
    H2 --> M2["9921 % 8 = 1"]
    M2 --> B1
```

*Figure 1 — A hash function maps each key to a bucket index in the array.*

Two different keys can hash to the same bucket. That event is a **collision**, and
handling it gracefully is the central engineering challenge of hash tables.

## 3. Formal Definition

A hash table stores a set of `(key, value)` pairs and supports lookup by key. It
is built from three parts:

| Component | Meaning |
|-----------|---------|
| **Key space `U`** | All possible keys (often huge, e.g. all strings) |
| **Hash function `h : U → {0, …, m-1}`** | Maps a key to a bucket index |
| **Bucket array of size `m`** | The physical storage for entries |

The **load factor** is

```
α = n / m
```

where `n` is the number of stored entries and `m` is the number of buckets. It
measures how full the table is, and it is the single best predictor of
performance: as `α` grows, collisions grow, and lookups slow down.

**Invariants of a well-formed table:**

1. `h` is **deterministic** — the same key always produces the same index.
2. Every stored key is reachable by following `h(key)` plus the collision rule.
3. `0 ≤ α ≤ 1` for open addressing; chaining may allow `α > 1`.

### Why collisions are inevitable

By the **pigeonhole principle**, if `|U| > m` then two distinct keys *must* share a
bucket — there are more keys than holes. Since real key spaces (all strings of
length ≤ 20) vastly outnumber any practical bucket count, collisions are not an
edge case; they are guaranteed. A good hash function doesn't *eliminate*
collisions, it makes them **rare and evenly spread**.

## 4. Hash Functions

A hash function must be three things:

- **Deterministic** — `hash(k)` never changes for a fixed `k` while the object is
  in the table.
- **Uniform** — outputs spread evenly across buckets, so `α` reflects the true
  density rather than clumping.
- **Fast** — computing `hash(k)` must be cheap relative to the lookup it enables.

### 4.1 Integer hashing

For integers, a common technique is to **multiply by a large odd constant** and
take the high bits (the Fibonacci / Knuth multiplicative method), because the low
bits of raw integers are often non-random.

```cpp
// Knuth multiplicative hashing for a 32-bit integer.
std::size_t hashInt(std::uint32_t x) {
    return x * 2654435761u;  // 2^32 / golden ratio (odd constant)
}
```

### 4.2 String hashing — polynomial rolling hash

Strings are sequences of characters, so we fold them into a single number. The
**polynomial rolling hash** treats the string as digits of a base-`p` number:

```
h(s) = s[0]·p^(k-1) + s[1]·p^(k-2) + ... + s[k-1]
```

Using `p = 31` (a small odd prime) is conventional and works well. This is
computed incrementally with Horner's rule: `h = h * p + c`.

```mermaid
flowchart LR
    A["start h = 0"] --> B["c = 'h'"]
    B --> C["h = 0*31 + 104 = 104"]
    C --> D["c = 'i'"]
    D --> E["h = 104*31 + 105 = 3329"]
    E --> F["final hash = 3329"]
```

*Figure 2 — A polynomial rolling hash folds each character into the running value.*

### 4.3 `std::hash`

The C++ standard library provides `std::hash<T>` in `<functional>` for all
fundamental types and `std::string`. You rarely call the algorithm directly —
the containers do — but you can:

```cpp
#include <functional>
#include <iostream>
#include <string>

int main() {
    std::hash<std::string> hasher;
    std::size_t h = hasher("hello");   // implementation-defined value
    std::cout << h << '\n';
    // The SAME string yields the SAME value within a single program run.
}
```

> [!WARNING]
> `std::hash` values are **not stable across runs** or compiler versions. Never
> persist a hash to disk, send it over the network, or compare across processes.

## 5. Core Operations

| Operation | Description | Average | Worst |
|-----------|-------------|---------|-------|
| `insert(k, v)` | Compute `h(k)`, place entry, resolving collisions | O(1) | O(n) |
| `find(k)` | Compute `h(k)`, scan that bucket for `k` | O(1) | O(n) |
| `erase(k)` | Compute `h(k)`, locate `k`, remove entry | O(1) | O(n) |
| `contains(k)` | Alias for `find(k) != end()` | O(1) | O(n) |

Average times assume a good hash function and `α` kept bounded by resizing.
Worst case O(n) occurs when every key collides into one bucket.

## 6. Collision Resolution

There are two dominant families.

### 6.1 Separate chaining

Each bucket holds a **container of all entries** that hash to it — traditionally a
**linked list**. `find` hashes, then linearly scans the short chain.

```mermaid
flowchart LR
    subgraph Buckets["Bucket array (m = 4)"]
        direction TB
        B0["0"] --> N0["-> null"]
        B1["1"] --> N1["(k1,v1)"] --> N2["(k5,v5)"] --> N3["-> null"]
        B2["2"] --> N4["(k2,v2)"] --> N5["-> null"]
        B3["3"] --> N6["-> null"]
    end
```

*Figure 3 — Separate chaining: colliding keys share a linked list.*

If all `n` keys collide, one chain holds them all and a lookup scans O(n) nodes.
With a good hash, expected chain length is `α = n/m`.

> [!TIP]
> **Java 8+** converts a bucket's list into a **balanced tree** (red-black) once it
> exceeds a threshold (8 entries). This caps the worst case of a single bucket at
> **O(log n)** instead of O(n), defending against adversarial collisions.

### 6.2 Open addressing

Rather than store chains, open addressing stores **one entry per bucket** and, on
collision, *probes* the array for the next free slot. The probe sequence is
determined by a strategy:

- **Linear probing** — try `(h(k) + i) % m` for `i = 0, 1, 2, …`. Simple and
  cache-friendly, but suffers **primary clustering**: occupied runs grow and merge,
  lengthening future probes.
- **Quadratic probing** — try `(h(k) + c₁i + c₂i²) % m`. Breaks up primary
  clustering but can create **secondary clustering** (keys with the same `h` follow
  the same probe path) and only visits all slots for certain `m`.
- **Double hashing** — step size from a second hash: `(h₁(k) + i·h₂(k)) % m`.
  Virtually eliminates clustering; needs `h₂(k) ≠ 0`.

```mermaid
flowchart TD
    S["insert key k, index h(k)"] --> Q{"slot i occupied?"}
    Q -->|no| P["place k at slot i"]
    Q -->|yes| N["probe next: i = (i + step) mod m"]
    N --> Q
```

*Figure 4 — Open addressing probes forward until it finds an empty slot.*

### 6.3 Tombstone deletion

In open addressing you **cannot simply empty** a slot on delete — that would break
the probe chain for keys that were inserted after it. Instead you write a
**tombstone**: a marker meaning "this slot had an entry, but you may probe past it."

```mermaid
stateDiagram-v2
    [*] --> Empty
    Empty --> Occupied: insert
    Occupied --> Tombstone: erase
    Tombstone --> Occupied: insert reuses slot
    Tombstone --> Empty: slot_never_used_here
```

*Figure 5 — A deleted slot becomes a tombstone so lookups keep probing.*

Tombstones must eventually be reclaimed (typically on the next rehash), otherwise
they accumulate and degrade performance toward O(n).

## 7. Resizing & Rehashing

When `α` crosses a threshold (commonly `0.75` for chaining, `0.5–0.7` for open
addressing), the table **grows geometrically** (usually doubles) and **rehashes**
every entry into its new bucket, because `h(k) % m` changes when `m` changes.

```mermaid
sequenceDiagram
    participant HT as Hash table
    participant Old as Old array (m = 4)
    participant New as New array (m = 8)
    Note over HT: load factor α = 3/4 = 0.75 → resize
    HT->>New: allocate 8 buckets
    HT->>Old: iterate every entry
    Old-->>New: reinsert with h(k) % 8
    Note over HT: old array freed; alpha drops to 3/8
```

*Figure 6 — Doubling the bucket count forces every key to be rehashed.*

Doubling gives **O(1) amortized** insertion — the same argument as
`std::vector::push_back` (see [Complexity Analysis](../02-complexity-analysis/README.md)).
Even though one insert triggers an O(n) rehash, spreading that cost over `n`
inserts makes the average O(1).

| Growth strategy | New size | Amortized insert |
|-----------------|----------|------------------|
| Add a constant | `m + 1` | O(n) — too slow |
| **Geometric (×2)** | `2m` | **O(1)** amortized |
| Grow to next prime | `p > 2m` | O(1) amortized |

---

> **Next:** [Practice — Hashing & Collisions](practice.md)
