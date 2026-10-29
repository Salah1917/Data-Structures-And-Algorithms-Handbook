# Hashing & Collisions — Practice

> **Lesson 09 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [1. Warm-Up Questions](#1-warm-up-questions)
- [2. Guided Exercise — Build a Separate-Chaining Hash Map](#2-guided-exercise--build-a-separate-chaining-hash-map)
- [3. Complexity Review](#3-complexity-review)
- [4. Practice Problems](#4-practice-problems)
- [5. Common Mistakes](#5-common-mistakes)
- [6. Key Takeaways](#6-key-takeaways)

---

## 1. Warm-Up Questions

Answer these from the theory before writing any code.

1. Why must a hash function be **deterministic**, and what breaks if it is not?
2. Which single number best predicts hash-table performance, and how is it defined?
3. Name the two dominant **collision-resolution** families.
4. Why are collisions **guaranteed** rather than merely possible?
5. Why must an open-addressed table use a **tombstone** on delete instead of
   emptying the slot?

## 2. Guided Exercise — Build a Separate-Chaining Hash Map

Below is a minimal **separate-chaining** hash map — enough to see every moving
part. It uses `% m` for the index and `std::list` for chains.

```cpp
#include <list>
#include <string>
#include <utility>
#include <vector>

template <typename K, typename V>
class ChainedMap {
public:
    explicit ChainedMap(std::size_t buckets = 8)
        : buckets_(buckets), size_(0) {}

    void put(const K& key, const V& value) {
        auto& chain = buckets_[index(key)];
        for (auto& kv : chain) {
            if (kv.first == key) { kv.second = value; return; }  // update
        }
        chain.emplace_back(key, value);   // insert new
        if (++size_ > buckets_.size()) rehash();   // keep alpha <= 1
    }

    bool get(const K& key, V& out) const {
        const auto& chain = buckets_[index(key)];
        for (const auto& kv : chain) {
            if (kv.first == key) { out = kv.second; return true; }
        }
        return false;
    }

    bool erase(const K& key) {
        auto& chain = buckets_[index(key)];
        for (auto it = chain.begin(); it != chain.end(); ++it) {
            if (it->first == key) { chain.erase(it); --size_; return true; }
        }
        return false;
    }

    std::size_t size() const { return size_; }

private:
    std::size_t index(const K& key) const {
        return std::hash<K>{}(key) % buckets_.size();
    }

    void rehash() {
        std::vector<std::list<std::pair<K, V>>> old;
        old.swap(buckets_);
        buckets_.assign(old.size() * 2, {});   // double the buckets
        for (auto& chain : old)
            for (auto& kv : chain)
                buckets_[index(kv.first)].push_back(kv);   // reinsert
    }

    std::vector<std::list<std::pair<K, V>>> buckets_;
    std::size_t size_;
};
```

A `main` that exercises it:

```cpp
#include <iostream>

int main() {
    ChainedMap<std::string, int> ages;
    ages.put("alice", 30);
    ages.put("bob", 25);
    ages.put("alice", 31);      // update, not a duplicate

    int v = 0;
    if (ages.get("alice", v)) std::cout << "alice=" << v << '\n';  // 31
    std::cout << "size=" << ages.size() << '\n';                    // 2
    ages.erase("bob");
    std::cout << "contains bob: " << ages.get("bob", v) << '\n';    // 0
}
```

And the standard tool you'll actually use:

```cpp
#include <string>
#include <unordered_map>
#include <unordered_set>

int main() {
    std::unordered_map<std::string, int> freq;   // {key -> value}
    freq["a"]++;         // inserts "a" with 0, then increments to 1
    freq["b"]++;
    freq["a"]++;         // now 2

    std::unordered_set<int> seen = {1, 2, 3};    // keys only, no values
    if (seen.count(2)) { /* O(1) average */ }
}
```

> [!NOTE]
> `operator[]` on a missing key **default-inserts** a zero-initialized value. Use
> `find` or `at` when you only want to check existence without mutating the map.

**Try it yourself:** add an `erase` that handles the head of a chain, then write a
small driver that inserts enough keys to force at least one `rehash`. Watch `α`
stay `≤ 1`.

## 3. Complexity Review

Let `n` = number of entries, `m` = number of buckets, `α = n/m`.

| Operation | Average | Worst | Assumption for average |
|-----------|---------|-------|------------------------|
| Insert | O(1) | O(n) | Good hash, `α` bounded, geometric resize |
| Lookup | O(1) | O(n) | Same |
| Delete | O(1) | O(n) | Same (chaining / open addressing) |
| Iterate all | O(n + m) | O(n + m) | Must visit every bucket |
| Resize/rehash | O(n) | O(n) | Triggers on threshold crossing |

**Why average is O(1).** With uniform hashing, the expected number of comparisons
is about `1 + α` for a hit (chaining) — a constant when `α` is bounded. Since
resizing keeps `α ≤ 1` (or `≤ 0.75`), lookups are expected O(1).

**Why worst is O(n).** If every key collides into one bucket, a lookup scans all
`n` entries. Java 8+'s treeified buckets reduce this to O(log n) per bucket.

**Space.** The table of `m` buckets plus the `n` stored entries and their chains →
**O(n + m)**, i.e. O(n) after a resize keeps `m = Θ(n)`.

## 4. Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Implement `hashInt` (Knuth multiplicative) and reduce it mod `m`; observe the spread | Easy | Integer hashing |
| 2 | Hand-compute a polynomial rolling hash with Horner's rule; compare with Figure 2 | Easy | Rolling hash |
| 3 | Insert keys chosen to collide into a chained table; draw the final bucket array | Easy | Separate chaining |
| 4 | Trace linear probing for the same keys, then delete one and explain the tombstone | Medium | Open addressing |
| 5 | Given `n` and `m`, compute `α` and decide whether a rehash at `0.75` is due | Easy | Load factor |
| 6 | Implement `put` / `get` / `erase` / `rehash` for `ChainedMap`, keeping `α ≤ 1` | Medium | Internals |
| 7 | Compare linear, quadratic, and double hashing on one fixed insert sequence | Medium | Probe strategies |

## 5. Common Mistakes

> [!WARNING]
> **Non-deterministic hashing.** If `hash(k)` depends on changing state, the key
> lands in a different bucket on lookup than it did on insert and becomes
> unreachable — invariant 1 fails.

> [!WARNING]
> **Stopping at `% m`.** Choosing a bucket index is not the end of the story; the
> pigeonhole principle guarantees two keys can share it. Always resolve the
> collision.

> [!WARNING]
> **Letting the load factor climb.** Without a rehash, probe chains grow and
> lookups drift toward O(n). Resize **geometrically** to keep `α` bounded.

> [!WARNING]
> **Emptying a slot on delete.** In open addressing this breaks the probe chain for
> later keys. Write a **tombstone** and reclaim it on the next rehash.

> [!WARNING]
> **Believing a "perfect" hash removes collisions.** A good hash only makes them
> rare and evenly spread; it never eliminates them.

## 6. Key Takeaways

- A hash function compresses an arbitrary key space into `m` buckets and must be
  **deterministic, uniform, and fast**.
- Collisions are **inevitable** (pigeonhole); the goal is to make them rare and
  evenly spread, not to prevent them.
- The **load factor `α = n/m`** is the single best predictor of performance.
- **Separate chaining** stores a container per bucket and tolerates `α > 1`;
  **open addressing** probes one entry per slot (linear, quadratic, double hashing).
- Open-addressing deletes need **tombstones** so lookups keep probing.
- **Geometric resizing** keeps `α` bounded and makes insertion **O(1) amortized**.

---

> **Next:** [Lesson 10 — Hash Tables in Practice](../10-hash-tables-in-practice/README.md)
