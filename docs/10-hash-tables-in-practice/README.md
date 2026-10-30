# Hash Tables in Practice

> **Lesson 10 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — A hash table maps a *key* to a *value* using a **hash function** that
> turns the key into a bucket index, giving **O(1) average** lookup, insertion,
> and deletion. The price is **unordered** storage, and the worst case degrades to
> **O(n)** when many keys collide.

## Table of Contents

- [1. Standard Libraries: C++ and C#](#1-standard-libraries-c-and-c)
- [2. Hashing Custom Types](#2-hashing-custom-types)
- [3. Common Patterns](#3-common-patterns)
- [4. Worked Examples](#4-worked-examples)

---

## 1. Standard Libraries: C++ and C#

### 1.1 Hash vs. tree in C++

`std::unordered_map` and `std::map` both associate key with value, but their
internals and guarantees differ fundamentally.

| Feature | `std::unordered_map` | `std::map` |
|---------|----------------------|------------|
| Backend | Hash table | Balanced BST (red-black) |
| Ordering | None | Sorted by key |
| `find` average | **O(1)** | O(log n) |
| `find` worst | O(n) | O(log n) |
| Iteration order | Unspecified | Ascending key |
| Key requirement | `std::hash` + `==` | `<` (strict weak ordering) |
| Extra per-entry cost | Bucket array overhead | Node + pointers |

Rule of thumb: **need speed and don't care about order → unordered; need sorted
iteration or range queries → map.**

### 1.2 C# `Dictionary` and `HashSet`

C# mirrors this with `Dictionary<TKey, TValue>` and `HashSet<T>`. Both rely on the
`GetHashCode()` / `Equals()` **contract**: if `a.Equals(b)` is true, then
`a.GetHashCode() == b.GetHashCode()` *must* be true. Equal objects must agree on
their hash, or the table can never find them.

```csharp
using System;
using System.Collections.Generic;

var ages = new Dictionary<string, int>
{
    ["alice"] = 30,
    ["bob"] = 25,
};

ages["alice"] = 31;                       // update
ages.TryGetValue("bob", out int bobAge);  // safe probe, no exception
bool hasCarol = ages.ContainsKey("carol");

var seen = new HashSet<int> { 1, 2, 3 };
seen.Add(2);            // returns false: already present
bool has4 = seen.Contains(4);

// Like C++ unordered_map, Dictionary does NOT preserve insertion order.
// Use OrderedDictionary / an explicit list if order matters.

Console.WriteLine($"{bobAge} {hasCarol} {has4}");
```

> [!TIP]
> `Dictionary` throws on a missing key with `[key]`; always prefer
> `TryGetValue` in hot paths to avoid exceptions and double lookups.

## 2. Hashing Custom Types

C++ containers require **two** things for a key type `K`: `std::hash<K>` and
`operator==`. To make your own type usable, specialize `std::hash`.

```cpp
#include <cstddef>
#include <functional>
#include <string>
#include <unordered_map>

struct Point {
    int x, y;
    bool operator==(const Point& o) const { return x == o.x && y == o.y; }
};

// SplitMix-style mixing of two ints, then combine.
namespace std {
    template <>
    struct hash<Point> {
        std::size_t operator()(const Point& p) const noexcept {
            std::size_t h1 = std::hash<int>{}(p.x);
            std::size_t h2 = std::hash<int>{}(p.y);
            // 0x9e3779b9 is the golden-ratio constant used to mix bits.
            return h1 ^ (h2 + 0x9e3779b9u + (h1 << 6) + (h1 >> 2));
        }
    };
}

int main() {
    std::unordered_map<Point, std::string> labels;
    labels[{0, 0}] = "origin";
    labels[{1, 2}] = "a";
    // labels.find({1, 2}) works because both == and hash<Point> exist.
}
```

The same contract appears in C# as an override pair:

```csharp
public readonly struct Point
{
    public int X { get; }
    public int Y { get; }
    public Point(int x, int y) => (X, Y) = (x, y);

    public override bool Equals(object? obj) =>
        obj is Point p && p.X == X && p.Y == Y;

    public override int GetHashCode() =>
        HashCode.Combine(X, Y);   // must match Equals: equal points, equal hash

    public static bool operator ==(Point a, Point b) => a.Equals(b);
    public static bool operator !=(Point a, Point b) => !a.Equals(b);
}
```

> [!WARNING]
> The key must be **immutable while it is in the table**. If a field used by the
> hash changes after insertion, the entry becomes unreachable — it lives in the
> bucket of its *old* hash but is searched for at the *new* one.

## 3. Common Patterns

Hash tables power a huge share of interview problems. Know these five.

| Pattern | Idea | Typical use |
|---------|------|-------------|
| **Frequency counting** | Map element → count | Anagrams, majority element, top-k |
| **Two-sum / complement** | Store seen values, look up `target - x` | Pair-sum problems |
| **Grouping** | Map a canonical key (e.g. sorted string) to a list | Group anagrams |
| **Deduplication** | Set of seen elements | Remove duplicates, cycle detection |
| **Caching / memoization** | Map input → computed result | DP memo, recursive caching |
| **Prefix-sum + map** | Count running sums seen so far | Subarray sum equals K |

```mermaid
flowchart LR
    A["for each x in array"] --> B["need = target - x"]
    B --> C{"need in seen table?"}
    C -->|yes| D["found pair: return"]
    C -->|no| E["store x in seen table"]
    E --> A
```

*Figure 7 — The two-sum lookup: store what you've seen, ask for the complement.*

## 4. Worked Examples

### Example 1 — Two Sum

1. **Problem:** Given an array `nums` and an integer `target`, return the indices
   of the two numbers that add up to `target`. Exactly one solution exists.
2. **Intuition:** For each number `x`, its partner must be `target - x`. If we've
   already seen that partner, we're done — no need to scan twice.
3. **Approach:** Walk the array once. Keep a hash map from value → index. At each
   `x`, check whether `target - x` is already stored; if so return both indices;
   otherwise store `x → index`.
4. **Solution:**
   ```cpp
   #include <unordered_map>
   #include <vector>

   std::vector<int> twoSum(const std::vector<int>& nums, int target) {
       std::unordered_map<int, int> seen;   // value -> index
       for (int i = 0; i < static_cast<int>(nums.size()); ++i) {
           int need = target - nums[i];
           auto it = seen.find(need);
           if (it != seen.end()) return {it->second, i};
           seen[nums[i]] = i;
       }
       return {};   // unreachable given the problem guarantee
   }
   ```
5. **Complexity:** O(n) average time (one pass, O(1) average lookups), O(n) space
   for the map. Worst case O(n²) only with a pathological hash.
6. **Edge cases:** Duplicate values (`[3, 3]`, target 6 — store then find);
   negative numbers; a value equal to `target/2`.

### Example 2 — Group Anagrams

1. **Problem:** Given a list of strings, group the ones that are anagrams of each
   other.
2. **Intuition:** Anagrams share the same multiset of letters. If we build a
   **canonical key** (e.g. the sorted string, or a 26-length count vector), all
   anagrams map to the same key.
3. **Approach:** Use an `unordered_map` keyed by the canonical form, mapping to a
   list of original strings. Append each word to its group.
4. **Solution:**
   ```cpp
   #include <array>
   #include <string>
   #include <unordered_map>
   #include <vector>

   std::vector<std::vector<std::string>>
   groupAnagrams(const std::vector<std::string>& words) {
       std::unordered_map<std::string, std::vector<std::string>> groups;
       for (const auto& w : words) {
           std::array<int, 26> count{};              // a..z
           for (char c : w) count[c - 'a']++;
           std::string key;                          // canonical signature
           for (int i = 0; i < 26; ++i) {
               key += std::to_string(count[i]);
               key += '#';                           // separator avoids ambiguity
           }
           groups[key].push_back(w);
       }
       std::vector<std::vector<std::string>> out;
       for (auto& [k, v] : groups) out.push_back(std::move(v));
       return out;
   }
   ```
5. **Complexity:** O(N · L) average time, where `N` = number of words and `L` =
   max length (build the key per word); O(N · L) space.
6. **Edge cases:** Empty string; words with repeated letters; using a count key
   avoids the O(L log L) sort and the `"1#11#"` vs `"11#1#"` ambiguity.

### Example 3 — Subarray Sum Equals K

1. **Problem:** Count the number of contiguous subarrays whose elements sum to `k`.
2. **Intuition:** Let `prefix[i]` be the sum of the first `i` elements. A subarray
   `(i, j]` sums to `k` exactly when `prefix[j] - prefix[i] = k`, i.e.
   `prefix[i] = prefix[j] - k`. So for each `j`, count how many earlier prefixes
   equalled `prefix[j] - k`.
3. **Approach:** Keep a hash map from prefix sum → how many times it has occurred,
   seeded with `{0: 1}` (the empty prefix). Walk the array, updating `prefix`, and
   add `count[prefix - k]` to the answer.
4. **Solution:**
   ```cpp
   #include <unordered_map>
   #include <vector>

   int subarraySum(const std::vector<int>& nums, int k) {
       std::unordered_map<long long, int> seen;
       seen[0] = 1;                     // empty prefix
       long long prefix = 0;
       int count = 0;
       for (int x : nums) {
           prefix += x;
           auto it = seen.find(prefix - k);
           if (it != seen.end()) count += it->second;
           seen[prefix]++;
       }
       return count;
   }
   ```
5. **Complexity:** O(n) average time, O(n) space. (Prefix sums fit in `long long`
   to avoid overflow.)
6. **Edge cases:** Negative numbers (the sliding window fails here — this hash
   approach is required); `k = 0`; subarrays starting at index 0 (handled by the
   `seen[0] = 1` seed).

---

> **Next:** [Practice — Hash Tables in Practice](practice.md)
